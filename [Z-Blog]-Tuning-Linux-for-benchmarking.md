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
rhightower      hard   nofile 1000000
rhightower      soft   nofile 1000000
```

```bash
$ sudo nano  /etc/security/limits.conf
```

Follow this guide for tuning network parameters.

[Linux Host tuning](https://fasterdata.es.net/host-tuning/linux/)
