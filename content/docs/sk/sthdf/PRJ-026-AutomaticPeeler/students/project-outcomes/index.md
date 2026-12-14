---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-06T13:23:32.796231+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "c6bb8eea-b6c7-4349-8589-af67529d16ff"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "project outcomes"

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
created: "2026-10-06 15:23"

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

<!-- SDLC_INSTANCE_ID: PRJ-026-AutomaticPeeler -->

# 📦 Project Outcomes

## 🔖 Stav projektu

- **Hotové:** CAD model v dvoch variantoch uchytenia ramena, vyrobené hliníkové diely (frézovanie na CNC, obrobenie hrany, zalisovanie čapu) a kompletne zmontovaný šúpač – podstava 25 × 13 cm, závitová tyč Ø 8 mm, disk s hrotmi a rameno s čepeľou na priečnom čape.
- **Plánované:** skúšky šúpania ovocia a zeleniny, pevnosti zostavy a pohodlia ovládania.

## 🧩 Výstupy podľa SDLC / V-modelu

| Fáza | Výstup | Stav |
|---|---|---|
| 1. Business požiadavky | Cieľ, zákazník a kritérium úspechu v [Business](../../projects/PRJ026/sdlc/01-business/notes.md) | ✅ hotové |
| 2. Top Level Architecture | [Diagram komponentov](../../projects/PRJ026/sdlc/03-solution-architecture/design.md) – základná doska, podpery, hriadeľ, kľuka, rameno s čepeľou | ✅ hotové |
| 3. Solution Architecture | Dva varianty uchytenia ramena, zvolené rameno na priečnom čape ([Solution Architecture](../../projects/PRJ026/sdlc/03-solution-architecture/design.md)) | ✅ hotové |
| 4. Analysis | Požiadavky a backlog v [Analysis](../../projects/PRJ026/sdlc/04-analysis/backlog.md) | 🟡 rozpracované |
| 5. Design | [Návrh pre výrobu a prototyp](../../projects/PRJ026/sdlc/05-design/prototype.md) | ✅ hotové |
| 6. Implementation | [Výroba dielov 9. 12. 2026](../../projects/PRJ026/sdlc/06-implementation/code-links.md) | ✅ diely vyrobené, šúpač zmontovaný |
| 7. Verification & Testing | [Skúšky šúpania, pevnosti a ovládania](../../projects/PRJ026/sdlc/07-testing-verification/test-report.md) | 🟡 montáž overená, skúšky šúpania plánované |
| 8. Operation | [Návod na použitie a údržbu](../../projects/PRJ026/sdlc/08-operation/operations.md), ukážka na prezentácii | 🟡 návod hotový, ukážka na prezentácii |

## 🏆 Finálny produkt

![Hotový šúpač AutomaticPeeler](../../projects/PRJ026/media/vyroba/foto-22-produkt-celkovy-pohlad.jpg)

Hotový šúpač stojí na hliníkovej podstave 25 × 13 cm. V dvoch podperách je maticami uchytená závitová tyč Ø 8 mm s diskom s hrotmi na nasadenie jablka, oproti nemu je na priečnom čape rameno s priskrutkovanou čepeľou a na konci tyče kľuka s kolíkovou rúčkou. Repozitár: [github.com/TomasH60/PRJ-026-AutomaticPeeler](https://github.com/TomasH60/PRJ-026-AutomaticPeeler).

Dokumentácia projektu je v priečinku projektu **PRJ026**:

- 🎬 [Prezentácia projektu (slides)](../../projects/PRJ026/presentation/slides.md)
- 🏭 [Výroba dielov – fotky a videá](../../projects/PRJ026/sdlc/06-implementation/code-links.md)
- 🧪 [Prototyp a finálny produkt](../../projects/PRJ026/sdlc/05-design/prototype.md)
- 📊 [Test report](../../projects/PRJ026/sdlc/07-testing-verification/test-report.md)

## 🧭 Porovnanie s Project Summary

| Plánovali sme | Aktuálny stav |
|---|---|
| Návrh mechanizmu a 3D model | ✅ Model hotový, zvolené rameno na priečnom čape |
| Konštrukcia prevažne z hliníka | ✅ Diely vyrobené z hliníkového plechu |
| CNC frézovanie a ďalšie spracovanie kovov | ✅ Frézovanie na portálovej aj stolovej fréze, lisovanie čapu |
| Obstaranie čepele a spojovacích prvkov, zostavenie | ✅ Šúpač kompletne zmontovaný |
| Overenie opakovaného šúpania ovocia a zeleniny | ⬜ Plánované |
| Funkčný a otestovaný šúpač do januára | ⬜ Podľa plánu |

---

## Navigácia
- [🎬 Prezentácia projektu](../../projects/PRJ026/presentation/slides.md)
- [↩️ Späť](../index.md)
