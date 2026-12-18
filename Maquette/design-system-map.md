# Maquette MEA — carte du design system et dossier de passation

Maquette HTML/CSS (Phase 1) du site de Madagascar Expedition Agency. Créée le 17 novembre 2026.
Statut : **à valider** (BEFIANA Digital, puis MEA). Rien n'est intégré sur WordPress.

Pour l'ouvrir : double-cliquer sur `index.html`. Une connexion internet est nécessaire pour les polices et les photos.

## 0. État au 17 novembre 2026 (version en vigueur)

**La maquette est en anglais, langue par défaut du site**, avec l'identité de MEA :

- **Logo** : fichiers de `Logo\`, réduits dans `assets\`. Logo horizontal `logo-mea.png` dans l'en-tête et `logo-mea-white.png` dans le pied de page (choix validé) ; l'emblème rond sert de favicon (`favicon.png`, source `logo-emblem.png`).
- **Couleurs** : deux couleurs de marque seulement. Primaire jaune du logo `#FFCC00` (boutons d'action, accents, chiffres, soulignement des liens, trait de surligneur sous les mots en italique). Bleu nuit `#0C2340` pour les textes forts, les panneaux sombres et le pied de page (`--color-night`, et `--color-secondary` qui a la même valeur). Le bleu vif `#1554F0` des versions précédentes n'est plus utilisé : les tableaux des sections suivantes qui le citent sont de l'historique.
- **Menu** : Our tours, Experiences & destinations, Why MEA?, Plan your trip, Contact, puis le bouton « Create my trip ». La page Contact porte le formulaire de demande d'information.
- **Hero de l'accueil** : titre, chapeau, deux boutons, mosaïque de 7 photos ; plus d'onglets (`.hero-tabs` supprimée).
- **Flèches** : icônes SVG en variables (`--icon-arrow-yellow` pour la pastille bleu nuit des boutons, `--icon-arrow-night` pour la pastille blanche des cartes). Les couleurs y sont écrites en dur (une image SVG ne lit pas les variables) : à garder identiques à `--color-primary` et `--color-night`.
- **Trophées** : « Three international awards » (3 `.card.card-plain`, sans fond de section) sur l'accueil et sur Why MEA? ; le bandeau `.logos` n'est plus utilisé sur l'accueil.
- **`.grid-split-sm`** : variante de `.grid-split` avec une image 16:9 dans une colonne de 2/5 (lignes « Four ways » de la page Experiences).
- **Mots en italique** (`.tone-accent`) : texte sombre sur un trait de surligneur jaune sur fond clair ; texte jaune sur fond sombre ou sur photo.
- **Page « Why MEA? »** : mise en page propre, sans les sections de l'accueil. Composants ajoutés : `.statement` (phrase de mission en grand italique, sur `.section-dark.section-center`), `.rows` (lignes titre + texte séparées par un filet), `.grid-split.grid-top` (colonnes alignées en haut), `.card-person` (portrait rond). La frise de l'histoire réutilise `.route` ; la photo du haut est au format 4:3 de `.grid-split` ; « Conservation » est un bloc centré sans fond (`.section.section-center`).
- **Polices** : Plus Jakarta Sans (textes et titres) ; Bodoni Moda italique pour les mots mis en valeur et Bodoni Moda gras pour les chiffres (`--font-accent`) ; Nunito en capitales pour les petits libellés (`--font-label`). Trois familles : la fiche projet en prévoyait deux.
- **Boutons** : jaunes à texte sombre, pastille bleu nuit ; ils restent jaunes sur fond sombre et sur photo (survol blanc).
- **Circuits** : les 13 programmes réels de MEA. Six sont montrés en carte ; la fiche d'exemple est « River Trip, Tsingy & Kirindy Forest », avec le programme jour par jour repris du PDF du client.
- **Accueil** : « Awards and partners » passe avant « Plan your trip » et devient un panneau large, comme « Featured ».

