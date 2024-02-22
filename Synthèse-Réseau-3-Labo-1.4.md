## Packet Tracer : Configuration de base du protocole EIGRP avec IPv6

Dans ce scénario, vous allez configurer et vérifier le fonctionnement du protocole EIGRP pour IPv6 dans un environnement de réseau. Voici les étapes à suivre pour réussir la configuration et la vérification :

### Remarques

Il faut juste config eigrp en ipv6 les adresses sont déjà configurée dans le cas contraire il aurait fallu ajouter : 
```
no ip address
ipv6 address 2001:DB8:CAFE:1::1/64 eui-64
```
### R1
```bash
en
conf t

ipv6 unicast-routing

ipv6 router eigrp 1
eigrp router-id 1.1.1.1
no shutdown
exit

int G0/0
ipv6 enable
ipv6 eigrp 1

int S0/0/0
ipv6 enable
ipv6 eigrp 1

int S0/0/1
ipv6 enable
ipv6 eigrp 1
```

### R2
```bash
en
conf t

ipv6 unicast-routing

ipv6 router eigrp 1
eigrp router-id 2.2.2.2
no shutdown
exit

int G0/0
ipv6 enable
ipv6 eigrp 1

int S0/0/0
ipv6 enable
ipv6 eigrp 1

int S0/0/1
ipv6 enable
ipv6 eigrp 1
```


### R3
```bash
en
conf t

ipv6 unicast-routing

ipv6 router eigrp 1
eigrp router-id 3.3.3.3
no shutdown
exit

int G0/0
ipv6 enable
ipv6 eigrp 1

int S0/0/0
ipv6 enable
ipv6 eigrp 1

int S0/0/1
ipv6 enable
ipv6 eigrp 1
```