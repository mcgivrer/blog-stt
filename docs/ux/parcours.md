# Parcours UX — blog STT bilingue (FR/EN)

Blog statique HTML+CSS+JS sans build, ouvert dans un navigateur, inspiré de la DA de `mcgivrer.github.io/csblog/stt/lanceur`.
Public : joueurs et followers du projet STT. Tâches principales : lire les articles, changer de thème, changer de langue.
Le premier article annonce la sortie du jeu, en français et en anglais.

## Pages

### Accueil (`index.html`)
- Titre du blog + accroche courte (le jeu STT est sorti).
- Liste des articles **de la langue active**, du plus récent au plus ancien : titre, date, extrait. Chaque entrée est un lien vers la page article.
- État vide : « Aucun article dans cette langue pour le moment. » / « No posts in this language yet. », avec proposition de changer de langue.

### Page article (`articles/<slug>.html`)
- Titre, date, langue de l'article, corps du texte.
- Lien « ← Retour à la liste des articles » / « ← Back to the article list ».
- Si la traduction existe : lien « Lire en français » / « Read in English » vers la version traduite du même article.

## Header (toutes les pages)
- Titre du blog, lien vers l'accueil.
- Sélecteur de thème : Clair / Sombre / Auto.
- Sélecteur de langue : FR / EN.
- Les deux sélecteurs sont utilisables au clavier et sur mobile.

## Footer (toutes les pages)
- « Projet STT — mcgivrer », année.
- Liens utiles : site personnel, contact.
- Rappel discret du thème et de la langue actifs (option).

## Comportement des sélecteurs

### Thème
- **Défaut** : selon `prefers-color-scheme` du système (clair ou sombre). Le mode « Auto » suit les changements système en direct.
- **Persistance** : le choix explicite (clair/sombre) est stocké dans `localStorage` et appliqué avant le premier rendu (pas de flash de thème). Absence de choix stocké = Auto.

### Langue
- **Défaut** : selon `navigator.language` (`fr-*` → fr, `en-*` → en) ; **repli sur le français** si la langue du navigateur n'est ni fr ni en.
- **Persistance** : le choix explicite est stocké dans `localStorage`, prioritaire sur `navigator.language`.

```mermaid
flowchart LR
  A{Choix stocké dans localStorage ?} -->|oui| B[Langue du choix]
  A -->|non| C[navigator.language]
  C -->|fr*| D[fr]
  C -->|en*| E[en]
  C -->|autre| F[fr — repli]
```

- **Article absent dans la langue active** : on n'invente pas de traduction. L'accueil filtre la liste aux articles de la langue active ; si l'utilisateur ouvre un article d'une autre langue (lien direct), un bandeau s'affiche — « Cet article est disponible en anglais. » — avec lien vers la version existante et retour à la liste.
- **Passage FR↔EN d'un article** : sur une page article, changer de langue mène à la traduction si elle existe (même article, autre version) ; si la traduction n'existe pas, on reste sur la version courante et le bandeau propose la liste des articles dans la langue cible.
- L'attribut `lang` de `<html>` suit la langue de l'interface à chaque changement ; le `lang` du conteneur d'article marque la langue du texte quand elle diffère de l'interface.

## Accessibilité (WCAG 2.1 AA) — liste de contrôle
- [ ] Contraste texte/fond ≥ 4.5:1 (texte normal) et ≥ 3:1 (texte large, composants), dans les deux thèmes.
- [ ] Focus visible sur tous les éléments interactifs (contour ≥ 3:1 contre le fond).
- [ ] Navigation entièrement au clavier : sélecteurs, liens d'articles, retour à la liste ; ordre de tabulation logique.
- [ ] Boutons des sélecteurs avec nom accessible (`aria-label` ou texte visible) et état courant exposé (`aria-pressed` pour les boutons de thème).
- [ ] Attribut `lang` de `<html>` à jour avec la langue de l'interface après chaque changement.
- [ ] Structure sémantique : un seul `<h1>` par page, `<nav>` pour le header, `<main>` pour le contenu, liste d'articles en `<ul>`.
- [ ] Liens explicites (« Lire l'article : <titre> », pas « Cliquez ici »).

## Mobile
- Header compact sans débordement à 320 px de large ; sélecteurs réductibles en menu ou icônes avec libellé ARIA.
- Listes d'articles en une colonne, zones tactiles ≥ 44×44 px.
- Aucun contenu caché derrière un hover ; tout est accessible au tap.
- Le choix de thème/langue reste persistant après rotation ou rechargement.