Les sections 2 à 8 ci-dessous décrivent l'historique et le système ; quand une valeur diffère, c'est cette section 0 qui fait foi. Les variables à jour sont dans `styles.css`.

## 1. Fichiers à transmettre à l'intégration

| Fichier | Page | Rôle à l'intégration |
|---|---|---|
| `index.html` | Home | Page |
| `tours.html` | Our tours | Archive du type de contenu « Tours » + filtres |
| `tour-river-trip-tsingy-kirindy.html` | Tour page (programme réel) | Gabarit dynamique « tour » |
| `experiences-destinations.html` | Experiences & destinations | Page d'entrée |
| `experience-nature-birdwatching.html` | Nature & birdwatching | Gabarit dynamique « experience » (4 entrées) |
| `destination-nosy-be.html` | Nosy Be | Gabarit dynamique « destination » |
| `why-mea.html` | Why MEA? | Page |
| `plan-your-trip.html` | Plan your trip | Page (conseils + FAQ) |
| `create-my-trip.html` | Create my trip | Page (formulaire en 2 étapes) |
| `companies-partners.html` | Companies & partners | Page (formulaire dédié) |
| `contact.html` | Contact | Page |
| `styles.css` | — | Variables, classes, components |
| `assets\` | — | Logo MEA (2 versions) et favicon |
| `design-system-map.md` | — | Ce document |

Non maquettées : mentions légales, CGV, confidentialité, cookies, accessibilité, 404, version française.

## 2. Direction (charte v2 — à valider)

La première charte (vert forêt, sable, latérite, Tenor Sans) a été remplacée le 17 novembre 2026 à la demande de BEFIANA Digital, à partir de cinq références Pinterest. L'ancienne feuille de styles et l'ancienne maquette française ont été supprimées le 17 novembre 2026.

**Références fournies (inspiration seulement, rien n'est copié) :**

| Référence | Ce qui en est retenu |
|---|---|
| « Traveling Agency Website » (Behance) | Fond blanc, bleu nuit, photos aux coins très arrondis |
| « Avenora » (gabarit Webflow) | Hero en panneau arrondi, bleu vif, cartes de chiffres dont une mise en avant, boutons en pilule avec pastille fléchée |
| « Travel Website Design — Booking Platform » (Ronas IT) | Recherche dans le haut de page, grandes cartes photo |
| « Travel Agency — Landing Page Design » (uixshuvo) | Fonds bleu très pâle, carte bleue mise en avant, étiquettes posées sur les photos |
| « Website Designs that Elevate Your Brand » | Titres en sans-serif très gras, panneaux sombres arrondis |

**Ce que la charte v2 change :**

- **Couleurs** : bleu nuit `#0C2340`, bleu lagon vif `#1554F0` pour les actions, bleu très pâle `#EEF3FA` pour les fonds, jaune soleil `#FFC24B` en accent.
- **Police** : une seule famille, Plus Jakarta Sans (400, 500, 700, 800). Titres en 800, serrés.
- **Formes** : rayons de 10, 20 et 32 px. Le hero, les panneaux sombres et l'appel final sont des panneaux arrondis en retrait des bords de l'écran.
- **Boutons** : pilule bleue avec pastille fléchée. Sur fond sombre ou sur photo, le bouton s'inverse (blanc, texte bleu nuit).
- **Réassurance** : trois cartes, celle du milieu en bleu.
- **Cartes** : étiquettes posées sur la photo.
- **Recherche « Je cherche un voyage »** : principe d'origine conservé à la demande de BEFIANA Digital (phrase à compléter, champs soulignés). Améliorations : filet plus fin et plus clair, flèche plus petite, largeur du champ égale à la valeur choisie, liste déroulante stylée.
- **Mouvement** : états de survol et de focus seulement. `prefers-reduced-motion` respecté.

