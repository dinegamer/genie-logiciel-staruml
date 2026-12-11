# Gestion d'une bibliothèque

## Présentation

Ce projet modélise une application simple de gestion de bibliothèque.
Un adhérent peut rechercher un livre et consulter ses emprunts.
Un bibliothécaire enregistre les emprunts et les retours, et gère les livres et les adhérents.
Avant un emprunt, le système vérifie que l'adhérent peut encore emprunter et que le livre est disponible.
Si un livre est rendu en retard, une pénalité peut être calculée.

## Diagrammes remis

1. Diagramme de cas d'utilisation : les acteurs Adhérent et Bibliothécaire, placés hors du cadre « Système de gestion de bibliothèque » qui contient les cas d'utilisation, avec les relations « include » et « extend ».
2. Diagramme de classes : Personne (abstraite), Adherent, Bibliothecaire, Livre, Categorie et Emprunt, avec leurs attributs, leurs opérations, l'héritage et les associations avec leurs multiplicités.
3. Diagramme de séquence : le scénario « Enregistrer un emprunt », entre le bibliothécaire, l'interface, l'adhérent, le livre et l'emprunt, avec un fragment « alt » : l'emprunt est créé si l'adhérent est autorisé et le livre disponible, sinon il est refusé.

## Fichiers

- `esquisse.mdj` : le projet StarUML modifiable
- `diagrammes.pdf` : l'export PDF des trois diagrammes
- `README.md` : cette présentation
