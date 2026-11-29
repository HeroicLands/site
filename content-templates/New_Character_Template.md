---
shortcode: ""
name:
  full: ""
  en: []
type: being
subType: character
description: ""
tags:
  - draft
data:
  # icon: "" # an icon address
  templatePriority: null # null = not a template
  archetypes: [] # always an array; [] where none apply
  occupation: ""
  lore: [] # lore addresses — the people it is of, the standing it holds
  homes: [] # place addresses
  affiliations: {} # affiliation address to standing; `{ rank: 1 }` is an ordinary member
    # affiliation-council: { rank: 1 }
    # affiliation-council: { office: Chancellor } # an appointed officeholder with no rank
    # affiliation-council: { rank: 2, office: Chancellor } # a ranked officeholder
  # gender: other # female | male | nonbinary | none | other
  species: "" # a lore address
  born: "unknown" # a date, or `unknown` where the birth is unrecorded; absent asserts the being was never born
  # died: "unknown"  # optional — a date, or `unknown`; absent, the being is alive
  # age: 34          # optional — an override on what `born` says; `~34` for an estimate.
  #                  # Unstated beside a dated `born` it is computed
  height: 0 # metres
  weight: 0 # kilograms
  # frame: medium # scant | light | medium | heavy | massive
  appearance:
    complexion: [] # a list of words
    extra_features: []
    # eye_color: "" # one word each; omit a field that is unrecorded
    # hair_color: ""
    # skin_color: ""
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
        zones:
          - { name: Head, shortcode: headzone, probWeight: 1 }
          - { name: Arms, shortcode: armszone, probWeight: 4 }
          - { name: Torso, shortcode: torsozone, probWeight: 4 }
          - { name: Legs, shortcode: legszone, probWeight: 6 }
        parts:
          - name: Head
            shortcode: headpart
            bodyZoneCode: headzone
            roles: [vital]
            canHoldItem: false
            probWeight: 1
          - name: Right Arm
            shortcode: rarmpart
            bodyZoneCode: armszone
            roles: [manipulator]
            canHoldItem: true
            probWeight: 2
          - name: Left Arm
            shortcode: larmpart
            bodyZoneCode: armszone
            roles: [manipulator]
            canHoldItem: true
            probWeight: 2
          - name: Torso
            shortcode: torsopart
            bodyZoneCode: torsozone
            roles: [core]
            canHoldItem: false
            probWeight: 4
          - name: Right Leg
            shortcode: rlegpart
            bodyZoneCode: legszone
            roles: [locomotor]
            canHoldItem: false
            probWeight: 3
          - name: Left Leg
            shortcode: llegpart
            bodyZoneCode: legszone
            roles: [locomotor]
            canHoldItem: false
            probWeight: 3
        locations:
          - name: Skull
            shortcode: skullloc
            bodyPartCode: headpart
            bleedingSusceptibility: low
            amputability: none
            shockValue: 5
            probWeight: 500
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Eye
            shortcode: leyeloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 5
            probWeight: 15
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Eye
            shortcode: reyeloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 5
            probWeight: 15
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Nose
            shortcode: noseloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 5
            probWeight: 30
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Cheek
            shortcode: lcheekloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 60
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Cheek
            shortcode: rcheekloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 60
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Ear
            shortcode: learloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 15
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Ear
            shortcode: rearloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 15
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Mouth
            shortcode: mouthloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 30
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Jaw
            shortcode: jawloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 60
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Neck
            shortcode: neckloc
            bodyPartCode: headpart
            bleedingSusceptibility: high
            amputability: low
            shockValue: 5
            probWeight: 200
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Shoulder
            shortcode: rshldloc
            bodyPartCode: rarmpart
            isFumble: true
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 3
            probWeight: 30
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Upper Arm
            shortcode: rupaloc
            bodyPartCode: rarmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Elbow
            shortcode: relbloc
            bodyPartCode: rarmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Forearm
            shortcode: rfraloc
            bodyPartCode: rarmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 20
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Hand
            shortcode: rhandloc
            bodyPartCode: rarmpart
            isFumble: true
            bleedingSusceptibility: none
            amputability: high
            shockValue: 2
            probWeight: 10
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Shoulder
            shortcode: lshldloc
            bodyPartCode: larmpart
            isFumble: true
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 3
            probWeight: 30
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Upper Arm
            shortcode: lupaloc
            bodyPartCode: larmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Elbow
            shortcode: lelbloc
            bodyPartCode: larmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Forearm
            shortcode: lfraloc
            bodyPartCode: larmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 20
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Hand
            shortcode: lhandloc
            bodyPartCode: larmpart
            isFumble: true
            bleedingSusceptibility: none
            amputability: high
            shockValue: 2
            probWeight: 10
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Thorax
            shortcode: thrxloc
            bodyPartCode: torsopart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 40
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Abdomen
            shortcode: abdmnloc
            bodyPartCode: torsopart
            bleedingSusceptibility: high
            amputability: none
            shockValue: 4
            probWeight: 40
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Pelvis
            shortcode: plvisloc
            bodyPartCode: torsopart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 20
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Thigh
            shortcode: rthghloc
            bodyPartCode: rlegpart
            isStumble: true
            bleedingSusceptibility: medium
            amputability: low
            shockValue: 3
            probWeight: 40
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Knee
            shortcode: rkneeloc
            bodyPartCode: rlegpart
            isStumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Calf
            shortcode: rcalfloc
            bodyPartCode: rlegpart
            isStumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Right Foot
            shortcode: rfootloc
            bodyPartCode: rlegpart
            isStumble: true
            bleedingSusceptibility: none
            amputability: medium
            shockValue: 2
            probWeight: 20
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Thigh
            shortcode: lthghloc
            bodyPartCode: llegpart
            isStumble: true
            bleedingSusceptibility: medium
            amputability: low
            shockValue: 3
            probWeight: 40
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Knee
            shortcode: lkneeloc
            bodyPartCode: llegpart
            isStumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Calf
            shortcode: lcalfloc
            bodyPartCode: llegpart
            isStumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
          - name: Left Foot
            shortcode: lfootloc
            bodyPartCode: llegpart
            isStumble: true
            bleedingSusceptibility: none
            amputability: medium
            shockValue: 2
            probWeight: 20
            protectionBase: { blunt: 0, edged: 0, piercing: 0, fire: 0 }
      weight: { base: 150, calc: (9 * str) + 50 }
      reachBase: 1
      bodyScaleBase: 1
      personalFatigue: enc + 5
    currentMoveMedium: terrestrial
    movementProfiles:
      - medium: terrestrial
        feetPerRound: 50
        leaguesPerWatch: 5
        encumbrance: floor(wt/4)
        strMod: -5 * floor((str - 10) / 2)
        disabled: false
