# Introduction

Anaconda is a package manager that allows user to install package in user's own directory, without using root or affecting other users

# Usage
### Initialize conda for your shell

Run `conda init` and follow the instruction to automatically load anaconda3 in your `.bashrc` or `.cshrc` 

### Activate default software stack
```
# General environment
ca-certificates=*
git=2.*

# Python related
python=3.*
ipython=7.*
jupyter-notebook=6.*
numpy=1.*
scipy=1.*

# Python unrelated libraries
gcc/gxx/gfortran=7.*
mkl/impi_rt/tbb/openmp=2018.*
openjdk=8.*
gnuplot=*
```

Run `conda activate` at the top of your shell script to use these preloaded packages, the preloaded packages should be enough for most general purposes.

```
[kftse@mu01 ~]$ python --version
Python 2.6.6
[kftse@mu01 ~]$ conda activate
(base) [kftse@mu01 ~]$ python --version
Python 3.6.5 :: Anaconda, Inc.
(base) [kftse@mu01 ~]$ conda deactivate
[kftse@mu01 ~]$ python --version
Python 2.6.6
```

### Install your own package

You can start by either cloning the `base` env or starting from scratch

```
# To create an env named `my_new_env` by clone `base`
conda create -n my_new_env --clone base

# To create a new env named `my_new_env` from scratch
conda create -n my_new_env python=3
```
After creation, you can activate your environment by
```
conda activate my_new_env
```
Then use `pip install` and `conda install` to install other packages as you wish without having root permission

[More info](https://conda.io/docs/user-guide/tasks/manage-environments.html)

# Administrative Guide

## Management

### Install base packages
Base packages should
- have general interest, and 
- should have tested in user environment

`conda install <package_name>`
### Updating conda
Update
`conda update --all`

## Install

https://conda.io/docs/user-guide/install/download.html

Considerations for cluster environment
- Conda on each computing node should be identical
- User's conda environment must be on NFS
- Conda can be conveniently triggered by linking to `/etc/profile.d`

Recommended installation route
- Install conda in NFS's app directory
- Linking init script `conda.sh and conda.csh` to `/etc/profile.d` for all nodes