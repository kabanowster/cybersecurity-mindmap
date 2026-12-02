---
tags:
  - linux
htb:
  - https://academy.hackthebox.com/app/module/147/section/1657#finding-kerberos-tickets-in-linux
---
Files storing secrets used to get [[Kerberos]] tickets on Linux machines that joined AD.

Tools used to identify if current machine is in AD:
[[realm]], [[sssd]], [[winbind]]

Managing tickets:
[[kinit]] - get/import TGT to current session (stores in [[ccache]])
[[klist]] - read active TGT (from [[ccache]])