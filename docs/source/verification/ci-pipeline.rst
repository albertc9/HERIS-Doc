CI Pipeline
===========

The ``heris-soc`` pipeline validates merge requests to ``dev`` and ``master``.
It does not run after a maintainer pushes directly to ``dev``.

Pipeline Matrix
---------------

.. list-table::
   :header-rows: 1

   * - Merge request
     - Required jobs
   * - Any current branch to ``dev``
     - MR policy, Host tests, KCU105, and Smoke
   * - ``dev`` to ``master``
     - MR policy, Host tests, KCU105, KCU105 VIO, and Full-test

All required jobs start in the same stage and can run in parallel. Draft and
ready merge requests use the same jobs. A new commit cancels obsolete
interruptible jobs.

The MR policy job requires the source branch to contain the current target
branch. Only ``dev`` may target ``master``.

Host Tests
----------

The host tests need no simulator and no FPGA tool:

.. code-block:: sh

   scripts/ci/run_host_tests.sh

The script runs every shell, Ruby, and ``tclsh`` test under
``scripts/tests``, and the host test of the boot ROM,
``sw/bootcode/tests/run_boot_recovery_test.sh``. These tests check the
scripts of the flow, the image tool, the start code of a guard build, the
recovery in the boot ROM, and values that have to agree between the RTL and
the software. All tests run before the job fails. A missing interpreter fails
the tests that need it.

A new test is picked up by its name: ``scripts/tests/test_<name>.sh``.

Smoke And Full-test
-------------------

The simulation jobs always request a clean platform rebuild:

.. code-block:: sh

   make smoke REBUILD=1
   make full-test REBUILD=1

Smoke runs sixteen CV32E40P software tests. Full-test currently runs the same
sixteen tests. Both build the SoC without the FPU and the HWPE accelerator.

Each simulation job writes a JUnit report for the GitLab merge request. Test
failures are collected before the suite fails. Environment or platform build
failures stop the suite and are also recorded in JUnit.

KCU105 Gate
-----------

The KCU105 job runs ``make kcu105`` and blocks the pipeline when:

* The Vivado build fails.
* WNS, WHS, or WPWS is negative.
* Vivado reports an error-level DRC violation.
* The clock test fails or cannot run.
* ``kcu105.bit`` or ``kcu105.bin`` is missing or empty.
* A required timing, utilization, methodology, or CDC report is missing or
  empty.
* The KCU105 JUnit report cannot be generated.

TNS, THS, TPWS, timing warnings, unconstrained paths, and utilization are
diagnostic information. They do not add another timing threshold.

The clock test is ``scripts/tests/test_kcu105_clock_constraints.tcl``. After
a successful build the job runs it in Vivado on the routed checkpoint. It
checks that the divided slow clock is defined at its divider, that the board
reference and JTAG are the only primary clocks, and that the synchronisers
which sample the slow clock are excluded at their first stage and timed
after it. It does not establish timing closure.

For a merge request from ``dev`` to ``master`` the KCU105 VIO job builds
``make kcu105-sram39-vio``, the bitstream with the fault injection port of L2
and the VIO, under the same gate.

The merge request evidence includes:

* Implementation status and duration.
* Setup WNS and TNS, hold WHS and THS, and pulse-width WPWS and TPWS.
* The number of error-level DRC violations.
* The result of the clock test.
* The required methodology and CDC reports.
* Bitstream and configuration image sizes.
* Required report status.
* LUT, register, BRAM, and DSP utilization.
* Commit, Vivado version, and Bender version.

JUnit reports, simulation logs, KCU105 reports, and generated images are
retained for one week.

HWPE Server Validation
----------------------

This flow applies to a SoC built with ``USE_HWPE`` enabled. The default
configuration leaves the accelerator out and does not register
``hwpe_mac_integration``, a CPU-driven SoC test of the HWPE control, event, and
shared-L2 paths. Until both are enabled again, the script stops at its first
step with ``Unknown CV32E40P test: hwpe_mac_integration``.

From ``heris-soc``, run the complete HWPE acceptance flow on a host with
QuestaSim and Vivado:

.. code-block:: sh

   ./scripts/hwpe/run_hwpe_mac_validation.sh

The script runs ``make full-test TEST=hwpe_mac_integration REBUILD=1`` and
requires the pass marker ``HWPE MAC INTEGRATION PASS``. It starts KCU105
implementation only after that test passes. Results are written under
``notes/hwpe-mac-validation/<timestamp>`` by default; set
``HWPE_VALIDATION_DIR`` to select another directory. Set
``FC_CLK_PERIOD_NS`` to override the default 10 ns FC clock period.

A complete run ends with ``HWPE MAC validation: PASS``. The validation
directory retains ``hwpe-test.log``, ``hwpe-test.xml``,
``simulation/transcript``, ``simulation/trace_core_*.log``,
``kcu105-console.log``, and the KCU105 log, summary, and JUnit report. Detailed
reports remain under ``target/fpga/kcu105/reports``; generated images remain at
``target/fpga/kcu105.bit`` and ``target/fpga/kcu105.bin``.

Dependencies And Retry
----------------------

CI uses the committed ``heris-soc/Bender.lock`` as the dependency source. It
does not update dependencies. The ``.bender/`` cache key is derived only from
``Bender.lock``.

A failed job is retried once only for Runner, timeout, scheduler, or GitLab API
infrastructure failures. Design, timing, and simulation failures are not
retried automatically.

GitLab Project Settings
-----------------------

Configure the following project settings:

* Enable **Pipelines must succeed** and do not accept skipped pipelines.
* Protect ``master``: no direct pushes; only Maintainers may merge.
* Protect ``dev``: Maintainers may push directly; Developers and Maintainers
  may merge.

The pipeline is the technical merge gate. Approval remains a visible review
procedure:

* A merge request to ``dev`` needs one Developer or Maintainer approval.
* A merge request to ``master`` needs one Maintainer approval.
* The author may provide the approval.
* Review the merge request again after new commits.
