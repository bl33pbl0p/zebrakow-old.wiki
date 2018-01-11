## zebrakow - A job scheduler for Paludis.

### Introduction

zebrakow is a simple job scheduler for Paludis. It is a bash script that wraps cave into it's own transient systemd service, and lifts a lot of concepts from systemd's object oriented execution engine to flexibly create a build scheduling tool that allows the user to put the builds in the background and forget about them, or to interactively allow the user to interact with a certain *machine* they are operating on to run builds and/or debug them. The tool uses systemd and it's various components throughout, therefore one must have a certain level of understanding of it. There are a few concepts that zebrakow is designed around, to abstract away details and make management of builds more logical. zebrakow is still a WIP and should not be used for anything more than testing, as there may be bugs, incorrect behaviour, or design inconsistencies outright! 

### Concepts

#### 1. Jobs
Every `cave` transaction initiated from `zebrakow` is called a job. These jobs have a set of metadata attached to them, most of which lets you easily identify a certain job and inspect its status. Some are subject to change dynamically, and are marked with a '*'. The following metadata is attached to every job:

* INVOCATION_ID - A 128-bit ID which is the same as the `InvocationID` of the unit the job runs in.
* CMDLINE - The `cave` command line passed to zebrakow for the initiated job.
* TIME - The time of invocation, in RFC 5322 format.
* UNIT - The name of the unit the job is running in.
* SLICE - The slice unit the job is running in.
* STATUS - The status of the job. *
* CAVE_PID - PID of `cave` in the job.
***
* MEMORY - The memory consumed by the job. *
* TASKS - The number of processes running in the job. *
* CPU - CPU time being consumed by the job, in seconds. *
* CGROUP - The cgroup the job lies in.
* IP_IN - The amount of data downloaded, in bytes. *
* IP_OUT - The amount of data uploaded, in bytes. *
* STDOUT - The value of the `StandardOutput=` directive in the job's unit (and we allow all values it accepts).
* STDERR - Same as above, but for the `StandardError=` directive.
***
* MACHINE - The machine the job is running on. It can be the hostname of the host, a container, or a remote host.
* MACHINE_ID - The machine-id of the machine the job is running on.
* MACHINE_PRETTY_HOSTNAME - Pretty hostname of the machine the job is running on (as configured in /etc/machine-info).
* MACHINE_LOCATION - Location of the machine the job is running on (as configured in /etc/machine-info).

Workflow:

```bash
$ zebrakow -l
  
  JOB_ID=b09bb18ee3eb4240be5388782781b148
  STATUS=Building sys-apps/inetutils...  
  TIME=Thu, 11 Jan 2018 10:51:05 (Running for nearly 6 hours)
  CMDLINE=cave resolve world -c -Cs -km -Km

1 job listed.
```

```bash
$ zebrakow -m b09bb18ee3eb4240be5388782781b148
INVOCATION_ID=b09bb18ee3eb4240be5388782781b148
CMDLINE=cave resolve world -c -Cs -km -Km
TIME=Thu, 11 Jan 2018 10:51:05 +0000
UNIT=zebrakow-b09bb18ee3eb4240be5388782781b148.service
SLICE=prio-0.slice
STATUS=Starting merge to filesystem...

MEMORY=234.7M
TASKS=23
CPU=1.45s
CGROUP=/prio-0.slice/zebrakow-b09bb18ee3eb4240be5388782781b148.service
IP_IN=0B
IP_OUT=0B
STDOUT=journal
STDERR=inherit

MACHINE=delta
MACHINE_ID=cabbd0ab8b7742b5a135974616f592a1
MACHINE_PRETTY_HOSTNAME=Workstation
MACHINE_LOCATION=London, UK.
```

```bash
$ zebrakow -f -j b09bb18ee3eb4240be5388782781b148
-- Logs begin at Sun 2017-12-24 17:45:05 UTC. --
Jan 11 16:46:03 delta systemd[1]: Started /usr/bin/cave resolve inetutils -x.
...
Jan 11 16:46:44 delta cave[25007]: === Running ebuild phases loadenv configure saveenv as paludisbuild:paludisbuild...
Jan 11 16:46:45 delta cave[25007]: === Starting builtin_loadenv
Jan 11 16:46:45 delta cave[25007]: === Done builtin_loadenv
Jan 11 16:46:45 delta cave[25007]: === Starting src_configure
Jan 11 16:46:45 delta cave[25007]: econf: updating /var/tmp/paludis/build/sys-apps-inetutils-1.9.4/work/inetutils-1.9.4/build-aux/config.sub with /usr/share/gnuconfig/config.sub
Jan 11 16:46:45 delta cave[25007]: econf: updating /var/tmp/paludis/build/sys-apps-inetutils-1.9.4/work/inetutils-1.9.4/build-aux/config.guess with /usr/share/gnuconfig/config.guess
Jan 11 16:46:45 delta cave[25007]: ./configure --build=x86_64-pc-linux-gnu --host=x86_64-pc-linux-gnu --prefix=/usr/x86_64-pc-linux-gnu --bindir=/usr/x86_64-pc-linux-gnu/bin --sbindir=/usr/x86_64-pc-linux-gnu/bin --libdir=/usr/x86_64-pc-linux-gnu/lib --datadir=/usr/share --datarootdir=/usr/share --docdir=/usr/share/doc/inetutils-1.9.4 --infodir=/usr/share/info --mandir=/usr/share/man --sysconfdir=/etc --localstatedir=/var/lib --disable-dependency-tracking --disable-silent-rules --enable-fast-install econf --without-wrap --with-pam --enable-ftp --enable-ftpd --enable-telnet --enable-telnetd --enable-talk --enable-talkd --enable-rlogin --enable-rlogind --enable-rsh --enable-rshd --enable-rcp --disable-hostname --disable-dnsdomainname --disable-rexec --disable-rexecd --disable-tftp --disable-tftpd --disable-ping --disable-ping6 --disable-logger --disable-syslogd --disable-inetd --disable-whois --disable-uucpd --disable-ifconfig --disable-traceroute
Jan 11 16:46:45 delta cave[25007]: configure: WARNING: you should use --build, --host, --target
Jan 11 16:46:45 delta cave[25007]: configure: WARNING: unrecognized options: --enable-fast-install
Jan 11 16:46:45 delta cave[25007]: checking build system type... x86_64-pc-linux-gnu
Jan 11 16:46:45 delta cave[25007]: checking host system type... x86_64-pc-linux-gnu
Jan 11 16:46:45 delta cave[25007]: checking for a BSD-compatible install... /usr/bin/ginstall -c
Jan 11 16:46:45 delta cave[25007]: checking whether build environment is sane... yes
...
Jan 11 16:46:52 delta systemd[1]: zebrakow-b09bb18ee3eb4240be5388782781b148.service: Consumed 12.566s CPU time, received 0B IP traffic, sent 0B IP traffic
```
TODO OTHER STUFF
#### 2. Slice
Each slice is a resource bundle to put your job into. Slices are configurable, and you can create as many as you want, and then put one or more jobs inside them, to be able to control how much resources a certain job or a group of jobs get.