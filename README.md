# Biogaz, un mod pour Eco

**Transformer les déchets de la ville en électricité, en compost et en soufre.**

Biogaz ajoute à [Eco](https://play.eco) une filière de méthanisation complète, inspirée des vraies installations. Elle donne un nouveau rôle au **Recycleur**, fait travailler le **Mécanicien** qui construit les machines, et fournit l'agriculteur en compost.

> **Mod en développement**, pour Eco 0.14.3 (bêta). Il n'est pas encore disponible au téléchargement. Toutes les valeurs citées ici sont provisoires : l'équilibrage se fera à la fin.

## Comment ça marche

```mermaid
flowchart TD
    D["Déchets organiques<br/>Food Scrap, Bio Residue, Spoiled Food"] --> R["Biomass Recycler"]
    R -->|Biomasse| S["Silo d'ensilage"]
    R -->|Biomasse| M["Méthaniseur"]
    S -->|Biomasse Fermentée| M
    W["Eaux usées domestiques"] -.->|facultatif| M
    M -->|Biogaz Brut| B["Réservoir à Biogaz"]
    M --> C["Compost"]
    M -.-> E["Eau traitée"]
    B --> P["Épurateur"]
    P --> U["Soufre"]
    P -->|CH4| T["Station de Remplissage"]
    T -->|Bouteilles de CH4| G["Générateurs du jeu"]
    G --> L["Électricité"]
```

1. Le **Biomass Recycler** broie les déchets organiques en Biomasse.
2. La Biomasse va directement au Méthaniseur, ou passe d'abord par le **Silo d'ensilage**, où elle fermente et donnera plus de gaz.
3. Le **Méthaniseur** la transforme en Biogaz Brut et en Compost.
4. Le **Réservoir à Biogaz** garde le gaz en attente.
5. L'**Épurateur** en tire du méthane (CH4) et récupère du soufre.
6. La **Station de Remplissage** met le CH4 en bouteilles, à brûler dans les générateurs du jeu, à transporter ou à vendre.

## Les machines

| Machine | Rôle | À savoir |
|---|---|---|
| **Biomass Recycler** | Déchets → Biomasse | Recettes de niveau Recycling 3 |
| **Silo d'ensilage** | Biomasse → Biomasse Fermentée | La Biomasse Fermentée donne 50 % de gaz en plus |
| **Méthaniseur** | Biomasse → Biogaz Brut + Compost | La machine centrale, 10 × 5 × 10 blocs |
| **Réservoir à Biogaz** | Stocke le Biogaz Brut | 14 400 L, à placer entre le Méthaniseur et l'Épurateur |
| **Épurateur** | Biogaz Brut → CH4 + soufre | Consomme des Carbon Filters du jeu |
| **Station de Remplissage** | CH4 ⇄ bouteilles | Peut aussi vider les bouteilles dans un réservoir |

## Le Méthaniseur, une machine à surveiller

Il ne suffit pas d'appuyer sur un bouton.

- **Démarrage progressif.** Les bactéries mettent 15 minutes à atteindre leur pleine activité. Au début, elles consomment plus et ne donnent pas encore de gaz.
- **Pression.** Le gaz gonfle une bâche étanche. Si personne ne l'utilise, la pression monte.
- **Torchère.** Quand la bâche est pleine, une torchère brûle le surplus. Son brûleur s'use et doit être remplacé.
- **Accident.** Sans brûleur en état, les gyrophares s'allument, puis la bâche se déchire : le gaz est perdu et la machine s'arrête jusqu'à la réparation.
- **Entretien.** L'agitateur et le graissage s'usent, comme les pièces des autres machines du jeu.
- **Trémie à vis sans fin.** Elle alimente la cuve. Le Méthaniseur peut aussi se servir dans les coffres liés.

## Un vrai choix écologique

- **CO2, mais pas de pluies acides.** Le Méthaniseur émet du CO2. Il suit le système de pollution d'Eco 0.14.3, qui sépare les deux effets.
- **Un carburant plus propre.** Un générateur émet deux fois moins de CO2 avec une Bouteille de CH4 qu'avec un carburant standard du jeu.
- **Les fuites coûtent cher.** Relâcher le biogaz dans l'air pollue environ dix fois plus que le brûler à la torchère.
- **Des déchets suivis jusqu'au bout.** La Biomasse pourrit si on la laisse traîner, et chaque bouteille brûlée laisse un déchet à trier.

## Qui fait quoi dans la ville

| Métier | Son rôle |
|---|---|
| **Recycleur** | Produit la Biomasse et prend la responsabilité du Méthaniseur et de l'Épurateur (Recycling 3) |
| **Mécanicien** | Fabrique les machines et les bouteilles (Mechanics 4 pour la plupart) |
| **Tailleur** | Fabrique la bâche du Méthaniseur |
| **Agriculteur** | Utilise le Compost dans ses engrais |

## Où en est le projet

| Élément | Fonctionnement | Modèle 3D |
|---|---|---|
| Biomass Recycler | Programmé | Vu en jeu (modèle d'Eco) |
| Méthaniseur | Programmé | Vu en jeu, avec flamme et gyrophares ; trémie à vérifier |
| Épurateur | Programmé | Vu en jeu (modèle d'Eco) |
| Réservoir à Biogaz | Programmé | Nouvelle cuve couchée, à vérifier en jeu |
| Silo d'ensilage | Première version programmée, va évoluer | À faire |
| Station de Remplissage | Programmée | À faire |
| Bouteilles dans les générateurs | Programmé | Sans objet |

« Programmé » veut dire que le code est écrit et que le serveur démarre avec. La filière n'a pas encore été testée en jeu de bout en bout.

## La suite

**Prochaines étapes**
- Tester toute la filière en jeu.
- Terminer les modèles 3D et dessiner les icônes.
- Équilibrer les recettes, les débits et la pollution.

**Le futur silo**

Le silo deviendra une grande case en béton, comme sur les vrais sites de méthanisation. Une fois pleine, une bâche viendra la recouvrir et tout le lot fermentera d'un coup. Il faudra donc au moins deux silos pour produire sans interruption.

**Idées à l'étude**
- Du bio-GNL (méthane liquéfié) transporté en barils.
- Des cultures agricoles comme matière première, en plus des déchets.
- Du digestat liquide à épandre comme engrais.
- Un chauffage de la cuve, alimenté par une partie du biogaz.

---

*Biogaz est un projet de mod indépendant, sans lien officiel avec Strange Loop Games, le studio qui développe Eco.*
