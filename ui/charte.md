# Charte UI — blog STT

Relevé de la direction artistique « lanceur » (`https://mcgivrer.github.io/csblog/stt/lanceur`) et traduction en jetons CSS.
Jetons : [`ui/assets/css/tokens.css`](assets/css/tokens.css). Parcours et exigences : [`docs/ux/parcours.md`](../docs/ux/parcours.md).

> **Limite du relevé (à lire en premier).** Pendant la tâche T1, l'accès réseau à la page de référence n'a pas été autorisé. Le relevé s'appuie sur la **charte graphique McGivrer** (blog `csblog`, dont la page « lanceur » fait partie), version web sombre extraite de `index.html`. Palette, polices, échelle d'espacement, rayons et composants viennent de cette charte. Les tailles de police, les ombres et les effets marqués *« proposé »* sont des valeurs choisies pour la DA, pas relevées sur la page. Une vérification visuelle sur la page « lanceur » reste à faire (voir §9).

## 1. Esprit de la DA

Esthétique **terminal / poste de contrôle** : fond bleu nuit profond, texte clair, accents **ambre** (marque, actions) et **cyan** (données, liens, étiquettes). Titres et libellés en police à chasse fixe, texte de lecture en sans-serif. Formes **anguleuses** (aucun arrondi), coins « en équerre » sur les blocs importants, filets fins, trame en grille discrète et voile CRT (lignes de balayage) en option décorative.

## 2. Palette

### 2.1 Thème sombre — fidèle à la DA

| Jeton de palette | Valeur | Jeton sémantique | Usage |
| --- | --- | --- | --- |
| `--palette-navy-950` | `#0b1220` | `--color-bg`, `--color-on-accent` | Fond de page ; texte sur ambre |
| `--palette-navy-900` | `#0e1729` | `--color-bg-alt` | Trame, bandes, blocs de code |
| `--palette-navy-850` | `#0f1a30` | `--color-surface` | Cartes, panneaux, header |
| `--palette-navy-700` | `#25375c` | `--color-border` | Filets **décoratifs** seulement |
| `--palette-slate-500` | `#5d6f92` | `--color-border-strong` | Contour des composants (boutons fantômes, sélecteurs) |
| `--palette-slate-400` | `#7d8fb3` | `--color-text-subtle` | Dates, métadonnées *(ajout, voir §2.3)* |
| `--palette-slate-300` | `#8ea0c4` | `--color-text-body` | Paragraphes |
| `--palette-snow-100` | `#e8edf5` | `--color-text` | Titres, texte fort |
| `--palette-amber-400` | `#ffb454` | `--color-accent`, `--color-focus` | Marque, CTA, eyebrow, survol des liens, focus |
| `--palette-amber-600` | `#a97a3d` | `--color-accent-dim` | Numéros de section |
| `--palette-cyan-300` | `#5eead4` | `--color-link`, `--color-data` | Liens, étiquettes, données |

### 2.2 Thème clair — dérivé

Règle de dérivation : **mêmes rôles, même hiérarchie, luminosité inversée**. L'ambre et le cyan d'origine sont trop clairs pour servir de texte sur fond clair : ils restent en **remplissage** (bouton, étiquette), et une variante foncée « encre » les remplace pour le **texte** et le focus.

| Jeton de palette | Valeur | Jeton sémantique | Usage |
| --- | --- | --- | --- |
| `--palette-paper-50` | `#f6f7fb` | `--color-bg` | Fond de page |
| `--palette-paper-100` | `#eef1f7` | `--color-bg-alt` | Trame, blocs de code |
| `--palette-white` | `#ffffff` | `--color-surface` | Cartes, panneaux, header |
| `--palette-paper-300` | `#d8dee9` | `--color-border` | Filets décoratifs |
| `--palette-ink-500` | `#6b7690` | `--color-border-strong` | Contour des composants |
| `--palette-ink-550` | `#5f6b85` | `--color-text-subtle` | Dates, métadonnées *(ajout, voir §2.3)* |
| `--palette-ink-600` | `#46536b` | `--color-text-body` | Paragraphes |
| `--palette-ink-900` | `#121826` | `--color-text`, `--color-on-accent` | Titres, texte sur ambre/cyan |
| `--palette-amber-400` | `#ffb454` | `--color-accent`, `--color-button-bg` | **Remplissage uniquement** |
| `--palette-amber-900` | `#92400e` | `--color-accent-text`, `--color-focus`, `--color-link-hover` | Accent en texte, focus, survol |
| `--palette-cyan-300` | `#5eead4` | `--color-tag-bg` | **Remplissage uniquement** (étiquettes) |
| `--palette-cyan-800` | `#0f766e` | `--color-link`, `--color-data` | Liens, données |

