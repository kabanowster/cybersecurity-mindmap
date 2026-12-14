---
htb:
  - https://academy.hackthebox.com/app/module/158/section/1427
  - https://academy.hackthebox.com/app/module/158/section/1426#enabling-dynamic-port-forwarding-with-ssh
---
#### direct port forwarding
address specific services on `<Target>`
```bash
ssh -L 1234:localhost:3306 -L 8080:localhost:80 ubuntu@<Target>
```
#### dynamic port forwarding
address internal network of the `<PivotHost>`
```bash
ssh -D 9050 ubuntu@<PivotHost>
```
#### reverse forwarding
Pivot host forwards traffic from internal targets, i.e reverse shells
```bash
ssh -R <PivotHost>:8080:0.0.0.0:8000 user@<PivotHost> -vN
```

[[Tunneling]]