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


