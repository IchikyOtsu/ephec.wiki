# Configuration de base du protocole EIGRP avec IPv4

## Objectifs

- **Partie 1** : configuration du routage EIGRP

- **Partie 2** : vérification du routage EIGRP

## Contexte

Au cours de cet exercice, vous allez mettre en œuvre les configurations EIGRP de base, notamment les commandes réseau, les interfaces passives et la désactivation de la récapitulation automatique. Vous vérifierez ensuite votre configuration EIGRP à l'aide de plusieurs commandes d'affichage, puis testerez la connectivité de bout en bout.

## Partie 1

### Étape 1 : Activez le processus de routage EIGRP.
```
en 
conf t
router eigrp 1
```
Le protocole EIGRP (Enhanced Interior Gateway Routing Protocol) utilise un numéro de système autonome (AS) pour identifier une instance unique du processus de routage EIGRP. Cette identification permet à plusieurs processus EIGRP de fonctionner indépendamment sur le même routeur sans interférer les uns avec les autres.

Pour les systèmes autonomes, EIGRP prend en charge les plages de numéros suivantes :

- **Plage de numéros de système autonome 32 bits** : Initialement, EIGRP utilisait une plage de numéros AS 16 bits, allant de 1 à 65535. Cependant, avec les extensions pour prendre en charge une plus grande variété de déploiements et la compatibilité avec BGP, EIGRP a été amélioré pour supporter une plage de numéros AS 32 bits.
- **Plage étendue** : 1 à 4294967295 (1 à \(2^{32} - 1\)).

Lorsque vous configurez EIGRP sur un routeur Cisco avec le numéro de système autonome comme indiqué dans votre commande (`router eigrp 1`), vous spécifiez quel processus EIGRP est utilisé et ce numéro doit correspondre sur tous les routeurs dans le même domaine EIGRP pour qu'ils puissent établir des relations de voisinage et échanger des informations de routage.


### Étape 2 : Annoncez les réseaux connectés directement.

- `show ip route`

#### Adresses du sous-réseau

Les adresses de sous-réseau représentent un ensemble d'adresses IP regroupées dans un bloc logique défini par un masque de sous-réseau. Ces adresses sont utilisées pour segmenter un réseau plus grand en sous-réseaux plus petits pour améliorer la gestion du réseau, la sécurité et l'efficacité du routage. Par exemple, dans votre sortie :

- `172.16.1.0/24` et `172.16.3.0/30` représentent les adresses de sous-réseau. Elles dénotent un ensemble d'adresses IP disponibles pour les hôtes dans ces sous-réseaux spécifiques.
- `192.168.10.4/30` est également une adresse de sous-réseau indiquant un petit bloc d'adresses.

Ces adresses sont marquées par le code "C" (connecté directement) dans la table de routage, indiquant que le routeur a une interface directement connectée à ces sous-réseaux.

#### Adresses de l'interface

Les adresses d'interface sont des adresses IP spécifiques assignées à des interfaces particulières sur les dispositifs de réseau comme les routeurs ou les commutateurs. Ces adresses permettent la communication avec le dispositif sur le réseau. Par exemple, dans votre sortie :

- `172.16.1.1/32` et `172.16.3.1/32` représentent les adresses IP attribuées aux interfaces spécifiques du routeur. Le masque `/32` indique une adresse spécifique, utilisée ici pour identifier une interface unique sur le routeur.
- `192.168.10.5/32` est une autre adresse d'interface indiquant une adresse IP unique assignée à une interface spécifique.

Les adresses marquées par le code "L" (local) dans la table de routage représentent les adresses IP assignées aux interfaces du routeur. Ces adresses sont utilisables pour la gestion du routeur ou comme points de terminaison pour les sessions de gestion réseau.

#### Différence Clé

La différence clé entre les deux types d'adresses est leur utilisation et leur portée :

- **Adresses du sous-réseau** : Utilisées pour définir un ensemble d'adresses IP dans un bloc logique pour le routage et l'organisation du réseau. Elles indiquent la portée et la taille du sous-réseau.
- **Adresses de l'interface** : Référencent des adresses IP spécifiques assignées à des interfaces de dispositifs de réseau. Elles sont utilisées pour la communication directe avec le dispositif.

__Configurez EIGRP de R1__
```
network 172.16.1.0 0.0.0.255
network 172.16.3.0 0.0.0.3
network 192.168.10.4 0.0.0.3
```
### Étape 3 :  Configurez des interfaces passives.
```
passive-interface g0/0
```