### 2.3 Écarts à la charte d'origine (pour l'accessibilité)

- Le gris secondaire d'origine `#5d6f92` donne **3.70:1** sur `#0b1220` et **3.43:1** sur `#0f1a30` : insuffisant pour du texte. Il est **conservé pour les contours de composants** (≥ 3:1) et remplacé, pour le texte secondaire, par `#7d8fb3` (5.75:1).
- En clair, `#6b7690` donne **4.25:1** sur `#f6f7fb` : insuffisant pour du texte. Il sert aux **contours** ; le texte secondaire passe à `#5f6b85` (4.99:1).
- `--palette-navy-700` (`#25375c`, 1.59:1) et `--palette-paper-300` sont réservés aux filets **décoratifs**. Tout contour qui identifie un composant utilise `--color-border-strong`.
- En clair, `--palette-amber-600` (`#a97a3d`) ne donne que 3.54:1 : il n'est pas utilisé ; `--color-accent-dim` pointe sur `#92400e`.

## 3. Typographies

| Rôle | Police | Poids | Taille (jeton) | Interligne | Particularités |
| --- | --- | --- | --- | --- | --- |
| Titre de page `h1` | JetBrains Mono | 800 | `--font-size-2xl` (30–44 px, fluide) | 1.2 | tracking `-0.01em` |
| Titre de section `h2` | JetBrains Mono | 700 | `--font-size-xl` (26 px) | 1.2 | précédé du numéro de section en `--color-accent-dim` |
| Sous-titre `h3` | JetBrains Mono | 700 | `--font-size-lg` (20 px) | 1.2 | |
| Eyebrow / catégorie | JetBrains Mono | 400 | `--font-size-sm` (14 px) | 1.5 | MAJUSCULES, tracking `0.12em`, couleur accent |
| Navigation, boutons, sélecteurs | JetBrains Mono | 500 | `--font-size-sm` | 1.5 | |
| Texte de lecture | Inter | 400 | `--font-size-body` (17 px) | 1.75 | colonne ≤ 42 rem |
| Citation | Inter italique | 400 | `--font-size-body` | 1.75 | filet gauche ambre |
| Méta (date, langue), légende | JetBrains Mono | 400 | `--font-size-xs` / `--font-size-sm` | 1.5 | `--color-text-subtle` |
| Code | JetBrains Mono | 400 | `--font-size-sm` | 1.5 | fond `--color-bg-alt` |

Familles et rôles relevés dans la charte ; tailles exactes *proposées* (non relevées sur la page).

### 3.1 Source et licence des polices

| Police | Source | Licence | Remarque |
| --- | --- | --- | --- |
| **JetBrains Mono** | Google Fonts (`fonts.google.com/specimen/JetBrains+Mono`) ; dépôt officiel `github.com/JetBrains/JetBrainsMono` | SIL Open Font License 1.1 | Libre, auto-hébergement autorisé |
| **Inter** | Google Fonts (`fonts.google.com/specimen/Inter`) ; dépôt officiel `github.com/rsms/inter` | SIL Open Font License 1.1 | Libre, auto-hébergement autorisé |

Les piles de repli (`ui-monospace…`, `system-ui…`) donnent un rendu correct si les polices ne chargent pas.

**Recommandation :** auto-héberger les deux polices en `woff2` (sous-ensemble latin) avec `font-display: swap`, plutôt que d'appeler `fonts.googleapis.com`. Cela évite une requête vers un tiers (vie privée, RGPD) et garde le blog consultable hors ligne. Il faut joindre le fichier `OFL.txt` à côté des fontes. Décision à confirmer par Hugo (architecture) et Yann (sécurité).

