---
tags:
  - linux
htb:
  - https://academy.hackthebox.com/app/module/147/section/1657#abusing-keytab-ccache
---
Files storing currently valid [[KeyTab]] tickets.

Location of the files is usually stored in env var: `KRB5CCNAME`
By default it is `/tmp/krb5cc_*`

To use ccache file -> copy file and assign new target to env var.

Can be converted to `.kirbi` file and vice-versa, using [[Impacket-ticketConverter]]