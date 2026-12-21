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

## Arbitrages L1

Décisions UX prises avant le squelette (T12), d'après l'ADR 0001 (accepté) et la charte UI (`ui/charte.md`). Chaque règle est vérifiable ; aucune ne recourt à l'attribut `style` (CSP `style-src 'self'`) : tout passe par des classes, les attributs `hidden`, `data-*` et ARIA, et `main.css`.

### A1 — `<noscript>` de l'accueil

**Décision** : message bilingue, **sans liste statique de repli**. Une liste en dur doublerait le manifeste, ce que l'ADR 0001 a écarté (désynchronisation). Les pages article restent lisibles sans JS ; seul l'accueil est concerné. Les sélecteurs, inopérants sans JS, sont masqués plutôt qu'affichés sans effet (heuristique de Nielsen n° 1, visibilité de l'état du système).

Texte exact, à reprendre mot pour mot :

```html
<noscript>
  <div class="noscript-notice">
    <p lang="fr">La liste des articles a besoin de JavaScript pour s'afficher. Activez JavaScript dans votre navigateur, puis rechargez la page.</p>
    <p lang="en">The article list needs JavaScript to display. Turn on JavaScript in your browser, then reload the page.</p>
  </div>
</noscript>
```

- **R1.1** — `index.html` contient exactement un `<noscript>`, dans `<main>`, juste avant le conteneur de la liste, avec ce balisage et ces deux phrases à l'identique (FR puis EN, chacune avec son `lang`).
- **R1.2** — Le `<noscript>` ne contient ni lien d'article, ni liste, ni attribut `style`. Sa mise en forme vient de `.noscript-notice` dans `main.css` (même apparence que le bandeau d'information de la charte).
- **R1.3** — Les conteneurs des sélecteurs de thème et de langue portent `hidden` dans le HTML statique ; `app.js` le retire à l'initialisation. Test, JS désactivé : l'accueil montre titre, accroche et les deux phrases, aucun bouton de sélecteur, pas de liste vide.
- **R1.4** — Les pages article n'ont pas de `<noscript>` : JS désactivé, l'article est lisible en entier et le lien « ← Retour à la liste des articles » fonctionne.

### A2 — Flash de langue

**Décision** : le flash FR → EN **n'est pas accepté**. Il touche, à chaque page vue, tout lecteur en anglais (texte qui change sous les yeux, libellé français parfois lu par le lecteur d'écran). On **masque les libellés traduisibles**, sans retirer leur place dans la mise en page, jusqu'à l'application de la langue, **seulement si la langue résolue est `en`**. En français, le HTML statique est déjà juste : rien n'est masqué.

Mécanisme :

1. Le script inline anti-flash résout la langue avec la règle de `app.js` (`localStorage["stt.lang"]` si `fr`/`en`, sinon `navigator.language` commençant par `en` → `en`, sinon `fr`) et, si elle vaut `en`, pose la classe `i18n-pending` sur `<html>`.
2. `main.css` masque `[data-i18n]` sous `html.i18n-pending` par `visibility: hidden` (pas `display: none` : aucun décalage de mise en page).
3. `app.js` retire la classe juste après avoir appliqué les libellés et mis à jour `html[lang]`.
4. Filet de sécurité si `app.js` échoue : une animation CSS sans durée, retardée de 1 s, rend les libellés visibles. La page n'est jamais bloquée.

