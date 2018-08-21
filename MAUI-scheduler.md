# Introduction

MAUI is a job scheduler, its main goal is to maintain a fair-share based schedule policy, and handle manual reservation on request and approval.

# Usage

### Check for idle nodes
```
[kftse@mu01 ~]$ showbf
backfill window (user: 'kftse' group: 'jyzhu' partition: ALL) Thu Aug 16 12:32:59

no procs available
```
If nodes are available, you can submit a job with
- walltime smaller than the specified time (minus a few minutes for scheduling)
- resources smaller or equal to specified

The job will run in a few minutes

### Making a reservation

You may want to make a reservation if there is
- strong reason for high priority job, reserve in advance (2d11h+)
- a bunch of small jobs each would take small amount of time, reserve a few nodes would save a lot of trouble

Contact admin for help

# Administrative Guide
## Management
### Manage reservation
**Check current jobs**
```
[root@mu01 ~]# showq
ACTIVE JOBS--------------------
JOBNAME            USERNAME      STATE  PROC   REMAINING            STARTTIME

27453                 cksin    Running    48     7:19:53  Tue Aug 14 10:27:39
# ...

    15 Active Jobs    1048 of 1080 Processors Active (97.04%)
                        44 of   44 Nodes Active      (100.00%)

IDLE JOBS----------------------
JOBNAME            USERNAME      STATE  PROC     WCLIMIT            QUEUETIME

27521                wygong       Idle    72  2:00:00:00  Thu Aug 16 10:48:06
# ...

12 Idle Jobs

BLOCKED JOBS----------------
JOBNAME            USERNAME      STATE  PROC     WCLIMIT            QUEUETIME
```

**Create reservation**

Reserve _cu07,cu08,cu11,cu12_ for _hbli group_ for _96 hr_ starting from _00:00:00 2 Jan 2018_
```
[root@mu01 ~]$ setres -g hbli -s 00:00:00_01/02/2018 -d 96:00 cu(0[78]|1[12])
```
A reservation will not remove job from an occupied node, therefore, it is wise to set reservation in advance (longer than 2d12h)


**Check reservation**
```
[kftse@mu01 ~]$ showres
Reservations

ReservationID       Type S       Start         End    Duration    N/P    StartTime
# ...
27522                Job R    -1:05:50    22:54:10  1:00:00:00    1/24   Thu Aug 16 11:19:05
hbli.0              User -  2:11:36:05  4:11:36:05  2:00:00:00   44/1080 Sun Aug 19 00:01:00

17 reservations located
```
**Delete reservation**
```
[root@mu01 ~]$ releaseres hbli.0
```

## Installation

Maui is required only on the management node running `pbs_server`

https://www.adaptivecomputing.com/support/download-center/maui-cluster-scheduler/

## Configuration

All configurations can be done by editing `maui.cfg`, edits are effective after restarting maui service