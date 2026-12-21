# ADR 0001 — Stack statique, arborescence, manifeste d'articles et i18n

- **Statut** : accepté, amendé (T10, T21). La partie CSP et en-têtes de l'amendement T21 est **provisoire** jusqu'à la confirmation de Yann (voir §8 et §9).
- **Date de décision** : 2026-12-21
- **Décideur** : DP
- **Auteur** : Hugo (architecte)
- **Lot** : L1 « Initialisation du blog STT »
- **Références** : `docs/ux/parcours.md` (parcours, liste de contrôle a11y, arbitrages T12 : A1 `<noscript>`, A2 flash de langue, A3 sélecteurs) ; avis de Yann sur la CSP (T18, provisoire) ; charte graphique `ui/charte.md` (§2).

> **Note de lecture (amendement T21)** : le §7 est conservé tel qu'accepté pour le thème (stockage, Auto par défaut, cascade de `tokens.css`). Son bloc « Script inline anti-flash » et la phrase qui le place « après la balise CSP » sont **remplacés par le §10** : le script devient le fichier externe `assets/js/preinit.js`, sans hash CSP. En cas d'écart entre le §7 et le §10 sur ce script, le §10 prévaut.

## Contexte

Le blog du jeu STT est un site **statique bilingue FR/EN** :

- écrit en HTML, CSS et JS vanilla, **sans étape de build** (ni bundler, ni générateur, ni Node requis) ;
- ouvert **directement dans un navigateur, y compris en `file://`**, puis hébergé sur **GitHub Pages, publié depuis la racine de la branche `main`** (décision confirmée par le DP, voir §9), donc servi sous un sous-chemin `/blog-stt/` et **sans en-têtes HTTP configurables** ;
- doté d'un accueil qui liste les articles de la langue active, d'une page par article (`articles/<slug>.html`), d'un sélecteur de thème (clair / sombre / auto, persistant, **sans flash**) et d'un sélecteur de langue (FR / EN : `localStorage`, puis `navigator.language`, repli `fr`).

Le mode `file://` impose plusieurs contraintes, qui orientent toute la décision :

