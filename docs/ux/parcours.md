# Parcours UX — blog STT

Blog statique HTML+CSS+JS sans build, inspiré de la DA de `mcgivrer.github.io/csblog/stt/lanceur`.
Public : joueurs et followers du projet STT. Tâche principale : lire les articles, changer de thème ou de langue.

## Pages

### Accueil (`index.html`)
- Titre du blog + accroche courte (le jeu STT est sorti).
- Liste des articles, du plus récent au plus ancien : titre, date, langue, extrait.
- Chaque entrée est un lien vers la page article.
- État vide : si aucun article n'existe dans la langue choisie, message « Aucun article dans cette langue pour le moment. » avec proposition de changer de langue.

### Page article (`article.html` ou `articles/<slug>.html`)
- Titre de l'article, date, langue de l'article.
- Corps de l'article (le premier article annonce la sortie du jeu, dans chaque langue).
- Lien « ← Retour à la liste des articles ».
- Liens vers les autres articles disponibles dans la langue courante (option, si simple à faire sans build).

## Header
- Titre / lien vers l'accueil.
- Sélecteur de thème : boutons ou menu « Clair / Sombre / Auto ».
- Sélecteur de langue : liste des langues disponibles (au lancement : fr, en).
- Les deux sélecteurs sont présents sur toutes les pages, au clavier et en mobile.

## Footer
- Mention « Projet STT — mcgivrer » et année.
- Liens utile s : site personnel, jeu (si applicable), contact.
- Rappel discret du thème et de la langue actifs (option).

## Comportement des sélecteurs

### Thème
- **Défaut** : selon `prefers-color-scheme` du système (clair ou sombre). Si l'utilisateur a choisi « Auto », on suit les changements système en direct.
- **Persistance** : le choix explicite (clair/sombre) est stocké dans `localStorage` et appliqué à la prochaine visite, avant le premier rendu pour éviter un flash de thème.
- Pas de choix stocké = mode Auto.

### Langue
- **Défaut** : selon `navigator.language` (ex. `fr-FR` → `fr`, `en-US` → `en`). Repli sur la langue par défaut du blog (fr) si la langue navigateur n'est pas supportée.
- **Persistance** : le choix explicite est stocké dans `localStorage`, prioritaire sur `navigator.language`.
- **Article absent dans la langue choisie** : on n'invente pas de traduction. L'accueil filtre la liste aux articles de la langue choisie ; si l'utilisateur ouvre un article dont la langue diffère (lien direct), on affiche un bandeau « Cet article est disponible en anglais. Lire la version anglaise / Voir les articles en français. » et on propose le lien vers la version existante si elle existe.
- Changement de langue : met à jour les libellés de l'interface et recharge/filtre le contenu ; l'attribut `lang` de `<html>` suit la langue de l'interface.

## Accessibilité (WCAG 2.1 AA)

- [ ] Contraste texte/fond ≥ 4.5:1 (texte normal) et ≥ 3:1 (texte large, composants), dans les deux thèmes.
- [ ] Focus visible sur tous les éléments interactifs (contour ou style equivalent, ≥ 3:1 contre le fond).
- [ ] Navigation entièrement au clavier : sélecteurs, liens d'articles, retour à la liste ; ordre de tabulation logique.
- [ ] Boutons des sélecteurs avec libellé ARIA (`aria-label` ou texte visible), état courant exposé (`aria-pressed` pour les boutons de thème, ou équivalent pour un menu).
- [ ] Attribut `lang` de `<html>` à jour avec la langue de l'interface ; `lang` de l'article marque la langue du contenu quand elle diffère.
- [ ] Structure sémantique : un seul `<h1>` par page, titres imbriqués correctement, `<nav>` pour le header, `<main>` pour le contenu.
- [ ] Listes d'articles en liste HTML (`<ul>`), pas en divs.
- [ ] Liens explicites (« Lire l'article : <titre> », pas « Cliquez ici »).

## Mobile
- Header compact : titre + sélecteurs réductibles (menu ou icônes avec libellé ARIA), sans débordement à 320 px de large.
- Listes d'articles en une colonne, zones tactiles ≥ 44×44 px.
- Pas de contenu caché derrière un hover ; tout est accessible au tap.
- Le choix de thème/langue reste persistant après rotation ou rechargement.
