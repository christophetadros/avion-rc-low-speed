# Avion RC basse vitesse ✈️

Conception, construction et mise au point d'un avion radiocommandé léger destiné au vol à basse vitesse.

![Avion RC](images/avion-rc-vue-dessus.jpeg)

## Objectif

Le projet consistait à réaliser un avion RC simple et léger en suivant une démarche d'ingénierie itérative :

**Conception → Construction → Tests → Corrections**

Le travail a notamment porté sur l'aérodynamique, la stabilité, le choix de la chaîne de propulsion, l'intégration de l'électronique et l'optimisation du poids.

## Conception

- Structure légère en Dépron
- Aile à profil porteur
- Calcul/prise en compte de la surface alaire et de la corde aérodynamique moyenne (MAC)
- Positionnement du centre de gravité en avant du centre aérodynamique
- Répartition des masses pour améliorer la stabilité

## Électronique et propulsion

La configuration documentée dans la soutenance comprend notamment :

- moteur brushless et hélice
- ESC 10 A
- batterie Li-Po
- servomoteurs
- récepteur radio

Chaîne fonctionnelle simplifiée :

`Batterie → ESC → Moteur`

`Récepteur → Servomoteurs → Gouvernes`

## Construction et essais

La structure a été découpée et assemblée en matériau léger, puis les composants ont été positionnés afin de conserver un centre de gravité adapté.

Plusieurs difficultés ont conduit à des itérations :

- perte de performances de la batterie par basse température ;
- masse et centre de gravité à réajuster ;
- débattement des ailerons insuffisant ;
- calibration et repositionnement de certains éléments.

## Résultats

Les essais finaux présentés lors de la soutenance ont permis d'obtenir :

- un avion léger ;
- un vol à basse vitesse ;
- une stabilité contrôlée ;
- un pilotage amélioré après réglages.

## Galerie

### Vue latérale

![Vue latérale](images/avion-rc-vue-laterale.jpeg)

## Documentation

- [`docs/presentation-projet.pdf`](docs/presentation-projet.pdf) — soutenance du projet
- [`plans/plan-rc-3d-geek.pdf`](plans/plan-rc-3d-geek.pdf) — plan de construction utilisé comme base

## Compétences mobilisées

`Aérodynamique` · `Électronique` · `Systèmes embarqués` · `Prototypage` · `Servomoteurs` · `ESC` · `Li-Po` · `Tests et validation` · `Travail en équipe`

## Équipe

Projet présenté par Christophe Tadros, Raphael Dantas-Moreira, Teo Da Silva, Axel Lupter-Vidal, Robin Amet et Gaspard Perrin.
