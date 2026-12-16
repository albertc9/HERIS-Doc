Build and Startup
=================

Work from ``heris-soc``. List the registered software tests, run one test, then
run the full smoke set:

.. code-block:: sh

   make test-list
   make test TEST=hello
   make test-env
   make smoke

``make test-env`` prints the effective compiler, ISA, ABI, runtime profile, and
simulator path without building an application. The repository sets those
values for every test. Do not export internal runtime variables in shell startup
files.

Adding a Test
-------------

Use ``sw/regression_tests/hello`` as the smallest application example. Create a
new directory under ``sw/regression_tests``, keep its source and Makefile
together, and register its short name, directory, and pass string in
``scripts/smoke/cv32e40p.sh``. The new test can then run through:

.. code-block:: sh

   make test TEST=<name>

Do not add a test to the default smoke list until it passes reliably with the
current CV32E40P profile and finishes within a bounded timeout.

Build Flow
----------

Runtime sources are compiled and linked with each application:

.. code-block:: text

   application sources
       + runtime sources
       + target and linker configuration
       -> application ELF
       -> target loading data
       -> execution

The default flow builds a 32-bit CV32E40P application with
``-march=rv32imc_xcorev`` and ``-mabi=ilp32``. The compiler executable prefix
does not determine the generated program width. Toolchain setup is documented
in :doc:`/getting-started/setup`.

Startup
-------

The application enters the runtime at ``_start``:

.. code-block:: text

   _start
     -> clear zero-initialized data
     -> initialize the stack, SoC, interrupts, allocation, and I/O
     -> run constructors
     -> call main()
     -> flush I/O and run destructors
     -> report the exit status

The linker places vectors, code, data, and the stack in L2 memory. The linker
configuration defines software section placement; the SoC datasheet defines
the physical memory map. Applications should not define ``_start`` or replace
the vector table unless they also provide the complete initialization path.

Restart Under the Guard
-----------------------

Set ``CONFIG_GUARD`` in the application Makefile to build the start-up support
for the SoC guard:

.. code-block:: make

   CONFIG_GUARD = 1

With this option the build links the protected image: code, constants, and
the initial values of ``.data`` lie in read-only blocks of 1 KiB, and
``heris_image.py`` writes a checksum of every block into the image after the
link. The runtime does the following at every start, before ``main()``:

* It copies the initial values of ``.data`` from the read-only part of the
  image, so a restarted program finds its initial values.
* It has the backup check and seal copy A of the image, and sets ``RUN``.
  The engine of the backup then builds copy B, compares the two copies, and
  repairs a word that one of them has lost. See :doc:`/architecture/backup`.
* When the program declares data with ``PI_L2``, it waits for copy B and
  sets ``BKDATA`` in the guard.
* At a first start it writes the address of ``_start`` to the guard as the
  start address of the core. After a reset by the guard the core then starts
  in the application instead of the boot ROM. An image whose copy A is not
  sealed gets no start address: a reset then goes through the boot ROM,
  which recovers the image.
* It sets three variables, declared in ``guard.h``:
  ``pos_guard_restarted`` is nonzero when this start follows a reset by the
  guard; ``pos_guard_cause`` and ``pos_guard_count`` hold ``RESET_CAUSE`` and
  ``RESET_COUNT`` as found at this start. Two more are declared in
  ``backup.h``: ``pos_backup_status`` holds the status of the backup at the
  end of the start code, and ``pos_backup_sealed`` is nonzero when this start
  sealed copy A.

A first start is one without a valid start address in the guard, or one after
the guard has given up.

Zero-initialized data is cleared at every start, with or without the option.
Only ``.data`` is restored. Data declared ``PI_L2`` lies from ``0x1C02_0000``,
in the supply domain of the backup. No loader writes it: it holds zeros after
power-up and keeps its content over a reset of the SoC. A cut of the backup
supply clears it, and the guard then resets the SoC. Small state that must
survive a reset belongs in the four ``SAVE`` words of the guard.

Apply the pad reset before a new program is loaded through JTAG. The pad
reset clears the start address that the guard keeps.

``sw/guard_restart`` is the reference application. The guard is described in
:doc:`/architecture/guard`.

Walkers of L2
-------------

Set ``CONFIG_L2_PATROL`` to have the start code start the walker of every
bank of L2:

.. code-block:: make

   CONFIG_L2_PATROL = 1

A walker reads its bank row by row, round after round, and writes a word
with one wrong bit back corrected. ``CONFIG_L2_PATROL_INTERVAL`` sets the idle
cycles between two rows; the default is 1024. Without the option no walker
runs after a reset. The option does not depend on ``CONFIG_GUARD``.
``sw/l2_patrol_start`` is the reference application.

Simulation Boundary
-------------------

The default smoke flow loads the application through the testbench. Runtime
startup uses fixed clock values and does not program the hardware FLLs.

Only ``l2_backup`` runs the boot ROM: after a reset without a start address
the ROM recovers the image from copy B or from the model of an SPI flash.
No test validates debug loading, a real flash, or physical board boot.
