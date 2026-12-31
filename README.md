# NDOX BI

**Alerte inondation et paludisme, en wolof**

[**Essayer la démo**](https://fils-kris.github.io/ndox-bi-demo/) · [Portfolio](https://portfolio-kris-memiaghe.onrender.com)

![NDOX BI](screenshots/ndox.webp)

| Appel vocal | Mobile |
| --- | --- |
| ![Appel vocal](screenshots/ndox-2.webp) | <img src="screenshots/ndox-mobile.webp" alt="Mobile" width="220"> |

## Le besoin

Après la pluie, l'eau qui stagne attire les moustiques. Les mairies et les habitants ont besoin de savoir où agir, et avant quel jour.

## Fonctionnalités

- Carte des points à risque
- Évolution sur dix jours, avec un cerne par jour d'eau stagnante
- Simulateur d'appel vocal en wolof
- Comparaison avec et sans le dispositif

## Contexte

Projet d'équipe, réalisé lors du hackathon UNIPRO Tech Club 2026.

## Architecture du projet complet

```mermaid
flowchart LR
  C[Capteur ESP32] --> A[API FastAPI]
  A --> U[Écran mairie React]
  A --> B[Borne vocale en wolof]
```

**Technologies :** React, TypeScript, Leaflet, Python, FastAPI, ESP32.

## Ce que contient ce dépôt

La version de démonstration de l'interface, déjà compilée. Faites avancer les jours, puis ouvrez « Téléphone » et appuyez sur 1 pour entendre l'alerte. Les mesures sont simulées.

Le code source et le serveur ne sont pas publiés ici. Ce dépôt ne contient ni base de données, ni clé, ni donnée d'utilisateur.

## Lancer en local

Avec Node.js installé :

```bash
git clone https://github.com/Fils-kris/ndox-bi-demo.git
cd ndox-bi-demo
npx serve .
```

## Droits

Contenu présenté à titre de démonstration. Tous droits réservés à ses auteurs.