### Étape 4 :  Désactivez la récapitulation automatique.
```
no auto-summary
```
La commande `no autosummary` est utilisée dans les configurations de protocoles de routage à vecteur de distance comme RIP et EIGRP sur les routeurs Cisco. Son but est de désactiver la fonctionnalité d'autosummarization (résumé automatique) du protocole de routage.

#### Fonction d'Autosummarization

Par défaut, certains protocoles de routage à vecteur de distance effectuent un résumé automatique aux limites des réseaux de classe (A, B, C). Cela signifie que lorsqu'un routeur envoie des informations de routage entre différentes interfaces, il résume les routes en utilisant l'adresse de réseau de classe la plus élevée commune. Cette fonction peut simplifier la table de routage et réduire la taille des mises à jour de routage, mais elle peut aussi causer des problèmes dans les réseaux modernes qui utilisent largement le CIDR (Classless Inter-Domain Routing) pour une allocation d'adresse IP plus efficace et flexible.

#### Impact de `no autosummary`

Lorsque vous configurez un protocole de routage avec `no autosummary`, vous indiquez au routeur de ne pas effectuer ce résumé automatique aux limites de réseau. Cela permet de maintenir la précision des informations de routage spécifiques au sous-réseau, ce qui est essentiel dans les réseaux qui utilisent des masques de sous-réseau de longueur variable (VLSM). En d'autres termes, cela assure que les mises à jour de routage incluent toutes les routes spécifiques au sous-réseau, plutôt que des résumés de réseau de classe, favorisant ainsi une plus grande précision et flexibilité dans la gestion des routes.

### Étape 5 : Enregistrez les configurations.

`copy running-config startup-config`

## Partie 2

### Étape 1 : Examinez les contiguïtés de voisinage.

**a.** La commande permettant d'afficher les voisins détectés par EIGRP est :

```
show ip eigrp neighbors
```

Cette commande affiche la table des voisins EIGRP, indiquant les routeurs avec lesquels des adjacences EIGRP ont été établies.

**b.** Pour un routeur comme R1, ayant correctement établi des adjacences EIGRP avec deux voisins, le résultat attendu de la commande `show ip eigrp neighbors` devrait ressembler à cela :

```
IP-EIGRP neighbors for process 1
H   Address         Interface   Hold Uptime   SRTT   RTO  Q  Seq
                                          (sec)    (ms)       Cnt Num
0   172.16.3.2      Se0/0/0     14   00:25:05 40     1000 0  28
1   192.168.10.6    Se0/0/1     12   00:13:29 40     1000 0  31
```

### Étape 2 : Affichez les paramètres du protocole de routage EIGRP.

**a.** La commande permettant d'afficher les paramètres et d'autres informations concernant l'état actuel des processus du protocole de routage IPv4 actifs configurés sur le routeur est :

```
show ip eigrp topology
```

Cette commande affiche la table de topologie EIGRP, qui contient les informations sur les itinéraires appris par EIGRP.

**b.** En saisissant la commande `show ip eigrp topology` sur R2, vous pouvez répondre aux questions suivantes :

- **Combien de routeurs partagent des informations de routage avec R2 ?**
  
  Le nombre de routeurs partageant des informations de routage avec R2 peut être déterminé en comptant les entrées uniques dans la table de topologie qui correspondent à des routes actives vers différents sous-réseaux.

- **Où se trouvent ces informations ?**
  
  Ces informations se trouvent dans la sortie de la commande `show ip eigrp topology`, sous les entrées listant les successeurs et éventuellement les successeurs faisables pour chaque route.

- **Quel est le nombre maximum de sauts ?**
  
  Le nombre maximum de sauts pour EIGRP est par défaut de 100, mais il peut être configuré jusqu'à 255. Cette information n'est pas directement visible dans la sortie de la commande `show ip eigrp topology`. Pour le vérifier, utilisez la commande `show ip protocols` où vous pouvez trouver le paramètre "Maximum path: x", où x est le nombre de sauts configuré.

### Étape 3 : Vérifiez la connectivité de bout en bout.

Pour s'assurer que PC1, PC2, et PC3 peuvent communiquer les uns avec les autres via des requêtes ping, exécutez une commande ping de chaque PC vers les autres. Si les pings échouent, il peut être nécessaire de revoir la configuration EIGRP sur les routeurs pour s'assurer que toutes les interfaces nécessaires sont correctement configurées pour participer à EIGRP, que les réseaux sont correctement annoncés, et que les masques de sous-réseau sont cohérents.