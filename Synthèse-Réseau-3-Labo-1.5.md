## Packet Tracer : propagation d'une route par défaut avec le protocole EIGRP pour IPv4 et IPv6

### Vérifier les routes IPV4
A priori elle sont correctement configurées, on peut utiliser les commandes : 

```
en
sh ip eigrp neighbors
sh ip route
sh ip route eigrp
sh run
```

### IPv4-Edge 
Route vers internet : `ip route 0.0.0.0 0.0.0.0 0.0.0.0`

#### Propagation de la route  par défaut dans EIGRP 

```
router eigrp 1
redistribute static
```
### Partie 2 : propagation d'une route par défaut avec le protocole EIGRP pour IPv6

IPv6-Edge : 

```
en 
conf t

ipv6 route ::/0 ::

ipv6 router eigrp 1
redistribute static
```

### Verification

Normalement on devrais ping les ipv4 avec les ipv6 et inversement cependant on utilisera pas les enveloppes car dans packet tracer les enveloppes n'aimes pas le passage de IPv6 à IPv4 et inversement.


