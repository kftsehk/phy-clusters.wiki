# Introduction

TORQUE provide environment for scheduled execution of job scripts

# Administrative Guide

## Installation

- TORQUE server has to be installed on management node along with [maui](https://github.com/kftsehk/phy-clusters/wiki/MAUI-scheduler)
- TORQUE client has to be installed on every computing node, client should not be installed on non-computing nodes.
- Both software can be `yum`-ed from epel repository, and is probably the only way since download has been discontinued (June 2018)

```
[kftse@mu01 ~]$ yum search torque
# Install this on management node
torque-client.x86_64 : Client part of TORQUE
torque-server.x86_64 : The main part of TORQUE

# Install this on computing nodes
torque-mom.x86_64 : Node execution daemon for TORQUE
```

## Configure
### Connect clients to server

**On server**

1. Initialize the server

```
pbs_server -t create
```

2. Edit node list

There is a directory with these file, possibly in `/var/lib/torque` or `/var/spool/torque`

```
[kftse@jygpu ~]$ ls /var/lib/torque/
aux         client_logs  mom_priv         sched_logs  server_logs  server_priv  undelivered
checkpoint  mom_logs     pbs_environment  sched_priv  server_name  spool
```

For each client node, add a line in `server_priv/nodes` as `<hostname> np=<number_of_cpu_core> num_node_boards=1`
E.g.
```
cu01 np=24 num_node_boards=1
```

3. Restart the server

```
service trqauthd restart
service pbs_server restart
```

**On client**

This has to be done on every client, the software `pdsh` may help you quicker complete this task

1. Edit server URL

Edit `mom_priv`, add the line `$pbsserver <server_host_name>`
E.g.
```
$pbsserver mu01
```

2. Restart client
```
service pbs_mom restart
```

**Checking everything worked**

`pbsnodes` should show all nodes, and state should not be `down` or `offline`

```
[kftse@jygpu mom_priv]$ pbsnodes
jygpu.phy.cuhk.edu.hk-0
     state = job-exclusive
     np = 16
     ntype = cluster
     jobs = 0/1560.jygpu,1/1560.jygpu,2/1560.jygpu,3/1560.jygpu,4/1560.jygpu,5/1560.jygpu,6/1560.jygpu,7/1560.jygpu,8/1560.jygpu,9/1560.jygpu,10/1560.jygpu,11/1560.jygpu,12/1560.jygpu,13/1560.jygpu,14/1560.jygpu,15/1560.jygpu
     status = rectime=1534817459,varattr=,jobs=,state=free,netload=? 0,gres=,loadave=0.00,ncpus=16,physmem=268206424kb,availmem=121516952kb,totmem=268206424kb,idletime=89139,nusers=0,nsessions=0,uname=Linux jygpu.phy.cuhk.edu.hk 3.10.0-514.26.2.el7.x86_64 #1 SMP Tue Jul 4 15:04:05 UTC 2017 x86_64,opsys=linux
     mom_service_port = 15002
     mom_manager_port = 15003
```

[Full Documentation](http://docs.adaptivecomputing.com/torque/3-0-5/1.2configuring_torque_on_server.php)

### Setting up queues

Use `qmgr` command, usually copy queue setting from other clusters are sufficient. Changes are immediately effective.

To print the setting from other cluster

```
[kftse@head ~]$ qmgr -c 'p s'
#
# Create queues and set their attributes.
#
#
# Create and define queue extended
#
create queue extended
set queue extended queue_type = Execution
# ...
```

Afterwards, `qmgr` to open the editor, paste the setting and modify from there.

### Associating nodes with queue

1. Edit the nodes file, usually `/var/spool/torque/server_priv/nodes`, add a tag after the nodes, e.g. `cu01 np=24 debug`
2. Edit queue config to require the label `resources_default.neednodes=debug`