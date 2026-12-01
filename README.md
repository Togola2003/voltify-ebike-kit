# VOLTIFY · kit d'électrification de vélo

> Transformer un vélo classique en vélo à assistance électrique avec un module amovible : un galet de friction vient s'appuyer sur la roue.

![Statut](https://img.shields.io/badge/statut-prototype%20en%20essais-E8A33D?style=flat-square)
![Équipe](https://img.shields.io/badge/équipe-binôme-0B1A2E?style=flat-square)
![CAO](https://img.shields.io/badge/CAO-3DEXPERIENCE%20%2F%20CATIA-0B1A2E?style=flat-square&logo=dassaultsystemes&logoColor=22D3EE)
![Embarqué](https://img.shields.io/badge/firmware-ESP32%20C%2FC%2B%2B-0B1A2E?style=flat-square&logo=espressif&logoColor=22D3EE)

![CAO du module VOLTIFY : le galet de friction en appui sur la roue du vélo](assets/voltify-cao-galet-roue.webp)

<sub>Dépôt vitrine : ni code ni plans complets (projet entrepreneurial). Le prototype est en cours d'essais.</sub>

**Fiche détaillée sur mon portfolio :** [togola-portfolio.vercel.app](https://togola-portfolio.vercel.app/fr/projects/voltify)

## En bref

| | |
|---|---|
| Contexte | Projet entrepreneurial en binôme, né d'un Startup Weekend, suivi par l'incubateur EIGSI (statut national étudiant-entrepreneur), depuis 06/2026 |
| Mon rôle | CAO complète, architecture électronique, firmware ESP32, guide d'essais, simulation énergétique |
| Résultat | Étude de marché : 102 réponses. Simulation d'un trajet urbain : 143 W à la roue à 25 km/h, environ 5 Wh/km (résultats de simulation, pas des mesures) |
| Stack | 3DEXPERIENCE/CATIA · ESP32 (C/C++) · contrôleur VESC · moteur brushless · Python |

## Le problème

Électrifier un vélo classique sans le remplacer : un kit modulaire qui se fixe sur le vélo existant, sans changer la roue, et qui respecte la norme des vélos à assistance électrique (EN 15194).

## Ma démarche

1. **Conception mécanique** sous 3DEXPERIENCE/CATIA : collier de fixation, bras articulé, ressort d'appui qui plaque le galet sur le pneu, système de débrayage.
2. **Architecture électronique 36 V** : contrôleur VESC, moteur brushless, ESP32. Architecture validée par un enseignant.
3. **Firmware ESP32** en C/C++ : envoi de la consigne à 50 Hz, coupure progressive de l'assistance à 25 km/h, sécurités.
4. **Simulation Python** d'un trajet urbain pour dimensionner la batterie et le moteur.
5. **Guide d'essais** de 14 pages pour tester le prototype pas à pas.

```mermaid
flowchart LR
    B["Batterie 36 V"] --> V["Contrôleur VESC"]
    V --> M["Moteur brushless"]
    M --> G["Galet de friction"]
    G --> R["Roue du vélo"]
    E["ESP32 · firmware C/C++"] -->|"consigne à 50 Hz"| V
    S["Vitesse du vélo"] --> E
    E -->|"coupure progressive à 25 km/h"| V
```

## Résultats

| Élément | Valeur | Nature |
|---|---|---|
| Étude de marché | 102 réponses | questionnaire |
| Puissance à la roue à 25 km/h | 143 W | simulation Python |
| Consommation sur trajet urbain | environ 5 Wh/km | simulation Python |
| Guide d'essais | 14 pages | document |

<table>
  <tr>
    <td width="50%"><img src="assets/voltify-cao-module.webp" alt="CAO du module VOLTIFY vu de côté"></td>
    <td width="50%"><img src="assets/voltify-cao-collier.webp" alt="CAO du collier de fixation et du bras articulé"></td>
  </tr>
</table>

## Ce qui a résisté et comment je l'ai résolu

| Problème | Solution |
|---|---|
| Nous avions conçu d'abord, puis vérifié la conformité à la norme | Repartir de la norme EN 15194 : elle n'a pas limité la conception, elle l'a orientée (assistance coupée à 25 km/h, sécurités) |
| `[À COMPLÉTER PAR NLT]` | `[À COMPLÉTER PAR NLT]` |

## Ce que j'en retiens

Commencer par les contraintes réglementaires fait gagner du temps : elles fixent le cahier des charges avant la première esquisse.

## Limites et suite

- Le prototype est en cours d'essais : aucune performance mesurée n'est encore publiée.
- Les chiffres de puissance et de consommation viennent d'une simulation ; ils seront comparés aux mesures des essais.

## English summary

VOLTIFY is a removable e-bike conversion kit: a friction roller pressed against the wheel, developed by a two-person student startup (EIGSI incubator, since June 2026).
My part: full CAD in 3DEXPERIENCE/CATIA (clamp, articulated arm, contact spring, disengagement), 36 V electronics (VESC controller, brushless motor, ESP32), ESP32 firmware in C/C++ (50 Hz setpoint, progressive cut-off at 25 km/h, safety checks), a 14-page test guide and a Python simulation of an urban ride.
Simulated results: 143 W at the wheel at 25 km/h, about 5 Wh/km. Market survey: 102 answers.
The prototype is still under test; this showcase repository contains no code or full drawings.
