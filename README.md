# 16-IR-SENSOR

Carte capteur infrarouge à **16 capteurs TCRT5000** multiplexés via un **CD74HC4067** (multiplexeur analogique 16 vers 1), conçue avec **KiCad**.

## Aperçu

### Face capteurs (dessus)

![Face avant de la carte 16-IR-SENSOR](16-IR-SENSOR-1.png)

### Face composants (dessous)

![Face arrière de la carte 16-IR-SENSOR](16-IR-SENSOR.png)

## Présentation du projet

La carte 16-IR-SENSOR est un module de détection infrarouge à 16 canaux, pensé pour un montage en arc / périphérie (forme en U de la carte). Elle permet de lire 16 capteurs TCRT5000 avec seulement quelques broches de commande grâce au multiplexeur CD74HC4067.

### Caractéristiques

- **16 capteurs TCRT5000** (référencés `U1` à `U16`) répartis sur les trois branches de la carte
- **Multiplexeur CD74HC4067M** (`U17`, boîtier SOIC-24W) pour sélectionner les 16 voies
- **Connecteur 1×8 broches** (pas de 2,54 mm, `J1`) pour l'alimentation et les signaux
- **Alimentation** : +3V3 / GND, condensateur de découplage 0,1 µF
- **Résistances CMS 0402** : 10 kΩ (polarisation / entrée de sélection) et 220 Ω (limitation des LED IR)
- **2 couches** (F.Cu / B.Cu), épaisseur 1,6 mm
- **Trous de fixation M2** (2,2 mm) pour l'assemblage
- **58 empreintes** au total

### Principe de fonctionnement

Chaque capteur TCRT5000 contient une LED infrarouge et un phototransistor. Les sorties des 16 capteurs sont reliées aux entrées du CD74HC4067, qui transmet la voie sélectionnée (via les broches d'adressage S0–S3) vers la sortie commune du connecteur `J1`. Cela réduit le nombre de broches nécessaires côté microcontrôleur : 4 broches d'adressage + 1 sortie analogique suffisent pour lire les 16 capteurs.

## Contenu du dépôt

```
16-IR-SENSOR.zip              Projet KiCad complet (à décompresser)
16-IR-SENSOR.png              Rendu 3D - face arrière (composants)
16-IR-SENSOR-1.png            Rendu 3D - face avant (capteurs)
README.md                     Ce fichier
```

### Fichiers du projet KiCad (dans `16-IR-SENSOR.zip`)

| Fichier | Description |
|---|---|
| `16-IR-SENSOR.kicad_pro` | Fichier de projet KiCad |
| `16-IR-SENSOR.kicad_sch` | Schéma principal (connecteur, alimentation, feuilles hiérarchiques) |
| `capteur.kicad_sch` | Feuille du capteur TCRT5000 |
| `ModuleCD74HC.kicad_sch` | Feuille du module multiplexeur CD74HC4067 |
| `16-IR-SENSOR.kicad_pcb` | Carte PCB (routage, empreintes, contour) |
| `16-IR-SENSOR.kicad_prl` | Préférences locales KiCad |

## Ouvrir le projet

1. Décompresser `16-IR-SENSOR.zip`
2. Lancer **KiCad** (version 7 ou plus récente recommandée)
3. Ouvrir le fichier `16-IR-SENSOR.kicad_pro`
4. Explorer :
   - l'**éditeur de schéma** pour le circuit (feuilles hiérarchiques `capteur` et `ModuleCD74HC`)
   - l'**éditeur de PCB** pour le routage et le rendu 3D (`Alt+3`)

