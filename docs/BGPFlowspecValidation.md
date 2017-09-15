# BGP Flowspec validation

_**Diagrams need to be added**_

## Flow Validation
---
Results of `show route flow validation` without and with covering unicast route.

```bash
klocal@neteng-mx960> show route flow validation
 
inet.0:
0.0.0.0/0
                Active unicast route
                    Dependent flow destinations: 1
                    Origin: 156.56.5.1, Neighbor AS: 0
10.0.1.0/24
                Flow destination (1 entries, 0 match origin, next-as)
                    Unicast best match: 0.0.0.0/0
```
```bash
klocal@neteng-mx960> show route flow validation
 
inet.0:
10.0.0.0/23
                Active unicast route
                    Dependent flow destinations: 1
                    Origin: 207.75.164.83, Neighbor AS: 65000
10.0.1.0/24
                Flow destination (1 entries, 1 match origin, next-as)
                    Unicast best match: 10.0.0.0/23
                    Flags: Consistent
```
  
---
Results of `show route table inetflow.0` without and with covering unicast route. Note the second occurrence of **Validation state**

```bash
klocal@neteng-mx960> show route table inetflow.0 10.0.1.0/24 hidden detail
 
inetflow.0: 1 destinations, 1 routes (0 active, 0 holddown, 1 hidden)
10.0.1/24,20.0.0/24/term:N/A (1 entry, 0 announced)
         BGP                 /-101
                Next hop type: Fictitious, Next hop index: 0
                Address: 0x95e4ae4
                Next-hop reference count: 1
                Next hop:
                State: <Hidden Ext>
                Peer AS: 65000
                Age: 2:11
                Validation State: unverified
                Task: BGP_65000_11537.207.75.164.83
                AS path: 65000 ?
                Communities: traffic-rate:0:0
                Accepted
                BMP: Pre: advertise Station: nsnocdev2
                Validation state: Reject, Originator: 207.75.164.83, Nbr AS: 65000
                Via: 0.0.0.0/0, Active
                Localpref: 100
                Router ID: 207.75.164.83
                Hidden reason: Flow-route fails validation
```

