# Introduction

MAUI is a job scheduler, its main goal is to maintain a fair-share based schedule policy, and handle manual reservation on request and approval by professor.

# Usage

**Check for idle nodes**
```
[kftse@mu01 ~]$ showbf
backfill window (user: 'kftse' group: 'jyzhu' partition: ALL) Thu Aug 16 12:32:59

no procs available
```
If nodes are available, you can submit a job with
- walltime smaller than the specified time (minus a few minutes for scheduling)
- resources smaller or equal to specified

The job will run in a few minutes


**Making a reservation**

You may want to make a reservation if there is
- strong reason for high priority job, reserve in advance (2d11h+)
- a bunch of small jobs each would take small amount of time, reserve a few nodes for 2d11h would complete the jobs

Contact admin for help

# Administrative Guide
## Configurating MAUI

## Management
### Manage reservation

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