## Workflow:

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

```bash
$ zebrakow -H root@foobar.bar.foo cave resolve -1x inetutils
Password:
$ zebrakow -M epsilon cave resolve world -c -Cs -km -Km
$ zebrakow -M epsilon -l
/run/zebrakow
├── f33a43343ccd404fb111784c79e9d954
    └── UNIT -> run-u1200.service
    └── STATE -> FAILED
└── 219bb18ee72349hdsa9k12090aklb148
    └── UNIT -> run-1221.service
    └── STATE -> FAILED

2 job(s) listed
└── 0 job(s) running
└── 0 job(s) completed
└── 2 job(s) failed
$ zebrakow -H root@buildserver.foo:container23 -l
Password:
/run/zebrakow
├── buuc3343ccd404fb1117892qyw231iaa
    └── UNIT -> run-u9837.service
    └── STATE -> RUNNING
└── asd18ee3eb4240bds234has9831b14813
    └── UNIT -> run-u9382.service
    └── STATE -> FAILED

2 job(s) listed
└── 1 job(s) running
└── 0 job(s) completed
└── 1 job(s) failed
```