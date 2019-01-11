---
documentclass: "article"
title: "Cahier des charges - Holygram - Projet Spring"
papersize: "a4"
institute: "Haute École Arc"
author: "Raphaël Margueron / Fabien Mottier / Segan Salomon"
date: "Haute École Arc, le 10 janvier 2019"
geometry: margin=2cm
linestretch: 1.3
output: pdf_document
---

# Concept
Le but serait de faire un site de petites annonces en ligne (ie: [Anibis](anibis.ch)) avec pour thème l'exorcisme. Les exorcistes pourront ainsi proposer leurs services en se créant un profil sur le site et n'importe quel utilisateur authentifié pourra prendre contact avec l'un d'eux.

Le site serait décomposé en plusieurs parties :

- Création de compte
- Les profils des exorcistes
- Une page de recherche
- Pages d'administration

# Fonctionnalités

## Fonctionnalités minimales

- Créer un compte utilisateur

L'utilisateur peut se créer un compte de type client ou exorciste et ainsi se connecter pour utiliser plus de fonctionnalités.

- Créer un compte d'exorciste

L'exorciste peut offrir ses services en créant un compte sur le site, ainsi n'importe qui peut consulter ses informations. Les utilisateurs authentifiés pourront prendre contact avec.

- Visionner les profils d'exorcistes

Tout le monde peut visionner l'ensemble des profils d'exorcistes, mais les visiteurs (Sans compte) ne peuvent pas voir les informations de contact.

- Faire une recherche d'exorciste spécifique
    - La recherche basique permet de rechercher par prix et région
    - La recherche avancée permet de rechercher par prix, région, spécialisation, renommée de l'exorciste (note), religion et nom.

- Noter un exorciste

Les clients peuvent noter les exorcistes en fonction du travail effectué.

- L'administrateur peut supprimer un compte ou une annonce

## Fonctionnalités optionnelles

- L'utilisateur peut consulter un wiki qui explique tout ce qu'il y a à savoir sur les démons.
- L'utilisateur peut consulter des tutoriels qui explique comment exorciser des démons soi-même.
- Les clients peuvent consulter des statistiques sur les exorcistes comme le nombre de fois qu'ils ont été engagés ou leur nombre de réussites.
- Le client peut prendre contact avec l'exorciste de manière sécuriser par mail.
- L'administrateur peut consulter un Dashboard avec les statistiques de son site et de ses utilisateurs.

# Détailles des fonctionnalités

## Rôles

|                                       | Visiteur | Client | Exorciste | Administrateur |
| ------------------------------------- | :------: | :----: | :-------: | :------------: |
| Consulter les profils d'exorcistes    | x        | x      | x         | x              |
| Faire une recherche basique           | x        | x      | x         | x              |
| Faire une recherche avancée           | x        | x      | x         | x              |
| Consulter les contacts des exorcistes |          | x      |           | x              |
| Éditer son propre compte              |          | x      | x         | x              |
| Consulter les profils d'exorcistes    |          | x      | x         | x              |
| Laisser un commentaire sur le profil d'un exorciste |          | x      | x         | x            |
| Noter un exorciste                    |          | x      |           | x              |
| Éditer n'importe quel commentaire     |          |        |           | x              |
| Supprimer n'importe quel compte       |          |        |           | x              |
| Supprimer n'importe quel commentaire  |          |        |           | x              |

# Profils d'exorciste
- Présentation de l'exorciste

* Données
    - Nom
    - Images?
    - Description
    - Prix
    - Région
    - Religion

- Spécialisation (type de démons)
- Avis sur l'exorciste
    - Commentaires
    - Évaluation de l'exorciste avec des notes (1-10)
