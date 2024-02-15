## Comparaison des protocoles de routage RIP et EIGRP dans Packet Tracer

### Objectifs

- **Partie 1**: Prédiction du chemin
- **Partie 2**: Création de la route
- **Partie 3**: Questions de réflexion

### Scénario

PCA et PCB doivent communiquer à travers un réseau qui comprend les routeurs R1, R2, R3, R4, et R5. Les protocoles de routage RIP (Routing Information Protocol version 2) et EIGRP (Enhanced Interior Gateway Routing Protocol) sont utilisés pour déterminer le chemin optimal pour le transfert de données. Ce laboratoire explore comment ces protocoles de routage à vecteur de distance sélectionnent le meilleur chemin.

### Partie 1: Prédiction du chemin

#### Étape 1: Mesures EIGRP

1. **Considérations sur les mesures EIGRP**:
   - EIGRP utilise principalement la bande passante et le délai comme mesures par défaut pour la sélection du chemin.
   - **Prédiction**: Sur la base des mesures de bande passante et de délai, prédire le chemin que les données emprunteront entre PCA et PCB.

#### Étape 2: Mesures RIP

1. **Mesures utilisées par RIP**:
   - RIP utilise le nombre de sauts comme principale mesure pour la sélection du chemin.
   - **Prédiction**: En considérant le nombre de sauts, prédire quel chemin les données emprunteront entre PCA et PCB.

### Partie 2: Création de la route

#### Étape 1: Chemin EIGRP

1. **Examinez le chemin EIGRP**:
   - Sur RA, utilisez la commande `show ip route` pour afficher la table de routage. 
D'après la sortie de la commande `show ip route` sur le routeur RA, voici l'analyse des informations clés concernant la table de routage et la sélection des chemins pour les protocoles EIGRP et RIPv2.

#### Codes de protocole dans la table de routage :

- **C** : Connecté directement
- **D** : EIGRP (Enhanced Interior Gateway Routing Protocol)
- Les autres codes représentent différents types de routes ou protocoles de routage, mais dans ce contexte, nous nous concentrerons sur EIGRP, indiqué par le code "D".

#### Chemins EIGRP :

- Les routes marquées avec le code **D** (EIGRP) incluent plusieurs destinations au sein du réseau 64.0.0.0/8, avec des sous-réseaux spécifiques et des métriques associées.
- Chaque route EIGRP listée montre la destination, la métrique (par exemple, [90/2172416] où 90 est la distance administrative d'EIGRP et 2172416 est la métrique composite basée sur la bande passante, le délai, etc.), l'interface de sortie, et le temps depuis la dernière mise à jour.
- Les métriques montrent la préférence d'EIGRP pour certains chemins par rapport à d'autres, basée sur la bande passante et le délai, principalement.

#### Analyse des chemins :

- **Vers 64.101.0.4/30**, **64.101.0.8/30**, **64.101.0.12/30**, et **64.103.0.0/24** : Ces routes passent toutes par l'interface FastEthernet1/0, avec des métriques indiquant le coût de chaque chemin. Le chemin via 64.101.0.2 est récurrent, indiquant un chemin préféré pour plusieurs destinations.
- **Vers 64.102.0.4/30** et **64.102.0.8/30** : Ces routes utilisent l'interface Serial0/0/0 via 64.102.0.2, montrant une autre voie préférée pour certaines destinations.

#### Implications pour la configuration de RIP :

- Pour forcer RA à préférer les routes RIPv2, vous avez modifié la distance administrative pour RIP à 89. Cela rend les routes apprises par RIP plus préférables que celles apprises par EIGRP (dont la distance administrative est de 90 par défaut).
- La première colonne entre parenthèses ([90/...]) dans chaque entrée de route EIGRP indique la distance administrative, qui est utilisée pour comparer la fiabilité des informations provenant de différents protocoles de routage.

Cette analyse de la table de routage EIGRP sur RA fournit une base pour comprendre comment EIGRP évalue et sélectionne les chemins. Pour la suite, en ajustant la distance administrative de RIP, vous pouvez observer comment RA réévalue les chemins préférés en fonction de ces nouvelles préférences.







#### Étape 2: Chemin RIPv2

1. **Modification de la distance administrative pour RIPv2**:
   - Modifiez la distance administrative pour RIPv2 sur RA pour forcer l'utilisation de RIP sur EIGRP avec les commandes `router rip` et `distance 89`.
   - Après une minute, réexaminez la table de routage pour identifier les codes de protocole et les protocoles représentés.
   - **Configuration de la route**: Identifiez le chemin, le nombre de sauts, et la bande passante minimale pour le chemin de PCA à PCB selon RIP.
   - Notez le premier numéro entre parenthèses dans chaque entrée RIP.

### Partie 3: Questions de réflexion

1. **Mesures ignorées par RIPv2**: Quelles sont-elles et quel impact cela peut-il avoir sur ses performances ?
2. **Mesures ignorées par EIGRP**: Quelles sont-elles et quel impact cela peut-il avoir sur ses performances ?
3. **Préférence personnelle**: Moins de sauts ou une bande passante plus élevée ? Justifiez votre choix.
4. **Adéquation des protocoles de routage**: Un seul protocole de routage est-il adapté à toutes les situations ? Pourquoi ou pourquoi pas ?

