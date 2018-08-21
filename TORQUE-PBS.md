# Introduction

TORQUE provide environment for scheduled execution of job scripts

# Administrative Guide

## Installation

- TORQUE server has to be installed on management node along with [maui](https://github.com/kftsehk/phy-clusters/wiki/MAUI-scheduler)
- TORQUE client has to be installed on every computing node, client should not be installed on non-computing nodes.
- Both software can be `yum`-ed from epel repository, and is probably the only way since download has been discontinued (June 2018)

```
[kftse@mu01 ~]$ yum search torque
torque-client.x86_64 : Client part of TORQUE
torque-server.x86_64 : The main part of TORQUE
```

## Configure
### Connect clients to server

Edit the `nodes` file

### Setting queue

Use `qmgr` command, usually copy queue setting from other clusters are sufficient. Changes are immediately effective.