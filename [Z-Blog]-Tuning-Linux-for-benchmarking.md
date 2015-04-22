Let's assume we want to tune linux to handle a lot of incoming network connections.

You want to make sure you can open enough file handles.


[Increasing file handles](http://www.cyberciti.biz/faq/linux-increase-the-maximum-number-of-open-files/).




Check system limit:
```bash
cat /proc/sys/fs/file-max
```


For this test we want 2 million open connections and it is likely that we will be running more than one process that is opening connections (simulators, load testers for smoke testing, ha_proxy, nginx, plus Java services).


If you do not have 2 million file handles that you can open, edit the sysctl conf file as follows.

```bash
$ sudo nano /etc/sysctl.conf
```


Now check to see if the soft and hard user limits for files are set.

```bash
# ulimit -Hn
# ulimit -Sn
```

Let's go ahead and check the various limits and see if we can open enough files from a user perpective.

```bash
$ ulimit -a
core file size          (blocks, -c) 0
data seg size           (kbytes, -d) unlimited
scheduling priority             (-e) 0
file size               (blocks, -f) unlimited
pending signals                 (-i) 1031032
max locked memory       (kbytes, -l) 64
max memory size         (kbytes, -m) unlimited
open files                      (-n) 30000
pipe size            (512 bytes, -p) 8
POSIX message queues     (bytes, -q) 819200
real-time priority              (-r) 0
stack size              (kbytes, -s) 8192
cpu time               (seconds, -t) unlimited
max user processes              (-u) 1031032
virtual memory          (kbytes, -v) unlimited
file locks                      (-x) unlimited
```

Most of the parameters look good for how we are going to use the OS except for the open files. 

Add the following to limits.conf.


```bash
*      hard   nofile 1000000
*      soft   nofile 1000000
```

```bash
$ sudo nano  /etc/security/limits.conf
```

Follow this guide for tuning network parameters.

[Linux Host tuning](https://fasterdata.es.net/host-tuning/linux/)


#### TCP Tuning

Ideas adapted from:
[TCP Tuning](http://kaivanov.blogspot.com/2010/09/linux-tcp-tuning.html?m=1)

Edit `/etc/sysctl.conf` file.
Reload with `sysctl -p`.


We are going to crank up the min buffers, max buffers. 
**16MB for 1GE, and 32M or 54M for 10GE**


Next we will increase the NIC (network card) interface queue. If the RTT is more than 50 ms, a value of 5,000-10,000 is recommended. 

To increase txqueuelen, do the following:

```bash
```


* TCP_FIN_TIMEOUT - elapsed time before TCP/IP can release a closed connection, and frees its resources.
* Smaller TCP_FIN_TIMEOUT means TCP/IP can release closed connection resources faster (like the port). 
* TCP_KEEPALIVE_INTERVAL - wait time between isAlive interval probes
* TCP_KEEPALIVE_PROBES - number of probes before timing out
* TCP_TW_RECYCLE - Turn on fast recycling of TIME_WAIT sockets (closed waiting to be reused)
* TCP_TW_REUSE - Safer version of TCP_TW_RECYCLE, good for short connections (server behind a load balancer)

Setting 'sysctl net.ipv4.tcp_available_congestion_control', use Cubic which is the default use this or htcp. 


Find more tuning ideas at ip-sysctl.txt, which is part of the Linux distribution.

