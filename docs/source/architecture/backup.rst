Program Backup
==============

L2 holds the program of a guard build twice. A word that the error correction
of L2 cannot correct is repaired from the other copy, and a copy that is lost
with its supply is built again from the other one. When both copies are lost,
the boot ROM reads the image from an SPI flash.

The two copies, their locks, and the engine that repairs them are in
``pulp_soc``. The boot ROM, the supply domains, and the tests are in
``heris-soc``. The image tool is in the runtime. The guard records what the
backup reports and resets the SoC when the program has to start again; see
:doc:`/architecture/guard`.

Current Status
--------------

``heris-soc`` integrates ``pulp_soc`` 7.5.0 and ``heris_guard`` 1.1.1. A
program built without ``CONFIG_GUARD`` does not use the backup and runs as
before.

Validation covers three layers:

* The L2 testbench of ``pulp_soc`` passes in the Vivado simulator and in
  Questa: 45 tests, and 47 with the fault injection port of the VIO build.
* ``make smoke`` and ``make full-test`` include the two SoC tests
  ``image_layout`` and ``l2_backup``.
* KCU105 implementation meets timing with the backup: setup WNS 3.186 ns,
  hold WHS 0.027 ns, and no error-level DRC violations. The design does not
  fit the Yehuo board; see :doc:`/architecture/guard`.

The backup has not been run on a board. No real supply supervisor has been
connected.

Image
-----

A copy is 64 blocks of 1 KiB. Copy A is the two private banks of L2. Copy B
is the first 64 KiB of the four interleaved banks.

.. list-table::
   :header-rows: 1

   * - Address
     - Content
     - Supply domain
   * - ``0x1C00_0000`` to ``0x1C00_FFFF``
     - Copy A. The program runs from here.
     - SoC
   * - ``0x1C01_0000`` to ``0x1C01_FFFF``
     - Copy B.
     - Backup
   * - ``0x1C02_0000`` to ``0x1C04_FFFF``
     - Memory of the program.
     - Backup

The linker script of a guard build, ``link_guard.ld``, places the program in
a copy as follows:

.. list-table::
   :header-rows: 1

   * - Blocks
     - Content
     - Written by the program
   * - 0 to n-1
     - Constants and the initial values of ``.data``.
     - No
   * - n to 30
     - Stack, ``.data``, and ``.bss``.
     - Yes
   * - 31
     - Work memory of the boot ROM.
     - Yes
   * - 32 to 63
     - Vectors and code. Block 63 ends with the descriptor.
     - No

The read-only set is the blocks 32 to 63 and 0 to n-1. The largest n is 31,
because block 31 belongs to the boot ROM until it jumps to the program.

The descriptor starts at offset ``0xFEF0`` of the copy: the magic word
``0x4B42_5348``, n, the entry point, and a word of flags. From offset
``0xFF00`` it holds one CRC-32 word for each block. The word of block 63 is
the last word of the block and covers the 255 words before it.

Copies And Locks
----------------

Each copy has a lock, ``l2_copy_lock``. Its flags exist three times and are
voted.

* Fill. After the supply of a copy has come up, every row of its banks is
  written once with a valid word of zero. Until then the banks serve no
  access.
* Seal. The lock checks block 63 and every block of the read-only set
  against the descriptor. When all have passed and none was written since,
  the copy is sealed. A sealed copy A takes no write of the bus into its
  read-only set, and a sealed copy B takes none at all. Such a write is
  answered with an error.
* Restore. A copy that is not sealed can be written as a whole from the
  other one. In operation mode this needs a grant of the guard, the answer
  of the other copy, and ``pwr_stable_i`` high. A copy asks three times at
  most until it is sealed again.
* A reset of the SoC leaves the flags of a lock. The "down" pin of the
  supply of its copy clears them.

The mode pin of the guard, ``guard_mode_i``, also selects the mode of the
locks:

