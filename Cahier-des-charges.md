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
Le but serait de faire un site de petites annonces en ligne (ie: [Anibis](anibis.ch)) avec pour thème l'exorcisme. Les exorcistes pourront ainsi proposer leurs services en créant une annonce et n'importe qui pourra prendre contact et engager un exorciste via l'annonce.

Il serait décomposé en plusieurs parties :

- Création de comptes
- Les annonces avec la possibilité d'effectuer des recherches.
- Les profils des annonceurs (exorcistes)
- Pages d'administration

# Fonctionnalités

## Fonctionnalités minimales

- Créer un compte

L'utilisateur peut se créer un compte de type client ou exorciste et ainsi se connecter pour utiliser plus de fonctionnalités.

- Créer une annonce

L'exorciste peut offrir ses services en créant une annonce que n'importe qui peut consulter.

- Visionner les annonces

Tout le monde peut visionner l'ensemble des annonces, mais les visiteurs (Sans compte) ne peuvent pas voir les informations de contact.

- Faire une recherche d'annonce spécifique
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
| Consulter les annonces                | x        | x      | x         | x              |
| Faire une recherche basique           | x        | x      | x         | x              |
| Faire une recherche avancée           | x        | x      | x         | x              |
| Consulter les contacts des exorcistes | x        | x      |           | x              |
| Editer son propre compte              |          | x      | x         | x              |
| Consulter les profils d'exorcistes    |          | x      | x         | x              |
| Commenter une annonce                 |          | x      | x         | x              |
| Noter un exorciste                    |          | x      |           | x              |
| Créer une annonce                     |          |        | x         | x              |
| Editer sa propre annonce              |          |        | x         | x              |
| Supprimer sa propre annonce           |          |        | x         | x              |
| Editer n'importe quel commentaire     |          |        |           | x              |
| Supprimer n'importe quel compte       |          |        |           | x              |
| Supprimer n'importe quelle annonce    |          |        |           | x              |
| Supprimer n'importe quel commentaire  |          |        |           | x              |

# Profils d'exorciste
- Présentation de l'exorciste

Affichage du nom, petite description personnalisé,

- Spécialisation (type de démons)
- Avis sur l'exorciste
    - Commentaires
    - Évaluation de l'exorciste avec des notes (1-10)

# Annonces
- Titre
- Images
- Description
- Prix
- Région
- Religion
- Infos du posteur
