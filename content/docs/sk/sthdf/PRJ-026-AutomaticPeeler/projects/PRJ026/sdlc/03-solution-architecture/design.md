---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.703370+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "be10ffce-da99-428b-b0e5-007dcf2edc7c"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "design"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "{{DESCRIPTION}}"


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Roman Kazicka"

# Zoznam autorov – generuje skript
authors:
  - "Roman Kazicka"


# 🗂 CLASSIFICATION ---------------------------------------------------

# Nadradená kategória – môže doplniť používateľ
category: ""

# Typ dokumentu (guide, case, tutorial...) – používateľ (voliteľné)
type: ""

# Priorita (low/medium/high) – voliteľné
priority: ""

# Tagy – odporúča sa 2–6 tagov.
# Typy tagov:
#   - rámce: knife, 7ds, sdlc, q12
#   - účel: tutorial, guide, pattern, case-study
#   - téma: git, backup, ai, communication
#   - úroveň: beginner, intermediate, advanced
tags: []


# 🌍 LOCALIZATION -----------------------------------------------------

# Jazyk dokumentu – doplní skript podľa štruktúry
locale: "sk"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-09-17 11:24"

# Dátum poslednej úpravy – dopĺňa človek
modified: "2026-12-14 11:10"

# Stav dokumentu – default "backlog"
status: "backlog"

# Viditeľnosť – default "public"
privacy: "public"


# ⚖ INTELLECTUAL PROPERTY -------------------------------------------

# Držiteľ práv k obsahu – dopĺňa skript
rights_holder_content: "Roman Kazicka"

# Systémový vlastník práv
rights_holder_system: "CAA / KNIFE / LetItGrow"

# Licencia
license: "CC-BY-NC-SA-4.0"

# Disclaimer
disclaimer: "Use at your own risk. Methods provided as-is; participation is voluntary and context-aware."

# Copyright
copyright: "© 2025 Roman Kazicka"


# 🔗 ORIGIN / PROVENANCE ---------------------------------------------

# Repozitár pôvodu
origin_repo: ""

# URL pôvodného repozitára
origin_repo_url: ""

# Commit pôvodu
origin_commit: ""

# Branch pôvodu
origin_branch: ""

# Systém pôvodu (CAA/KNIFE/STHDF…)
origin_system: "CAA"

# Pôvodný autor
origin_author: "Roman Kazicka"

# Importovaný zdroj
origin_imported_from: ""

# Dátum importu
origin_import_date: ""


# 🧱 RESERVED ---------------------------------------------------------

fm_reserved1: ""
fm_reserved2: ""
---

<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

PRJ026 / 03-solution-architecture / design.md

## 🧱 Komponenty

| Komponent | Funkcia | Materiál / výroba |
|---|---|---|
| Základná doska | Nesie celú zostavu | Hliník, 25 × 13 cm, CNC frézovanie |
| Dve podpery | Vedú hriadeľ nad základňou | Hliník, CNC frézovanie |
| Hriadeľ | Nesie držiak ovocia a prenáša otáčanie z kľuky | Závitová tyč Ø 8 mm, uchytená maticami v podperách |
| Držiak ovocia | Hroty, na ktoré sa nasadí jablko | Hliníkový disk so zalisovanými hrotmi |
| Kľuka | Ručný pohon hriadeľa | Hliníková páka s kolíkovou rúčkou, pripevnená maticou na konci závitovej tyče |
| Šúpacie rameno s čepeľou | Prikladá čepeľ k jablku | Hliníkové rameno, priskrutkovaná čepeľ |
| Uchytenie ramena | Umožňuje ramenu sklopiť sa k jablku a sledovať jeho obrys | Priečny čap pri základnej doske |

Väzby medzi komponentmi sú zakreslené v súbore `sdlc/02-top-level-architecture/diagram.drawio` (otvoríš ho v aplikácii draw.io alebo na app.diagrams.net).

## 🔀 Varianty uchytenia ramena

| Rameno s pružinou | Rameno na priečnom čape |
|---|---|
| ![CAD zostava s ramenom otočným okolo zvislého čapu a pružinou](../../media/cad/rameno-pruzina.png) | ![CAD zostava so šikmým ramenom medzi dvoma stojkami](../../media/cad/rameno-cap.png) |
| Rameno sa otáča okolo zvislého čapu. Pružina medzi ramenom a základňou pritláča čepeľ k jablku, aby pri otáčaní sledovala jeho obrys. | Rameno je uložené medzi dvoma stojkami na priečnom čape. Zelené zvýraznenie ukazuje polohu čepele voči hrotom držiaka ovocia. |

## ✅ Zvolený variant

Na výrobu sme zvolili **rameno na priečnom čape**. Rameno sa sklápa okolo čapu pri základnej doske a čepeľ je priskrutkovaná na jeho hornom konci.

<img src={require('../../media/vyroba/foto-21-produkt-strana-cepele.jpg').default} alt="Hotový šúpač s ramenom na priečnom čape" style={{maxHeight: '480px', width: 'auto', maxWidth: '100%', display: 'block', margin: '0 auto 1rem', borderRadius: '8px'}} />
