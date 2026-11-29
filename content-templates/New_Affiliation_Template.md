---
shortcode: ""
name:
  full: ""
  en: []
type: affiliation
subType: guild # guild | order | polity | faithtradition | arcanetradition | spirittradition | lineage | venture | criminal | governmental | fellowship
description: ""
tags:
  - draft
data:
  templatePriority: null # null = not a template
  # icon: "" # an icon address
  packFolder: "" # the compendium folder
  governance:
    model: "" # how the body is governed, e.g. council | monarchy | hierarchy
    summary: "" # a sentence on how governance actually works
    ranks: # standings a member holds; level 0 and level 1 are required
      - { level: 0, title: "", description: "" } # those the body excludes
      - { level: 1, title: "", description: "" } # its ordinary members
      # - { level: 2, title: "", description: "" } # add rungs above level 1 only where the body has them
    offices: {} # post name to description, e.g. Master: Keeps the curriculum.
  seat: "" # address of where its authority sits; omit when it has none
  # range: [] # addresses of the places it is active in; permitted only without a seat
  relations: {} # affiliation address to standing: aligned | unaligned | rival | nemesis
  parents: [] # addresses of the affiliations it is subordinate to
  lore: [] # addresses of the lore notes about it: its peoples, its deity, its law
  # epithet: "" # the by-name it is known by, e.g. The All-Father
  # symbol: "" # its emblem in words
sohl:
  commonSkills: [] # skill addresses its members share
---

<!-- What this body is, who belongs to it, and what belonging to it means. -->

## Organization

<!-- How it is structured and governed: offices, ranks, and who holds authority.
     A character's rank is the `level` on their own copy of this affiliation. -->

## Membership

<!-- Who joins, how they are admitted, and what is expected of them. -->

## History

<!-- Origins, how it spread, schisms, and its relationship to political power. -->

## Relations

<!-- Standing toward other affiliations — state each one in `data.relations`. -->

## See Also

- <!-- [[affiliation-shortcode|Related body]] — Description -->
