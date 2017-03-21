Welcome to the redis-reshard wiki!


[root@db1 bin]# sh manual-reshard.sh -s  10.11.11.122:6991 -d 10.11.11.122:6992 -S  2731 -E 2732 -a run    
[info]: importing 2731 OK
[info]: importing 2732 OK
[info]: migrating 2731 OK
[info]: migrating 2732 OK
slot:2731 key: k17680
OK
[info]: 10.11.11.122:6991 migrate k17680 to 10.11.11.122:6992 OK
slot:2731 key: k21131
OK
[info]: 10.11.11.122:6991 migrate k21131 to 10.11.11.122:6992 OK
slot:2731 key: k24643
OK
[info]: 10.11.11.122:6991 migrate k24643 to 10.11.11.122:6992 OK
slot:2731 key: k30170
OK
[info]: 10.11.11.122:6991 migrate k30170 to 10.11.11.122:6992 OK
slot:2731 key: k35602
OK
[info]: 10.11.11.122:6991 migrate k35602 to 10.11.11.122:6992 OK
slot:2732 key: k49065
OK
[info]: 10.11.11.122:6991 migrate k49065 to 10.11.11.122:6992 OK
slot:2732 key: k7991
OK
[info]: 10.11.11.122:6991 migrate k7991 to 10.11.11.122:6992 OK
slot:2732 key: k8006
OK
[info]: 10.11.11.122:6991 migrate k8006 to 10.11.11.122:6992 OK
[info]: node 2731 OK on  10.11.11.122:6991
[info]: node 2731 OK on  10.11.11.122:6992
[info]: node 2731 OK on  10.11.11.122:6993
[info]: node 2732 OK on  10.11.11.122:6991
[info]: node 2732 OK on  10.11.11.122:6992
[info]: node 2732 OK on  10.11.11.122:6993

Now we will check nodes,please wait...
[from 10.11.11.122:6991]
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
cluster_known_nodes:7
cluster_size:3
cluster_current_epoch:58
cluster_my_epoch:57
cluster_stats_messages_sent:1637433
cluster_stats_messages_received:1637277

*       *       *

[from 10.11.11.122:6992]
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
cluster_known_nodes:7
cluster_size:3
cluster_current_epoch:58
cluster_my_epoch:58
cluster_stats_messages_sent:1713851
cluster_stats_messages_received:1713771



