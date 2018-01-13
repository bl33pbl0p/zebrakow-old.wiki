## zebrakow - A job scheduler for Paludis.

### Introduction

zebrakow is a simple job scheduler for Paludis. It is a bash script that wraps cave into it's own transient systemd service, and lifts a lot of concepts from systemd's execution engine to flexibly create a build scheduling tool that allows the user to put the builds in the background and forget about them, or to allow the user to interact with a certain *machine* they are operating on to run builds and/or debug them. The tool uses systemd and it's various components throughout, therefore one must have a certain level of understanding of it. There are a few concepts that zebrakow is designed around, to abstract away details and make management of builds more logical. zebrakow is still a WIP and should not be used for anything more than testing, as there may be bugs, and a lot of bugs.

### Terminology and Features

#### 1. Jobs
Every `cave` transaction initiated from `zebrakow` is called a job. These jobs have a set of metadata attached to them, most of which lets you easily identify a certain job and inspect its status. Some are subject to change dynamically, and are marked with a '*'. The following metadata is attached to every job:

* JOB_ID - A 128-bit UUID which is the same as the `InvocationID` of the unit the job runs in.
* CMDLINE - The `cave` command line passed to zebrakow for the initiated job.
* TIME - The time the job has been running since.
* UNIT - The name of the unit the job is running in.
* SLICE - The slice unit the job is running in.
* STATUS - The status of the job. *
* PID - PID of `cave` in the job.

* MEMORY - The memory consumed by the job. *
* TASKS - The number of processes running in the job. *
* CPU - CPU time being consumed by the job, in seconds. *
* CGROUP - The cgroup the job lies in.
* IP - The amount of data exchanged, in bytes. *
* LOG_TARGET - The location of logs, and has the same value as the `StandardOutput=` directive of the unit.

* MACHINE_HOSTNAME - The hostname of the machine the job is running on.
* MACHINE_ID - The machine-id of the machine the job is running on.
* MACHINE_PRETTY_HOSTNAME - Pretty hostname of the machine the job is running on (as configured in /etc/machine-info).
* MACHINE_LOCATION - Location of the machine the job is running on (as configured in /etc/machine-info).

Every job can be in one of these three `STATE`S, `RUNNING`, `COMPLETED`, or `FAILED`, which are self explanatory.

Workflow:

```bash
$ zebrakow -l
/run/zebrakow
├── 943a43243cd3404fb111784c79e9d954
    └── UNIT -> run-u4321.service
    └── STATE -> COMPLETED
└── b09bb18ee3eb4240be5388782781b148
    └── UNIT -> run-u4412.service
    └── STATE -> RUNNING

2 job(s) listed
└── 1 job(s) running
└── 1 job(s) completed
└── 0 job(s) failed
```

```bash
$ zebrakow -j b09bb18ee3eb4240be5388782781b148 -m

Unit run-u4412.service has JOB_ID b09bb18ee3eb4240be5388782781b148

JOB_ID=b09bb18ee3eb4240be5388782781b148
CMDLINE=cave resolve world -c -Cs -km -Km
TIME=Running since Fri 2018-01-12 21:38:25 IST; 11min ago
UNIT=run-u4412.service
SLICE=zebrakow.slice
STATUS=Starting merge to filesystem...
--
MEMORY=234.7M
TASKS=23
CPU=1.45s
CGROUP=/prio-0.slice/run-u4412.service
IP=0B in, 0B out
LOG_TARGET=journal
--
MACHINE_HOSTNAME=delta
MACHINE_ID=cabbd0ab8b7742b5a135974616f592a1
MACHINE_PRETTY_HOSTNAME=Workstation
MACHINE_LOCATION=London, UK.
```

```bash
$ zebrakow -j b09bb18ee3eb4240be5388782781b148 -f

Unit run-u4412.service has JOB_ID b09bb18ee3eb4240be5388782781b148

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
Jan 11 16:46:52 delta systemd[1]: run-u4412.service: Consumed 12.566s CPU time, received 0B IP traffic, sent 0B IP traffic
```

#### 2. Slices
Each slice is a resource unit to put your job into. Slices are configurable in systemd, and you can ofcourse create as many as you want, and then put one or more jobs inside them, to be able to control how much resources a certain job or a group of jobs get. All resource control options from `systemd.resource-control(5)` apply. A sample slice named `zebrakow.slice` is already shipped with `zebrakow`, and all jobs run in this slice by default.

#### 3. Machines and Remotability
Every job has a machine context, and one machine can initiate jobs on another which will transparently appear in the `zebrakow` listings of that machine. A machine can be any one of these:
* A container runtime which registers with systemd-machined, like `rkt`, `nspawn`, etc.
* A remote host, like `foo.bar.org`, `192.168.1.104`, etc.
* The local machine.

All machines need to be booted with systemd during time of invocation.

`zebrakow` has two options to augment this feature, `-H` and `-M`, which are the same as what systemd's control utilities use. Therefore, the value passed will be the same as what systemctl, journalctl, machinectl, and others accept. If none of these two are specified, it is assumed that `zebrakow` has to operate on the local machine.
* Note: `-H` accepts the `user@remote.host.net:container` notation which the user could take advantage of in `zebrakow` to operate on a container on the remote host.

#### 4. Notifications and Inhibition
`zebrakow` comes with a set of hooks for Paludis that set appropriate status messages for each job at each stage of the build. Thus, it becomes easy to quickly introspect what phase the build is in. It also inhibits all power options and keys as long as a job is running. Thus, only a privileged user can shutdown or reboot the machine during a job's runtime.
The inhibitor lock is released after all jobs are complete. To inspect all inhibitor locks, one can run `systemd-inhibit`.