.. list-table::
   :header-rows: 1

   * - ``guard_mode_i``
     - Mode
     - Locks
   * - 0
     - Service
     - The bus and the debugger may write into a sealed copy, which ends its
       seal. A write into the read-only set of copy A also ends the seal of
       copy B, so that B is built again from the new program. A restore needs
       no grant.
   * - 1
     - Operation
     - A sealed copy takes no write. A restore needs the grant of the guard.

Load and start a program in service mode, wait until both copies are sealed,
and then select operation mode.

Engine
------

The engine, ``l2_backup_engine``, is in the SoC domain. In this order it:

* serves a command of the software: seal, verify, restore, or unseal;
* repairs a word that a copy reported as uncorrectable, from the other copy
  when the word is in the read-only set of a sealed copy, and with zero
  elsewhere;
* restores copy B from copy A when A is sealed and B is not;
* runs the pass when both are sealed: every word of the read-only set is
  read in both copies. When two words that both read well differ, both
  copies check the block, and the one that passes is copied over the other.

The last three run only while the software has set ``RUN``. The start code of
a guard build seals copy A and sets ``RUN``.

The engine reports six kinds of event to the guard:

.. list-table::
   :header-rows: 1

   * - Event
     - Meaning
     - Guard
   * - Repaired
     - A word or a block was written again from the other copy.
     - Records it.
   * - Image lost
     - The read-only set of copy A cannot be repaired.
     - Withdraws the start address and resets the SoC, so the boot ROM
       recovers the image.
   * - Data lost, SoC domain
     - An uncorrectable word outside the read-only set of copy A was set to
       zero.
     - Resets the SoC.
   * - Data lost, backup domain
     - The same in the memory of the program above copy B.
     - Resets the SoC when the program has set ``BKDATA``.
   * - Refilled
     - Copy B was filled and sealed again after a cut of its supply.
     - Resets the SoC when the program has set ``BKDATA``.
   * - Backup gone
     - Copy B cannot be restored, or both copies agree with their own
       descriptor and differ.
     - Records it.

A program sets ``BKDATA`` when it keeps data in the backup domain. The start
code does this for a guard build that declares data with ``PI_L2``. Such data
lies from ``0x1C02_0000``, is written by no loader, and keeps its content
over a reset of the SoC.

Timing
~~~~~~

In a bank the bus goes first. A request of the engine that waits is served
after 16 granted accesses of the bus, so the time of a pass depends on the
program. The table gives cycles of the SoC clock, and times at 20 MHz.

.. list-table::
   :header-rows: 1

   * - Step
     - Time
     - Source
   * - One word of the pass
     - About 3 cycles on an idle bus, at most 19 when the bus uses the bank
       in every cycle.
     - RTL
   * - Pass over the largest read-only set, 63 blocks
     - 2.4 ms to about 15 ms.
     - Derived from the row above.
   * - Pass over 35 blocks while ``l2_backup`` runs
     - 99,875 cycles, 11 for each word; 5.0 ms.
     - Simulation, one sample.
   * - Restore of copy A from copy B by the boot ROM, with the check of the
       blocks
     - 54,030 cycles for 35 blocks, 6 for each word; 4.9 ms for 63 blocks.
     - Simulation; the time for 63 blocks is scaled.

The guard restarts the program about 0.31 ms after its request, ten ticks of
the slow clock; see :doc:`/architecture/guard`.

Supply Domains
--------------

``pulpissimo`` has three supply domains: the guard, the SoC, and the backup
domain, which is the module ``l2_backup_domain`` with the four interleaved
banks. Every line between two domains passes a clamp, ``hw/pwr_clamp.sv``,
that holds it at a fixed level while the driving domain is down. A domain is
reset while it is down.

.. list-table::
   :header-rows: 1

   * - Supply cut
     - Lost
     - Recovery
   * - SoC
     - Copy A and the state of the program.
     - The boot ROM restores copy A from copy B and starts the program.
   * - Backup
     - Copy B and the memory of the program beside it.
     - The engine builds copy B again from copy A. The guard resets the SoC
       when the program has set ``BKDATA``.
   * - Guard
     - The records of the guard, the start address, and the ``SAVE`` words.
     - The SoC is held in reset meanwhile. The program starts again when the
       guard is back. Both copies keep their seals.

