---
tags:
  - tool
  - linux
  - python
htb:
  - https://academy.hackthebox.com/app/module/158/section/1432#ssh-pivoting-with-sshuttle
www: https://github.com/sshuttle/sshuttle
---
Automaticaly creates `iptables` rules to route traffic through pivot host, without the need for `proxychains`.

>To use sshuttle, we specify the option `-r` to connect to the remote machine with a username and password. Then we need to include the network or IP we want to route through the pivot host, in our case, is the network 172.16.5.0/23.
```bash
sudo sshuttle -r ubuntu@<PivotHost> <TargetCIDR>/23 -v
```

[[SSH Tunneling]]