**Trois sections reprises des références, à la demande de BEFIANA Digital (17/11/2026) :**

| Section de référence | Où elle est utilisée | Classes |
|---|---|---|
| Rangée de photos inclinées, à liseré blanc | Accueil, « Quatre façons de découvrir l'île » (les 4 expériences) | `.tilt-row`, `.card-tilt`, `.section-center` |
| Titre à gauche, cartes photo hautes et décalées à droite | Accueil « Trois circuits pour commencer » ; circuits similaires de la fiche circuit ; circuits liés des pages expérience et destination | `.grid-highlights`, `.stagger`, `.card-portrait`, `.meta-line` |
| Étapes en notes inclinées, épinglées et reliées par des pointillés | Accueil, « Votre voyage en quatre étapes » (remplace le bandeau photo final) | `.notes`, `.note-card` |

**Sections modernisées ensuite, d'après six exemples d'appels à l'action fournis par BEFIANA Digital :**

| Section | Avant | Maintenant | Classes |
|---|---|---|---|
| Appel final (8 pages) | Bandeau photo avec titre et bouton | Section blanche centrée : grand titre en trois tons, avec deux petites photos glissées dans la phrase (à gauche et à droite de « commence par ») qui changent en fondu. Ni fond ni photos latérales (retirés à la demande de BEFIANA Digital) | `.cta`, `.cta-line`, `.inline-slider`, `.tone-soft`, `.tone-accent` |
| Carte circuit (accueil, catalogue, fiches) | Photo, étiquettes, titre, description, tableau de détails | Photo pleine carte, texte posé dessus (expérience, titre, durée, période), pastille fléchée qui pivote au survol, léger zoom de la photo | `.card.card-tile.card-tour` |
| « Voyager à votre façon » | Quatre colonnes de texte sur fond sombre | Quatre cartes de couleur (bleu nuit, bleu lagon, bleu pâle, soleil) avec pastille fléchée et une photo ronde dans l'angle | `.card.card-bento` |
| « Pourquoi MEA ? » (accueil) | Photo et texte dans la largeur du contenu | Panneau partagé : photo bord à bord à gauche, texte et trois chiffres à droite (1998, 25+ ans, 3 trophées) | `.split`, `.stats` |

Les six exemples ne sont pas copiés : le titre en plusieurs tons, la photo dans le titre et les photos latérales en sont l'idée, appliquée aux contenus de MEA. Les personnages dessinés et les autocollants de deux des exemples ne sont pas repris.

Seule la disposition est reprise, avec les contenus de MEA. L'écriture manuscrite de la troisième référence n'est pas reprise (elle demanderait une troisième police).

**Objectif rappelé : un site de tourisme moderne, avec peu de texte.** Les textes des 11 pages sont raccourcis (un chapeau court par section, une ligne par carte, réponses de la FAQ en une phrase). L'accueil est allégé : 3 circuits à la une au lieu de 6, sans description ; expériences réduites à une photo et un nom ; un seul chapeau court par section ; « Pourquoi MEA ? » ramené à 3 points.

## 3. Variables (→ Variables Elementor V4)

### Couleurs

