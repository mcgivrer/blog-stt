# ADR 0001 — Stack statique, arborescence, manifeste d'articles et i18n

- **Statut** : accepté
- **Date de décision** : 2026-12-21
- **Décideur** : DP
- **Auteur** : Hugo (architecte)
- **Lot** : L1 « Initialisation du blog STT »
- **Références** : `docs/ux/parcours.md` (parcours et liste de contrôle a11y)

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
- JS vanilla en **scripts classiques** (`<script src defer>`), sans module ES, sans dépendance, sans CDN.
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
│   │   ├── articles.js         manifeste des articles (données seules)
│   │   ├── i18n.js             libellés d'interface FR/EN (données seules)
│   │   └── app.js              logique : langue, thème, liste, liens de traduction
│   └── img/                    images (articles, logo, favicon)
└── docs/                       documentation projet (ADR, UX, architecture)
```

Règles :

- Toutes les URL internes sont **relatives** : `assets/…` depuis `index.html`, `../assets/…` et `../index.html` depuis `articles/`. Pas de `<base>`.
- `articles/` reste plat, sans sous-dossier : toutes les pages article ont la même profondeur, donc les mêmes chemins relatifs.
- Les fichiers de `assets/js/` sont soit des **données**, soit de la **logique**, jamais les deux. Ajouter un article ne touche que `articles.js` et `articles/`.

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
- **Ordre de chargement**, en bas du `<head>`, avec `defer` (qui préserve l'ordre) : `articles.js`, puis `i18n.js`, puis `app.js`.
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
5. **CSP par balise `<meta>`**, car GitHub Pages ne permet pas d'en-têtes. Elle est identique dans toutes les pages et placée en premier dans le `<head>`, après `<meta charset>` :

   ```html
   <meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' 'sha256-<HASH_DU_SCRIPT_ANTI_FLASH>'; style-src 'self'; img-src 'self'; font-src 'self'; connect-src 'none'; object-src 'none'; base-uri 'none'; form-action 'none'; require-trusted-types-for 'script'; trusted-types 'none'">
   ```

   - Le seul script inline autorisé est le script anti-flash, par son **hash SHA-256**, sans `'unsafe-inline'`. Calcul du hash sur le contenu exact entre `<script>` et `</script>` : `printf '%s' '<contenu>' | openssl dgst -sha256 -binary | openssl base64 -A`. **Toute modification du script oblige à recalculer le hash et à le reporter dans toutes les pages.** En cas d'écart, la console du navigateur affiche le hash attendu.
   - `require-trusted-types-for 'script'` et `trusted-types 'none'` **font respecter la règle 1 par le navigateur** : sur les navigateurs compatibles, une affectation de chaîne à `innerHTML` lève une exception. Les autres ignorent ces directives sans casser la page.
   - Limites des CSP en `<meta>` : `frame-ancestors`, `report-uri` et `sandbox` y sont sans effet. On l'accepte pour un blog sans donnée sensible.
6. **Liens externes** : `rel="noopener noreferrer"` sur tout lien vers un autre domaine, qu'il ouvre ou non un nouvel onglet. L'ouverture dans un nouvel onglet (`target="_blank"`) est une décision UX, et n'est pas recommandée par défaut.
7. **Aucune ressource tierce** (CDN, polices, analytics) : la CSP `'self'` l'interdit de toute façon.
8. **Aucun secret** dans le dépôt : le site n'en a pas besoin.

### 9. Hébergement

- **Décision confirmée par le DP le 2026-12-21** : le site est hébergé sur **GitHub Pages**, publié depuis la **racine (`/`) de la branche `main`**, sans GitHub Actions ni étape de build.
- Le site est donc servi sous le sous-chemin `/blog-stt/`, ce qui justifie les **chemins relatifs uniquement** (§2).
- Le fichier **`.nojekyll`** à la racine désactive le traitement Jekyll de GitHub Pages, qui ignorerait sinon les fichiers et dossiers commençant par `_` et appliquerait un rendu non voulu.
- GitHub Pages ne permet pas de configurer d'en-têtes HTTP, d'où la CSP par balise `<meta>` (§8, règle 5).

### Séquence de chargement d'une page

```mermaid
sequenceDiagram
  participant N as Navigateur
  participant H as head (inline)
  participant D as articles.js / i18n.js
  participant A as app.js
  N->>H: analyse du head : CSP, puis script anti-flash
  H->>N: data-theme posé sur html (ou rien = Auto)
  N->>N: chargement de tokens.css puis main.css, analyse du body
  N->>D: exécution différée (defer, dans l'ordre)
  D->>N: window.STT.articles, window.STT.i18n
  N->>A: exécution différée
  A->>N: lang résolue, libellés appliqués, html lang mis à jour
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
| **Script anti-flash externe et bloquant (`<script src>` sans `defer` dans le `<head>`)** | Faible | Pas de hash CSP à maintenir | Une requête bloquante de plus. Le brief demande un script inline. Reste le plan de repli si la maintenance du hash pose problème. |
| **CSP avec `'unsafe-inline'`** | Nul | Aucune maintenance de hash | Annule l'essentiel de la protection contre l'injection de script. |

## Conséquences

### Positives

- Le site s'ouvre par double-clic sur `index.html`, sans serveur ni outil, et se déploie tel quel sur GitHub Pages, y compris sous un sous-chemin.
- Ajouter un article ou une traduction ne touche que deux fichiers. Le lien entre traductions se déduit de l'`id`.
- Pas de flash de thème. Le mode Auto suit le système en direct, en CSS pur.
- La surface d'attaque est minimale : aucun tiers, aucune injection de HTML depuis des données, CSP stricte, Trusted Types là où le navigateur les gère.

### Négatives et limites connues

- **Sans JS**, l'accueil n'affiche pas la liste et l'interface reste en français. Les pages article restent lisibles. Il faut un message `<noscript>` bilingue sur l'accueil (à préciser par Oscar).
- **Flash de langue possible** : le HTML statique est en français et les libellés anglais n'arrivent qu'après les scripts `defer`. Sur des pages légères, c'est en général invisible. À observer en recette.
- **Hash CSP à maintenir** à chaque modification du script anti-flash, et ce script doit rester identique dans toutes les pages. Le copier depuis la page modèle, sans le retaper.
- **Duplication du titre** d'un article entre le manifeste (pour la liste) et sa page HTML. C'est le prix de l'absence de build.
- **`file://` et `localStorage`** : Chrome et Edge partagent un même stockage entre tous les fichiers locaux. Le comportement de Firefox et Safari entre deux fichiers de dossiers différents (`index.html` et `articles/…`) reste **à vérifier** : la persistance entre pages pourrait n'y être garantie qu'une fois le site hébergé. Le repli reste correct, avec `navigator.language` et le thème Auto.
- **CSP `'self'` en `file://`** : la correspondance de `'self'` pour une origine `file:` dépend du navigateur. **À vérifier en recette** sur Chrome et Firefox. Si les scripts ou styles locaux sont bloqués, le correctif prévu est d'ajouter la source `file:` à `script-src`, `style-src` et `img-src`, ce qui est sans effet sur le site hébergé en https.

### Critères de vérification

1. Ouvrir `index.html` en `file://` sous Chrome et Firefox : la liste des articles de la langue active s'affiche, la console ne montre aucune erreur CSP, aucun `fetch` ni `import` n'est utilisé.
2. Choisir « Sombre », recharger, puis ouvrir un article : aucun flash clair, à vérifier en throttling CPU ×6 dans les DevTools.
3. Passer en Auto, puis basculer le thème système : la page suit sans rechargement.
4. Sur `articles/stt-release.fr.html`, choisir EN : navigation vers `stt-release.en.html`. Sur un article sans traduction, le bandeau s'affiche.
5. `grep -rnE "innerHTML|outerHTML|insertAdjacentHTML|document\.write|eval\(|new Function|onclick=|style=" index.html articles assets` ne renvoie rien.
6. Tous les liens `href="http…"` vers un autre domaine portent `rel="noopener noreferrer"`.
7. Le hash de la CSP correspond au script inline, sans erreur « Refused to execute inline script » dans la console.

### Conditions de révision

- Plus de 20 articles environ, besoin d'un flux RSS ou Atom, d'un plan du site ou de pages générées par étiquette : envisager un générateur statique (nouvel ADR).
- Ajout d'une troisième langue : le format reste valable (une clé de plus dans `versions` et `i18n`), mais il faudra revoir le sélecteur et le bandeau.
- Abandon de l'exigence `file://` : `articles.json` et les modules ES redeviennent possibles.

## Historique

- 2026-12-21 : ADR accepté par le DP.
- 2026-12-21 : amendement (T10), sur décision du DP du 2026-12-21 : les variables de thème (couleurs, typographie, espacements) et la cascade clair / sombre / auto passent dans un fichier dédié `assets/css/tokens.css`, chargé par `<link rel="stylesheet">` avant `assets/css/main.css` dans chaque page, sans `@import`. `main.css` consomme ces variables sans les redéfinir. Sections modifiées : §2, §7 et séquence de chargement.
