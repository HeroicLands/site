---
shortcode: ""
name:
  full: ""
  en: []
type: being
subType: creature
description: ""
tags:
  - draft
data:
  # icon: "" # an icon address
  templatePriority: null # null = not a template
  archetypes: [] # always an array; [] where none apply
  species: "" # a lore address
  # frame: medium # scant | light | medium | heavy | massive
sohl:
  items:
    - { model: attribute-str, system: { scoreBase: 10 } }
    - { model: attribute-end, system: { scoreBase: 10 } }
    - { model: attribute-dex, system: { scoreBase: 10 } }
    - { model: attribute-agl, system: { scoreBase: 10 } }
    - { model: attribute-per, system: { scoreBase: 10 } }
    - { model: attribute-cml, system: { scoreBase: 10 } }
    - { model: attribute-aur, system: { scoreBase: 10 } }
    - { model: attribute-wil, system: { scoreBase: 10 } }
    - { model: attribute-rea, system: { scoreBase: 10 } }
    - { model: attribute-cre, system: { scoreBase: 10 } }
    - { model: attribute-emp, system: { scoreBase: 10 } }
    - { model: attribute-elo, system: { scoreBase: 10 } }
    - { model: attribute-mor, system: { scoreBase: 10 } }
    - { model: attribute-voi, system: { scoreBase: 10 } }
    # - { model: skill-melee, system: { masteryLevelBase: 40 } }
  system:
    body:
      structure:
        zones: []
        parts: []
        locations: []
      weight: { base: 0 }
      reachBase: 0
      bodyScaleBase: 1
      personalFatigue: enc + 5
    currentMoveMedium: terrestrial
    movementProfiles: []
---

# Appearance {#appearance}

<!-- The portrait opens this section, always: ![[<icon address>|<the being's full name>]]{float=top-left}. A being with no portrait writes no lead image. -->

<!-- Opening sensory paragraph: what a character sees, hears, and feels when they first encounter this creature. Written in second person. -->

# Dossier {#dossier}

<!-- Detailed physical description: size, weight, coloring, distinguishing features. Objective and encyclopedic. -->

## Presentation

<!-- Musculature, build, sensory organs, and physical details relevant to combat or identification. -->

## Key Behaviors

<!-- Social structure, hunting patterns, territorial behavior, daily activity cycle. -->

## Combat Strategy

<!-- How this creature fights — ambush, charge, pack tactics, defensive posture, etc. -->

## Attack Methods

### <!-- Attack Name -->

<!-- Description of the attack, its effects, and how it is delivered. -->

## Special Abilities

### <!-- Ability Name -->

<!-- Description of the special ability and its mechanical or narrative effects. -->

## Attributes

<!-- List each attribute with its range and dice formula, e.g.: -->
<!-- - **Strength:** 16-21 (1d6+15) -->
