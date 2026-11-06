# Supported Machines and Compilers

| Machine | Compiler | Dycores | Testing | Notes |
|---|---|---|---|---|
| Derecho (CPU) | Intel | theta-l, theta-l_kokkos | regression gate (`aux_cam_e3sm`), climate tests | primary platform |
| Derecho (CPU) | GNU | theta-l, theta-l_kokkos | regression gate | |
| Derecho (CPU) | NVHPC | theta-l | build-and-run canary | not reproducible across PE layouts (#101); theta-l_kokkos does not build (#100) |
| Derecho (A100 GPU) | GNU | theta-l_kokkos | GPU suite (`aux_cam_e3sm_gpu`) | restarts not bit-for-bit (#111) |
| Casper (H100 GPU) | GNU | theta-l_kokkos | GPU suite | rehearsal platform for TAMU's VISION (H200) |
| Izumi | GNU | theta-l, theta-l_kokkos | regression gate | optimized restarts produce NaNs (#110); those tests are tracked separately |
| Izumi | NAG | theta-l | regression gate (debug) | theta-l_kokkos: debug runs trap on HOMME's NaN padding; see [[Known Issues and Troubleshooting]] |
| Izumi | Intel | theta-l | regression gate (debug only) | optimized builds crash at startup (#107) |

CAM's own regression suite (`aux_cam`) runs on Derecho (Intel, NVHPC) and Izumi (GNU, NAG), as for CAM.
See [[StormSPEED SE Workflows]] for the commands.
