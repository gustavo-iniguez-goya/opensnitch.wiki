### Known problems

* **OpenSnitch icon doesn't show up on gnome-shell**

On gnome-shell3, the systray icon doesn't show up. Some recommend install gnome-shell-extension-[appindicator,desktop-icons,top-icons], but none of them works (as of today: 23/02/2020, on Debian 10/sid).

If you know how to fix this problem, open a bug indicating the workaround, or send a PR.

* **UI doesn't load/crashes on LinuxMint 19.3 (or others): QSQLITE driver not loaded**

Not solution and not workaround for now.


* **opensnitchd does not start || opensnitchd service do not start**

A common error you may encounter (in the original repo):

> [2019-08-08 11:51:14]  !!!  Error while enabling probe descriptor for opensnitch_exec_probe: write /sys/kernel/debug/tracing/kprobe_events: no such file or directory

This is because opensnitch uses [ftrace](https://www.kernel.org/doc/Documentation/trace/ftrace.txt) to get running processes (pids). 

ftrace mounts a file system called _debugfs_ in /sys/kernel/debugfs, and outputs kernel events to _/sys/kernel/debugfs/tracing/trace_ and _/sys/kernel/debugfs/tracing/trace_pipe_

If for any reason those files can not be opened, opensnitch does not work. 

Some reasons because ftrace is not available:

* debugfs is not mounted. If it's mounted you should see a similar output:
```
  $ mount | grep debugfs
  none on /sys/kernel/debug type debugfs (rw)
  $
```

* log in syslog or journalctl: _Lockdown: opensnitchd: Use of kprobes is restricted; see man kernel_lockdown.7_

Quoting anreiple in issue n.235: 

> Since kernel 4.17 if you have UEFI Secure Boot enabled then kernel does lockdown - using kernel probes, 3rd party kernel modules (even signed), etc is restricted

Starting from version [v1.0.0-rc3](https://github.com/gustavo-iniguez-goya/opensnitch/releases/tag/v1.0.0-rc3), there's an alternative method to workaround this problem.


***


### FAQs


**OpenSnitch displays too many dialogs to allow/deny connections**

Yes, it does. But only the first time it is used. Once you configure which processes/connections you want to allow/deny, you won't notice that it's running. Really.

In the future, maybe we add an option to queue events, and allow/deny them from the GUI applying th default configured action until further interaction from the user.


**Why Qt and not GTK?**

I tried, but for very fast updates it failed bad on my configuration (failed bad = SIGSEGV), moreover I find Qt5 layout system superior and easier to use.


**Why gRPC and not DBUS?**

The UI service is able to use a TCP listener instead of a UNIX socket, that means the UI service itself can be executed on any operating system, while receiving messages from a single local daemon instance or multiple instances from remote computers in the network, therefore DBUS would have made the protocol and logic uselessly GNU/Linux specific.

**Which connections does OpenSnitch intercept?**

We currently (v1.0.0-rc4) only intercept new connections of TCP, UDP and UDPLITE protocols, to/from any port.