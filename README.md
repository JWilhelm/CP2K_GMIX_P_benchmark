# GMIX_P in CP2K calculations without GAPW

Antiferromagnetic NiO (rock salt, 4 atoms) with PBE+U, U = 4 eV on Ni 3d, 3x3x3 k-points, Broyden mixing. U is increased from 0 to 4 eV in steps of 2 eV during the SCF (`U_RAMPING`). 4 MPI ranks with 1 thread each.

| Folder | CP2K version | `GMIX_P` | Result | SCF steps | Energy (Ha) | Run time (s) | Memory per rank (MB) |
|---|---|---|---|---|---|---|---|
| `master_GMIX_P_F` | current master | F | converged | 29 | -370.4563895513 | 57 | 329 |
| `master_GMIX_P_T` | current master | T | crash when U is increased for the first time | - | - | - | - |
| `pull_request_GMIX_P_T` | with the pull request | T | converged | 29 | -370.4563895513 | 59 | 329 |

`GMIX_P` mixes the density around the atoms and is meant for GAPW. In GPW there is no such density: the crash is the access to it in `mixing_init`. "Current master" is CP2K commit c9a0c4545; the pull request was built on commit f2ad9d0523, which differs only in Hartree-Fock exchange with RI-RS. The revision number printed in the outputs is the one of the first configuration of the build directory.
