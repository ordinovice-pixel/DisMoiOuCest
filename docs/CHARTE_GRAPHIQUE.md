# Identité visuelle — Dis moi où c'est !

## Nom et ton
- Nom : **dis moi où c'est !** (avec le point d'exclamation), en minuscules, « où » en couleur d'accent.
- Slogan : *Retrouve tout, en quelques secondes.*
- Ton : tutoiement, phrases courtes, un peu malin.

## Logo
Un **repère de carte** contenant une **loupe** : *où se trouve… ?* Fichiers dans [`../assets/`](../assets) :

| Fichier | Usage |
|---|---|
| `icone-app-clair.svg` / `-192.png` / `-512.png` | Icône d'application (carré arrondi Océan, repère blanc) |
| `icone-app-sombre.svg` / `-512.png` | Icône d'application, version sombre |
| `favicon.svg` (+ `favicon-64.png` dans `docs/`) | Icône d'onglet : traits de la loupe épaissis pour rester lisible en petit |
| `logo-monochrome.svg` | Usages en une couleur |

## Couleurs : charte Océan, en clair et en sombre (v11)
Une seule charte. Les couleurs sont des variables CSS portées par `data-theme` (clair / sombre) sur `<html>`.

| Rôle | Variable | Clair | Sombre |
|---|---|---|---|
| Fond de page | `--bg` | `#F3F7F7` | `#0A1A1D` |
| Surface (cartes, fiches) | `--card` | `#FFFFFF` | `#10272B` |
| Texte | `--ink` | `#0E2A2D` | `#E4F1F2` |
| Texte secondaire | `--mute` | `#52696C` | `#94ADB0` |
| Filets | `--line` | `#DDE7E8` | `#1F4247` |
| Accent | `--acc` | `#0E7C86` | `#4FD1D9` |
| Accent doux | `--acc2` | `#E2F2F3` | `#12363A` |
| Prêté (fond / texte) | `--pret-bg` / `--pret-ink` | `#FDEBDD` / `#A33F08` | `#43230F` / `#F4A261` |

**6 pastels de groupe** (`--g0`…`--g5`) avec leur teinte foncée (`--d0`…`--d5`) pour les icônes : turquoise, pêche, sauge, lavande, beurre, rose. Chaque groupe racine (Physique, Immatériel, Maison, Ordinateur…) reçoit un pastel ; la rotation est partagée entre catégories et emplacements, donc deux groupes n'ont jamais la même couleur avant le 7ᵉ. Les sous-niveaux reprennent la teinte de leur groupe, avec un liseré foncé à gauche.

**Cartes** : fond blanc ; les fiches, indicateurs et cartes de l'Accueil, de Mes fiches, de la Synthèse, des Bases et de l'Aide ont un **cadre pastel de 2 px** dont la couleur alterne (classe `.tint` + `data-t="0…5"`). La grande vignette d'une fiche prend la couleur de son cadre ; une photo y est posée avec une marge de 5 px. Les étiquettes gardent le pastel de leur groupe. L'orange reste réservé au « prêté ».

## Icônes
- **Interface et catégories** : Material Symbols Rounded, version pleine (Google, licence Apache 2.0), `fill: currentColor`.
- **Accueil** : vignettes des fiches en Phosphor duotone (licence MIT, seconde couche à 30 %), autres icônes de la ligne en Material Rounded contour.
- Sprite unique au début de `index.html` : `i-…` (interface), `k-…` (catégories pleines), `ko-…` (accueil, contour), `kd-…` (vignettes duotone).
- **Bibliothèque de 47 icônes de catégories**, classées par thème : Maison, Outils & bricolage, Papiers, Numérique, Véhicules & voyages, Souvenirs & loisirs (constante `ICS`). Une catégorie enregistre l'identifiant (`outil`, `facture`, `maison`…), plus aucun emoji ; les anciens emojis sont convertis (table `EMO`).
- Étiquette : pastille ronde de la teinte foncée du groupe avec l'icône claire, puis le libellé, sur le pastel du groupe.

## Composants
- Barre du bas : Accueil · Ajouter · Mes fiches · Synthèse · Bases · Aide ; pastille claire sur la rubrique active, « Ajouter » dans une pastille verte de même taille.
- En-tête allégé : logo, logotype, Actualiser, clair / sombre. Le nom de la base est affiché sur l'accueil.
- Rayons : cartes 18 px, boutons 14 px, champs 12 px, étiquettes en gélule, fenêtres du bas 26 px. Ombre douce en clair, filet en sombre.
- Texte aligné à gauche, sans césure.

## Typographie
Polices système pour l'interface (rapide, aucun téléchargement). Titres de page 24 px graisse 800, corps 16 px. Manrope 800 pour le logotype hors application.
