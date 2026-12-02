---
tags:
  - tool
  - windows
www: https://github.com/ghostpack/rubeus
htb:
  - https://academy.hackthebox.com/app/module/147/section/1639#rubeus-export-tickets
  - https://academy.hackthebox.com/app/module/147/section/1639#rubeus-pass-the-key-aka-overpass-the-hash
---
Dump hashes, ask for TGT. Does not require root (i.e. dumps current user instead all).

`dump` dump hashes and tickets
`asktgt` ask for tgt ticket
`ptt` import ticket to the current session

[[Kerberos]]