---

# Appearance {#appearance}

<!-- The portrait opens this section, always: ![[<icon address>|<the being's full name>]]{float=top-left}. A being with no portrait writes no lead image. -->

<!-- Physical appearance, bearing, mannerisms, and how others perceive this character at first glance. -->

# Dossier {#dossier}

<!-- Life history, origin, formative events, and how they arrived at their present circumstances. Use ### subsections for major life chapters. -->

# Skills and Abilities

<!-- Notable skills, training, and capabilities — both combat and non-combat. What this character is good at and how they acquired those skills. -->

## Psyche

### Personality

<!-- Temperament, habits, social style, and the traits that define how this character interacts with the world. -->

### Motivation

<!-- What drives this character — their goals, fears, desires, and the deeper needs beneath the surface. -->

### Strengths

<!-- Notable abilities, virtues, and advantages — both practical and personal. -->

## Social

## Companions

<!-- Close allies, trusted friends, and those who travel or work alongside this character. -->

### Patrons

<!-- Mentors, benefactors, allies in positions of power, or anyone who actively supports this character's interests. -->

### Enemies

<!-- Rivals, antagonists, and anyone who opposes or threatens this character — and why. -->

## Plot Hooks

<!-- 3-5 numbered story hooks involving this character. Each hook should have a bold title, a setup paragraph, and optionally sub-bullets for key challenges, elements, or rewards. -->
