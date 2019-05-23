# Introduction

TORQUE provide environment for scheduled execution of job scripts

# Administrative Guide

## Installation

- `torque-server` has to be installed on management node along with [maui](https://github.com/kftsehk/phy-clusters/wiki/MAUI-scheduler)
- `torque-mom` has to be installed on every computing node, mom should not be installed on non-computing nodes.
- `torque-client` is installed on every node which requires a job submit/monitoring CLI
- Package can be `yum`-ed from epel repository, and is probably the only way since source download has been discontinued (June 2018)

```
[kftse@mu01 ~]$ yum search torque
# Install this on management node
torque-client.x86_64 : Client part of TORQUE
torque-server.x86_64 : The main part of TORQUE

# Install this on computing nodes
torque-mom.x86_64 : Node execution daemon for TORQUE
```

### Config munge
Munge is used for authentication of torque server, however the yum-ed package does not perform initialization, below is an example initialization.

```
dd if=/dev/urandom of=/etc/munge/munge.key bs=1 count=1024
chmod 400 /etc/munge/munge.key
chown munge:munge /etc/munge/munge.key
chown munge:munge /var/run/munge -R
systemctl restart munge
systemctl enable munge
```

### Config client for HPC
**Remove memory size limit**

In HPC environment, the small default limit in stack size or locked memory could result in segmentation fault or communication error in several scientific applications. To lift this limit:

In `/etc/security/limits.conf`

```
* soft stack unlimited
* hard stack unlimited
* soft memlock unlimited
* hard memlock unlimited
root soft stack unlimited
root hard stack unlimited
root soft memlock unlimited
root hard memlock unlimited
```

In `/etc/systemd/system/multi-user.target.wants/pbs_mom.service`

```
[Service]
LimitSTACK=infinity
LimitMEMLOCK=infinity
```
The change will take effect when `pbs_mom.service` is restarted

**Config numa layout**

To utilize multiple cpu sockets, the layout for compute node has to be set.

In `/var/lib/torque/mom_priv/mom.layout` (for the case of 2 cpu socket)
```
nodes=0,1
```
The change will take effect when `pbs_mom.service` is restarted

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
systemctl restart trqauthd pbs_server
systemctl enable trqauthd pbs_server
```

**On client**

This has to be done on every client, the software `pdsh` may help you quicker complete this task
1. Edit server URL
```
echo mu01 > /var/lib/torque/server_name
echo '$pbsserver mu01' > /var/lib/torque/mom_priv/config
```
2. Restart client
```
systemctl restart pbs_mom
systemctl enable pbs_mom
```
**Checking everything worked**

`pbsnodes` should show all nodes, and state should not be `down` or `offline`

```
[kftse@jygpu mom_priv]$ pbsnodes
jygpu-0
     state = job-exclusive
     np = 16
     ntype = cluster
     jobs = 0/1560.jygpu,1/1560.jygpu,2/1560.jygpu,3/1560.jygpu,4/1560.jygpu,5/1560.jygpu,6/1560.jygpu,7/1560.jygpu,8/1560.jygpu,9/1560.jygpu,10/1560.jygpu,11/1560.jygpu,12/1560.jygpu,13/1560.jygpu,14/1560.jygpu,15/1560.jygpu
     status = rectime=1534817459,varattr=,jobs=,state=free,netload=? 0,gres=,loadave=0.00,ncpus=16,physmem=268206424kb,availmem=121516952kb,totmem=268206424kb,idletime=89139,nusers=0,nsessions=0,uname=Linux jygpu.phy.cuhk.edu.hk 3.10.0-514.26.2.el7.x86_64 #1 SMP Tue Jul 4 15:04:05 UTC 2017 x86_64,opsys=linux
     mom_service_port = 15002
     mom_manager_port = 15003
```

**(Optional) Start a FIFO scheduler**

This simple scheduler can be used if NO advanced scheduling mechanism is required
```
qmgr -c 'set server scheduling = T'
systemctl start pbs_sched
systemctl enable pbs_sched
```

[Full Documentation](http://docs.adaptivecomputing.com/torque/3-0-5/1.2configuring_torque_on_server.php)

## Configurations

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