| Variable | Valeur | Rôle |
|---|---|---|
| `--color-primary` | `#0C2340` | Bleu nuit : marque, panneaux sombres, pied de page |
| `--color-secondary` | `#1554F0` | Bleu lagon vif : boutons d'action, liens, repères |
| `--color-accent` | `#FFC24B` | Soleil : étiquette « Exemple », accents sur fond sombre |
| `--color-bg` | `#FFFFFF` | Fond de page |
| `--color-surface` | `#EEF3FA` | Fond des sections alternées, des cartes de réassurance, des filtres |
| `--color-text` | `#0B1B33` | Texte |
| `--color-muted` | `#55657D` | Texte secondaire |
| `--color-border` | `#D5DFEC` | Traits et bordures |
| `--color-ink` | `#0B1B33` | Encre fixe (ne s'inverse pas sur fond sombre) |
| `--color-secondary-strong` | `#0E3FC0` | Survol des boutons |
| `--color-accent-soft` | `#FFF1D1` | Fond des mentions « à compléter » |
| `--color-lagoon` | `#0B7C8F` | Turquoise : notes de maquette |
| `--color-on-dark` | `#FFFFFF` | Texte sur fond sombre |
| `--color-on-dark-muted` | `#C9D6EA` | Texte secondaire sur fond sombre |
| `--color-on-dark-border` | `rgb(255 255 255 / 0.24)` | Traits sur fond sombre |
| `--color-line` | `var(--color-secondary)` | Soulignement des liens (jaune sur fond sombre) |
| `--color-line-soft` | bleu lagon à 30 % | Filet discret des champs de la recherche |
| `--btn-bg`, `--btn-bg-hover`, `--btn-fg`, `--btn-badge-bg`, `--btn-badge-fg` | bleu / bleu foncé / blanc / blanc / bleu | Bouton d'action ; valeurs inversées sur fond sombre |
| `--overlay-strong` / `--overlay-soft` | `rgb(8 22 44 / 0.78)` / `rgb(8 22 44 / 0.06)` | Voile sur les photos |

Contrastes vérifiés (WCAG 2.1 AA) : blanc sur bleu lagon 5,9 · bleu lagon sur surface 5,3 · blanc sur bleu nuit 15,8 · texte secondaire sur blanc 5,9 et sur surface 5,3 · soleil sur bleu nuit 9,8 · encre sur soleil 10,7.

Sur fond sombre (`.section-dark`, `.hero`, `.site-footer`), les variables de texte, de trait, de focus, de soulignement et de bouton sont redéfinies : les mêmes classes fonctionnent sans variante « claire ».

### Typographie

| Variable | Valeur |
|---|---|
| `--font-heading` / `--font-body` | Plus Jakarta Sans |
| `--fs-h1` | `clamp(2.25rem, 1.45rem + 3.6vw, 4.25rem)` |
| `--fs-h2` | `clamp(1.75rem, 1.4rem + 1.6vw, 2.75rem)` |
| `--fs-h3` | `clamp(1.25rem, 1.15rem + 0.45vw, 1.5rem)` |
| `--fs-h4` | `1.125rem` |
| `--fs-finder` | `clamp(1.5rem, 1rem + 2.2vw, 3rem)` (phrase de recherche) |
| `--fs-lead` | `clamp(1.125rem, 1.06rem + 0.3vw, 1.3125rem)` |
| `--fs-body` / `--fs-small` / `--fs-nav` | `1rem` / `0.875rem` / `clamp(0.875rem, 0.6rem + 0.45vw, 1rem)` |
| `--fw-regular` / `--fw-medium` / `--fw-bold` / `--fw-heading` | `400` / `500` / `700` / `800` |
| `--ls-heading` / `--ls-brand` | `-0.025em` / `0.04em` |
| `--lh-tight` / `--lh-heading` / `--lh-body` | `1.05` / `1.15` / `1.6` |
| `--measure` / `--measure-narrow` | `62ch` / `46ch` (longueurs de ligne maximales) |

### Espacements, rayons, ombres, dimensions

| Variable | Valeur |
|---|---|
| `--space-1` … `--space-8` | `0.25` · `0.5` · `0.75` · `1` · `1.5` · `2` · `3` · `4` rem |
| `--space-gutter` | `clamp(1.25rem, 0.5rem + 3vw, 3rem)` (marge latérale) |
| `--space-inset` | `clamp(0.5rem, 0.2rem + 1vw, 1.25rem)` (retrait des panneaux arrondis) |
| `--space-section` | `clamp(4rem, 2.9rem + 4.8vw, 7.5rem)` (marge verticale des sections) |
| `--space-nav` | `clamp(1rem, -0.25rem + 2vw, 1.5rem)` |
| `--section-pad` / `--section-pad-inset` | largeur du contenu, pour une section pleine largeur / pour un panneau en retrait |
| `--radius-sm` / `-md` / `-lg` / `-pill` | `10px` / `20px` / `32px` / `999px` |
| `--shadow-sm` / `-md` / `-lg` | étiquettes / méga-menu et liste déroulante / barre mobile |
| `--border-w` / `--border-w-strong` | `1px` / `2px` |
| `--focus-w` / `--focus-offset` | `3px` / `3px` |
| `--container-max` | `76rem` (largeur du contenu) |
| `--sidebar-w` / `--brand-name-w` | `22rem` / `9rem` |
| `--header-h` / `--bar-h` | `4.5rem` / `4.75rem` |
| `--tap-min` | `2.75rem` (44 px, cible tactile minimale) |
| `--badge` / `--caret` | `1.75rem` (pastille des boutons) / `0.16em` (flèche des champs) |
| `--hero-min` / `--hero-page-min` / `--tile-min` | `34rem` / `24rem` / `15rem` |
| `--ratio-card` / `--ratio-wide` / `--ratio-portrait` / `--ratio-tilt` | `4 / 3` / `16 / 9` / `4 / 5` / `20 / 21` |
| `--tilt-a` / `--tilt-b` | `-5deg` / `5deg` (photos inclinées) |
| `--tilt-c` / `--tilt-d` | `-2.5deg` / `2.5deg` (notes épinglées) |
| `--frame` / `--pin` / `--arc-h` | `0.375rem` (liseré) / `1rem` (punaise) / `2.75rem` (lien en pointillés) |
| `--stagger-a` / `--stagger-b` | `7rem` / `3.5rem` (décalage des cartes de la sélection) |
| `--dur-fast` / `--ease` | `200ms` / `cubic-bezier(0.2, 0.6, 0.2, 1)` |
| `--bp-md` / `--bp-lg` / `--bp-xl` | `48rem` (768 px) / `64rem` (1024 px) / `90rem` (1440 px) |

## 4. Classes réutilisables (→ Global Classes)

| Classe | Type | Rôle | États |
|---|---|---|---|
| `.section` | base | Fond, marges verticales **et largeur du contenu** (`padding-inline: max(gutter, (100% - container-max) / 2)`). Aucun conteneur de largeur | — |
| `.section-tight`, `.section-surface`, `.section-dark` | modificateurs | Marges réduites · fond bleu pâle · panneau bleu nuit arrondi, en retrait | — |
| `.grid` | base | Grille à une colonne sur mobile | — |
| `.grid-2`, `.grid-3`, `.grid-4` | modificateurs | 2 colonnes dès 768 px, 3 ou 4 dès 1024 px | — |
| `.grid-split` | modificateur | Deux colonnes 5 / 6 (image + texte), dès 1024 px | — |
| `.grid-sidebar` | modificateur | Contenu + colonne latérale de 22 rem, dès 1024 px | — |
| `.grid-feature` | modificateur | 1 grande tuile + 3 petites (n'est plus utilisée sur l'accueil) | — |
| `.grid-highlights` | modificateur | Titre à gauche (4/13), sélection à droite (9/13), dès 1024 px | — |
| `.section-center` | modificateur | Contenu centré | — |
| `.section-boxed` | modificateur | Panneau aligné sur la largeur du contenu (mêmes bords qu'une section simple) | — |
| `.meta-line` | base | Ligne de détails séparés par une puce (durée, période) | — |
| `.stack` | base | Groupe vertical espacé | — |
| `.cluster` | base | Groupe horizontal qui passe à la ligne (boutons, étiquettes) | — |
| `.lead` | base | Chapeau | — |
| `.eyebrow` | base | Petit libellé de groupe (méga-menu) | — |
| `.link` | base | Lien de texte souligné | survol |
| `.btn` | base | Bouton en pilule, 44 px de haut au minimum | focus visible |
| `.btn-primary` | modificateur | Bouton d'action bleu avec pastille fléchée ; inversé (blanc) sur fond sombre | survol, focus |
| `.btn-outline` | modificateur | Bouton secondaire, s'adapte au fond clair ou sombre | survol, focus |
| `.tag`, `.tag-flag` | base + modificateur | Étiquette (posée sur la photo dans une carte) · étiquette « Exemple » | — |
| `.list`, `.list-check`, `.list-cross` | base + modificateurs | Liste à puces · inclus · non inclus | — |
| `.list-links` | base | Liste de grands liens séparés par des traits | survol |
| `.facts` | base | Faits clés (durée, effort, période…) en colonnes fluides | — |
| `.meta` | base | Métadonnées de carte ou de journée | — |
| `.field`, `.field-wide`, `.field-hint`, `.field-check` | base + modificateurs | Champ de formulaire · pleine largeur · aide · case à cocher | focus |
| `.placeholder`, `.placeholder-map` | maquette | Tuile neutre vide, avec un libellé réservé aux lecteurs d'écran | — |
| `.visually-hidden`, `.skip-link` | accessibilité | Texte pour lecteurs d'écran · lien d'évitement | focus |

## 5. Sections répétables (→ Components)

| Component | Classes | Pages | Propriétés à exposer |
|---|---|---|---|
| En-tête | `.site-header`, `.brand`, `.nav`, `.mega` | Toutes | Menu WordPress, logo, lien du bouton. Sans filet ni sélecteur de langue (lien « English » dans le pied de page) |
| Pied de page | `.site-footer`, `.social`, `.footer-legal` | Toutes | Menus, coordonnées, réseaux sociaux |
| Barre fixe mobile | `.mobile-bar` | Toutes sauf Créer mon voyage | Libellé et lien (« Demander une réservation » sur une fiche circuit) |
| Hero | `.hero` (+ `.hero-page`, `.hero-band`) | Accueil, expérience, destination, Préparer, Entreprises, appels finaux | Image, titre, chapeau, boutons |
| Recherche en une phrase | `.finder` | Accueil | Options des 4 listes. Champs soulignés d'un filet discret, largeur selon la valeur choisie |
| Carte circuit | `.card.card-tile.card-tour` + `.eyebrow` + `.meta-line` | Accueil, catalogue, fiches | Photo, expérience, titre, durée, période (champs dynamiques) |
| Appel final | `.cta` + `.inline-photo` + `.tone-soft` / `.tone-accent` | 8 pages (toutes sauf Créer mon voyage, Entreprises, Contact) | Titre, phrase, bouton, 5 photos |
| Cartes de profils | `.card.card-bento` | Accueil | Titre, une ligne, lien |
| Tuile expérience | `.card.card-tile` | Accueil | Photo, titre, texte, lien |
| Carte simple | `.card.card-plain` (+ `.card-sticky`) | Incontournables, conseils, trophées, encarts | Titre, texte |
| Rangée de photos inclinées | `.tilt-row` + `.card.card-tile.card-tilt` | Accueil (expériences) | Photo, nom, lien |
| Sélection décalée | `.stagger` + carte circuit | Accueil, fiche circuit, expérience, destination | Photo, titre, durée, période (champs dynamiques, 3 circuits) |
| Étapes épinglées | `.notes` + `.note-card` | Accueil (appel final) | 4 étapes : numéro, titre, une ligne |
| Parcours | `.route`, `.route-step` | Programme jour par jour, frise, étapes | Répéteur : repère, titre, texte, métadonnées |
| Galerie | `.gallery` | Fiche circuit, destination | 5 images |
| Filtres du catalogue | `.filter-bar` | Nos circuits | Taxonomies |
| Formulaire en étapes | `.form`, `.form-step` | Créer mon voyage, Entreprises | Champs |
| Questions fréquentes | `.faq` | Préparer son voyage | Répéteur question / réponse |
| Bandeau de logos | `.logos` | Accueil, Entreprises | Logos |
| Fil d'Ariane | `.breadcrumb` | Fiche circuit, expérience, destination | Automatique (Yoast) |
| Pagination | `.pagination` | Nos circuits | Automatique |

## 6. Structure (règle de l'arbre à plat)

Contrôle fait sur les 11 pages : 1 seul `h1` par page · aucun style en ligne · aucun JavaScript · aucune image sans `alt` · aucun lien interne cassé · aucune couleur en dur hors des Variables · **2 niveaux de `div` de mise en page au maximum**.

Arbre type d'une section : `section.section` (niveau 1, porte la largeur) → `ul.grid` (niveau 2) → `li.card` (niveau 3) → groupe `.meta` ou `.cluster` (niveau 4, seulement si nécessaire). Quand une section est elle-même en deux colonnes, elle cumule les classes (`section grid grid-split`) : pas d'élément intermédiaire.

À l'intégration, le programme jour par jour et les cartes circuit sont des éléments de boucle : la profondeur se mesure dans le gabarit, pas dans chaque fiche.

## 7. Choix de maquette à connaître avant l'intégration

- **Sans JavaScript** : les deux étapes du formulaire sont affichées l'une sous l'autre (pagination par Elementor Forms à l'intégration) ; les filtres et la recherche sont des formulaires statiques ; le menu mobile s'ouvre par une case à cocher (remplacée par le widget de menu).
- **Méga-menu** : visible au survol et au clavier sur ordinateur, masqué sur mobile (les pages d'entrée jouent ce rôle).
- **Cinquième entrée du menu** : « Créer mon voyage » est rendue par le bouton de l'en-tête sur ordinateur, et par la barre fixe sur mobile.
- **Pages d'exemple** : toutes les cartes circuit mènent à la fiche d'exemple, toutes les destinations à « Nosy Be », les expériences à « Nature & ornithologie ».
- **Recherche en une phrase** : faisable en natif avec un formulaire dont les libellés sont les morceaux de phrase et une redirection vers le catalogue filtré. À confirmer au module 1 ; solution de repli : une rangée de 4 listes. La largeur du champ selon la valeur choisie (`field-sizing: content`) et la liste déroulante stylée (`appearance: base-select`) fonctionnent dans Chrome, Edge et Brave ; les autres navigateurs gardent la largeur et la liste natives, sans perte de fonction.
- **Pastille fléchée des boutons** : dessinée en CSS dans la maquette ; à l'intégration, c'est l'icône du bouton Elementor.
- **Polices** : chargées depuis un CDN pour la maquette, à héberger localement à l'intégration.
- **Lien EN** : inactif (version anglaise à l'intégration).
- **Photos en fondu de l'appel final** : animation CSS en boucle (cycle de 9 s, 3 photos par emplacement), demandée par BEFIANA Digital. C'est la seule animation en boucle du site ; elle s'arrête sur la première photo si le visiteur a demandé moins d'animations. À l'intégration : CSS personnalisé sur la Global Class, ou repli sur une photo fixe.
- **Photos des cartes de profils** : photos rondes provisoires. Des images PNG détourées (objets ou personnages sans fond) peuvent les remplacer dès que MEA ou BEFIANA Digital les fournit ; la carte est prévue pour.
- **Sections inclinées** : les inclinaisons et le lien en pointillés sont du CSS (`rotate`, pseudo-éléments). À l'intégration, ils passent par le CSS personnalisé des Global Classes, sans élément supplémentaire. Le lien en pointillés n'apparaît qu'à partir de 1024 px ; en dessous, les notes s'empilent.

## 8. Contenus : ce qui est réel, ce qui ne l'est pas

**Depuis le 17/11/2026, la maquette n'affiche plus aucun texte d'aide** (notes « Maquette », mentions « à compléter », étiquettes « Exemple », libellés des emplacements vides, aides sous les champs), à la demande de BEFIANA Digital. Ce tableau remplace ces repères : il dit ce qui est provisoire sans que cela se voie à l'écran.

| À l'écran | Statut réel |
|---|---|
| Noms, durées, régions et programme jour par jour des circuits | **Réels**, repris des documents de MEA (anglais d'origine, légèrement resserré). Liste des circuits encore actifs à confirmer par MEA |
| Rattachement des circuits aux quatre expériences, points forts de la fiche | Proposés à partir des programmes, à valider |
| Meilleure période, niveau d'effort, inclus et non-inclus, prix | Absents des sources : non affichés (le filtre « Effort level » reste dans le catalogue) |
| Tuiles vides (logos des trophées et partenaires, photos de l'équipe, visuels des trophées, références, cartes) | Emplacements en attente des fichiers de MEA |
| « Prénom Nom », « Fonction », « Nom du trophée », « Organisme, année » | Libellés provisoires |
| « À venir » (page Contact) | Coordonnées non fournies. Le pied de page ne les affiche plus |
| Options « Tranche 1 à 3 » et niveaux de confort du formulaire | À définir avec MEA |
| Hébergement de chaque journée, taille du groupe, options du circuit | Retirés de la fiche d'exemple ; ils restent des champs du gabarit |
| Titres, accroches, conseils, FAQ, texte de Nosy Be, espèces et périodes | Rédigés pour la maquette, à valider par MEA |
| Fondation en 1998, ornithologie avec Rockjumper, conservation, associations locales, trois trophées, lieux cités | Repris des documents de MEA |

Rien n'a été inventé pour combler les manques : pas de coordonnées, de noms, de prix ni de logos fictifs.

**Autres retraits demandés :** les trois cartes de réassurance sous le hero de l'accueil (la fiche projet prévoyait ce bandeau ; l'ancienneté reste dans le titre du hero, les trophées et Rockjumper dans « Pourquoi MEA ? » et « Distinctions et partenaires ») ; le filet sous l'en-tête ; le nom complet à côté du logo dans l'en-tête (il reste dans le pied de page).

**Finitions :** les sections bleu pâle sont des panneaux arrondis en retrait, comme le hero ; deux sections blanches qui se suivent ne cumulent plus leurs marges ; marges verticales réduites ; titres de carte en 700, grands titres plus serrés, chapeaux plus étroits ; « Pourquoi MEA ? » de l'accueil passe en panneau bleu nuit. Le survol des boutons posés sur photo ou fond sombre ne colore plus le texte en jaune.

## 9. Photos provisoires (Unsplash, licence gratuite)

À remplacer par les photos de MEA. Certaines n'ont pas été prises à Madagascar (oiseau rouge, baleine) : elles ne servent qu'à illustrer la mise en page. Aucune image n'est téléchargée dans le dossier, elles sont appelées en ligne.

Auteurs : Yasmine Arfaoui, Graphic Node, gemmmm, Noah Grossenbacher, Nicolas Jehly (baobabs) · Guillermo Suarez, Bob Brewer, Ingeborg Korme, Hans-Jurgen Mager, Tracy Winn (lémuriens) · Vijayalakshmi Nidugondi, Juantelle Louw (oiseaux) · Michael Büchi, Bob Brewer (caméléons) · Rafael Peier (Tsingy) · Daniele Levis Pelusi, Falco Negenman (Isalo) · Sandy Ravaloniaina, Rado Rafidinjatovo, 2Photo Pots, iAko Randrianarivelo, Sitraka Mamy Tantely Andriamialijaona (Hautes Terres) · Stefano Intintoli, Du Bin, Alessandro Zanini, Joanna Wieczorek (plages) · Todd Cravens (baleine).
