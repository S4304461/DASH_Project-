

**Emulate network artifacts with tc (TBF, HTB, Ingress policing)**



**A) TBF on egress of VM server** 



**# delete existing qdisc if any**

sudo tc qdisc del dev eth0 root 2>/dev/null || true



**# add tbf**

sudo tc qdisc add dev eth0 root tbf rate 2500kbit burst 20kb limit 30000 latency 50ms



**B) HTB on egress of VM server** 



**# clear qdisc first:**

sudo tc qdisc del dev eth0 root 2>/dev/null || true



**# add root htb**

sudo tc qdisc add dev eth0 root handle 1: htb default 30



**# parent class with full ceiling**

sudo tc class add dev eth0 parent 1: classid 1:1 htb rate 5mbit ceil 5mbit



**# child: guaranteed class for video (2.5 Mbps)**

sudo tc class add dev eth0 parent 1:1 classid 1:10 htb rate 2500kbit ceil 5000kbit burst 20k



**# child: iperf (higher priority) get bigger share or priority**

sudo tc class add dev eth0 parent 1:1 classid 1:20 htb rate 3000kbit ceil 5000kbit burst 20k



**# attach sfq (or fq\_codel) qdiscs to classes**

sudo tc qdisc add dev eth0 parent 1:10 handle 10: sfq

sudo tc qdisc add dev eth0 parent 1:20 handle 20: sfq



**# use filter to direct iperf-marked traffic to class 1:20**

sudo tc filter add dev eth0 protocol ip parent 1:0 handle 10 fw flowid 1:20



**C) Traffic policing ingress (drop at 3.5 Mbps)**



**# add ingress qdisc**

sudo tc qdisc add dev eth0 handle ffff: ingress



**# drop packets above 3.5Mbit**

sudo tc filter add dev eth0 parent ffff: protocol ip prio 1 u32 match ip src 0.0.0.0/0 police rate 3500kbit burst 10k drop flowid :1











