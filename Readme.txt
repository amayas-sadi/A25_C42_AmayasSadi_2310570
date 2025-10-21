PROJET 2 - GESTION DE BIBLIOTHÈQUE (C#)
=======================================

DESCRIPTION
-----------
Ce projet est une application console en C# permettant de gérer les activités d’une bibliothèque.
Il met en pratique la programmation orientée objet (héritage, encapsulation, listes génériques...)
à travers la gestion des livres, membres, auteurs et employés.

FONCTIONNALITÉS PRINCIPALES
---------------------------
- Gestion des livres : ajouter, supprimer, rechercher, emprunter, retourner
- Gestion des membres : ajouter, rechercher, supprimer
- Gestion des employés : ajouter, supprimer
- Gestion des auteurs : ajout automatique lors de la création d’un livre
- Gestion globale : afficher les informations générales de la bibliothèque

STRUCTURE DU PROJET
-------------------
projet2/
│
├── Program.cs              -> Menu principal
├── Bibliotheque.cs         -> Gestion principale
│
├── Livres/
│   └── Livre.cs            -> Classe Livre
│
├── Personnes/
│   ├── Personne.cs         -> Classe de base abstraite
│   ├── Auteur.cs           -> Classe Auteur
│   ├── Membre.cs           -> Classe Membre
│   └── Employe.cs          -> Classe Employe
│
└── TestProjet2/
    └── BibliothequeTests.cs -> Tests unitaires MSTest

UTILISATION
------------
1. Ouvrir le projet dans Visual Studio
2. Exécuter le programme ()
3. Naviguer dans le menu pour effectuer des opérations

MENU PRINCIPAL
--------------
1. Afficher les informations de la bibliothèque
2. Ajouter un livre
3. Supprimer un livre
4. Rechercher un livre par titre
5. Lister les livres disponibles
6. Ajouter ou supprimer un membre
7. Ajouter ou supprimer un employé
8. Emprunter un livre
9. Retourner un livre
10. Rechercher un membre
0. Quitter

TESTS UNITAIRES
---------------
- Ajouter et supprimer des membres
- Ajouter et supprimer des employés
- Emprunter et retourner des livres
- Vérifier les comportements de la bibliothèque


CONCEPTS UTILISÉS
-----------------
- Classes et héritage
- Encapsulation et validation
- Listes génériques
- Exceptions et gestion d’erreurs

AUTEUR
-------
Amayas Sadi
Cégep de Chicoutimi — Automne 2025
