# Introduction

Density Functional Theory calculation (Accessible to licensed group only)

# Usage

1. `conda activate`
2. `module load vasp`
3. `mpirun vasp-544-s`

Make sure _not_ to `module load intel_parallel_studio_xe_2015`

### Naming of Executable

naming of executable: `vasp-<ver>-<props>-<gpu>`

`vasp-544-nx` means non-collinear, x direction will not relax, not using gpu.

### Executable availability

`gsn`: gamma, collinear, non-collinear magnetic moment
`c`: constrained cell force on
`v`: VTST
`w`: Wannier90

cluster | standard | gpu
 --- | --- | --- 
cluster1 | gv,sc,sv,nc,nv | - 
cluster2 | ? | ? 
cluster3 | ? | ? 
jygpu | gv,sc,sv,nc,nv | sc,sv,nc,nv

