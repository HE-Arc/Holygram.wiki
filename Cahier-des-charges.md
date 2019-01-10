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
Le but serait de faire un site de petites annonces en ligne (ie: [Anibis](anibis.ch)) avec pour thème l'exorcisme.

Il serait décomposé en plusieurs parties :
- Création de comptes
- Les annonces avec la possibilité d'effectuer des recherches.
- Les profils des annonceurs (exorcistes)
- Pages d'administration

## Rôles
- Utilisateurs
    - Inscription libre
    - Exorciste
        - Créer des annonces, proposition.
        - Profil de l'exorciste / contact.
    - Client
        - Créer des annonces, de requête.
        - Voter
        - Commenter
        - Consulter les infos de l'exorciste
    - Visiteur (sans connexion)
        - Consulter des annonces
    - Possibilité de supprimer son propre compte
- Administrateur
    - Peut supprimer
        - Annonces
        - Utilisateurs

## Profils d'exorciste
- Présentation de l'exorciste
- Spécialisation (type de démons)
- Avis (Commentaires)
- Évaluation de l'exorciste

## Annonces
- Infos
- Images
- Description
- Prix
- Région
- Religion
- Infos du posteur

## Recherches / Filtres
- Basiques
    - Prix
    - Région
- Avancés
    - Spécialisation
    - Renommée de l'exorciste / Note
    - Nombre de fois engagés
    - Religion
    - Nom

## Nice-To-Have
- Lexique des démons
- Tutos rituels
- Nombre de fois engagé
- Sécurisation des informations de contact
    - Mailbox
    - ou
    - Captcha
- Un dashboard administrateur, pour avoir des states