## 4. Espacements, grille et formes

| Jeton | Valeur | Usage type |
| --- | --- | --- |
| `--space-1` | 4 px | micro-ajustements (icône/libellé) |
| `--space-2` | 8 px | écart entre éléments en ligne |
| `--space-3` | 14 px | padding de bouton, étiquette |
| `--space-4` | 20 px | gouttière, padding de carte (mobile) |
| `--space-5` | 28 px | padding de carte, pas de la grille de fond |
| `--space-6` | 40 px | séparation de sections |
| `--space-7` | 56 px | marges de hero / grandes ruptures |

L'échelle `8 · 14 · 20 · 28 · 40 · 56` vient de la charte ; le pas de 4 px est un ajout.

- **Conteneur** : `--layout-max-width` 72 rem, colonne de lecture `--layout-reading-width` 42 rem *(proposé)*.
- **Rupture responsive** : 680 px (charte). En dessous : header compact, une colonne. Aucun débordement à 320 px.
- **Rayons** : `0` partout (`--radius`). Pas de forme arrondie, pas de pilule.
- **Bordures** : 1 px (`--border-width`), 2 px pour l'accent ou l'état actif.
- **Zones tactiles** : ≥ 44×44 px (`--tap-target-min`).

## 5. Effets visuels

| Effet | Thème sombre | Thème clair | Jeton |
| --- | --- | --- | --- |
| Trame en grille (pas 28 px) | filets `#25375c` à 35 % | filets `#d8dee9` à 60 % | `--bg-grid` |
| Voile CRT (lignes de balayage) | calque fixe, `pointer-events: none`, opacité 0.5 | désactivé | `--crt-scanlines`, `--crt-opacity` |
| Halo d'accent (survol de CTA, logo) | `0 0 12px` ambre à 35 % | aucun | `--glow-accent`, `--text-glow` |
| Ombre de panneau | aucune (filets uniquement) | légère, 2 niveaux | `--shadow-panel` |
| Coins en équerre (header, cartes mises en avant) | pseudo-éléments `::before/::after`, 14 px, `--color-accent` | idem avec `--color-accent-text` | `--corner-bracket-size` |

Le voile CRT et la trame viennent de la charte ; les valeurs exactes sont *proposées*.

- Animations limitées à `transform` et `opacity`, durées `--duration-*` (120 / 200 / 400 ms).
- `prefers-reduced-motion: reduce` met toutes les durées à 0. `prefers-contrast: more` retire le voile CRT et les halos.
- Les animations lourdes de l'accueil McGivrer (réseau de neurones, oscilloscope, globe 3D) ne sont **pas reprises** : la charte les réserve à `index.html` du site personnel.

## 6. Composants récurrents

### Header
Bandeau pleine largeur sur `--color-surface`, filet bas `--color-border`, coins en équerre ambre. À gauche, le titre du blog en JetBrains Mono 800, couleur `--color-text`, avec le préfixe ambre (`>` ou `STT_`). À droite, le sélecteur de thème (Clair / Sombre / Auto) et le sélecteur de langue (FR / EN), en boutons fantômes. Sous 680 px, les sélecteurs passent en icônes avec `aria-label`. Contenu dans un `<header>` avec `<nav>`.

### Cartes d'article (liste de l'accueil)
Bloc `--color-surface`, bordure `--color-border`, angle droit, padding `--space-5`. Contenu : eyebrow (date · langue) en `--color-text-subtle`, titre `h2` en `--color-text`, extrait en `--color-text-body`, lien « Lire l'article : <titre> » en `--color-link`. Au survol ou au focus, la bordure passe à `--color-accent` et la carte monte de 2 px (`transform`). Toute la carte est cliquable via le lien du titre (pseudo-élément étendu), pas via un `onclick`.

