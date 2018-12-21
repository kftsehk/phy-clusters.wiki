# Introduction
A module is a software package that you can depend on when compiling/running your program, this can be a compiler, a library, an application. 

Environment-modules make switching between different module easier, particularly different versions of the same software that may result in conflict if loaded together.

# Usage
`module avail`: List all available module names on this cluster

`module list`: List all loaded module by you

`module add <module_name>`: Load a module

`module rm <module_name>`: Unload a module

`module initadd <module_name>`: Mark a module to load by default. **Add a line `module load null` to your .bashrc (or equivalent rc file) before using `module initadd`.**

# Administrative Guide
## Initial setup
1. Install environment module using package manager
2. Add a modulefiles location on NFS

Modify `/usr/share/Modules/init/.modulespath` to add custom modulefile path on NFS, e.g.
```
/usr/share/Modules/modulefiles  # Module pkg modulefiles (if no versioning)
/etc/modulefiles                                # General module files
/opt/mellanox/bupc/2.18.0/modules
/opt/modulefiles   # This is the module file path on cluster2
```

## Adding packages
- Install the package (as usual)
- Create a modulefile (using a script called env2 or handcrafted edit PATH/LD_LIBRARY_PATH etc)
