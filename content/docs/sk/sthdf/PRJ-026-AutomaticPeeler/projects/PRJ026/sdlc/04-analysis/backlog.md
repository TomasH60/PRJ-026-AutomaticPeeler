---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.703969+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "854c76fc-a5a4-4e67-ae1c-6afcdeba6de5"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "backlog"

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
modified: "2026-12-09 18:45"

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

PRJ026 / 04-analysis / backlog.md

## 📋 Požiadavky

| ID | Požiadavka | Priorita | Plánované overenie | Stav |
|---|---|---|---|---|
| R1 | Šúpač opakovane ošúpe ovocie a zeleninu | vysoká | Skúšky na vopred dohodnutých vzorkách | ⬜ neoverené |
| R2 | Mechanizmus funguje podľa návrhu | vysoká | Skúšobná montáž a chod mechanizmu | 🟡 diely zapadajú, montáž prebieha |
| R3 | Pohodlné ručné ovládanie | stredná | Praktická skúška a spätná väzba používateľa | ⬜ neoverené |
| R4 | Kompaktné rozmery | stredná | Zmeranie zostavy a porovnanie s limitom | ⬜ limit treba dohodnúť |
| R5 | Kvalitné spracovanie, prevažne hliník | stredná | Kontrola povrchu a zostavenia dielov | 🟡 diely vyrobené |
| R6 | Jednoduché čistenie | nízka | Skúška čistenia po použití | ⬜ neoverené |
| R7 | Bezpečná manipulácia s čepeľou, materiály vhodné na potraviny | vysoká | Kontrola návrhu a materiálov | ⬜ neoverené |

Konkrétne limity a kritériá prijatia dohodneme pred príslušnými skúškami. Kým chýbajú alebo neboli overené, požiadavku neoznačíme ako splnenú.

## 🗂️ Backlog

| Úloha | Zodpovedný | Stav |
|---|---|---|
| Definovanie požiadaviek | ST056 | ✅ hotové |
| Návrh mechanizmu a 3D model (2 varianty ramena) | ST056 | ✅ hotové |
| Príprava výrobných podkladov pre CNC | ST057 | ✅ hotové |
| CNC frézovanie hliníkových dielov | ST057 | ✅ hotové (9. 12. 2026) |
| Obrobenie hrany a zalisovanie čapu | ST057 | ✅ hotové (9. 12. 2026) |
| Skúšobné zloženie dielov | ST056, ST057 | ✅ hotové (9. 12. 2026) |
| Výber variantu ramena | ST056 | ⬜ doplniť |
| Obstaranie čepele a spojovacích prvkov | ST057 | ⬜ doplniť |
| Kompletná montáž | ST057 | 🟡 prebieha |
| Skúšky šúpania, pevnosti a ovládania | ST056, ST057 | ⬜ čaká |
| Úpravy podľa výsledkov skúšok | ST056, ST057 | ⬜ čaká |
| Dokumentácia a prezentácia | ST056, ST057 | 🟡 prebieha |

:::info Doplniť
Aktualizuj stav úloh a dopíš tie, ktoré pribudnú počas montáže a testovania.
:::
