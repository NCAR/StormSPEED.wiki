# Quick Start

How to download StormSPEED, and create, set up, build and run a case. The examples use FKESSLER (Kessler
moist physics, a quick first test) and the production configuration FHISTC_LTso. The dycore is chosen with
**`CAM_TARGET`**: `theta-l` (Fortran), `theta-l_kokkos` (C++/Kokkos, CPU or GPU), or `cam` (CAM's own
hydrostatic SE dycore, for comparison).

- [Get the code](#get-the-code)
- [Derecho](#derecho) · [Casper](#casper) · [Izumi](#izumi) · [GPU runs](#gpu-runs)
- [Production configuration](#production-configuration)
- [Useful settings](#useful-settings)

## Get the code

```
git clone https://github.com/NCAR/StormSPEED.git
cd StormSPEED
git checkout stormspeed          # or a tag, e.g. cam6_4_211_ss.06
./bin/git-fleximod update        # checks out the components (CIME, CTSM, HOMME, ...)
```

`git-fleximod` needs Python 3.7 or newer. Rerun it whenever you switch branches or tags.

## Derecho

```
cd cime/scripts
./create_newcase --case /path_to_your_case_dir --mach derecho --compset FKESSLER --res ne30_ne30_mg17 \
  --compiler intel --queue main --run-unsupported
cd /path_to_your_case_dir
./xmlchange CAM_TARGET=theta-l
./xmlchange STOP_OPTION=ndays,STOP_N=12,RESUBMIT=0
./xmlchange PROJECT=YOUR_PROJECT_ACCOUNT
./xmlchange JOB_WALLCLOCK_TIME=00:30:00
./xmlchange DOUT_S=FALSE
./case.setup
./case.build
./case.submit
```

Build on a compute node (for example inside `qcmd`) rather than on the login nodes when possible.

## Casper

The same steps on Casper's HTC CPU nodes (62 cores per node), with `--mach casper` and:

```
./xmlchange NTASKS=62            # NTASKS=124 for two nodes
```

During the 2025 DCMIP workshop, cases used `JOB_QUEUE=workshop` (a reservation) and
`CIME_OUTPUT_ROOT=/glade/work/$USER`; neither is needed otherwise.

## Izumi

```
cd cime/scripts
./create_newcase --case /scratch/cluster/$USER/FKESSLER_StormSPEED.01 --mach izumi --compset FKESSLER \
  --res ne16_g17 --compiler gnu --run-unsupported
cd /scratch/cluster/$USER/FKESSLER_StormSPEED.01
./xmlchange CAM_TARGET=theta-l
./xmlchange STOP_OPTION=ndays,STOP_N=12,RESUBMIT=0
./xmlchange DOUT_S=FALSE
./case.setup
./case.build                     # in a batch job on Izumi
./case.submit
```

On Izumi use GNU (or NAG for debugging); optimized Intel builds currently fail at startup (#107). Load
`lang/python/3.11.5` **or** a conda environment, not both. Kokkos is built with the model; no extra
environment variables are needed (older instructions set `Kokkos_ROOT` by hand and used `--driver mct`;
both are obsolete).

## GPU runs

`theta-l_kokkos` runs on NVIDIA GPUs (Derecho A100, Casper H100), one MPI rank per GPU, with GNU:

```
./create_newcase --case /path_to_your_case_dir --mach derecho --compset FHISTC_LTso \
  --res ne30pg2_ne30pg2_mt232 --compiler gnu --run-unsupported
cd /path_to_your_case_dir
./xmlchange CAM_TARGET=theta-l_kokkos
./xmlchange NTASKS=64,NTHRDS=1,ROOTPE=0
./xmlchange NGPUS_PER_NODE=4,OVERSUBSCRIBE_GPU=FALSE
./xmlchange KOKKOS_GPU_OFFLOAD=TRUE
./xmlchange GPU_TYPE=a100        # h100 on Casper
./case.setup && ./case.build && ./case.submit
```

GPU runs are deterministic; restarts are not yet bit-for-bit (#111).

## Production configuration

StormSPEED's ne30 climate configuration is **FHISTC_LTso on ne30pg2_ne30pg2_mt232** (physics on the pg2
physics grid), with `CAM_TARGET=theta-l` on CPUs or `theta-l_kokkos` on GPUs. For runs that may restart with a
different processor layout, set `./xmlchange BFBFLAG=TRUE`.

## Useful settings

Interpolate history output to a latitude-longitude grid for easier visualization:

```
cat >> user_nl_cam << EOF
 interpolate_output = .true.
 interpolate_nlat = 192
 interpolate_nlon = 288
EOF
```
