# Document de cadrage — TacticalViz

**Université Claude Bernard Lyon 1**  
Master 2 — UE Visualisation interactive de données  
Année universitaire 2026–2027

**Membres du groupe**

- BATTAL Mohammed Othmane
- MAHAMOUD GUEDI Idil
- BAH Mamadou Sotho

**Technologies :** Python, HTML, CSS, JavaScript, D3.js v7 et GitHub Pages.

## 1. Problème abordé et besoin identifié

Les statistiques de football destinées au grand public se limitent souvent à des indicateurs agrégés, tels que la possession, le nombre de tirs ou le pourcentage de passes réussies. Elles renseignent peu sur la localisation des actions, la construction des occasions et l’évolution du rapport de force au cours d’un match. Certaines plateformes professionnelles proposent des analyses plus détaillées, mais leur complexité ou la séparation des dimensions spatiale et temporelle peut rendre leur exploration difficile. TacticalViz propose une visualisation interactive dans le navigateur, fondée sur le principe *Overview + Detail*, qui relie la chronologie des buts attendus (*Expected Goals*, xG) à l’exploration spatiale des tirs, des séquences qui les précèdent et des zones d’activité. Notre problématique est la suivante : **comment pourrait-on permettre à des amateurs de tactique et à des journalistes sportifs de comprendre l’enchaînement spatial et temporel des occasions clés d’un match au-delà des statistiques agrégées ?**

## 2. Public cible et tâches supportées

Le public principal est constitué d’amateurs de tactique et de journalistes sportifs. Les analystes vidéo amateurs et les étudiants en sciences du sport constituent un public secondaire.

1. **Comparer la qualité et la localisation des occasions.** Identifier les différences de volume, de qualité et de localisation des tirs entre deux équipes sur une période sélectionnée, à l’aide de la carte des tirs et de la courbe des xG cumulés.
2. **Reconstituer la construction d’une action clé.** Sélectionner un tir sur le terrain ou un marqueur de but sur la chronologie pour explorer les passes et conduites précédentes ainsi que, lorsque les données le permettent, les positions des joueurs observés à l’instant du tir.
3. **Explorer l’activité et la progression spatiales.** Repérer les zones d’activité d’un joueur ou d’une équipe, les passes progressives et les zones d’influence géométrique des joueurs observés à un instant donné.

Ces trois tâches sont complémentaires : elles articulent la qualité des occasions, la progression du ballon et l’organisation spatiale, tout en limitant le nombre de représentations proposées à l’utilisateur.

## 3. Sources de données choisies

### 3.1. Nature et intérêt des données

