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

Every job can be in one of these three states, `RUNNING`, `COMPLETED`, or `FAILED`, held by the `STATE` key on listing, which are self explanatory.

#### 2. Slices
Each slice is a resource unit to put your job into. Slices are configurable in systemd, and you can ofcourse create as many as you want, and then put one or more jobs inside them, to be able to control how much resources a certain job or a group of jobs get. All resource control options from `systemd.resource-control(5)` apply. A sample slice named `zebrakow.slice` is already shipped with `zebrakow`, and all jobs run in this slice by default.

#### 3. Profiles
Job Profiles are much like slices except that they carry execution properties that apply to a specific job, directly exposing some of the directives in `systemd.service(5)`, `systemd.resource-control(5)`, and `systemd.exec(5)` for resource control to sandboxing and much more. Again, one can create as many generic profiles and then invoke the job by specifying it in the `-P` argument. A default profile `zebrakow.profile` is shipped and used by default with `zebrakow` and contains tested settings.

#### 4. Machines and Remotability
Every job has a machine context, and one machine can initiate jobs on another which will transparently appear in the `zebrakow` listings of that machine. A machine can be any one of these:
* A container runtime which registers with systemd-machined, like `rkt`, `nspawn`, etc.
* A remote host, like `foo.bar.org`, `192.168.1.104`, etc.
* The local machine.

All machines need to be booted with systemd during time of invocation.

`zebrakow` has two options to augment this feature, `-H` and `-M`, which are the same as what systemd's control utilities use. Therefore, the value passed will be the same as what systemctl, journalctl, machinectl, and others accept. If none of these two are specified, it is assumed that `zebrakow` has to operate on the local machine.
* Note: `-H` accepts the `user@remote.host.net:container` notation which the user could take advantage of in `zebrakow` to operate on a container on the remote host.

#### 5. Notifications and Inhibition
`zebrakow` comes with a set of hooks for Paludis that set appropriate status messages for each job at each stage of the build. Thus, it becomes easy to quickly introspect what phase the build is in. It also inhibits all power options and keys as long as a job is running in the merge phase. Thus, only a privileged user can shutdown or reboot the machine during a job's merge phase.
The inhibitor lock is released after all merge phases in jobs are complete. To inspect all inhibitor locks, one can run `systemd-inhibit`.

