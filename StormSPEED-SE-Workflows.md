# StormSPEED SE Workflows

This page describes how NSF StormSPEED software engineers bring changes into the `stormspeed` branch of
[NCAR/StormSPEED](https://github.com/NCAR/StormSPEED): pull requests, regression testing, the ChangeLog,
merging and tagging. It follows the [CAM SE Workflows](https://github.com/ESCOMP/CAM/wiki/CAM-SE-Workflows),
with the additions StormSPEED needs for the nonhydrostatic Spectral Element dynamical cores (SE-NH: `theta-l`
and `theta-l_kokkos`) and their regression tests.

## Table of Contents

- [Overview](#overview)
- [Bring a change into stormspeed](#bring-a-change-into-stormspeed)
- [Run StormSPEED tests](#run-stormspeed-tests)
- [Review test results](#review-test-results)
- [Make a StormSPEED tag](#make-a-stormspeed-tag)
- [Store baselines](#store-baselines)
- [Update stormspeed from cam_development](#update-stormspeed-from-cam_development)
- [Update a forked external](#update-a-forked-external)
- [Troubleshooting](#troubleshooting)

## Overview

- `stormspeed` is the integration branch. Every change arrives through a pull request (PR) and is merged
  with a merge commit; each merge is tagged `<cam tag>_ss.NN` (for example `cam6_4_219_ss.07`).
- Every tag is tested twice:
  1. **CAM's regression suite** (`aux_cam`) against CAM's own baselines for the CAM tag StormSPEED is based on.
     StormSPEED must reproduce CAM in CAM's configurations.
  2. **The E3SM-dycore suite** (`aux_cam_e3sm`) against the previous StormSPEED tag's baselines.
- The full record of each tag is its entry in `doc/ChangeLog_stormspeed`; a digest is on [[Tag Notes]].

## Bring a change into stormspeed

1. Create a branch on NCAR/StormSPEED from the head of `stormspeed` (or from the latest `ss` tag).
2. Make the change. If it touches HOMME, `ccs_config` or CTSM, see [Update a forked external](#update-a-forked-external).
3. Consider whether a new regression test is needed (`cime_config/testdefs/testlist_cam.xml`, category
   `aux_cam_e3sm` for the gate). Discuss new tests in the PR.
4. [Run StormSPEED tests](#run-stormspeed-tests) on the head of `stormspeed` (merge `stormspeed` into your branch first if it moved).
5. Open the PR against `stormspeed`. Give it a title and a description of what it changes, and add the
   **`ready_for_ci`** label to start the CI tests (run on CISL's Cirrus system).
6. Add the ChangeLog entry (see [Make a StormSPEED tag](#make-a-stormspeed-tag)) and push it to the PR branch.
7. Post a **review-summary comment** before merging: scope, changes reviewed, testing, known issues, and
   answer changes.
8. Merge with **"Create a merge commit"**. Do not edit the merge title (`Merge pull request #NNN from NCAR/<branch>`).
9. [Make the tag](#make-a-stormspeed-tag), [store the baselines](#store-baselines), and close the issues the PR resolved,
   naming the tag in the closing comment.

## Run StormSPEED tests

Make sure your branch contains the head of `stormspeed`, and rerun `bin/git-fleximod update` after any
change to `.gitmodules`. Run from `<root>/test/system`. `XXXX` is the CAM tag `stormspeed` is based on;
`SSPREV`/`SSNEW` are the previous and new StormSPEED tags (for example `cam6_4_211_ss.06` / `cam6_4_219_ss.07`).

**CAM's suite (`aux_cam`)**, exactly as on the [CAM SE Workflows](https://github.com/ESCOMP/CAM/wiki/CAM-SE-Workflows#run-cam-tests) page:

- On Izumi: `CAM_FC=gnu` and `CAM_FC=nag`
  - `env BL_TESTDIR=/fs/cgd/csm/models/atm/cam/pretag_bl/XXXX_nag CAM_FC=NAG ./test_driver.sh -f`
  - `env BL_TESTDIR=/fs/cgd/csm/models/atm/cam/pretag_bl/XXXX_gnu CAM_FC=GNU ./test_driver.sh -f`
- On Derecho: `CAM_FC=intel` and `CAM_FC=nvhpc`
  - `env BL_TESTDIR=/glade/campaign/cesm/amwg/soft_eng/cam_baselines/XXXX_intel CAM_FC=intel ./test_driver.sh -f`
  - `env BL_TESTDIR=/glade/campaign/cesm/amwg/soft_eng/cam_baselines/XXXX_nvhpc CAM_FC=nvhpc ./test_driver.sh -f`

**The E3SM-dycore gate (`aux_cam_e3sm`)**: `--cesm` selects the category; `--baseline-dir` writes the new
baselines to StormSPEED's own baseline area (never to CAM's).

- On Derecho: `CAM_FC=intel` and `CAM_FC=gnu`
  - `env BL_TESTDIR=/glade/campaign/cesm/community/StormSPEED/SSPREV_e3sm_intel CAM_FC=intel ./test_driver.sh -f --cesm aux_cam_e3sm --baseline-dir /glade/campaign/cesm/community/StormSPEED/SSNEW_e3sm_intel`
  - `env BL_TESTDIR=/glade/campaign/cesm/community/StormSPEED/SSPREV_e3sm_gnu CAM_FC=gnu ./test_driver.sh -f --cesm aux_cam_e3sm --baseline-dir /glade/campaign/cesm/community/StormSPEED/SSNEW_e3sm_gnu`
- On Izumi: `CAM_FC=gnu`, `CAM_FC=nag` and `CAM_FC=intel`
  - `env BL_TESTDIR=/project/amp/jet/baselines_stormspeed/SSPREV_e3sm_gnu CAM_FC=GNU ./test_driver.sh -f --cesm aux_cam_e3sm --baseline-dir /project/amp/jet/baselines_stormspeed/SSNEW_e3sm_gnu`
  - `env BL_TESTDIR=/project/amp/jet/baselines_stormspeed/SSPREV_e3sm_nag CAM_FC=NAG ./test_driver.sh -f --cesm aux_cam_e3sm --baseline-dir /project/amp/jet/baselines_stormspeed/SSNEW_e3sm_nag`
  - `env BL_TESTDIR=/project/amp/jet/baselines_stormspeed/SSPREV_e3sm_intel CAM_FC=INTEL ./test_driver.sh -f --cesm aux_cam_e3sm --baseline-dir /project/amp/jet/baselines_stormspeed/SSNEW_e3sm_intel`

For the first run on a new platform, leave out `BL_TESTDIR` and only generate.

**On-demand suites** (run when the change affects them, not for every tag):

| Suite | Where | Purpose |
|---|---|---|
| `aux_cam_e3sm_climate` | Derecho, `CAM_FC=intel` | 62-day restart tests across a month boundary, ne30pg2 production configuration |
| `aux_cam_e3sm_gpu` | Derecho (A100) and Casper (H100), `CAM_FC=gnu` | `theta-l_kokkos` on GPUs; `ERS` is a known failure (#111) |
| `aux_cam_e3sm_canary` | Derecho, `CAM_FC=nvhpc` | build-and-run check only (no baseline comparison) |
| `aux_cam_e3sm_izumi` | Izumi, `CAM_FC=gnu` | tracks known failures (#110) |

On Derecho, `test_driver.sh` builds and runs through the batch system; do not build on the login nodes.

## Review test results

- For each run, find the test root in the `aux_cam_*.log` / `aux_cam_e3sm_*.log` file and run its
  `cs.status.*` script, for example `./cs.status.<id> | grep -v PASS | grep -v TPUTCOMP | grep -v MEMCOMP`.
- The only failures allowed are expected ones, and every one must be explained in the ChangeLog entry.
- Reading the results:
  - `NLFAIL`: only the namelist comparison differs. Find the differing variables in `TestStatus.log` and
    explain them (for example, a CTSM update adds a `lnd_in` group).
  - `BASELINE ... BFAIL`: no baseline exists for this test (a new test, or a first run on a platform).
    `cs.status -s` shows this as `DIFF`; check `TestStatus` before assuming an answer change.
  - `BASELINE FAIL` with a `cprnc` difference: answers changed. Find the cause and document it.
- If a few tests fail from machine glitches, rerun just those (see CAM's procedure, using `--cesm` with a
  temporary category).

## Make a StormSPEED tag

1. Tests have been run on the head of `stormspeed` (merged into your branch).
2. Add an entry at the top of `doc/ChangeLog_stormspeed` (same template as CAM's ChangeLog): tag name,
   originator, date, one-line summary, PR URL, purpose, changes to build system / namelist / defaults,
   files added and modified, **test results for every suite run**, the baseline comparison tags, and answer
   changes. Results that arrive after a merge are recorded in the next tag's entry; earlier entries are
   not edited.
3. Push the ChangeLog commit to the PR branch, post the review summary, and merge with a merge commit.
4. Tag the merge commit, after checking it is the expected merge (its parents are the previous tag and your
   branch head):

   ```
   git fetch origin stormspeed
   git --no-pager log --format='%h parents: %p  %s' -1 FETCH_HEAD
   git tag -a <tag> FETCH_HEAD -m "<tag>: <one-line summary>; see doc/ChangeLog_stormspeed"
   git push origin <tag>
   ```

## Store baselines

StormSPEED's gate baselines live in StormSPEED's own shared areas, one directory per tag and compiler:
`/glade/campaign/cesm/community/StormSPEED/<tag>_e3sm_<compiler>` on Derecho and
`/project/amp/jet/baselines_stormspeed/<tag>_e3sm_<compiler>` on Izumi (to be replaced by a shared Izumi area). When baselines were generated under
a commit name during testing (`stormspeed_<hash>_e3sm_<compiler>`), link the tag name to them after tagging.
CAM's own baselines are never written by StormSPEED testing.

## Update stormspeed from cam_development

1. Create a branch from the latest `ss` tag and merge the new CAM tag (`git fetch https://github.com/ESCOMP/CAM.git tag <cam tag>`, then `git merge --no-ff <cam tag>`).
2. Expect conflicts only where StormSPEED points at its forks (`.gitmodules`, `ccs_config`). Resolve them by
   updating the fork onto the CAM tag's version first ([Update a forked external](#update-a-forked-external)).
3. Where CAM has adopted code that StormSPEED carried first (for example the shared-memory code, which entered CAM
   in `cam6_4_220`), conflicts appear in those files. Check which StormSPEED commits touched each file since the
   last CAM tag (`git log <merge-base>..stormspeed -- <file>`); if all of them have counterparts in CAM, take CAM's
   version of the file, and resolve only the remaining hunks by hand in files with other StormSPEED changes (such
   as `namelist_definition.xml`).
4. Check CAM's changes to `src/dynamics/se`: StormSPEED's `src/dynamics/senh` mirrors CAM-SE's interface, so
   interface changes may need porting.
5. Run `bin/git-fleximod update`, then the full test round: `aux_cam` against the new CAM tag's baselines and
   `aux_cam_e3sm` against the previous `ss` tag's. Attribute any answer changes to the CAM tags merged (CAM's
   `doc/ChangeLog`).

## Update a forked external

StormSPEED carries a few changes in forks until they are accepted upstream; see [[Forks and Externals]].

- **ccs_config** (`jtruesdal/ccs_config_cesm`, branch `ccs_config_nh`): merge the new upstream tag into
  `ccs_config_nh` and tag `<upstream tag>_nh.NN`.
- **CTSM** (`jtruesdal/ctsm`): upstream CTSM tag plus the ne1024 default; tag `<ctsm tag>_nh.NN`.
- **HOMME** (`jtruesdal/E3SM`, tags `stormspeed_homme.NN`): one commit with StormSPEED's HOMME fixes on top of
  the E3SM commit StormSPEED pins. At a HOMME update, rebase that commit onto the new E3SM commit. When E3SM
  has the fixes, point `src/dynamics/senh/dycore` back at E3SM-Project/E3SM.

After changing a fork, update `.gitmodules` (`url`, `fxtag`), run `bin/git-fleximod update`, and `git add` the
submodule directory so the new pointer is committed.

## Troubleshooting

See [[Known Issues and Troubleshooting]]. The most common surprises:

- Pushing to NCAR/StormSPEED fails with `remote: fatal error in commit_refs_rules`: your NCAR single sign-on
  session for GitHub has expired. Open any `github.com/NCAR/...` page in a browser, sign in, and push again.
- `git-fleximod` reports "Python 3.7 or later is required" on Izumi: load `lang/python/3.11.5` **or** activate
  a conda environment, never both.
