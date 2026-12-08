# Démonstrations UAV — campus inspiré de l'UM6P

Mini-vitrine média d'un environnement Gazebo inspiré du campus de l'UM6P et de deux démonstrations déterministes avec exactement deux drones.

![Cour du campus dans Gazebo](images/campus-courtyard.png)

## Démo 1 — Croisement coordonné

[![Voir la démonstration 1](images/demo-1/coordinated-crossing.png)](videos/demo-1-coordinated-crossing.mp4)

Deux drones décollent, approchent d'un croisement et coordonnent leur passage avec une heuristique simple de priorité, tandis qu'un affichage indique leur séparation en direct.

## Démo 2 — Évitement d'un obstacle statique

[![Voir la démonstration 2](images/demo-2/sphere-avoidance.png)](videos/demo-2-static-obstacle-avoidance.mp4)

![Passage coordonné après l'obstacle](images/demo-2/coordinated-crossing.png)

Deux drones évitent un obstacle sphérique statique tout en coordonnant leur passage, avec affichage en direct des marges de dégagement.

Ces séquences sont des démonstrations cinématiques déterministes réalisées dans Gazebo ; elles ne constituent pas une validation de dynamique de vol réel ni une certification de sécurité.

Environnement visuel inspiré de l'UM6P, sans prétention de reproduction officielle ou de jumeau numérique.

## Utilisation de l'IA

Déclaration d'utilisation de l'IA — format : aidisclose 1.13.2 (extension de GAIDeT), en texte.

L'auteur déclare l'utilisation d'outils d'IA générative pour cette vitrine. L'environnement Gazebo inspiré du
campus de l'UM6P et les deux démonstrations ont été programmés par ChatGPT en mode Work (OpenAI ; GPT), à partir
des instructions de l'auteur ; les vidéos et les images sont des enregistrements de ces simulations. Ce README
et l'organisation du dépôt ont été rédigés par ChatGPT en mode Work. Certaines instructions de l'auteur ont pu
être données par dictée vocale (ChatGPT, Claude ou Wispr Flow) ; ce n'est pas consigné. Grammarly n'a pas été
utilisé. L'auteur a vérifié et approuvé le contenu, et en assume l'entière responsabilité. Le travail complet
est décrit dans le dépôt [`dr1-ccbd-model0D`](https://github.com/ismo-idi/dr1-ccbd-model0D).

*Déclaration ajoutée le 8 décembre 2026, après l'archivage du dépôt ; rien d'autre n'a été modifié. Rédigée
avec l'IA (Claude Code, Anthropic) et approuvée par l'auteur.*
