### Packet Tracer : Configuration de base du protocole EIGRP avec IPv6

Dans ce scénario, vous allez configurer et vérifier le fonctionnement du protocole EIGRP pour IPv6 dans un environnement de réseau. Voici les étapes à suivre pour réussir la configuration et la vérification :

#### Partie 1 : Configuration du routage EIGRP pour IPv6

##### Étape 1 : Activez le routage IPv6 sur chaque routeur.

Pour activer le routage IPv6, vous devez entrer dans le mode de configuration globale sur chaque routeur et exécuter la commande :
```
ipv6 unicast-routing
```
Cette commande active le routage IPv6 sur le routeur, permettant le traitement et le routage des paquets IPv6.

##### Étape 2 : Activez le routage EIGRP pour IPv6 sur chaque routeur.

Pour activer EIGRP pour IPv6, vous devez spécifier un numéro de système autonome (AS) et activer EIGRP sur les interfaces concernées. Contrairement à IPv4, EIGRP pour IPv6 est configuré directement sur les interfaces.

1. Entrez dans le mode de configuration de l'interface.
2. Appliquez la commande suivante sur toutes les interfaces concernées :
   ```
   ipv6 eigrp 1
   ```

##### Étape 3 : Attribuez un ID de routeur à chaque routeur.

Avant que le processus EIGRP pour IPv6 ne puisse démarrer, un ID de routeur EIGRP doit être configuré. Cet ID est un adresse IPv4 formatée.

- Sur R1 :
  ```
  ipv6 router eigrp 1
  eigrp router-id 1.1.1.1
  ```
- Sur R2 :
  ```
  ipv6 router eigrp 1
  eigrp router-id 2.2.2.2
  ```
- Sur R3 :
  ```
  ipv6 router eigrp 1
  eigrp router-id 3.3.3.3
  ```

##### Étape 4 : Configurez le protocole EIGRP pour IPv6 sur chaque interface.

Assurez-vous que le routage EIGRP est activé sur toutes les interfaces nécessaires en utilisant la commande `ipv6 eigrp 1` dans le mode de configuration de l'interface, comme indiqué à l'étape 2.

#### Partie 2 : Vérification du routage EIGRP pour IPv6

##### Étape 1 : Examinez les contiguïtés de voisinage.

Pour vérifier la contiguïté de voisinage EIGRP pour IPv6, utilisez la commande suivante sur chaque routeur :
```
show ipv6 eigrp neighbors
```
Cette commande affiche la table des voisins EIGRP, y compris les adresses link-local des voisins.

##### Étape 2 : Examinez la table de routage IPv6 EIGRP.

Pour voir les routes apprises via EIGRP pour IPv6, utilisez :
```
show ipv6 route eigrp
```
Les routes EIGRP sont marquées par un "D" dans la table de routage.

##### Étape 3 : Vérifiez les paramètres et l'état actuel des processus du protocole de routage IPv6 actif.

Pour inspecter les protocoles IPv6 actifs et leurs paramètres, y compris EIGRP, utilisez :
```
show ipv6 protocols
```

##### Étape 4 : Vérifiez la connectivité de bout en bout.

Effectuez des tests de ping entre les PC pour confirmer la connectivité de bout en bout à travers le réseau. Si les pings échouent, revoyez les configurations pour identifier et corriger les problèmes.