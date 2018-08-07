# Introduction

Anaconda is a package manager that allows user to install package in user's own directory, without using root or affecting other users

# For general users

Here is a guide for you to create a env, from there, you can use `pip install` and `conda install` to install other packages as you wish without asking for permission

https://conda.io/docs/user-guide/tasks/manage-environments.html

# Administrative Guides

https://conda.io/docs/user-guide/install/download.html

Considerations for cluster environment
- Conda on each computing node should be the same, a subtly different environment in each nodes bring users huge headache
- User's conda environment is in `/home/user/kftse/.conda/envs`, this path, or other path that serves this purpose must be on NFS
- Conda can installed as a module or triggered from `/etc/profile.d`, it isn't clear of the intention of conda's group how it should be triggered. Check this
```
[kftse@head ~]$ conda activate vasp

CommandNotFoundError: Your shell has not been properly configured to use 'conda activate'.
If your shell is Bash or a Bourne variant, enable conda for the current user with

    $ echo ". /home/apps/anaconda3/etc/profile.d/conda.sh" >> ~/.bashrc

or, for all users, enable conda with

    $ sudo ln -s /home/apps/anaconda3/etc/profile.d/conda.sh /etc/profile.d/conda.sh

The options above will permanently enable the 'conda' command, but they do NOT
put conda's base (root) environment on PATH.  To do so, run

    $ conda activate

in your terminal, or to put the base environment on PATH permanently, run

    $ echo "conda activate" >> ~/.bashrc

Previous to conda 4.4, the recommended way to activate conda was to modify PATH in
your ~/.bashrc file.  You should manually remove the line that looks like

    export PATH="/home/apps/anaconda3/bin:$PATH"

^^^ The above line should NO LONGER be in your ~/.bashrc file! ^^^
```

Recommended installation route
- Install conda in NFS's app directory
- Set up a module
```module-cmd
#%Module

conflict anaconda2 python-2.7.14 python-3.6.3
prepend-path PATH {/home/apps/anaconda3/bin};
```

# Management

Update
`conda update --all`