### Boutons
- **Primaire** : fond `--color-button-bg` (ambre), texte `--color-button-text`, bordure 1 px `--color-button-border`, MAJUSCULES mono 500, padding `--space-2` × `--space-4`, hauteur ≥ 44 px. Survol : `--glow-accent` (sombre) ou soulignement (clair).
- **Fantôme** (sélecteurs) : fond transparent, texte `--color-button-ghost-text`, bordure `--color-border-strong`. État actif (`aria-pressed="true"`) : bordure 2 px `--color-accent` et fond `--color-bg-alt`. L'état ne repose pas que sur la couleur : un repère `■` ou un soulignement l'accompagne.
- **Désactivé** : opacité 0.5 et `cursor: not-allowed`. Ce cas est exempté du contraste WCAG, mais à éviter quand c'est possible.

### Liens
Couleur `--color-link`, toujours soulignés dans le texte courant (`text-underline-offset: 0.2em`), survol `--color-link-hover`. Lien de retour « ← Retour à la liste des articles » en mono.

### Étiquettes (tags)
Mono `--font-size-xs` en MAJUSCULES. En sombre : texte cyan sur fond transparent, bordure cyan. En clair : fond cyan `#5eead4`, texte `#121826`, bordure `#0f766e`.

### Bandeau d'information (article dans une autre langue)
Bloc `--color-bg-alt`, filet gauche 2 px `--color-accent`, texte `--color-text-body`, lien d'action `--color-link`. Le bandeau porte `role="status"` s'il apparaît après un changement de langue.

### Focus
`outline: var(--focus-width) solid var(--color-focus); outline-offset: var(--focus-offset);` sur `:focus-visible`, pour tous les éléments interactifs. Le décalage place le contour sur le fond de page, ce qui garantit le contraste même sur un bouton ambre.

### Footer
Filet haut `--color-border`, fond `--color-bg`, texte mono `--font-size-xs` en `--color-text-subtle`. Contenu : « Projet STT — mcgivrer », l'année, puis les liens (site personnel, contact) en `--color-link`. Rappel du thème et de la langue actifs en option.

### Description visuelle (en l'absence de capture)

```text
┌⌐────────────────────────────────────────────────────────────¬┐   ← coins ambre
│ >STT_BLOG                         [ CLAIR ][■SOMBRE][ AUTO ]  │   header surface
│                                   [■FR ][ EN ]               │
└⌙────────────────────────────────────────────────────────────⌐┘
  // ANNONCE · 2026-12-21 · FR                                       eyebrow ambre
  STT est sorti                                                      h1 mono 800
  Texte de lecture en Inter, gris bleuté, interligne 1.75 …          corps

  ┌──────────────────────────────────────┐
  │ 2026-12-21 · FR                      │   carte surface, filet navy-700
  │ STT est sorti                        │
  │ Extrait en Inter…                    │
  │ Lire l'article : STT est sorti →     │   lien cyan souligné
  └──────────────────────────────────────┘
───────────────────────────────────────────────────────────────────
  Projet STT — mcgivrer · 2026 · site · contact                     footer mono
```

## 7. Contrastes WCAG 2.1 AA

Seuils : texte normal ≥ 4.5:1 ; texte large (≥ 24 px, ou ≥ 18.66 px en gras), composants et focus ≥ 3:1. Calcul selon la formule de luminance relative WCAG 2.1, arrondi à deux décimales par défaut.

### 7.1 Thème sombre

