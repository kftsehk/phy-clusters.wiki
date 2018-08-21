# Introduction

Anaconda is a package manager that allows user to install package in user's own directory, without using root or affecting other users

# Usage

### Activate default software stack
- Python 3.6.5
- Git 2.17.1
- Gcc/gxx/gfortran 7.2.0
- Numpy 1.14.3
- Scipy 1.1.0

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

Here is a guide for you to create a env, from there, you can then use `pip install` and `conda install` to install other packages as you wish without having root permission

https://conda.io/docs/user-guide/tasks/manage-environments.html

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