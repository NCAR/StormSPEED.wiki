# Tag Notes

A short guide to each NSF StormSPEED tag: what changed, whether answers changed, how it was tested, and
what is known not to work. The complete record of every tag is its entry in
[`doc/ChangeLog_stormspeed`](https://github.com/NCAR/StormSPEED/blob/stormspeed/doc/ChangeLog_stormspeed).
Tags are named `<CAM tag>_ss.NN`: the CAM tag StormSPEED is based on, and a StormSPEED number that keeps
counting across CAM updates.

| Tag | Date | Summary | Answers |
|---|---|---|---|
| [cam6_4_219_ss.07](#cam6_4_219_ss07) | 2026-11-07 | Update to CAM cam6_4_219; Izumi theta-l tests join the gate | changed where CAM changed them |
| [cam6_4_211_ss.06](#cam6_4_211_ss06) | 2026-11-06 | NAG Fortran support and portability fixes | unchanged |
| [cam6_4_211_ss.05](#cam6_4_211_ss05) | 2026-11-05 | CTSM returns to upstream (ctsm5.4.057) | unchanged |
| [cam6_4_211_ss.04](#cam6_4_211_ss04) | 2026-11-04 | Production-configuration, climate and GPU tests | unchanged |
| [cam6_4_211_ss.03](#cam6_4_211_ss03) | 2026-10-28 | HOMME update: split-form theta advection, tensor sponge layer | unchanged by default |
| [cam6_4_211_ss.02](#cam6_4_211_ss02) | 2026-10-28 | E3SM-dycore regression tests; shared-memory probe; fixes | unchanged |
| [cam6_4_211_ss.01](#cam6_4_211_ss01) | 2026-10-28 | Izumi build configuration fixes | unchanged |
| [cam6_4_211_ss.00](#cam6_4_211_ss00) | 2026-10-27 | Starting point for StormSPEED tags | (reference) |

---

## cam6_4_219_ss.07

**Update to CAM cam6_4_219** · [PR #116](https://github.com/NCAR/StormSPEED/pull/116) · 2026-11-07

- CAM tags `cam6_4_212` through `cam6_4_219` merged into StormSPEED (see CAM's ChangeLog). Conflicts only where
  StormSPEED points at its ccs_config fork, now `ccs_config_cesm1.0.93_nh.06` (upstream 1.0.93 plus StormSPEED's
  unchanged changes). `atmos_phys0_34_001` and the removal of the separate `clubb` submodule come from CAM. SENH
  needed no changes.
- **Izumi rejoins the regression gate**: GNU (8 tests), NAG (debug theta-l, with NAG's runtime checks) and Intel
  (debug theta-l).
- **Answers**: identical to CAM wherever CAM has a baseline (Derecho Intel and NVHPC, Izumi GNU and NAG).
  Against ss.06, answers change only where CAM changed them: FHISTC and F2000climo configurations
  (`cam6_4_219` PUMAS bug fixes, `cam6_4_213` F-compset changes). QPC6 and FKESSLER are bit-for-bit.
- **Known**: CAM's RTTOV test cannot build on Derecho (CAM's hard-coded library path was removed by a
  file-system reorganization; affects CAM too). Izumi testing lessons are on [[Known Issues and Troubleshooting]].

## cam6_4_211_ss.06

**NAG Fortran support and portability fixes** · [PR #115](https://github.com/NCAR/StormSPEED/pull/115) · 2026-11-06

- The nonhydrostatic dycores now build and run with NAG Fortran 7.0, CAM's strictest compiler.
- **HOMME fixes**, carried as one commit on a fork of E3SM (`jtruesdal/E3SM`, tag `stormspeed_homme.01`) until
  they are accepted upstream. Two are real bugs: a dangling pointer in the grid setup (`MetaVertex`) and a
  wrong argument size in a memory diagnostic. The rest are portability fixes (declaration order, portable
  kinds, standard `flush`), including issue #102.
- **SENH fixes**: `namelist_mod_cam` now uses `implicit none` and imports what it uses, which repairs the
  METIS/Zoltan partitioning options (the default space-filling curve was not affected).
- **Build**: `ccs_config` `nh.05` adds `-std=c++17` for NAG's C++ compiler (needed by Kokkos 4).
- **Testing**: the E3SM-dycore gate on Derecho (Intel 35, GNU 16 tests) is bit-for-bit with ss.04. NAG theta-l
  (debug, with NAG's runtime checks) and Izumi Intel debug theta-l pass.
- **Known**: NAG theta-l_kokkos builds, but its debug run stops on HOMME's deliberate NaN padding (NAG traps
  floating-point exceptions); its optimized run is under investigation. #110 also affects theta-l_kokkos.

## cam6_4_211_ss.05

**CTSM returns to upstream** · [PR #114](https://github.com/NCAR/StormSPEED/pull/114) · 2026-11-05

- CTSM is now upstream `ctsm5.4.057` plus one change, the ne1024np4.pg2 surface dataset default (fork tag
  `ctsm5.4.057_nh.01`, being proposed upstream). StormSPEED no longer carries untested land code.
- **Testing**: no answer changes on any platform: Derecho Intel `aux_cam` (58 tests), NVHPC, Izumi GNU (31) and
  NAG (17). Namelists differ only in `lnd_in`.

## cam6_4_211_ss.04

**Production-configuration, climate and GPU tests** · [PR #112](https://github.com/NCAR/StormSPEED/pull/112) · 2026-11-04

- New gate tests for StormSPEED's production configuration (FHISTC_LTso on ne30pg2), on-demand climate tests
  (62-day restarts across a month boundary) and GPU tests (theta-l_kokkos on Derecho A100 and Casper H100).
- Fix to the `SHM` system test: its second run now uses the first run's CAM configuration (with a user
  chemistry mechanism, the second run had silently lost its chemistry).
- **Testing**: all new CPU tests pass; GPU runs are deterministic. The ss.03 gate was completed (33/33
  bit-for-bit).
- **Known**: GPU restarts are not yet bit-for-bit (#111). An intermittent FX2000 restart failure (#113) is
  unrelated to StormSPEED's changes.

## cam6_4_211_ss.03

**HOMME update** · [PR #99](https://github.com/NCAR/StormSPEED/pull/99) · 2026-10-28

- HOMME updated to E3SM `b70b675a7b`, which brings the split-form theta advection and the tensor sponge layer.
- New namelist options: `se_laplace_scaling` (tensor sponge) and `se_tom_sponge_start`. With the defaults,
  answers are unchanged; the new options change answers only when set.
- **Testing**: the gate is bit-for-bit (33/33); namelists differ only by the new variables.

## cam6_4_211_ss.02

**E3SM-dycore regression tests and fixes** · [PR #109](https://github.com/NCAR/StormSPEED/pull/109) · 2026-10-28

- The `aux_cam_e3sm` regression suite for the nonhydrostatic dycores.
- A fix to hydrostatic-mode restarts, a fix to `tracer_data`'s shared reads and carry-forward, and a startup
  probe in `cam_shmem_mod`: if MPI-3 shared memory windows don't work, every rank falls back to private
  copies with identical answers. The new `SHM` system test checks that both modes agree.
- **Answers**: unchanged.

## cam6_4_211_ss.01

**Izumi build configuration fixes** · [PR #108](https://github.com/NCAR/StormSPEED/pull/108) · 2026-10-28

- `ccs_config` `nh.04`: restores GNU's `-fallow-invalid-boz`, gives NAG builds a C++ compiler, and builds Intel
  on Izumi with `-heap-arrays 64` (fixes a stack overflow in COMPOSE).
- **Answers**: unchanged (machine configuration only).

## cam6_4_211_ss.00

**Starting point** · 2026-10-27

- The first StormSPEED tag, on CAM `cam6_4_211`: the reference for all later tags and baselines.

---

## Template for a new tag

```
## <tag>

**<one-line summary>** · [PR #NNN](https://github.com/NCAR/StormSPEED/pull/NNN) · <date>

- What changed, in a few bullets (with issue numbers).
- **Answers**: unchanged / changed in <configurations>, because <reason>.
- **Testing**: suites run and their results.
- **Known**: open problems that affect this tag.
```
