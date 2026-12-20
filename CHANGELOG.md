# Journal des versions

## v11 — 20 décembre 2026 (refonte de la charte graphique)
- **Plus aucun emoji** : catégories et emplacements utilisent une bibliothèque de 47 icônes classées par thème (Maison, Outils & bricolage, Papiers, Numérique, Véhicules & voyages, Souvenirs & loisirs). On enregistre un identifiant (« outil ») au lieu d'un emoji ; les emojis déjà enregistrés sont convertis automatiquement à l'ouverture de la base (sauf en lecture seule, où ils sont simplement affichés avec l'icône correspondante).
- **Icônes** : Material Symbols Rounded pleines (Apache 2.0) dans toute l'application ; sur l'accueil, vignettes en Phosphor duotone (MIT) et autres icônes au trait (Material contour).
- **Couleurs** : une seule charte, Océan, en clair et en sombre (Azur et Indigo retirées avec leurs pastilles) ; 6 pastels de groupe au lieu de 4, rotation partagée entre catégories et emplacements ; fiches, indicateurs et cartes sur fond blanc avec un cadre pastel alterné, et grande vignette assortie au cadre.
- **Barre du bas** : Accueil · Ajouter · Mes fiches · Synthèse · Bases · Aide (« Tableaux de bord » devient « Synthèse », « Mes Infos » devient « Mes fiches »), libellés sur une ligne, pastille sur la rubrique active, « Ajouter » en pastille verte.
- **Accueil** : en-tête allégé, nom de la base et nombre d'éléments au-dessus d'une grande recherche, exemples affichés en entier sous le champ, état vide illustré.
- **Ajouter & Modifier** : un seul bouton « … » par ligne (Ajouter dedans / Nom, icône, photo / Supprimer), « + » conservé sur les groupes, liseré à gauche des sous-niveaux ; sélecteur d'icône avec recherche.
- **Lisibilité** : texte aligné à gauche (plus de justification avec césure), cartes plus aérées, titres plus grands, champs de choix de catégorie et d'emplacement en pleine largeur sur téléphone.
- Pictogrammes texte (☰ ▦ ↺ ▶ ＋ ⏳) remplacés par des icônes. Repère de version : « (v11) » au démarrage.
- `Base.gs` : icônes des nouvelles bases en identifiants. Tests mis à jour (82 scénarios, test d'interface, captures).

## v10 — 9 novembre 2026
- **Identité visuelle** : logo (repère + loupe), trois chartes Océan (par défaut), Azur et Indigo en clair et en sombre, jeu d'icônes SVG au trait fin qui remplace les émojis de l'interface.
- **Aide** : 8 tutos pas à pas dépliables.
- **Navigation** : « Catégories & emplacements » est fusionné dans « Ajouter & Modifier » ; la barre du bas passe à 6 rubriques.
- **Mise en page** : textes justifiés avec césure, mots longs coupés proprement, en-tête resserré sur petit écran, état vide d'accueil.
- Favicon hébergé (`setFaviconUrl`).
- Test d'interface adapté, captures d'écran générées automatiquement (`npm run captures`).

## v9
- Icône et photo pour chaque catégorie et emplacement, sous-emplacements suggérés, description visible dans les listes, rubrique Aide, e-mails de partage personnalisés.

## v1 à v8
- Prompt, maquette (POC), mini-test Android, architecture, backend (Sheets + Drive), interface, déploiement réel testé sur téléphone et PC, 82 scénarios de test serveur.