Script anti-flash proposé (remplace celui de l'ADR 0001 §7 ; **à valider par Hugo**, hash CSP à recalculer et à reporter dans toutes les pages) :

```html
<script>(function(){var d=document.documentElement;try{var t=localStorage.getItem("stt.theme");if(t==="light"||t==="dark"){d.setAttribute("data-theme",t)}}catch(e){}var l=null;try{l=localStorage.getItem("stt.lang")}catch(e){}if(l!=="fr"&&l!=="en"){l=/^en/i.test(navigator.language||"")?"en":"fr"}if(l==="en"){d.classList.add("i18n-pending")}})();</script>
```

Règles attendues dans `main.css` :

```css
html.i18n-pending [data-i18n] {
  visibility: hidden;
  animation: stt-i18n-reveal 0s linear 1s forwards;
}
@keyframes stt-i18n-reveal { to { visibility: visible; } }
```

- **R2.1** — Langue résolue `fr` : `<html>` ne porte jamais `i18n-pending` (point d'arrêt en tête de `app.js`, onglet Elements).
- **R2.2** — Langue résolue `en`, throttling CPU ×6, enregistrement *Performance* avec captures : aucune image n'affiche un libellé d'interface en français.
- **R2.3** — Après `app.js`, `<html>` ne porte plus `i18n-pending` et `html[lang]` vaut `en`.
- **R2.4** — `app.js` bloqué (DevTools, *Request blocking*), langue `en` : les libellés réapparaissent (en français) en 1 s au plus.
- **R2.5** — Seuls les `[data-i18n]` sont masqués : le corps d'un article n'est jamais masqué.
- **R2.6** — Le délai de 1 s est exempté de la règle `prefers-reduced-motion` de la charte (elle annule les durées, pas ce délai) : R2.4 reste vrai avec cette préférence.
- **R2.7** — Le `grep` de la recette de l'ADR (point 5) ne renvoie rien ; la console n'affiche aucune erreur CSP avec le nouveau hash.

Repli si l'ADR n'est pas amendé : accepter le flash et le mesurer par R2.2 ; si une image FR est visible en throttling ×6, la question remonte au DP.

### A3 — Sélecteurs et bandeau : validation de la charte

**Décision** : la charte est **validée** (boutons fantômes, `aria-pressed`, repère non chromatique, bandeau `role="status"`), avec les précisions et corrections suivantes, au regard de la liste de contrôle WCAG ci-dessus.

Sélecteur de thème :

- **R3.1** — Trois `<button type="button">` (Clair, Sombre, Auto) dans un `<div role="group">` nommé « Thème » / « Theme » par `aria-labelledby` vers un libellé `data-i18n="theme.label"` (visible, ou masqué visuellement par une classe).
- **R3.2** — Exactement un bouton porte `aria-pressed="true"`, les autres `aria-pressed="false"` ; sans choix stocké, c'est Auto.
- **R3.3** — Repère non chromatique de l'état actif : préfixe `■` généré en CSS, `[aria-pressed="true"]::before { content: "■ " / ""; }` (texte alternatif vide : l'état est porté par `aria-pressed`), en plus de la bordure 2 px. Test : DevTools, *Emulate vision deficiencies* → *Achromatopsia*, le bouton actif reste identifiable.

Sélecteur de langue (correction : la charte ne fixait ni les noms accessibles ni la langue des libellés) :

- **R3.4** — Deux `<button type="button">` dans un `<div role="group">` nommé « Langue » / « Language », avec `aria-pressed` et le repère de R3.3.
- **R3.5** — Chaque bouton est nommé **dans sa propre langue**, jamais traduit : texte `FR` + `aria-label="Français"` + `lang="fr"` ; texte `EN` + `aria-label="English"` + `lang="en"`. Ni `data-i18n` ni `data-i18n-attr` sur ces boutons (le nom accessible commence par le texte visible : critère 2.5.3).
- **R3.6** — Changer de langue ne déplace pas le focus, sauf navigation vers la traduction (nouvelle page, comportement natif).

Commun aux deux sélecteurs :

- **R3.7** — Zone cliquable ≥ 44 × 44 px par bouton, à 320 px comme sur ordinateur.
- **R3.8** — Sous 680 px, en icônes : chaque bouton de thème garde un nom accessible traduit (`data-i18n-attr="aria-label:theme.light"`, etc.) ; les boutons de langue gardent le texte FR / EN (pas de drapeau).
- **R3.9** — Ordre de tabulation : titre du blog, Clair, Sombre, Auto, FR, EN, puis contenu. Activation par `Entrée` et `Espace`. Focus visible selon la charte.

Bandeau « article dans une autre langue » (correction : un `role="status"` injecté avec son contenu n'est pas annoncé de façon fiable ; la région doit exister avant d'être remplie) :

- **R3.10** — Chaque page article contient, dans `<main>` juste avant `<article>`, `<div class="lang-notice" role="status" hidden></div>`, vide dans le HTML statique.
- **R3.11** — `app.js` le remplit (`textContent`, `createElement`, jamais `innerHTML`) puis retire `hidden`, au chargement comme après un changement de langue ; il le vide et remet `hidden` quand la langue de l'article redevient celle de l'interface.
- **R3.12** — Le bandeau est dans la langue de l'interface : message plus un lien d'action (« Lire la version en anglais » / « Read the French version », ou, sans traduction, « Voir les articles en anglais » / « See the posts in English »). Il ne prend pas le focus, n'a pas de bouton de fermeture en L1 et ne masque aucun contenu.
- **R3.13** — Test lecteur d'écran (NVDA + Firefox ou VoiceOver + Safari) : sur un article sans traduction, choisir l'autre langue ; le bandeau est annoncé une fois, sans déplacement du focus.

La liste de contrôle WCAG s'étend en conséquence : `aria-pressed` vaut aussi pour les boutons de langue (R3.4), et l'item `lang` de `<html>` est complété par R2.3 et R3.5.

**Protocole de test court** (si un doute subsiste sur A2 ou R3.13) : 3 participants, dont un utilisateur de lecteur d'écran ; tâche « passez le blog en anglais puis ouvrez l'annonce de sortie » ; réussite si la tâche aboutit en moins d'une minute, sans hésitation sur l'état actif des sélecteurs ni remarque sur un texte qui change.