| Premier plan | Fond | Usage | Ratio | Seuil | Résultat |
| --- | --- | --- | --- | --- | --- |
| `#e8edf5` text | `#0b1220` bg | titres, texte fort | 15.93 | 4.5 | ✅ |
| `#e8edf5` text | `#0f1a30` surface | titres de carte | 14.75 | 4.5 | ✅ |
| `#e8edf5` text | `#0e1729` bg-alt | code, bandeau | 15.23 | 4.5 | ✅ |
| `#8ea0c4` text-body | `#0b1220` bg | paragraphes | 7.11 | 4.5 | ✅ |
| `#8ea0c4` text-body | `#0f1a30` surface | extraits | 6.59 | 4.5 | ✅ |
| `#8ea0c4` text-body | `#0e1729` bg-alt | bandeau | 6.80 | 4.5 | ✅ |
| `#7d8fb3` text-subtle | `#0b1220` bg | dates, footer | 5.75 | 4.5 | ✅ |
| `#7d8fb3` text-subtle | `#0f1a30` surface | méta de carte | 5.33 | 4.5 | ✅ |
| `#7d8fb3` text-subtle | `#0e1729` bg-alt | méta | 5.50 | 4.5 | ✅ |
| `#5eead4` link | `#0b1220` bg | liens | 12.65 | 4.5 | ✅ |
| `#5eead4` link | `#0f1a30` surface | liens de carte | 11.72 | 4.5 | ✅ |
| `#5eead4` link | `#0e1729` bg-alt | lien du bandeau | 12.10 | 4.5 | ✅ |
| `#ffb454` accent / link-hover | `#0b1220` bg | eyebrow, survol | 10.62 | 4.5 | ✅ |
| `#ffb454` accent | `#0f1a30` surface | survol en carte, ghost | 9.84 | 4.5 | ✅ |
| `#ffb454` accent | `#0e1729` bg-alt | | 10.15 | 4.5 | ✅ |
| `#a97a3d` accent-dim | `#0b1220` bg | numéros de section | 4.94 | 4.5 | ✅ |
| `#a97a3d` accent-dim | `#0f1a30` surface | | 4.57 | 4.5 | ✅ |
| `#0b1220` button-text | `#ffb454` button-bg | bouton primaire | 10.62 | 4.5 | ✅ |
| `#5d6f92` border-strong | `#0b1220` bg | contour de composant | 3.70 | 3 | ✅ |
| `#5d6f92` border-strong | `#0f1a30` surface | contour dans le header | 3.43 | 3 | ✅ |
| `#ffb454` focus | `#0b1220` bg | contour de focus | 10.62 | 3 | ✅ |
| `#ffb454` focus | `#0f1a30` surface | focus dans le header/carte | 9.84 | 3 | ✅ |
| `#5eead4` tag-border | `#0b1220` bg | étiquette | 12.65 | 3 | ✅ |
| ~~`#5d6f92`~~ muted-2 d'origine | `#0b1220` bg | texte secondaire | 3.70 | 4.5 | ❌ → remplacé par `#7d8fb3` |

### 7.2 Thème clair

| Premier plan | Fond | Usage | Ratio | Seuil | Résultat |
| --- | --- | --- | --- | --- | --- |
| `#121826` text | `#f6f7fb` bg | titres, texte fort | 16.56 | 4.5 | ✅ |
| `#121826` text | `#ffffff` surface | titres de carte | 17.73 | 4.5 | ✅ |
| `#121826` text | `#eef1f7` bg-alt | code, bandeau | 15.67 | 4.5 | ✅ |
| `#46536b` text-body | `#f6f7fb` bg | paragraphes | 7.24 | 4.5 | ✅ |
| `#46536b` text-body | `#ffffff` surface | extraits | 7.75 | 4.5 | ✅ |
| `#46536b` text-body | `#eef1f7` bg-alt | bandeau | 6.85 | 4.5 | ✅ |
| `#5f6b85` text-subtle | `#f6f7fb` bg | dates, footer | 4.99 | 4.5 | ✅ |
| `#5f6b85` text-subtle | `#ffffff` surface | méta de carte | 5.34 | 4.5 | ✅ |
| `#5f6b85` text-subtle | `#eef1f7` bg-alt | méta | 4.72 | 4.5 | ✅ |
| `#0f766e` link | `#f6f7fb` bg | liens | 5.11 | 4.5 | ✅ |
| `#0f766e` link | `#ffffff` surface | liens de carte | 5.47 | 4.5 | ✅ |
| `#0f766e` link | `#eef1f7` bg-alt | lien du bandeau | 4.84 | 4.5 | ✅ |
| `#92400e` accent-text / link-hover | `#f6f7fb` bg | eyebrow, survol | 6.62 | 4.5 | ✅ |
| `#92400e` accent-text | `#ffffff` surface | | 7.09 | 4.5 | ✅ |
| `#92400e` accent-text | `#eef1f7` bg-alt | | 6.27 | 4.5 | ✅ |
| `#121826` button-text | `#ffb454` button-bg | bouton primaire | 10.06 | 4.5 | ✅ |
| `#121826` tag-text | `#5eead4` tag-bg | étiquette | 11.98 | 4.5 | ✅ |
| `#92400e` button-border | `#f6f7fb` bg | contour du bouton primaire | 6.62 | 3 | ✅ |
| `#6b7690` border-strong | `#f6f7fb` bg | contour de composant | 4.25 | 3 | ✅ |
| `#6b7690` border-strong | `#ffffff` surface | contour dans le header | 4.55 | 3 | ✅ |
| `#92400e` focus | `#f6f7fb` bg | contour de focus | 6.62 | 3 | ✅ |
| `#92400e` focus | `#ffffff` surface | focus dans le header/carte | 7.09 | 3 | ✅ |
| `#0f766e` tag-border | `#f6f7fb` bg | étiquette | 5.11 | 3 | ✅ |
| ~~`#ffb454`~~ ambre brut | `#f6f7fb` bg | (texte interdit) | 1.65 | 4.5 | ❌ → `#92400e` pour le texte |
| ~~`#6b7690`~~ muted-2 d'origine | `#f6f7fb` bg | texte secondaire | 4.25 | 4.5 | ❌ → remplacé par `#5f6b85` |

