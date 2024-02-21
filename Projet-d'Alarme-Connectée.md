

# Projet d'Alarme Connectée

## Introduction

Ce projet vise à développer une alarme connectée capable de détecter des mouvements à distance et d'alerter l'utilisateur en conséquence. 

## Composants Disponibles

- **Bouton poussoir**
- **Écran LCD 2x16**
- **Leds** (rouge, orange, verte)
- **Moteur DC**
- **Servomoteur**
- **Sonde de température analogique LM35**
- **Capteur de distance à ultra-sons HC-SR04**
- **Capteur de distance IR**
- **Afficheur 7 segments**
- **Potentiomètre**
- **Clavier matriciel**
- **Joystick**
- **Accéléromètre**
- **Buzzer**
- **Sonde de température et d’humidité DHT11**
- **Capteur de mouvement PIR (Passive Infrared Sensor)**

## Fonctionnement de l'Alarme

L'alarme utilise principalement le **capteur de mouvement PIR** pour détecter la présence et le mouvement dans son champ de vision. À la détection d'un mouvement :

- Une **LED** s'illumine pour signaler l'activation de l'alarme.
- La **distance du mouvement** est calculée, à l'aide du capteur de mouvement PIR, et affichée sur des **afficheurs 7 segments**.
- La particularité de cette alarme réside dans sa capacité à ajuster l'intensité sonore de l'alerte en fonction de la proximité du mouvement détecté. Plus l'objet est proche, plus le son produit par le **mini haut-parleur** est fort.
- Il y aurait un compte à rebours également affiché au démarrage de l'alarme sur un afficheur et grâce à la led d'activation afin de laisser le temps au propriétaire de désactiver l'alarme.
- une app web pour activer et désactiver l'alarme.

## Horaire

Les dates importantes durant le Q2 pour le projet :
- 11 février : tous être inscrit dans un groupe
- 21 février : faire présentation de 5 mins du projet
- 18 mars : faire présentation avancement du projet durant mois de mars avec rapport de 2-3 pages (idéalement composé de ceci :
  - Objectifs du projet basés sur l’idée du groupe
  - Répartition du travail au sein du groupe
  - Schéma électronique finalisé et définitif de la carte dans Eagle
  - Etat d’avancement général
  - Etat d’avancement de la simulation (si applicable)
  - Etat d’avancement de la programmation

- Dernière semaine de cours de Mai : présentation oral final devant jury/prof