```bash
klocal@neteng-mx960> show route table inetflow.0 10.0.1.0/24 detail
 
inetflow.0: 1 destinations, 1 routes (1 active, 0 holddown, 0 hidden)
10.0.1/24,20.0.0/24/term:1 (1 entry, 1 announced)
        *BGP    Preference: 170/-101
                Next hop type: Fictitious, Next hop index: 0
                Address: 0x95e4ae4
                Next-hop reference count: 1
                Next hop:
                State: <Active Ext>
                Peer AS: 65000
                Age: 6
                Validation State: unverified
                Task: BGP_65000_11537.207.75.164.83
                Announcement bits (1): 0-Flow
                AS path: 65000 ?
                Communities: traffic-rate:0:0
                Accepted
                BMP: Pre: advertise Station: nsnocdev2
                Validation state: Accept, Originator: 207.75.164.83, Nbr AS: 65000
                Via: 10.0.0.0/23, Active
                Localpref: 100
                Router ID: 207.75.164.83
```
---
Diff comparison of `show route table inetflow.0`
![Diff of show route table inetflow.0](/img/val_compare.png)
---
Results of `show firewall filter __flowspec_default_inet__`
```bash
klocal@neteng-mx960> show firewall filter __flowspec_default_inet__
 
Filter: __flowspec_default_inet__
Counters:
Name                                                Bytes              Packets
10.0.1/24,20.0.0/24                                     0                    0
```
---
Results of `show log`
```bash
klocal@neteng-mx960> show log fs
Sep 12 20:49:41 neteng-mx960 clear-log[91434]: logfile cleared
Sep 12 20:49:43.665820 inet.0 10.0.1.0/24 add depnode
Sep 12 20:49:43.665848 inet.0 10.0.1.0/24 dependent resolves via best match 0.0.0.0/0
Sep 12 20:49:43.665868 inet.0 0.0.0.0/0 add rtnode
 
Sep 12 20:50:08.079789 Flash (inet.0) 10.0.0.0/23 active: has dependents
Sep 12 20:50:08.079811 inet.0 10.0.0.0/23 add rtnode
Sep 12 20:50:08.079832 inet.0 10.0.0.0/23 schedule reresolution
Sep 12 20:50:08.079846 task_job_create_background: create prio 5 job rt-flow resolution for task flow-validate
Sep 12 20:50:08.080339 background dispatch running job rt-flow resolution for task flow-validate
Sep 12 20:50:08.080361 inet.0 10.0.0.0/23 reresolving dependents
Sep 12 20:50:08.080379 inet.0 10.0.1.0/24 dependent resolves via parent rtnode: 10.0.0.0/23
Sep 12 20:50:08.080395 inet.0 0.0.0.0/0 delete rtnode
Sep 12 20:50:08.080419 inet.0 10.0.1.0/24 depnode transitions to active: flags <Consistent>
Sep 12 20:50:08.080460 task_job_delete: delete background job rt-flow resolution for task flow-validate
Sep 12 20:50:08.080472 background dispatch completed job rt-flow resolution for task flow-validate
```
---
## Peer max prefix policy
---
Family inet flow policy to set peer max prefix limit and threshold to start logging
```bash
[edit protocols bgp group GOBGP neighbor 207.75.164.83]

family inet {
    unicast;
    flow {
        prefix-limit {
            maximum 2;
            teardown 1;
        }
    }
}
```
---
Log messages when peer max prefix exceeds threshold and max.
```bash
Sep 12 21:03:49.761  neteng-mx960 rpd[15794]: BGP_PREFIX_THRESH_EXCEEDED: 207.75.164.83 (External AS 65000): Configured maximum prefix-limit threshold(0) exceeded for inet-flow nlri: 1 (instance master)

Sep 12 21:04:17.444  neteng-mx960 rpd[15794]: BGP_PREFIX_THRESH_EXCEEDED: 207.75.164.83 (External AS 65000): Configured maximum prefix-limit threshold(0) exceeded for inet-flow nlri: 2 (instance master)

Sep 12 21:04:38.238  neteng-mx960 rpd[15794]: BGP_CEASE_PREFIX_LIMIT_EXCEEDED: 207.75.164.83 (External AS 65000): Shutting down peer due to exceeding configured maximum prefix-limit(2) for inet-flow nlri: 3 (instance master)

Sep 12 21:04:38.238  neteng-mx960 rpd[15794]:   Family inet-flow, prefix 10.0.1/24,30.0.0/24/80
```
---
## Prefix list
---
Enforce flowspec with standard policy. The following policy matches an exact prefix.
```bash
klocal@neteng-mx960# top show policy-options policy-statement GOBGP-IN
term 1 {
    from {
        rib inetflow.0;
        prefix-list GOBGP-FS;
    }
    then accept;
}
term 2 {
    from {
        prefix-list GOBGP-FS;
    }
    then accept;
}
term 3 {
    then reject;
}
 
[edit protocols bgp group GOBGP]
klocal@neteng-mx960# top show policy-options prefix-list GOBGP-FS
10.0.0.0/23;
```
---
The route is rejected because it is more specific than the allowed prefix-list.
```bash
klocal@neteng-mx960# run show route table inetflow.0 hidden detail
 
inetflow.0: 2 destinations, 2 routes (0 active, 0 holddown, 2 hidden)
10.0.0/24,20.0.0/24/term:N/A (1 entry, 0 announced)
         BGP                 /-101
                Next hop type: Fictitious, Next hop index: 0
                Address: 0x95e4ae4
                Next-hop reference count: 2
                Next hop:
                State: <Hidden Ext>
                Peer AS: 65000
                Age: 26
                Validation State: unverified
                Task: BGP_65000_11537.207.75.164.83
                AS path: 65000 ?
                AS path: Recorded
                Communities: traffic-rate:0:0
                BMP: Pre: advertise Station: nsnocdev2
                Localpref: 100
                Router ID: 207.75.164.83
                Hidden reason: rejected by import policy
```
---
The prefix list is adjusted to allow more specific prefixes.
```bash
[edit policy-options policy-statement GOBGP-IN]
klocal@neteng-mx960# show
term 1 {
    from {
        rib inetflow.0;
        prefix-list-filter GOBGP-FS orlonger;
    }
    then accept;
}
term 2 {
    from {
        prefix-list GOBGP-FS;
    }
    then accept;
}
term 3 {
    then reject;
}
 
[edit protocols bgp group GOBGP]
klocal@neteng-mx960# top show policy-options prefix-list GOBGP-FS
10.0.0.0/23;
```
---
```bash
klocal@neteng-mx960# run show route table inetflow.0 detail
 
inetflow.0: 2 destinations, 2 routes (2 active, 0 holddown, 0 hidden)
10.0.0/24,20.0.0/24/term:1 (1 entry, 1 announced)
        *BGP    Preference: 170/-101
                Next hop type: Fictitious, Next hop index: 0
                Address: 0x95e4ae4
                Next-hop reference count: 2
                Next hop:
                State: <Active Ext>
                Peer AS: 65000
                Age: 59
                Validation State: unverified
                Task: BGP_65000_11537.207.75.164.83
                Announcement bits (1): 0-Flow
                AS path: 65000 ?
                AS path: Recorded
                Communities: traffic-rate:0:0
                Accepted
                BMP: Pre: advertise Station: nsnocdev2
                Validation state: Accept, Originator: 207.75.164.83, Nbr AS: 65000
                Via: 10.0.0.0/23, Active
                Localpref: 100
                Router ID: 207.75.164.83
```
---
## Prefix list to allow host routes
---
If you only want to allow host routes (/32) then you need to use a route-filter and will need to maintain prefix sets in multiple locations.
```bash
[edit policy-options policy-statement GOBGP-IN]
klocal@neteng-mx960# show
term 1 {
    from {
        rib inetflow.0;
        route-filter 10.0.0.0/23 prefix-length-range /32-/32;
    }
    then accept;
}
term 2 {
    from {
        rib inet.0;
        prefix-list GOBGP-FS;
    }
    then accept;
}
term 3 {
    then reject;
}
 
[edit protocols bgp group GOBGP]
klocal@neteng-mx960# top show policy-options prefix-list GOBGP-FS
10.0.0.0/23;
```
---
Route is rejected because it is not a /32
```bash
klocal@neteng-mx960# run show route table inetflow.0 detail hidden
 
inetflow.0: 2 destinations, 2 routes (1 active, 0 holddown, 1 hidden)
10.0.1/24,20.0.0/24/term:N/A (1 entry, 0 announced)
         BGP                 /-101
                Next hop type: Fictitious, Next hop index: 0
                Address: 0x95e4ae4
                Next-hop reference count: 2
                Next hop:
                State: <Hidden Ext>
                Peer AS: 65000
                Age: 5:33
                Validation State: unverified
                Task: BGP_65000_11537.207.75.164.83
                AS path: 65000 ?
                AS path: Recorded
                Communities: traffic-rate:0:0
                BMP: Pre: advertise Station: nsnocdev2
                Localpref: 100
                Router ID: 207.75.164.83
                Hidden reason: rejected by import policy
```
---
Route is accepted because it is a /32
```bash
klocal@neteng-mx960# run show route table inetflow.0 detail
 
inetflow.0: 2 destinations, 2 routes (1 active, 0 holddown, 1 hidden)
10.0.1.0,20.0.0/24/term:1 (1 entry, 1 announced)
        *BGP    Preference: 170/-101
                Next hop type: Fictitious, Next hop index: 0
                Address: 0x95e4ae4
                Next-hop reference count: 2
                Next hop:
                State: <Active Ext>
                Peer AS: 65000
                Age: 2:29
                Validation State: unverified
                Task: BGP_65000_11537.207.75.164.83
                Announcement bits (1): 0-Flow
                AS path: 65000 ?
                AS path: Recorded
                Communities: traffic-rate:0:0
                Accepted
                BMP: Pre: advertise Station: nsnocdev2
                Validation state: Accept, Originator: 207.75.164.83, Nbr AS: 65000
                Via: 10.0.0.0/23, Active
                Localpref: 100
                Router ID: 207.75.164.83
```
---
