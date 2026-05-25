# Mission 1 — Lire ta configuration réseau

```powershell
Adresse IPv4. . . . . . . . . . . . . .: 192.168.0.227(préféré)
Masque de sous-réseau. . . . . . . . . : 255.255.255.0
Passerelle par défaut. . . . . . . . . : 192.168.0.1
Serveurs DNS. . .  . . . . . . . . . . : 205.151.222.250
```

### Est-ce que ton adresse IP est privée ou publique ? Comment tu le sais ?

- Mon adresse IP est publique sur le réseau local de Cybercap. Il est nécessaire pour communiquer avec le routeur et les autres ordinateurs, le cas échéant.

### Sur ton terminal Linux (WSL2) :

- Exécute ip a et ip route

1. ip a

```bash
inet 10.0.2.15/24
```

2. ip route

```bash
default via 10.0.2.2
```
