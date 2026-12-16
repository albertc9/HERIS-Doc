Simple Runtime
==============

The developer-facing entry point is ``main()``. A minimal application needs
only standard output and a return value:

.. code-block:: c

   #include <stdio.h>

   int main(void)
   {
       printf("Hello from HERIS\n");
       return 0;
   }

Returning ``0`` reports success. A nonzero return value reports failure. In RTL
simulation, ``printf()`` writes to the testbench stdout device; it does not use
the physical UART.

Current Interfaces
------------------

The minimal C library implements ``printf()``, ``puts()``, ``putchar()``, and
``sprintf()``. It is not a complete hosted C library and does not provide a
general-purpose ``malloc()`` implementation.

The runtime provides an L2 allocator:

.. code-block:: c

   void *pi_l2_malloc(int size);
   void pi_l2_free(void *ptr, int size);

The caller supplies the allocation size again when freeing a block. Allocation
failure returns a null pointer. In a build with ``CONFIG_GUARD=1`` the
allocator takes memory of the interleaved banks only when the program
declares data with ``PI_L2``; see :doc:`build-and-startup`.

The UART driver exposes blocking transfers:

.. code-block:: c

   int uart_open(int uart_id, int baudrate);
   int uart_write(int uart_id, void *buffer, uint32_t size);
   int uart_read(int uart_id, void *buffer, uint32_t size);
   void uart_close(int uart_id);

The UART test configures the pads, opens UART 0 at 115200 baud, transfers data,
and compares the received bytes. In the default profile, application
``printf()`` remains connected to the testbench stdout; the UART test calls the
UART interfaces directly.

The bundled runtime header declares these interfaces. Until ``heris-sdk``
provides HERIS-owned public headers, use an existing regression test as the
include and build reference.

HWPE MAC HAL
------------

The PULPissimo runtime exposes the HWPE MAC v1 HAL through ``<hal/pulp.h>``.
The implementation is in ``include/hal/hwme/hwme_v1.h``. It provides context
acquisition, job configuration, trigger and status accessors, and event 140/141
mask helpers. Applications should use these accessors instead of open-coding
memory-mapped register accesses.

The CPU-driven reference is
``sw/regression_tests/hwpe_mac_integration/test.c``. It uses FC core 0, places
all accelerator buffers in shared L2, and preserves the event mask around the
event-driven job. The complete register layout remains in the runtime headers
and is not duplicated here. Poll ``STATUS`` for idle before reading the
read-to-clear ``FINISHED`` count.

The accelerator is not instantiated by default (``USE_HWPE=0``), so this HAL
applies only to a SoC built with it. See :doc:`/architecture/hwpe-mac`.

SoC Guard
---------

``include/guard.h`` declares the register offsets of the SoC guard and inline
helpers: ``guard_read()``, ``guard_write()``, ``guard_write_protected()``,
``guard_password()``, ``guard_round()``, ``guard_request()``,
``guard_save_get()``, and ``guard_save_set()``. Any application can use them.
The interrupt line of the guard is ``GUARD_IRQ``.

The runtime does not feed the watchdog. In service mode, which the board
targets and the default simulation select, the watchdog starts with the first
completed password round.
An application that never writes a password is not reset by the watchdog. An
application that uses the watchdog writes the three passwords of each round
itself.

Build with ``CONFIG_GUARD=1`` to let the program restart by itself after a
reset by the guard. The start-up behavior is described in
:doc:`build-and-startup`. The references are ``sw/guard_monitor/test.c`` and
``sw/guard_restart/test.c``. See :doc:`/architecture/guard` for the guard
itself.

L2 Protection
-------------

``include/l2_patrol.h`` declares the registers of the walkers and of the
patrol of L2, which write a stored word with one wrong bit back corrected.
``include/backup.h`` declares the registers of the program backup. Any
application can use the helpers of both.

The start code uses them with two build options. ``CONFIG_GUARD=1`` seals the
image of the program and starts the backup. ``CONFIG_L2_PATROL=1`` starts the
walker of every bank. Both are described in :doc:`build-and-startup`. See
:doc:`/architecture/backup` for the backup itself.

Current Target
--------------

The supported target is a single CV32E40P core using
``-march=rv32imc_xcorev`` and the ``ilp32`` ABI. The FPU and Zfinx are
disabled. The default execution target is QuestaSim RTL simulation.

Validation
----------

``make smoke`` validates startup and exit, testbench stdout, the absence of the
FPU and the HWPE accelerator, the return of bus accesses, the SoC guard and
the restart under it, the error correction of L2 and its walkers, the layout
of a guard build, the backup of the program, basic integer execution,
misaligned access, the UART loopback, and three standalone algorithms.
``make full-test`` currently runs the same tests. The exact smoke list is
maintained in
:doc:`/getting-started/first-smoke-test`.

The L2 allocator and interrupt initialization do not have isolated smoke tests.
FLL programming and other peripheral drivers are not covered. The current
target has no multi-core runtime contract.

The simple runtime is not an operating system. It has no scheduler, processes,
threads, or portable device model.
