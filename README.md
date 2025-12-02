# 🎬 Movie Explorer

Movie Explorer est une mini-application web qui permet de parcourir une sélection de films grâce à une interface moderne avec des cartes.  
L'utilisateur peut **rechercher un film**, **filtrer par genre** et **ajouter des films à une liste de favoris**.

Ce projet a été réalisé dans le cadre d'une activité GoMyCode pour mettre en pratique HTML, CSS, JavaScript et le déploiement via GitHub Pages.

---

## 🎯 Spécification du projet (courte)

- **Type d'application :** Application cinéma (explorateur de films avec cartes UI)
- **Technologies :**
  - HTML5 (structure sémantique)
  - CSS3 (mise en page responsive, mode clair/sombre)
  - JavaScript Vanilla (DOM, événements, filtrage, gestion d'état)
- **Données :**
  - Tableau statique de films dans `script.js` (titre, année, genre, note, description, poster)
- **Fonctionnalités :**
  1. Afficher une grille de cartes de films.
  2. Barre de recherche pour filtrer les films par titre.
  3. Menu déroulant pour filtrer par genre.
  4. Ajout de films à une liste de favoris.
  5. Suppression d’un film des favoris.
  6. Bouton pour vider tous les favoris.
  7. Mode clair/sombre persistant (localStorage).
- **Contraintes :**
  - Application front-end uniquement (aucun backend).
  - Doit être déployée via GitHub Pages.
  - Code organisé dans 3 fichiers : `index.html`, `style.css`, `script.js`.

---

## 🚀 Démarrage

### 1. Cloner ou télécharger le projet

```bash
git clone https://github.com/TON-UTILISATEUR/movie-explorer.git
cd movie-explorer
