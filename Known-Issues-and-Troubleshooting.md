# Known Issues and Troubleshooting

## Open issues

| Issue | Problem | Workaround |
|---|---|---|
| [#110](https://github.com/NCAR/StormSPEED/issues/110) | Izumi GNU 12.4, optimized: restart runs get NaNs (theta-l and theta-l_kokkos) | debug builds and Derecho GNU are fine |
| [#111](https://github.com/NCAR/StormSPEED/issues/111) | GPU restarts not bit-for-bit (first dynamics step after restart differs) | none yet; continuous runs are deterministic |
| [#107](https://github.com/NCAR/StormSPEED/issues/107) | Izumi Intel, optimized: crash at startup in the FoX XML parser (CDEPS) | use debug builds or GNU |
| [#106](https://github.com/NCAR/StormSPEED/issues/106) | Izumi Intel and NAG: node-shared memory unavailable (MVAPICH2 2.3.3 returns a bad address from `MPI_Win_shared_query`; fixed in 2.3.4) | automatic: the shared-memory probe fails and every rank uses its own copy (identical answers); a newer MVAPICH2 on Izumi would remove it |
| [#113](https://github.com/NCAR/StormSPEED/issues/113) | intermittent FX2000 `ERS` failure: `rpointer` file not found | rerun |
| [#100](https://github.com/NCAR/StormSPEED/issues/100), [#101](https://github.com/NCAR/StormSPEED/issues/101) | NVHPC: theta-l_kokkos does not build; theta-l not reproducible across PE layouts | NVHPC is a canary only |

## NAG and HOMME's NaN padding

HOMME's C++ state setup fills the unused end of its last vector pack with quiet NaNs and later compares
values with `<`. NAG's debug builds trap IEEE exceptions process-wide (`-ieee=stop`), so a debug theta-l_kokkos
run stops at initialization with *Floating invalid operation*. This is not a model bug; use theta-l for NAG
debug runs.

## Testing on Izumi

- **NAG "Internal error - please report this bug"** during builds: NAG 7.0 sometimes crashes when many tests build
  at once on one node (`create_test --no-batch` with several tests). It is not a code problem. Rebuild the affected
  tests one at a time with a clean build (`./case.build --clean-all`, then `./case.build`, then `./case.submit`), and
  use less build parallelism for NAG (for example `create_test -j 4`).
- **`tm_poll(obit_event) failed with TM error 17002`** at the end of a run whose model log shows it finished:
  `mpiexec` could not collect the processes' exit from Torque. It is intermittent (the same test from plain CAM
  and StormSPEED passed when rerun). Rerun the test, for example with `./case.submit` from its case directory.

## Common messages

- **`remote: fatal error in commit_refs_rules`** when pushing to NCAR/StormSPEED: your NCAR single sign-on
  session for GitHub has expired. Open any `github.com/NCAR/...` page in a browser, sign in, and push again.
- **`Python 3.7 or later is required`** (`git-fleximod`, `cs.status` on Izumi): load `lang/python/3.11.5` or
  activate a conda environment, never both (the module's `PYTHONHOME` breaks conda's Python).
- **`cs.status` shows `DIFF` for a new test**: check `TestStatus`; `BASELINE ... BFAIL` means no baseline exists
  yet, not an answer change.
- **`NLCOMP` failures after a component update**: compare the namelist variables in `TestStatus.log`; for
  example, upstream CTSM writes a `for_testing_options` group in `lnd_in`.
- **`FileNotFoundError: ... /glade/campaign/cesm/community/amwg/rttov/RTTOV`** when building CAM's RTTOV test on
  Derecho: CAM hard-codes that library path (`cime_config/buildlib` and the `outfrq9s_rttov` test), and the
  `/glade/campaign/cesm/community` reorganization removed it. It affects CAM too and is not a StormSPEED failure.
