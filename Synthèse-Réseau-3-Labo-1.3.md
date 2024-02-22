### Packet Tracer : Dépannage du protocole EIGRP pour IPv4

#### Table d'adressage

| Appareil | Interface  | Adresse IP      | Masque de sous-réseau | Passerelle par défaut |
|----------|------------|-----------------|-----------------------|-----------------------|
| R1       | G0/0       | 172.31.10.1     | 255.255.255.0         | N/A                   |
|          | S0/0/0     | 172.31.40.225   | 255.255.255.252       | N/A                   |
|          | S0/0/1     | 172.31.40.233   | 255.255.255.252       | N/A                   |
| R2       | G0/0       | 172.31.20.1     | 255.255.255.0         | N/A                   |
|          | S0/0/0     | 172.31.40.226   | 255.255.255.252       | N/A                   |
|          | S0/0/1     | 172.31.40.229   | 255.255.255.252       | N/A                   |
|          | S0/1/0     | 209.165.201.1   | 255.255.255.224       | N/A                   |
| R3       | G0/0       | 172.31.30.1     | 255.255.255.0         | N/A                   |
|          | S0/0/0     | 172.31.40.234   | 255.255.255.252       | N/A                   |
|          | S0/0/1     | 172.31.40.230   | 255.255.255.252       | N/A                   |
| PC1      | Carte réseau | 172.31.10.10   | 255.255.255.0         | 172.31.10.1           |
| PC2      | Carte réseau | 172.31.20.10   | 255.255.255.0         | 172.31.20.1           |
| PC3      | Carte réseau | 172.31.30.10   | 255.255.255.0         | 172.31.30.1           |

#### Scénario

Votre mission est de résoudre les problèmes de voisinage EIGRP, d'utiliser les commandes `show` pour identifier les erreurs de configuration du réseau, de documenter ces erreurs, d'implémenter une solution appropriée, et de vérifier la connectivité de bout en bout.

#### Procédure de dépannage

1. **Utilisez les commandes de test** pour détecter les problèmes de connectivité du réseau. Les commandes utiles incluent `ping` pour tester la connectivité et `show ip eigrp neighbors` pour vérifier l'état du voisinage EIGRP. Documentez les problèmes identifiés.

2. **Utilisez les commandes de vérification** telles que `show ip eigrp neighbors`, `show ip eigrp topology`, et `show ip route` pour déterminer la source du problème. Discutez d'une solution appropriée et documentez-la.

3. **Mettez en œuvre la solution** identifiée et vérifiez si le problème a été résolu en utilisant les commandes de test et de vérification appropriées. Documentez l'état de résolution.

4. **Si le problème persiste**, envisagez de retirer la solution mise en œuvre et revenez à l'étape 2 pour une nouvelle analyse.

5. **Testez la connectivité complète de bout en bout** une fois tous les problèmes résolus pour vous assurer que la communication est rétablie entre tous les appareils du réseau.

#### Exemple de Documentation

| Problème identifié | Solution proposée | État de résolution |
|--------------------|-------------------|---------------------|
| Les voisins EIGRP ne s'établissent pas entre R1 et R2 | Vérifier les configurations EIGRP et les adresses IP sur les interfaces concernées | Résolu |
| Absence de routes EIGRP dans la table de routage de R3 | Assurer que toutes les interfaces nécessaires sont incluses dans la configuration EIGRP | Résolu |
| PC1 ne peut pas pinger PC3 | Confirmer les configurations de passerelle par défaut et les annonces EIGRP | R