The chip does not measure its supplies. Four pins, ``pwr_guard_down_i``,
``pwr_soc_down_i``, ``pwr_bk_down_i``, and ``pwr_stable_i``, come from a
supply supervisor on the board. The rules that the supervisor has to keep are
in ``heris-soc/README.md``, section "Contract With The Supply Supervisor". Do
not maintain another copy of these rules in this manual.

The KCU105, KC705, and Yehuo wrappers tie the three "down" pins to 0 and
``pwr_stable_i`` to 1. ``make kcu105-sram39-vio`` builds a KCU105 bitstream
in which a VIO drives the mode pin and the three "down" lines; see
``heris-soc/target/fpga/kcu105/README.md``.

Boot ROM
--------

With ``bootsel`` 0 the boot ROM recovers the protected image:

1. It waits until copy A is filled, and uses A when it is sealed.
2. When only copy B is sealed, it asks up to three times for the restore of
   A from B.
3. When A still has no image, it reads one from an SPI flash on chip select
   0, then on chip select 1. Each flash holds up to four copies of the image.
   A block that fails its check is read from the next copy.
4. It asks for the seal of A, checks that the entry point is a word address
   inside the read-only set, and jumps to it. Without a sealed image it waits
   for the debugger.

``heris-soc/sw/bootcode/README.md`` gives the flash format and the pads.

Building An Image
-----------------

Set ``CONFIG_GUARD`` in the application Makefile; see
:doc:`/software-runtime/build-and-startup`. The build seals the image with
``heris_image.py`` after the link. The tool is in
``heris-soc/sw/pulp-runtime/bin`` and has four commands:

.. code-block:: sh

   heris_image.py seal  build/app    # write n and the CRC words into the ELF
   heris_image.py check build/app    # check an ELF that was sealed
   heris_image.py info  build/app    # print the descriptor
   heris_image.py flash -o image.bin build/app

``flash`` writes the image for the SPI flash, four copies by default.

The registers of the backup follow those of the L2 patrol, from offset
``0x400`` of ``0x1A10_8000``. Offsets, bits, commands, and C accessors are in
``heris-soc/sw/pulp-runtime/include/backup.h``.

Verification
------------

Run the L2 testbench from the ``pulp_soc`` repository:

.. code-block:: sh

   scripts/run_xsim.sh
   scripts/run_questa.sh

Run the SoC tests from ``heris-soc``:

.. code-block:: sh

   make test TEST=image_layout
   make test TEST=l2_backup

.. list-table::
   :header-rows: 1

   * - Test
     - Coverage
     - Pass marker
   * - ``sw/image_layout``
     - The layout of a guard build and its CRC words, and the initial values
       of ``.data`` after a reset by the guard.
     - ``IMAGE LAYOUT PASS``
   * - ``sw/l2_backup``
     - Operation mode, with the image in two SPI flash models. The program is
       restarted six times: the seal of both copies and the refused write;
       the repair of a word with two wrong bits in either copy; a cut of the
       backup domain; a cut of the SoC domain; the loss of a word in both
       copies, twice, after which the image comes from the first and then
       from the second flash; and a cut of the guard supply.
     - ``L2 BACKUP PASS``

``l2_backup`` runs on a second optimised design of the simulation,
``vopt_tb_op``, in which the watchdog of the guard leaves time for the boot
ROM to read the flash. The suites build it when they need it.

Two host tests need no simulator:

.. code-block:: sh

   sw/bootcode/tests/run_boot_recovery_test.sh
   scripts/tests/test_heris_image.sh

Known Limits
------------

* The clamp ``hw/pwr_clamp.sv`` is a multiplexer. It marks the place of an
  isolation cell and is not one.
* The clocks are not clamped. The slow clock has to be supplied together
  with the guard.
* A "down" pulse shorter than eight periods of the slow clock, and two
  supplies down at the same time, are not simulated.
* The boot ROM has read an SPI flash only in simulation, from a flash model.
* Upsets of two copies of a lock flag in the same bit are not corrected.
