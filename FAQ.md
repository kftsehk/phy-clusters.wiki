# Cluster2
## Cannot connect to local mpd
```
[kftse@mu01 ~]$ mpirun vasp-544-s
mpiexec_mu01: cannot connect to local mpd (/tmp/mpd2.console_kftse); possible causes:
  1. no mpd is running on this host
  2. an mpd is running but was started without a "console" (-n option)
In case 1, you can start an mpd on this host with:
    mpd &
and you will be able to run jobs just on this host.
For more details on starting mpds on a set of hosts, see
the MPICH2 Installation Guide.
```

### Solution 1
`conda activate` to use default provided through anaconda

### Solution 2
Intel MPI is the only working and supported MPI implementation. To use intel MPI
```
module load intel_parallel_studio_xe_2015
# or
module load intel_parallel_studio_xe_2018
```

[More information for the config](https://github.com/kftsehk/phy-clusters/wiki/Environment-modules)

## Module initadd does not work
```
[kftse@mu01 ~]$ module initadd intel_parallel_studio_xe_2015
ModuleCmd_Init.c(507):WARN:164: Cannot find a 'module load' command in any of the 'bash' startup files
```

### Solution

Add a line to your .bashrc (or equivalent),

```
module load null
```

and run the `module initadd` command again

[More information](https://github.com/kftsehk/phy-clusters/wiki/Environment-modules)