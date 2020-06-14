### Known problems

**GUI crash/exception/does not show up**

If you have installed it by double clicking on the pkgs, using a graphical installer, try to install it from command line:

> $ sudo dpkg -i `*opensnitch*deb`; sudo apt -f install

See [issue #25](https://github.com/gustavo-iniguez-goya/opensnitch/issues/25) and [issue #16](https://github.com/gustavo-iniguez-goya/opensnitch/issues/16) for additional information.

--

Check that you don't have a previous installation of opensnitch GUI in _/usr/lib/python3*/*/opensnitch/_ or _/usr/local/lib/python3*/*/opensnitch/_

If you have a previous installation remove it, and install the GUI again (you may have an installation of the original repo). 

If it doesn't work, report it describing the steps to reproduce it, and the exception or log. For example:
```
Traceback (most recent call last):
  File "/usr/lib/python3.8/site-packages/opensnitch/dialogs/prompt.py", line 362, in _on_apply_clicked
    self._rule.name = slugify("%s %s %s" % (self._rule.action, self._rule.operator.type, self._rule.operator.data))
  File "/usr/lib/python3.8/site-packages/slugify.py", line 24, in slugify
    unicode(
NameError: name 'unicode' is not defined
```

--

For ArchLinux/Manjaro users this worked:
> installed was from AUR python-unicode-slugify-git r43.b696c37-1

> removed it and installed python-unicode-slugify 0.1.3-1.

--

**OpenSnitch icon doesn't show up on gnome-shell**

On gnome-shell3, the systray icon doesn't show up. Some recommend installing gnome-shell-extension-[appindicator,desktop-icons,top-icons], but none of them works (as of today: 23/02/2020, on Debian 10/sid).

If you know how to fix this problem, open a bug indicating the workaround, or send a PR.

--

**opensnitchd does not start || opensnitchd service do not start**

A common error you may encounter (in the original repo):

> [2019-08-08 11:51:14]  !!!  Error while enabling probe descriptor for opensnitch_exec_probe: write /sys/kernel/debug/tracing/kprobe_events: no such file or directory

This is because opensnitch uses [ftrace](https://www.kernel.org/doc/Documentation/trace/ftrace.txt) to get running processes (pids). 

`ftrace` mounts a file system called _debugfs_ in /sys/kernel/debugfs, and outputs kernel events to _/sys/kernel/debugfs/tracing/trace_ and _/sys/kernel/debugfs/tracing/trace_pipe_

If for some reason those files can not be opened, opensnitch will not work. 

Some reasons because `ftrace` is not available:

* debugfs is not mounted. If it's mounted you should see a similar output:
```
  $ mount | grep debugfs
  none on /sys/kernel/debug type debugfs (rw)
  $
```

* log in syslog or journalctl: _Lockdown: opensnitchd: Use of kprobes is restricted; see man kernel_lockdown.7_

Quoting `anreiple` in issue n.235: 

> Since kernel 4.17 if you have UEFI Secure Boot enabled then kernel does lockdown - using kernel probes, 3rd party kernel modules (even signed), etc is restricted

Starting from version [v1.0.0-rc3](https://github.com/gustavo-iniguez-goya/opensnitch/releases/tag/v1.0.0-rc3), there's an alternative method to workaround this problem.

**Another possible error:**
> [2020-06-13 17:07:34]  !!!  Error while creating queue #0: Error binding to queue: operation not permitted.

Fixed in 1.0.0rc10. If you still see this error open a new issue and [provide the following information](https://github.com/gustavo-iniguez-goya/opensnitch/issues/18#issuecomment-643661484)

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

We currently (v1.0.0-rc4) only intercept new connections (iptables/conntrack state NEW) of TCP, UDP and UDPLITE protocols, to/from any port.

**What means "intercept unknown connections" configuration option**

When a process established a new connection, we first receive the connection information. Then, we try to get who created the connection.

Sometimes we fail to discover the PID of the process, or the path of the PID, thus in these cases if you check this option, a pop-up will be appear to allow or deny an "unknown connection".

**What's the behaviour of daemon's default action "deny"**

The daemon option "default_action" "deny" will block ALL traffic (as of version 1.0.0rc10) that is not answered or configured by the user. If an outgoing connection timeouts while waiting for user action, then it'll apply the default action.

But not only that, because as we don't intercept ICMP, IGMP or SCTP (among others), they'll also be blocked. We'll add an option to configure this behaviour in the near future.