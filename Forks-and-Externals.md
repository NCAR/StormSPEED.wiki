# Forks and Externals

StormSPEED uses CAM's components (`.gitmodules`, checked out by `git-fleximod`) with three exceptions: forks
that carry StormSPEED changes until they are accepted upstream. Each fork is a temporary measure.

| Component | Fork | Branch / tag | StormSPEED changes | Upstream status |
|---|---|---|---|---|
| ccs_config | [jtruesdal/ccs_config_cesm](https://github.com/jtruesdal/ccs_config_cesm) | `ccs_config_nh`, tags `<upstream tag>_nh.NN` | ne1024 and other grid aliases; Izumi Intel `-heap-arrays 64`; GNU `-fallow-invalid-boz`; NAG C++ settings incl. `-std=c++17` | to be proposed |
| CTSM | [jtruesdal/ctsm](https://github.com/jtruesdal/ctsm) | tags `<ctsm tag>_nh.NN` | ne1024np4.pg2 surface dataset default | being proposed |
| E3SM (HOMME) | [jtruesdal/E3SM](https://github.com/jtruesdal/E3SM) | `stormspeed/homme_nag_portability`, tags `stormspeed_homme.NN` | one commit on the pinned E3SM commit: two bug fixes and NAG portability fixes | proposed: [E3SM-Project/E3SM#9154](https://github.com/E3SM-Project/E3SM/pull/9154) |

## Updating a fork

- **ccs_config**: merge the new upstream tag into `ccs_config_nh` (the fork's history is a series of such
  merges), tag `<upstream tag>_nh.NN`, push branch and tag.
- **CTSM**: start from the new upstream tag, reapply the default, tag `<ctsm tag>_nh.NN`.
- **E3SM/HOMME**: rebase the StormSPEED commit onto the new E3SM commit and tag `stormspeed_homme.NN`. When
  E3SM has the fixes, point `src/dynamics/senh/dycore` back at E3SM-Project/E3SM.

Then update `.gitmodules` (`url`, `fxtag`), run `bin/git-fleximod update`, and commit the submodule pointer
(`git add <path>`). Changes to forks are tested like any other change; see [[StormSPEED SE Workflows]].
