---
name: "NOVA STREET — Urban Impact Color"
description: "Système de design sombre et fortement contrasté pour le prototype e-commerce de mode urbaine NOVA STREET."
---

## Overview

NOVA STREET adopte une direction artistique urbaine, audacieuse, moderne et professionnelle. L'interface repose sur une polarité sombre fortement contrastée qui met en valeur la photographie lifestyle urbaine et la structure typographique sans fioriture.

- **Identité visuelle** : Traitement typographique exclusif du nom « NOVA STREET » (aucun logo inventé).
- **Hiérarchie et lisibilité** : Navigation simple et lisible, contraste strict (≥ 4,5:1 pour les textes courants, ≥ 3:1 pour les grands titres et composants), aucun texte posé sur une photographie sans contrôle de lisibilité par voile d'assombrissement.
- **Usage de l'accent** : Le jaune citron (`#D7FF43`) est strictement réservé aux appels à l'action principaux, aux états de focus clavier et aux sélections importantes.

## Colors

La palette **Urban Impact Color** associe des surfaces anthracite profondes à un texte crème chaud (`#F3F1EA`) pour éviter l'éblouissement, et un accent citron haute visibilité (`#D7FF43`).

- **Surface (`#111315`) & Surface Container (`#24282B`)** : Arrière-plan principal et cartes/panneaux secondaires.
- **On Surface (`#F3F1EA`) & On Surface Variant (`#BCC2BC`)** : Texte principal et texte secondaire.
- **Primary (`#D7FF43`) & On Primary (`#111315`)** : Appels à l'action principaux, sélection active et anneau de focus.
- **Outline (`#596168`)** : Bordures structurelles, séparateurs et contours d'états normaux.

```yaml
colors:
  surface: "#111315"
  on-surface: "#F3F1EA"
  surface-container: "#24282B"
  on-surface-container: "#F3F1EA"
  surface-container-high: "#2E3337"
  on-surface-variant: "#BCC2BC"
  primary: "#D7FF43"
  on-primary: "#111315"
  outline: "#596168"
  outline-variant: "#363B40"
  success: "#CBF235"
  on-success: "#171E00"
  error: "#FF897D"
  on-error: "#410002"
```

## Typography

L'échelle typographique associe **Barlow Condensed** (Bold 700 et ExtraBold 800) pour les titres H1, H2 et H3 à **Inter** pour la navigation, les descriptions, les prix et les boutons. Chaque niveau supérieur à 32 px dispose de son équivalent `-mobile`.

```yaml
typography:
  headline-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 48px
    fontWeight: 800
    lineHeight: 56px
    letterSpacing: 0.02em
  headline-lg-mobile:
    fontFamily: "Barlow Condensed"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 40px
    letterSpacing: 0.02em
  headline-md:
    fontFamily: "Barlow Condensed"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: 0.01em
  headline-md-mobile:
    fontFamily: "Barlow Condensed"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0.01em
  headline-sm:
    fontFamily: "Barlow Condensed"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
  headline-sm-mobile:
    fontFamily: "Barlow Condensed"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  label-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
  label-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
```

## Layout & Spacing

Le système repose sur une grille adaptative : **4 colonnes** sur mobile (marges de 16 à 20 px), **8 colonnes** sur tablette et **12 colonnes** sur desktop (gouttières de 24 px, largeur maximale 1280 px). Toutes les zones tactiles respectent un minimum de **44 × 44 px**.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  3xl: 48px
  4xl: 64px
```

## Elevation & Depth

La hiérarchie visuelle s'appuie sur la superposition tonale (`#111315` vers `#24282B`) et des bordures nettes de 1 px (`#596168`), sans ombres portées lourdes ni flou d'arrière-plan (`backdrop-blur`). Les états sélectionnés et le focus clavier utilisent une bordure nette `#D7FF43` accompagnée d'un libellé ou d'une icône explicite (jamais la couleur seule).

## Shapes

Les rayons d'angles restent contenus entre **4 px et 8 px** pour préserver le caractère net et architectural de l'interface.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  full: 9999px
```

## Motion & Micro-interaction

Les transitions sont sèches et immédiates (`transform`, `opacity` et couleur uniquement). Les retours d'interaction répondent en 120 ms ; les panneaux ou messages de confirmation apparaissent en 200 ms. `prefers-reduced-motion` est respecté.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Ton** : Direct, factuel, urbain et sobre.
- **Placeholders obligatoires** : Aucun produit, prix, avis, promotion, délai ou caractéristique commerciale n'est inventé. Les données manquantes sont explicitement nommées : `[Image produit]`, `[Nom du produit]`, `[Prix]`, `[Description]`, `[Caractéristique]`, `[Taille ou variante]`.
- **Visuels conceptuels** : Les photographies lifestyle d'ambiance sont identifiées comme des visuels conceptuels non officiels.
- **Accessibilité** : Libellés explicites, états communiqués par texte/icône en plus de la couleur, anneaux de focus `#D7FF43` visibles.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
