In order to intercept an application (i.e.: display what application is trying to open a connection), we need 4 things:

1. Intercept the connection using iptables and redirect it to us.

2. Find the socket inode of the connection (sockfs):

   2.1 Using netlink

   2.2 or using procfs

3. Find the PID of the connection:

   3.1 Using auditd

   3.2 or using Ftrace

   3.3 or using procfs

4. Find the application name and the command line (and (optionally) the directory from where it was executed):

   4.1 Using auditd

   4.2 Using procfs

# 
### 1. Intercept the connection using iptables and redirect it to us.

When a new connection is opened, 5 steps happen in the system (well, many more, but for simplicity sake):
1. An application creates a socket() [0].
2. A socket inode is allocated [5].
3. The connection details are dumped to procfs.
4. The connection travels through iptables.
5. The connection leaves the system.

By using the NFQUEUE iptables target, we can decide from userspace if deny or accept a connection. But when a connection is about to leave the system, we don't know the PID of the process who created it, thus we can't show the user the name of the process who created the connection.

iptables does not provide out of the box the PID of a connection, only the source and destination port/ip and optionally the UID/GID who created it. And that's why we need to find it out using different mechanisms.

sock_alloc() is a kernel function to alloc a socket inode when a new socket is created, and as you can see, there's no PID information added:
```
        inode->i_ino = get_next_ino();
	inode->i_mode = S_IFSOCK | S_IRWXUGO;
	inode->i_uid = current_fsuid();
	inode->i_gid = current_fsgid();
	inode->i_op = &sockfs_inode_ops;
```



On the other hand, the path a new connection follows when it's created by a local process is as follow:

socket() -> ::route decision:: -> <IPTABLES> (RAW chain)OUTPUT -> [conntrack module] -> (MANGLE chain)OUTPUT -> ::reroute if needed:: -> (NAT table)OUTPUT -> (FILTER table)OUTPUT -> (* table)POSTROUTING <IPTABLES>

https://i.stack.imgur.com/YkwUi.png

By using iptables, we can intercept the outgoing connection and redirect it to a [netfilter queue](https://home.regit.org/netfilter-en/using-nfqueue-and-libnetfilter_queue/):

> iptables -t mangle -I OUTPUT -j NFQUEUE -m conntrack --ctstate NEW --queue-num 0

In this case we only redirect NEW connections in the _mangle_ table. That means that we can access and use the information of connections statuses provided by the conntrack kernel module. [1]

nanoseconds prior to this point, a socket has been created by a local process, but it may be too late to get the socket inode (if it's written to disk at all) or the application can bypass that rule by crafting an special packet with an invalid state.

One thing you can play with is, to add a rule to intercept connections in the RAW table:
> iptables -t raw -I OUTPUT -j NFQUEUE --queue-num 0 --queue-bypass

Notice that at this point of the path, we can't know if a connection is new, established or invalid, so every packet is forwarded to opensnitch. That means that the performance may be degraded, using too much CPU. 

But on the other hand, we're intercepting connections faster and earlier than on the MANGLE table, so maybe we can get processes faster and not miss them.
.
**References:**

[0] How Linux creates sockets - https://ops.tips/blog/how-linux-creates-sockets/

[1] https://people.netfilter.org/pablo/docs/login.pdf

[2] https://sock-raw.org/papers/sock_raw

[3] https://ops.tips/blog/how-linux-creates-sockets/

[4] netlink howto https://lwn.net/Articles/208755/

[5] Demystifying the Linux Kernel Socket File Systems (Sockfs) - http://www.voidcn.com/article/p-kxdmdjfh-zd.html