# GMIX_P in CP2K calculations without GAPW

Antiferromagnetic NiO (rock salt, 4 atoms) with PBE+U, U = 4 eV on Ni 3d, 3x3x3 k-points, Broyden mixing. U is increased from 0 to 4 eV in steps of 2 eV during the SCF (`U_RAMPING`). 4 MPI ranks with 1 thread each.

| Folder | CP2K version | `GMIX_P` | Result | SCF steps | Energy (Ha) | Run time (s) | Memory per rank (MB) |
|---|---|---|---|---|---|---|---|
| `master_GMIX_P_F` | current master | F | converged | 29 | -370.4563895513 | 90 | 321 |
| `master_GMIX_P_T` | current master | T | crash when U is increased for the first time | - | - | - | - |
| `pull_request_GMIX_P_T` | with the pull request | T | converged | 29 | -370.4563895513 | 89 | 329 |

`GMIX_P` mixes the density around the atoms and is meant for GAPW. In GPW there is no such density: the crash is the access to it in `mixing_init`. "Current master" is CP2K commit 9db05bb9e (27 December 2026) with two pull requests that do not concern this input (cp2k/cp2k#7288 and cp2k/cp2k#7405); the pull request is the same code with the change of cp2k/cp2k#7478. The three runs were made at the same time on one node.
