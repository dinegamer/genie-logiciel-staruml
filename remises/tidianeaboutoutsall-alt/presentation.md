# Projet Bibliothèque - Génie Logiciel

**Nom :** Tidiane Boutoutsall
**Outil :** StarUML

## Description
Application de gestion d'une bibliothèque.
Un élève peut rechercher, emprunter et retourner un livre.
Le bibliothécaire peut ajouter un livre et gérer les emprunts.

## Diagrammes

### 1. Diagramme de cas d'utilisation
- Acteurs : Eleve, Bibliothecaire
- Cas : Rechercher un livre, Emprunter un livre, Retourner un livre, Ajouter un livre, Gérer les emprunts

### 2. Diagramme de classe
- Classes : Eleve, Bibliothecaire, Livre, Emprunt
- Eleve emprunte des livres, Bibliothecaire gère les livres, Emprunt relie Eleve et Livre.

### 3. Diagramme de séquence - Emprunter un livre
1. Eleve demande un livre
2. Systeme vérifie la disponibilité
3. Systeme crée l'emprunt
4. Livre devient indisponible
5. Bibliothecaire donne le livre à l'Eleve

## Fichiers
- Diagramme de cas d'utilisation.pdf
- Diagramme de classe.pdf
- Diagramme de séquence.pdf