| Mécanisme | Comportement en `file://` | Conséquence |
| --- | --- | --- |
| `fetch()` / `XMLHttpRequest` d'un `.json` local | Bloqué (origine opaque `null`, CORS) sous Chrome/Edge ; refusé par défaut sous Firefox | **Interdit** pour charger des données |
| `<script type="module">` et `import` | Chargement soumis à CORS → bloqué sous Chrome/Edge | **Interdit** : scripts classiques uniquement |
| `<script src="…">` classique | Autorisé partout (pas de contrôle CORS) | **Retenu** pour charger données et logique |
| `<link rel="stylesheet">`, `<img>` relatifs | Autorisés | Retenus |
| `@font-face` vers un dossier parent | Bloqué sous Firefox (politique d'origine stricte des fichiers) | Pas de police web au lot L1 |
| Chemins absolus (`/assets/…`) | Pointent vers la racine du disque, et vers la racine du domaine sur GitHub Pages | **Chemins relatifs uniquement** |
| `localStorage` | Disponible, mais sa portée entre fichiers dépend du navigateur | Accès toujours protégé par `try/catch`, à vérifier en recette (voir Limites) |

## Décision

### 1. Stack

- HTML5 statique, une page HTML complète par vue. Le corps des articles est écrit à la main dans leur fichier HTML.
- CSS natif avec propriétés personnalisées (variables) pour les thèmes, sans préprocesseur.
- JS vanilla en **scripts classiques** (`<script src defer>`), sans module ES, sans dépendance, sans CDN. Seule exception au `defer` : `assets/js/preinit.js`, chargé de façon synchrone dans le `<head>` (§10).
- Aucun script inline, aucun `<style>` inline, aucun attribut `style` (§8).
- Aucune ressource tierce : pas de police web, d'analytics ni de script externe. Le site fonctionne hors ligne.
- Polices : piles système au lot L1 (par exemple `ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace` pour l'esprit terminal de la DA). Un ADR ultérieur pourra auto-héberger une police, après vérification en `file://`.

### 2. Arborescence

```text
/
├── index.html                  accueil : liste des articles de la langue active
├── .nojekyll                   désactive le traitement Jekyll de GitHub Pages
├── articles/
│   ├── stt-release.fr.html     un fichier par article et par langue
│   └── stt-release.en.html
├── assets/
│   ├── css/
│   │   ├── tokens.css          variables des thèmes (couleurs, typographie, espacements) et cascade clair/sombre/auto
│   │   └── main.css            styles, qui consomment les variables de tokens.css sans les redéfinir
│   ├── js/
│   │   ├── preinit.js          pré-initialisation synchrone : thème et classe i18n-pending (§10)
│   │   ├── articles.js         manifeste des articles (données seules)
│   │   ├── i18n.js             libellés d'interface FR/EN (données seules)
│   │   └── app.js              logique : langue, thème, liste, liens de traduction
│   └── img/                    images (articles, logo, favicon)
├── ui/
│   └── charte.md               charte graphique : seul fichier de référence de la DA (Inès)
└── docs/                       documentation projet (ADR, UX, architecture)
```

Règles :

- Toutes les URL internes sont **relatives** : `assets/…` depuis `index.html`, `../assets/…` et `../index.html` depuis `articles/`. Pas de `<base>`.
- `articles/` reste plat, sans sous-dossier : toutes les pages article ont la même profondeur, donc les mêmes chemins relatifs.
- Les fichiers de `assets/js/` sont soit des **données**, soit de la **logique**, jamais les deux. Ajouter un article ne touche que `articles.js` et `articles/`.
- **Charte graphique et jetons, chemins fixés** (amendement T21) :
  - la charte graphique est **un seul fichier Markdown, `ui/charte.md`** (racine du dépôt). Elle décrit la DA, les composants (sélecteurs, bandeau, `.noscript-notice`) et la correspondance avec les jetons. Aucune autre copie de la charte n'est tenue à jour ailleurs ;
  - les jetons CSS sont dans **`assets/css/tokens.css`** (fixé en T10, §7). La charte décrit les jetons, `tokens.css` les implémente : en cas d'écart, la charte fait foi et `tokens.css` est corrigé ;
  - `ui/charte.md` n'est chargé par aucune page. Publié avec le reste de la racine sur GitHub Pages, il est lisible en texte brut, ce qui est sans risque (aucun secret, aucune donnée personnelle).

### 3. Convention de slugs FR/EN

Un article est identifié par un **`id`** commun à toutes ses traductions. Le slug d'une version vaut `<id>.<lang>`, d'où le fichier `articles/<id>.<lang>.html`.

- `id` : ASCII minuscule, chiffres et tirets, regex `^[a-z0-9]+(-[a-z0-9]+)*$`, 60 caractères au plus. On le choisit une fois pour toutes, de préférence en anglais court et neutre (`stt-release`), et on ne le renomme jamais : il fait partie des URL publiques.
- `lang` : `fr` ou `en` (codes ISO 639-1, en minuscules).
- Exemple : `articles/stt-release.fr.html` et `articles/stt-release.en.html`.

Le chemin d'une traduction se **déduit** de l'`id` et de la langue, sans table de correspondance.

### 4. Manifeste des articles et lien entre traductions

Le manifeste est un **script JS classique** qui déclare un tableau dans un espace de noms global unique, `window.STT`. On le charge par `<script src>`, ce qui fonctionne en `file://`, contrairement à `fetch` d'un JSON.

```js
/* assets/js/articles.js : manifeste des articles. Données seules, aucune logique. */
window.STT = window.STT || {};
window.STT.articles = [
  {
    id: "stt-release",            // identifiant commun aux traductions, voir §3
    date: "2026-12-21",           // date de publication, ISO 8601 (AAAA-MM-JJ)
    versions: {                   // une clé par langue disponible : c'est le lien entre traductions
      fr: { title: "STT est sorti !", excerpt: "Le jeu STT est disponible…" },
      en: { title: "STT is out!",     excerpt: "The STT game is available…" }
    }
  }
];
```

Contrat :

| Champ | Type | Obligatoire | Règle |
| --- | --- | --- | --- |
| `id` | chaîne | oui | regex du §3, unique dans le manifeste |
| `date` | chaîne | oui | `AAAA-MM-JJ`. Affichage par `Intl.DateTimeFormat(lang, { dateStyle: "long", timeZone: "UTC" })` |
| `versions` | objet | oui | clés possibles : `fr`, `en`, au moins une présente |
| `versions.<lang>.title` | chaîne | oui | texte brut, sans HTML |
| `versions.<lang>.excerpt` | chaîne | oui | texte brut, sans HTML, 200 caractères au plus |

- **Lien entre traductions** : deux versions sont traductions l'une de l'autre si et seulement si elles sont dans la **même entrée** (même `id`). La traduction existe si `versions[lang]` existe, et son URL est `<id>.<lang>.html`.
- **Accueil** : les entrées qui ont une version dans la langue active, triées par `date` décroissante puis par `id`.
- **Page article** : le `<body>` porte `data-page="article" data-article-id="<id>" data-article-lang="<lang>"`. `app.js` retrouve l'entrée dans le manifeste et en déduit le lien « Lire en … », le bandeau de langue et la redirection lors d'un changement de langue (voir §6).
- **Accueil** : `<body data-page="home">`.
- **Ordre de chargement**, en bas du `<head>`, avec `defer` (qui préserve l'ordre) : `articles.js`, puis `i18n.js`, puis `app.js`. `preinit.js` est chargé avant, sans `defer` (§10).
- **`connect-src`** : le manifeste est chargé par `<script src>`, jamais par `fetch` ni `XMLHttpRequest`. Le site n'émet donc aucune requête de connexion, et la CSP fixe `connect-src 'none'` (§8). Charger un jour le manifeste par `fetch` imposerait `connect-src 'self'` et un nouvel ADR (abandon de `file://`).
- **Publier un article** : écrire `articles/<id>.<lang>.html` à partir de la page modèle, puis ajouter ou compléter l'entrée du manifeste. Une entrée sans fichier, ou l'inverse, est une erreur de publication. `app.js` journalise en console un `id` de page absent du manifeste et masque alors le lien de traduction.

### 5. Libellés d'interface traduits

- Dictionnaire en script classique `assets/js/i18n.js` : `window.STT.i18n = { fr: { "nav.home": "Accueil", … }, en: { "nav.home": "Home", … } }`. Les clés sont en notation pointée par zone (`nav.*`, `theme.*`, `lang.*`, `home.*`, `article.*`, `footer.*`).
- Dans le HTML, chaque élément traduisible porte :
  - `data-i18n="cle"` pour son texte, que `app.js` remplace par `textContent` ;
  - `data-i18n-attr="aria-label:cle;title:cle2"` pour ses attributs, via `setAttribute`, limité à une liste blanche : `aria-label`, `title`, `alt`, `placeholder`, `content`.
- Le texte statique du HTML est écrit **en français** : c'est la langue de repli, et la page reste lisible si JS est désactivé.
- Une clé absente dans la langue active retombe sur `fr`, puis sur la clé brute, avec un avertissement en console.
- Résolution de la langue d'interface (conforme au parcours) : `localStorage["stt.lang"]` si `fr` ou `en`, sinon `navigator.language` qui commence par `fr` ou `en`, sinon `fr`.
- Après chaque résolution ou changement, `document.documentElement.lang` prend la langue d'interface. Sur une page article, le conteneur `<article>` porte toujours `lang="<langue de l'article>"`.
- Les dates passent par `Intl.DateTimeFormat`, sans libellé de mois dans le dictionnaire.
- **Pas de flash de langue** (amendement T21, arbitrage A2 de `docs/ux/parcours.md`) : quand la langue résolue est `en`, les libellés `[data-i18n]` sont masqués par la classe `i18n-pending` jusqu'à l'application de la langue. Mécanisme détaillé au §10.2.

### 6. Comportement du sélecteur de langue sur une page article

```mermaid
flowchart TD
  A[Clic FR/EN] --> B[Écrire stt.lang dans localStorage]
  B --> C{Page article ?}
  C -->|non| D[Réappliquer les libellés et re-rendre la liste]
  C -->|oui| E{"versions[cible] existe dans le manifeste ?"}
  E -->|oui| F["Naviguer vers id.cible.html"]
  E -->|non| G[Réappliquer les libellés et afficher le bandeau, avec lien vers la liste]
```

Au chargement d'une page article dont la langue diffère de la langue d'interface, `app.js` affiche le bandeau défini par le parcours, sans redirection automatique : un lien direct reste respecté.

### 7. Thème appliqué avant le premier rendu

- Stockage : `localStorage["stt.theme"]` vaut `light` ou `dark`. **L'absence de clé signifie Auto** : choisir Auto supprime la clé.
- Application : attribut `data-theme="light|dark"` sur `<html>`. En Auto, pas d'attribut : le CSS suit `prefers-color-scheme`, ce qui gère **en direct** les changements système sans JS.
- **Script inline anti-flash**, identique à l'octet près dans toutes les pages, placé dans le `<head>` juste après `<meta charset>` et la balise CSP, **avant** les feuilles de style :

```html
<script>(function(){try{var t=localStorage.getItem("stt.theme");if(t==="light"||t==="dark"){document.documentElement.setAttribute("data-theme",t)}}catch(e){}})();</script>
```

Il est synchrone et s'exécute pendant l'analyse du `<head>`, avant la construction du `<body>` et donc avant tout rendu. Il ne fait que lire une valeur et la valider par liste blanche, puis poser un attribut. Le `try/catch` couvre le stockage indisponible (navigation privée, politique `file://`) : on reste alors en Auto.

- **Variables et cascade des thèmes dans `assets/css/tokens.css`** : ce fichier dédié définit tous les jetons (couleurs, typographie, espacements) et la cascade clair / sombre / auto ci-dessous. `assets/css/main.css` consomme ces variables par `var(--…)` **sans jamais les redéfinir**.
- **Chargement** : chaque page charge `tokens.css` puis `main.css` par deux balises `<link rel="stylesheet">`, dans cet ordre, après le script anti-flash. **Aucun `@import`** : on évite une requête sérielle, et tout problème de résolution en `file://`.

```html
<link rel="stylesheet" href="assets/css/tokens.css">  <!-- ../assets/css/tokens.css depuis articles/ -->
<link rel="stylesheet" href="assets/css/main.css">    <!-- ../assets/css/main.css depuis articles/ -->
```

- Cascade attendue dans `tokens.css`, dont le détail revient à Inès :

```css
:root { color-scheme: light; /* variables du thème clair */ }
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) { color-scheme: dark; /* variables du thème sombre */ }
}
:root[data-theme="dark"] { color-scheme: dark; /* variables du thème sombre */ }
```

Ajouter aussi `<meta name="color-scheme" content="light dark">` dans chaque page.

- `app.js` gère ensuite les boutons (`aria-pressed`), l'écriture et la suppression de la clé, et la mise à jour de l'attribut.

### 8. Règles de sécurité de base

1. **Aucun `innerHTML`, `outerHTML`, `insertAdjacentHTML` ni `document.write` avec des données**, y compris celles du manifeste et du dictionnaire. On construit le DOM avec `createElement`, `textContent` et `setAttribute`. Le HTML riche n'existe que dans le corps statique des articles, écrit par l'auteur.
2. **URL construites, jamais copiées** : `app.js` construit un `href` interne uniquement à partir d'un `id` qui passe la regex du §3 et d'une langue de la liste `fr`/`en`. Une entrée invalide est ignorée et journalisée en console.
3. **Valeurs lues dans `localStorage` validées par liste blanche** : `light`/`dark` pour le thème, `fr`/`en` pour la langue. Toute autre valeur est ignorée.
4. **Pas d'`eval`, de `new Function`, de `setTimeout` avec une chaîne, de gestionnaire inline (`onclick=`) ni d'attribut `style=`.** Le style dynamique passe par des classes ou des attributs `data-*`.
   - **Règle de code (avis de Yann, T18, provisoire)** : ni attribut `style`, ni élément `<style>` inline, ni `innerHTML`, dans aucune page ni aucun script. Aucun `<script>` inline non plus : tout script est un fichier de `assets/js/` chargé par `src`. Toute mise en forme passe par `tokens.css` et `main.css`.
5. **CSP de référence — PROVISOIRE**, d'après l'avis de Yann (T18), **en attente de sa confirmation**. Elle remplace la CSP précédente, qui autorisait le script anti-flash inline par son hash. Il n'y a plus de script inline : **ni hash, ni `'unsafe-inline'`**.

   | Directive | Valeur | Raison |
   | --- | --- | --- |
   | `default-src` | `'none'` | Tout est interdit par défaut ; chaque type de ressource est ouvert explicitement. |
   | `script-src` | `'self'` | Seuls les fichiers de `assets/js/` (`preinit.js`, `articles.js`, `i18n.js`, `app.js`). Aucun hash, aucun `'unsafe-inline'`, aucun `'unsafe-eval'`. |
   | `style-src` | `'self'` | Seuls `tokens.css` et `main.css`. Interdit `<style>` et l'attribut `style`. |
   | `img-src` | `'self'` | Images de `assets/img/`. Pas de `data:` : un favicon ou un pictogramme est un fichier. |
   | `font-src` | `'self'` | Aucune police web au lot L1 (§1) ; ouvre la voie à une police auto-hébergée. |
   | `connect-src` | **`'none'`** (tranché) | Le manifeste est chargé par `<script src>`, pas par `fetch` (§4). Aucune requête de connexion n'est émise. Passer à `'self'` seulement si un ADR introduit `fetch`. |
   | `base-uri` | `'none'` | Pas de `<base>` (§2) ; empêche d'en injecter une pour détourner les URL relatives. |
   | `form-action` | `'none'` | Le site n'a aucun formulaire. |
   | `object-src` | `'none'` | Ni `<object>` ni `<embed>`. |
   | `frame-ancestors` | `'none'` | Interdit l'affichage du site dans un cadre (clickjacking). **Sans effet en `<meta>`** : n'est appliquée que par en-tête HTTP (§9). |

   Complément conservé de la version acceptée, **à confirmer par Yann** : `require-trusted-types-for 'script'; trusted-types 'none'`. Ces directives **font respecter la règle 1 par le navigateur** : sur les navigateurs compatibles, une affectation de chaîne à `innerHTML` lève une exception. Les autres les ignorent sans casser la page. `preinit.js` et `app.js` n'utilisent que `setAttribute`, `classList` et `textContent`, compatibles avec ces directives.

   **Livraison par balise `<meta>`** (hébergement GitHub Pages, §9), identique dans toutes les pages, placée en premier dans le `<head>`, juste après `<meta charset>`. `frame-ancestors` en est **retirée** : elle y serait ignorée et le navigateur le signalerait en console.

   ```html
   <meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; font-src 'self'; connect-src 'none'; base-uri 'none'; form-action 'none'; object-src 'none'; require-trusted-types-for 'script'; trusted-types 'none'">
   ```

   - Limites des CSP en `<meta>` : `frame-ancestors`, `report-uri`/`report-to` et `sandbox` y sont sans effet, et la politique ne couvre que ce qui suit la balise (d'où sa place en tête du `<head>`). Voir §9 pour les en-têtes non réglables par `<meta>`.
   - Le script anti-flash n'étant plus inline, **aucun hash n'est à maintenir** : modifier `preinit.js` ne touche à aucune page.
6. **Liens externes** : `rel="noopener noreferrer"` sur tout lien vers un autre domaine, qu'il ouvre ou non un nouvel onglet. L'ouverture dans un nouvel onglet (`target="_blank"`) est une décision UX, et n'est pas recommandée par défaut.
7. **Aucune ressource tierce** (CDN, polices, analytics) : la CSP `'self'` l'interdit de toute façon.
8. **Aucun secret** dans le dépôt : le site n'en a pas besoin.
9. **Referrer-Policy — PROVISOIRE** (avis de Yann, T18) : `strict-origin-when-cross-origin`. Livrée par `<meta name="referrer" content="strict-origin-when-cross-origin">` dans chaque page, juste après la balise CSP. Cette politique est réglable par `<meta>` : elle s'applique pleinement sur GitHub Pages. Un lien externe ne reçoit que l'origine du blog, jamais le chemin de l'article ; les liens externes gardent en plus `rel="noopener noreferrer"` (règle 6).

### 9. Hébergement

- **Décision confirmée par le DP le 2026-12-21** : le site est hébergé sur **GitHub Pages**, publié depuis la **racine (`/`) de la branche `main`**, sans GitHub Actions ni étape de build.
- Le site est donc servi sous le sous-chemin `/blog-stt/`, ce qui justifie les **chemins relatifs uniquement** (§2).
- Le fichier **`.nojekyll`** à la racine désactive le traitement Jekyll de GitHub Pages, qui ignorerait sinon les fichiers et dossiers commençant par `_` et appliquerait un rendu non voulu.
- GitHub Pages ne permet pas de configurer d'en-têtes HTTP, d'où la CSP par balise `<meta>` (§8, règle 5).

#### 9.1 Choix de l'hébergeur (amendement T21)

| Option | Coût / effort | Valeur | Risques |
| --- | --- | --- | --- |
| **GitHub Pages (retenu)** | Nul : le dépôt est déjà sur GitHub, publication depuis `main` sans action ni compte de plus | HTTPS imposé sur `*.github.io`, déploiement par simple fusion sur `main`, aucun service tiers | **En-têtes HTTP non réglables** : `frame-ancestors`, `X-Content-Type-Options`, `Permissions-Policy` impossibles (voir 9.2) |
| Cloudflare Pages ou Netlify avec fichier `_headers` | Faible : un compte, la liaison au dépôt, un fichier `_headers` | Tous les en-têtes de sécurité, CSP par en-tête (donc `frame-ancestors` et rapports possibles) | Un service tiers de plus, des droits d'accès au dépôt à gérer, une configuration hors du dépôt (tableau de bord) |

**Décision** : **GitHub Pages**, avec livraison des politiques par `<meta>`. Raisons :

- c'est la décision du DP du 2026-12-21, et rien dans l'avis de Yann ne la rend intenable : la CSP, qui porte l'essentiel de la protection (aucun script tiers ni inline, aucune injection de HTML), s'applique par `<meta>` ;
- les protections perdues pèsent peu pour ce site : pas d'authentification, pas de formulaire, pas de donnée personnelle, pas de contenu déposé par des tiers. Le clickjacking n'a rien à faire déclencher (seuls les boutons de thème et de langue) ; `nosniff` protège surtout les sites qui servent des fichiers fournis par des utilisateurs ;
- le coût d'un second hébergeur (compte, accès au dépôt, configuration hors dépôt) n'est pas justifié au lot L1.

#### 9.2 Mode de livraison et limites

| Politique | Livraison sur GitHub Pages | Effective ? |
| --- | --- | --- |
| CSP (sauf `frame-ancestors`) | `<meta http-equiv="Content-Security-Policy">` (§8, règle 5) | Oui |
| `frame-ancestors 'none'` | Aucune : ignorée en `<meta>` | **Non** — risque accepté (voir ci-dessus) |
| Referrer-Policy `strict-origin-when-cross-origin` | `<meta name="referrer">` (§8, règle 9) | Oui |
| `X-Content-Type-Options: nosniff` | Aucune : pas d'équivalent `<meta>` | **Non**, sauf si GitHub Pages l'envoie de lui-même (à constater en recette par `curl -sI`, sans pouvoir le régler) |
| `Permissions-Policy` | Aucune : pas d'équivalent `<meta>` | **Non** — sans conséquence tant qu'aucun script tiers n'est chargé (la CSP l'interdit) |

En-tête du `<head>` de chaque page, dans cet ordre :

```html
<meta charset="utf-8">
<meta http-equiv="Content-Security-Policy" content="…§8, règle 5…">
<meta name="referrer" content="strict-origin-when-cross-origin">
<meta name="color-scheme" content="light dark">
<script src="assets/js/preinit.js"></script>  <!-- ../assets/js/preinit.js depuis articles/ ; synchrone, §10 -->
<link rel="stylesheet" href="assets/css/tokens.css">
<link rel="stylesheet" href="assets/css/main.css">
<script src="assets/js/articles.js" defer></script>
<script src="assets/js/i18n.js" defer></script>
<script src="assets/js/app.js" defer></script>
```

#### 9.3 Plan de repli : hébergeur avec `_headers`

Si Yann juge bloquante l'absence de `frame-ancestors` ou de `nosniff`, ou si le site gagne un formulaire, des commentaires ou un contenu embarqué, on migre vers **Cloudflare Pages** (ou Netlify), qui lit un fichier `_headers` à la racine. Ce fichier n'est **pas** créé au lot L1. Contrat prévu :

```text
/*
  Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; font-src 'self'; connect-src 'none'; base-uri 'none'; form-action 'none'; object-src 'none'; frame-ancestors 'none'; require-trusted-types-for 'script'; trusted-types 'none'
  Referrer-Policy: strict-origin-when-cross-origin
  X-Content-Type-Options: nosniff
  Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
```

La balise `<meta>` CSP reste alors dans les pages pour le mode `file://` ; les deux politiques sont identiques, hors `frame-ancestors`. La migration fait l'objet d'un nouvel ADR.

### 10. Pré-initialisation synchrone : `assets/js/preinit.js` (amendement T21)

Ce paragraphe **remplace** le bloc « Script inline anti-flash » du §7 (et sa CSP par hash du §8). Le reste du §7 (stockage, Auto par défaut, cascade de `tokens.css`, chargement des feuilles) reste en vigueur.

#### 10.1 Le fichier

- **Chemin** : `assets/js/preinit.js`. **Avis de Yann (T18), provisoire.**
- **Chargement** : `<script src="assets/js/preinit.js"></script>` (`../assets/js/preinit.js` depuis `articles/`), **synchrone** (ni `defer` ni `async`), dans le `<head>` après les balises `<meta>` (CSP, referrer, color-scheme) et **avant** `tokens.css` et `main.css`. Il s'exécute avant la construction du `<body>`, donc avant tout rendu.
- **Sans hash ni `'unsafe-inline'`** : il est autorisé par `script-src 'self'`, comme les autres scripts.
- **Contenu de référence** (logique seule, aucune donnée) :

```js
/* assets/js/preinit.js : thème et langue appliqués avant le premier rendu. Synchrone, sans dépendance. */
(function () {
  var d = document.documentElement;
  try {
    var t = localStorage.getItem("stt.theme");
    if (t === "light" || t === "dark") { d.setAttribute("data-theme", t); }
  } catch (e) {}
  var l = null;
  try { l = localStorage.getItem("stt.lang"); } catch (e) {}
  if (l !== "fr" && l !== "en") { l = /^en/i.test(navigator.language || "") ? "en" : "fr"; }
  if (l === "en") { d.classList.add("i18n-pending"); }
})();
```

- **Contraintes** : listes blanches `light|dark` pour `stt.theme` et `fr|en` pour `stt.lang`, toute autre valeur ignorée ; ni `innerHTML`, ni `eval`, ni `new Function`, ni écriture dans `localStorage` ; `try/catch` autour de chaque accès au stockage (navigation privée, `file://`). Il ne pose que `data-theme` et la classe `i18n-pending`.
- **Règle de résolution de la langue** : identique à celle d'`app.js` (§5). Toute modification de l'une se reporte dans l'autre.
- **Coût** : une requête bloquante de plus, sur un fichier de quelques centaines d'octets, mis en cache par le navigateur après la première page. Accepté en échange de la suppression du hash.

#### 10.2 Classe `i18n-pending` (arbitrage A2 de `docs/ux/parcours.md`)

Le flash FR → EN n'est pas accepté. Quand la langue résolue est `en`, les libellés traduisibles sont masqués, sans perte de place, jusqu'à l'application de la langue. En `fr`, le HTML statique est déjà juste : rien n'est masqué.

```mermaid
sequenceDiagram
  participant P as preinit.js (synchrone)
  participant C as main.css
  participant A as app.js (defer)
  P->>P: résout la langue (stt.lang, sinon navigator.language, sinon fr)
  alt langue = en
    P->>P: html.classList.add("i18n-pending")
    C->>C: [data-i18n] en visibility: hidden, révélation de secours à 1 s
    A->>A: applique les libellés EN, puis html[lang] = "en"
    A->>A: html.classList.remove("i18n-pending")
  else langue = fr
    P->>P: aucune classe posée
  end
```

1. **Pose** : `preinit.js` pose `i18n-pending` sur `<html>` **avant le rendu**, seulement si la langue résolue vaut `en`.
2. **Masquage** : `main.css` masque `[data-i18n]` sous `html.i18n-pending` par `visibility: hidden` (pas `display: none` : aucun décalage de mise en page). Le corps des articles n'est jamais masqué.
3. **Retrait** : `app.js` retire la classe **juste après** avoir appliqué les libellés et mis à jour `html[lang]`.
4. **Filet de sécurité** : si `app.js` échoue ou est bloqué, l'animation CSS `stt-i18n-reveal`, sans durée et retardée de 1 s, rend les libellés visibles (en français). La page n'est jamais bloquée.

Règles attendues dans `assets/css/main.css` (texte de `docs/ux/parcours.md`, A2) :

```css
html.i18n-pending [data-i18n] {
  visibility: hidden;
  animation: stt-i18n-reveal 0s linear 1s forwards;
}
@keyframes stt-i18n-reveal { to { visibility: visible; } }
```

- La règle `prefers-reduced-motion` de la charte annule les **durées**, jamais ce **délai** : elle ne doit ni poser `animation: none` sur `[data-i18n]`, ni modifier `animation-delay` (R2.6 du parcours).
- Sans JS, `preinit.js` ne s'exécute pas : aucune classe, le HTML français reste visible.
- Les boutons de langue (`FR`, `EN`) n'ont pas de `data-i18n` (R3.5 du parcours) : ils ne sont jamais masqués.
- Vérification : R2.1 à R2.7 de `docs/ux/parcours.md`. Pour R2.7, la recette ne vérifie plus de hash : la console ne doit afficher aucune erreur CSP.

### Séquence de chargement d'une page

```mermaid
sequenceDiagram
  participant N as Navigateur
  participant P as preinit.js (synchrone)
  participant D as articles.js / i18n.js
  participant A as app.js
  N->>N: analyse du head : meta CSP, meta referrer, meta color-scheme
  N->>P: chargement et exécution bloquants
  P->>N: data-theme posé sur html (ou rien = Auto), i18n-pending si langue = en
  N->>N: chargement de tokens.css puis main.css, analyse du body
  N->>D: exécution différée (defer, dans l'ordre)
  D->>N: window.STT.articles, window.STT.i18n
  N->>A: exécution différée
  A->>N: lang résolue, libellés appliqués, html lang mis à jour, i18n-pending retirée
  A->>N: accueil : liste rendue / article : lien de traduction ou bandeau
```

## Alternatives écartées

| Option | Coût / effort | Valeur | Raison du rejet |
| --- | --- | --- | --- |
| **Manifeste `articles.json` chargé par `fetch`** | Faible | Format de données pur, réutilisable | Échoue en `file://` sous Chrome/Edge et Firefox. Contraire au critère « ouvert dans un navigateur sans serveur ». |
| **Modules ES (`import`)** | Faible | Code mieux découpé | Bloqués en `file://` (CORS, origine `null`). |
| **Générateur statique (Jekyll, Eleventy, Hugo)** | Moyen | Gabarits, flux RSS, plan du site | Introduit une étape de build, explicitement exclue au lot L1. À reconsidérer si le blog dépasse une vingtaine d'articles (voir Conditions de révision). |
| **Liste des articles écrite en dur dans `index.html`, une par langue (`index.fr.html`, `index.en.html`)** | Faible | Fonctionne sans JS | Double la saisie, avec un risque de désynchronisation. La langue choisie ne pilote plus l'accueil sans redirection. Liens de traduction écrits à la main dans chaque article. |
| **Slugs traduits sans lien implicite (`sortie-de-stt.html` / `stt-release.html`)** | Faible | URL plus lisibles dans chaque langue | Le lien entre traductions demande alors une table explicite, une source d'erreur de plus. Gain SEO marginal pour un blog de projet. |
| **Sous-dossiers par langue (`fr/articles/…`, `en/articles/…`)** | Moyen | Structure classique de site multilingue | Profondeurs et chemins relatifs différents, deux accueils, deux manifestes ou un manifeste partagé plus loin dans l'arbre. Trop complexe pour deux langues. |
| **Script anti-flash inline autorisé par hash SHA-256** (version acceptée, remplacée en T21) | Faible, mais récurrent | Aucune requête de plus | Hash à recalculer et à reporter dans toutes les pages à chaque modification ; l'ajout de `i18n-pending` (A2) l'aurait changé. Avis de Yann (T18) : préférer un fichier externe, sans hash. Remplacé par `preinit.js` (§10). |
| **CSP avec `'unsafe-inline'`** | Nul | Aucune maintenance de hash | Annule l'essentiel de la protection contre l'injection de script. |
| **Accepter le flash de langue** (sans `i18n-pending`) | Nul | Aucun code | Rejeté par l'arbitrage A2 (T12) : chaque lecteur anglophone voit, ou entend au lecteur d'écran, les libellés français. |
| **Hébergeur avec `_headers` dès le lot L1** (Cloudflare Pages, Netlify) | Faible | En-têtes complets, `frame-ancestors` effectif | Service tiers et configuration hors dépôt, pour un gain faible sur un blog sans formulaire ni donnée. Plan de repli (§9.3). |
| **Charte dans `docs/ui/charte.md`** | Nul | Regroupée avec la documentation | `docs/ux/parcours.md` (T12) cite déjà `ui/charte.md` ; changer de chemin obligerait à reprendre le parcours. Retenu : `ui/charte.md` (§2). |

## Conséquences

### Positives

- Le site s'ouvre par double-clic sur `index.html`, sans serveur ni outil, et se déploie tel quel sur GitHub Pages, y compris sous un sous-chemin.
- Ajouter un article ou une traduction ne touche que deux fichiers. Le lien entre traductions se déduit de l'`id`.
- Pas de flash de thème. Le mode Auto suit le système en direct, en CSS pur.
- Pas de flash de langue : les libellés sont masqués par `i18n-pending` quand la langue résolue est `en`, avec un filet CSS à 1 s.
- La surface d'attaque est minimale : aucun tiers, aucun script inline, aucune injection de HTML depuis des données, CSP stricte sans hash ni `'unsafe-inline'`, Trusted Types là où le navigateur les gère.
- Plus aucun hash CSP à maintenir : `preinit.js` évolue sans toucher aux pages.

### Négatives et limites connues

- **Sans JS**, l'accueil n'affiche pas la liste et l'interface reste en français. Les pages article restent lisibles. Le message `<noscript>` bilingue de l'accueil est fixé par l'arbitrage A1 de `docs/ux/parcours.md`.
- **Requête bloquante de plus** : `preinit.js` est chargé de façon synchrone avant les feuilles de style. Son poids est négligeable et il est mis en cache.
- **En `en`, libellés invisibles jusqu'à `app.js`** : quelques dizaines de millisecondes en général, 1 s au plus si `app.js` échoue.
- **En-têtes non réglables sur GitHub Pages** : `frame-ancestors`, `X-Content-Type-Options` et `Permissions-Policy` ne sont pas appliqués (§9.2). Risque accepté, **sous réserve de la confirmation de Yann**.
- **CSP et Referrer-Policy provisoires** : elles reprennent l'avis de Yann (T18) et peuvent encore changer à sa confirmation.
- **Duplication du titre** d'un article entre le manifeste (pour la liste) et sa page HTML. C'est le prix de l'absence de build.
- **`file://` et `localStorage`** : Chrome et Edge partagent un même stockage entre tous les fichiers locaux. Le comportement de Firefox et Safari entre deux fichiers de dossiers différents (`index.html` et `articles/…`) reste **à vérifier** : la persistance entre pages pourrait n'y être garantie qu'une fois le site hébergé. Le repli reste correct, avec `navigator.language` et le thème Auto.
- **CSP `'self'` en `file://`** : la correspondance de `'self'` pour une origine `file:` dépend du navigateur. **À vérifier en recette** sur Chrome et Firefox. Si les scripts ou styles locaux sont bloqués, le correctif prévu est d'ajouter la source `file:` à `script-src`, `style-src` et `img-src`, ce qui est sans effet sur le site hébergé en https.

### Critères de vérification

1. Ouvrir `index.html` en `file://` sous Chrome et Firefox : la liste des articles de la langue active s'affiche, la console ne montre aucune erreur CSP, aucun `fetch` ni `import` n'est utilisé.
2. Choisir « Sombre », recharger, puis ouvrir un article : aucun flash clair, à vérifier en throttling CPU ×6 dans les DevTools.
3. Passer en Auto, puis basculer le thème système : la page suit sans rechargement.
4. Sur `articles/stt-release.fr.html`, choisir EN : navigation vers `stt-release.en.html`. Sur un article sans traduction, le bandeau s'affiche.
5. `grep -rnE "innerHTML|outerHTML|insertAdjacentHTML|document\.write|eval\(|new Function|onclick=|style=|<style|<script>" index.html articles assets` ne renvoie rien (`<script>` sans attribut signale un script inline).
6. Tous les liens `href="http…"` vers un autre domaine portent `rel="noopener noreferrer"`.
7. La console n'affiche aucune erreur CSP, ni en `file://` ni sur GitHub Pages. La CSP ne contient ni `sha256-`, ni `'unsafe-inline'`, ni `frame-ancestors` (cette dernière étant ignorée en `<meta>`).
8. Chaque page charge `preinit.js` sans `defer` ni `async`, avant `tokens.css` ; chaque page porte la balise CSP puis `<meta name="referrer" content="strict-origin-when-cross-origin">`.
9. Langue résolue `en` : `<html>` porte `i18n-pending` jusqu'à l'exécution d'`app.js`, puis ne la porte plus ; langue `fr` : jamais (R2.1 à R2.6 de `docs/ux/parcours.md`).
10. `ui/charte.md` existe et c'est le seul fichier de charte du dépôt ; `assets/css/tokens.css` existe.

### Conditions de révision

- Plus de 20 articles environ, besoin d'un flux RSS ou Atom, d'un plan du site ou de pages générées par étiquette : envisager un générateur statique (nouvel ADR).
- Ajout d'une troisième langue : le format reste valable (une clé de plus dans `versions` et `i18n`), mais il faudra revoir le sélecteur et le bandeau.
- Abandon de l'exigence `file://` : `articles.json` et les modules ES redeviennent possibles (avec `connect-src 'self'`).
- Confirmation de Yann qui modifie la CSP, ou qui juge bloquants `frame-ancestors` ou `nosniff` : amender le §8, ou migrer vers un hébergeur avec `_headers` (§9.3).
- Ajout d'un formulaire, de commentaires, d'un contenu embarqué ou d'un script tiers : revoir l'hébergeur et la CSP (nouvel ADR).

## Historique

- 2026-12-21 : ADR accepté par le DP.
- 2026-12-21 : amendement (T10), sur décision du DP du 2026-12-21 : les variables de thème (couleurs, typographie, espacements) et la cascade clair / sombre / auto passent dans un fichier dédié `assets/css/tokens.css`, chargé par `<link rel="stylesheet">` avant `assets/css/main.css` dans chaque page, sans `@import`. `main.css` consomme ces variables sans les redéfinir. Sections modifiées : §2, §7 et séquence de chargement.
- 2026-12-21 : amendement (T21, remplace T13). (1) Mécanisme `i18n-pending` de l'arbitrage A2 (T12), avec le filet `stt-i18n-reveal` dans `main.css` (§5, §10.2). (2) Avis **provisoire** de Yann (T18), en attente de sa confirmation : script anti-flash externalisé dans `assets/js/preinit.js`, synchrone, sans hash ni `'unsafe-inline'` (§10.1) ; CSP de référence directive par directive, `connect-src 'none'` tranché (§8, règle 5) ; Referrer-Policy `strict-origin-when-cross-origin` (§8, règle 9) ; règle de code sans `style`, `<style>` inline ni `innerHTML` (§8, règle 4). (3) Hébergeur GitHub Pages maintenu et justifié, livraison par `<meta>` et limites, plan de repli `_headers` (§9.1 à 9.3). (4) Chemin de la charte fixé : `ui/charte.md`, à côté de `assets/css/tokens.css` (§2). Le §7 n'est pas modifié ; son bloc de script inline est remplacé par le §10. Sections modifiées : en-tête, §1, §2, §4, §5, §8, §9, §10 (nouveau), séquence de chargement, alternatives, conséquences, critères, conditions de révision.
