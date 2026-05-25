# Mission 2 — Diagnostiquer avec ping, traceroute et nslookup

### - ping -c 4 google.com

```bash
PING google.com (142.250.69.142) 56(84) bytes of data.
64 bytes from tzyula-ab-in-f14.1e100.net (142.250.69.142): icmp_seq=1 ttl=255 time=18.1 ms
64 bytes from tzyula-ab-in-f14.1e100.net (142.250.69.142): icmp_seq=2 ttl=255 time=10.1 ms
64 bytes from tzyula-ab-in-f14.1e100.net (142.250.69.142): icmp_seq=3 ttl=255 time=19.3 ms
64 bytes from tzyula-ab-in-f14.1e100.net (142.250.69.142): icmp_seq=4 ttl=255 time=14.0 ms

--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3094ms
rtt min/avg/max/mdev = 10.140/15.383/19.251/3.606 ms
```

### ping -c 4 8.8.8.8

```bash
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=255 time=14.3 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=255 time=20.1 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=255 time=13.7 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=255 time=10.6 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 10.643/14.681/20.147/3.440 ms
```

### traceroute google.com

```bash
traceroute to google.com (142.250.69.142), 64 hops max
  1   10.0.2.2  0.267ms  0.221ms  0.189ms
  2   *  *  *
  3   *  *  *
  4   *  *  *
  5   *  *  *
  6   *  *  *
  7   *  *  *
  8   *  *  *
  9   *  *  *
 10   *  *  *
 11   *  *  *
 12   *  *  *
 13   *  *  *
 14   * ^C
```

### nslookup google.com

```bash
Server:		127.0.0.53
Address:	127.0.0.53#53

Non-authoritative answer:
Name:	google.com
Address: 142.250.69.110
Name:	google.com
Address: 2607:f8b0:4020:c07::64
Name:	google.com
Address: 2607:f8b0:4020:c07::8a
Name:	google.com
Address: 2607:f8b0:4020:c07::71
Name:	google.com
Address: 2607:f8b0:4020:c07::66
```

### nslookup github.com

```bash
Server:		127.0.0.53
Address:	127.0.0.53#53

Non-authoritative answer:
Name:	github.com
Address: 140.82.113.3
```

# Qu'est-ce que cette commande fait ?

- La commande "ping -c 4 google.com" fait une réponse de ping à google 4 fois avec la extension "-c 4" pour voir si il y a de reponses.

# Qu'est-ce que le résultat t'apprend ?

- Il m'apprends que il ya de conexion et que je peu contacter google

# Quelle est la différence entre ping google.com et ping 8.8.8.8 ?

- Si on ping "google.com" on ping le site directement. Si on ping "8.8.8.8" on ping le DNS de google.