Le projet exploite les données ouvertes de [StatsBomb Open Data (Hudl)](https://github.com/hudl/open-data). Les données sont extraites et préparées avec Python, `statsbombpy` et Pandas, puis exportées en fichiers JSON de moins de 1 Mo par match. D3.js charge directement ces fichiers dans le navigateur.

| Source | Intérêt | Limites |
| --- | --- | --- |
| StatsBomb Events | Coordonnées de départ et d’arrivée sur un terrain de 120 × 80 unités, horodatage, joueurs, équipes, possessions, résultats et xG des tirs. | Données événementielles, sans suivi continu des joueurs. |
| StatsBomb Lineups | Informations sur les équipes et les joueurs permettant d’enrichir les événements et les filtres. | Absence de positions instantanées. |
| StatsBomb 360 | Positions des joueurs observés lors de certains événements, utiles pour l’analyse de leur répartition spatiale. | Disponibilité variable selon les matchs et couverture spatiale partielle. |
| Instantanés associés aux tirs (*shot freeze-frames*) | Positions observées au moment d’un tir, utilisables notamment lorsque les données 360 sont absentes. | Observation limitée à un instant et aux joueurs enregistrés. |

### 3.2. Matchs sélectionnés

| Match | Intérêt pour le projet |
| --- | --- |
| Liverpool 2–0 Tottenham Hotspur — Finale de la Ligue des champions 2019 | Reprendre les données de la visualisation Tableau étudiée et améliorer ses encodages. Les données 360 sont absentes, mais des instantanés associés aux tirs sont disponibles. |
| Argentine 3–3 France (4–2 aux tirs au but) — Finale de la Coupe du monde 2022 | Étudier les retournements du match, les prolongations et les positions observées à l’aide des données StatsBomb 360. |

### 3.3. Préparation, fusion et limites

Les événements et les instantanés 360 sont associés par identifiant d’événement et enrichis avec les informations de composition. Les données dérivées comprennent les xG cumulés, les séquences précédant les tirs, les passes progressives, les contours de densité et les cellules de Voronoï.

La séance de tirs au but (période 5) est exclue de l’analyse des xG du match. La chronologie utilise un axe continu recalé selon les périodes pour représenter le temps additionnel et les prolongations sans chevauchement. Dans les exports actuels, les fins de périodes sont estimées à partir des événements disponibles.

En l’absence de données 360, les instantanés de tirs constituent une solution de repli. La carte des tirs, la chronologie, les cartes de chaleur et les passes progressives restent utilisables. Une erreur de chargement est signalée et les éventuelles données de démonstration sont identifiées comme simulées.

Les diagrammes de Voronoï représentent une proximité géométrique entre les joueurs observés, et non une probabilité de contrôle du terrain. Les cartes de chaleur représentent la densité des événements, et non la présence continue des joueurs. Leur échelle est relative à la sélection courante, ce qui limite la comparaison directe des intensités entre deux sélections. Les séquences d’actions peuvent présenter des discontinuités lorsque des déplacements intermédiaires ne sont pas documentés.

StatsBomb est cité comme source. L’intégration du logo officiel reste prévue avant la publication définitive.

## 4. Travaux connexes et inspirations

Trois analyses critiques individuelles réalisées au sein du groupe orientent les choix de conception de TacticalViz.

### 4.1. Xg 2019 Champions League Final — Shaun McNamee

[Consulter la visualisation sur Tableau Public](https://public.tableau.com/app/profile/shaun.mcnamee/viz/Xg2019ChampionsLeagueFinal/Sheet3)

**Points forts.** Les deux terrains orientés dans le même sens facilitent la comparaison des tirs. Les filtres et les infobulles permettent une exploration par joueur et par type d’événement.

**Limites.** La taille des symboles traduit mal les différences de xG. Le contraste de Tottenham est faible, les résultats des tirs sont peu différenciés et le filtre des joueurs contient des valeurs manquantes ou étrangères au match. Les infobulles et les informations de contexte sont incomplets.

**Apports à TacticalViz.** Nous utilisons une échelle racine carrée afin que la surface des cercles soit proportionnelle aux xG. Le remplissage distingue les résultats des tirs et le contour identifie les équipes. Des filtres limités au match, des infobulles détaillées et des légendes explicites facilitent la lecture. La lisibilité des contours des tirs à faible xG fera l’objet de tests d’utilisabilité.

### 4.2. SoccerStories — Charles Perin, Romain Vuillemot et Jean-Daniel Fekete (2013)

[Consulter le projet SoccerStories](http://charlesperin.net/publications/soccerstories)

**Points forts.** Le découpage du match en phases et l’approche *Overview + Detail* relient la chronologie aux séquences spatiales. Le filtrage et les représentations adaptées aux actions évitent l’accumulation de passes sur le terrain.

**Limites.** La matrice d’adjacence, le hiveplot et le nuage de mots demandent un effort d’interprétation important ou suppriment le repère spatial. L’interface est dense et le placement de la défense adverse n’est pas représenté.

**Apports à TacticalViz.** Nous privilégions une représentation directe des passes et des conduites sur le terrain, une chronologie repliable et une couche optionnelle des joueurs observés à l’instant du tir. Les vues avancées redondantes sont écartées.

### 4.3. PassVizor — Visualisation des schémas de passes

[Consulter l’article scientifique](https://arxiv.org/abs/2009.02464)

**Points forts.** Le regroupement des phases en schémas de passes, leur représentation temporelle et l’accès à une vue détaillée permettent de suivre l’évolution tactique sans parcourir toutes les actions une à une.

**Limites.** L’interprétation des schémas et des symboles demande un effort important. La préparation des données de suivi est coûteuse et l’évaluation porte sur peu de matchs et d’experts. La barre résumant la défense adverse est contre-intuitive.

**Apports à TacticalViz.** Nous retenons le lien entre chronologie et détail, les filtres ciblant les tirs et l’affichage optionnel des adversaires observés sur le terrain. Le regroupement algorithmique des phases et le suivi vidéo continu ne sont pas retenus, car ils dépassent les données et le périmètre du projet.

## 5. Organisation du groupe

### 5.1. Communication et suivi

Une messagerie dédiée facilite les échanges. GitHub Issues permet de répartir les tâches et le cahier d’avancement est tenu dans le Wiki du dépôt ou le dossier `avancement/`.

### 5.2. Sessions de travail

Une réunion hebdomadaire de deux heures est prévue jusqu’à la soutenance, complétée par des sessions de programmation en binôme avant les séances de retour.

| Date | Jalon |
| --- | --- |
| 8 décembre 2026 | Document de cadrage |
| 15 décembre 2026 | Séance banalisée et retours |
| 6 janvier 2027 | Séance banalisée et retours |
| 12 janvier 2027 | Soutenance |
| 23 janvier 2027 à 23 h 59 | Rendu final |

### 5.3. Répartition des responsabilités

| Membre | Responsabilités principales |
| --- | --- |
| BATTAL Mohammed Othmane | Préparation des données, export JSON, indicateurs, séquences de possession, chronologie des xG et sélection temporelle en D3.js. |
| MAHAMOUD GUEDI Idil | Terrain SVG, carte des tirs, encodage xG, légendes, infobulles, séquences de passes et instantanés au clic. |
| BAH Mamadou Sotho | Interface HTML/CSS, filtres et état global, densité, passes progressives, Voronoï, déploiement et documentation. |

Les responsabilités ne sont pas exclusives. Chaque membre contribue à la conception, au développement D3.js, aux tests et à la documentation.

## 6. Esquisses initiales

La conception s’appuie sur la méthode des *Five Design-Sheets* présentée en cours. Les planches ci-dessous sont des reformulations graphiques en français des pistes de conception. Elles ne constituent pas des captures de l’application définitive.

### 6.1. Génération et filtrage des idées

Les premières pistes comprennent la carte des tirs, la courbe des xG, les réseaux et séquences de passes, la carte de chaleur, le diagramme de Voronoï, le radar et le tableau statistique. Les radars et tableaux bruts sont écartés afin de limiter la surcharge visuelle. Les représentations sont regroupées autour de trois axes : efficacité devant le but, progression du ballon et organisation spatiale.

![Planche A — Exploration des pistes de conception](https://raw.githubusercontent.com/VOTRE_COMPTE/TacticalViz/main/docs/esquisses/planche-a.png)

*Figure 1 — Premières représentations, variantes et articulation entre chronologie et espace.*

### 6.2. Alternatives et raffinement

Trois orientations sont étudiées : la comparaison directe des équipes, l’exploration des séquences de jeu et l’analyse spatiale. La juxtaposition des cartes, la comparaison simultanée des séquences et la classification des phases sont envisagées, puis écartées dans la réalisation actuelle afin de préserver la lisibilité et la simplicité des interactions.

![Planche B — Évolution des pistes de conception](https://raw.githubusercontent.com/VOTRE_COMPTE/TacticalViz/main/docs/esquisses/planche-b.png)

*Figure 2 — Raffinement des pistes. L’étape 5 de cette illustration correspond à une maquette intermédiaire : ses onglets Séquences et Statistiques, son panneau latéral chiffré et sa frise simple ne constituent pas l’architecture définitive.*

### 6.3. Conception retenue

La solution retenue associe une barre latérale de filtres communs, une chronologie repliable des xG cumulés et un terrain interactif à trois modes. Les séquences d’actions sont intégrées à la carte des tirs, sans onglet supplémentaire. La sélection temporelle coordonne les vues, les légendes sont générées en D3.js et les positions des joueurs observés sont affichables en option lorsqu’un tir est sélectionné.

Le schéma fonctionnel suivant représente la disposition retenue dans le code actuel :

```text
┌─────────────────────┬───────────────────────────────────────────────┐
│ FILTRES COMMUNS     │ MATCH — SCORE ET INDICATEURS                   │
│ Match               ├───────────────────────────────────────────────┤
│ Équipe              │ CHRONOLOGIE DES xG CUMULÉS      [Masquer]      │
│ Joueur              │ Courbes en escalier • survol • sélection      │
│ Période             ├───────────────────────────────────────────────┤
│                     │ Carte des tirs │ Densité et passes │ Voronoï  │
│ FILTRES CONTEXTUELS ├───────────────────────────────────────────────┤
│ Selon le mode actif │                                               │
│                     │              TERRAIN INTERACTIF               │
│                     │                                               │
│                     ├───────────────────────────────────────────────┤
│                     │ Légende dynamique D3.js                       │
└─────────────────────┴───────────────────────────────────────────────┘
```

Les couches de densité et de passes progressives peuvent être activées séparément sur un terrain unique. Le détail d’un tir peut être fermé pour retrouver l’ensemble des tirs. La chronologie peut être masquée sans perdre la sélection temporelle.

La validation prévoit des tests d’utilisabilité portant sur les trois tâches définies dans la section 2. Le cadrage est destiné au Wiki du dépôt public et son lien doit figurer dans la feuille de suivi du projet. Le rendu final comprend également le cahier d’avancement, le code source, un README illustré et l’application hébergée sur GitHub Pages.