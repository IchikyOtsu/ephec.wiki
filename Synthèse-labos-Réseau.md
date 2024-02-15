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
   - Sur RA, utilisez la commande `show ip route` pour afficher la table de routage. Notez les codes de protocole et leurs significations.
   - **Configuration de la route**: Déterminez le chemin que les données empruntent entre PCA et PCB, le nombre de sauts, et la bande passante minimale sur ce chemin.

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