Le fond ambre du bouton primaire n'a que 1.65:1 contre le fond clair. Le contour `#92400e` (6.62:1) identifie donc le composant (critère 1.4.11).

### 7.3 Règles d'usage qui découlent du tableau

1. Le texte n'utilise que `--color-text`, `--color-text-body`, `--color-text-subtle`, `--color-link`, `--color-accent-text`, `--color-on-accent`, `--color-button-text` et `--color-tag-text`.
2. `--color-accent` et `--color-tag-bg` sont des **remplissages**. En clair, ils ne servent jamais à colorer du texte.
3. `--color-border` est décoratif. Un composant interactif s'identifie par `--color-border-strong`, par son texte, ou par les deux.
4. Le focus utilise `--color-focus` avec `--focus-offset`, sur le fond de page ou de surface uniquement (les deux sont vérifiés).
5. Les ratios ont été calculés à la main pendant T1 (l'exécution de scripts n'était pas autorisée). Ils sont à **re-vérifier avec un outil** (axe, Lighthouse ou WebAIM Contrast Checker) lors de l'intégration des pages.

## 8. Ressources de licence incertaine

| Ressource | Statut | Action |
| --- | --- | --- |
| Logo, titre graphique et visuels du jeu STT présents sur la page « lanceur » | **Incertain** : non vérifiés pendant T1 et sans licence affichée connue. Ils appartiennent probablement au projet (mcgivrer). | Le DP confirme la propriété et fournit les fichiers sources avant tout usage. Rien n'est copié pour l'instant. |
| Images et captures d'écran de la page « lanceur » | **Incertain**, même raison | Idem |
| Icônes éventuelles de la page de référence (jeu d'icônes tiers ?) | **Incertain** : non identifiées | Utiliser des caractères Unicode (`☀ ☾ ◐`) ou des SVG maison en attendant |
| Captures de référence de la charte McGivrer (`home.jpg`, `article.jpg`…) | Propriété de l'auteur du blog. Elles servent de référence interne et **ne doivent pas être publiées** dans ce dépôt sans accord. | Aucune copie dans le dépôt |
| JetBrains Mono, Inter | **Libres** (SIL OFL 1.1) | Joindre `OFL.txt` en cas d'auto-hébergement |

Aucune police ni image de licence incertaine n'est référencée dans `tokens.css`.

## 9. Reste à vérifier

- [ ] Ouvrir la page « lanceur » et confirmer les points marqués *proposé* : tailles de police, halo, voile CRT, conteneur, coins en équerre. Ajuster `tokens.css` si un écart apparaît.
- [ ] Repasser les contrastes du §7 avec un outil automatique sur les pages intégrées.
- [ ] Décider entre auto-hébergement et Google Fonts pour les polices.
- [ ] Déplacer ce document vers `docs/ui/charte.md` et les jetons vers `assets/css/tokens.css`, si le DP valide ces emplacements (voir le rapport T1).
