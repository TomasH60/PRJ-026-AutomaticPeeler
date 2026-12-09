---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.703043+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "dbf1c832-6c4f-4644-b8eb-e8a297288059"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "prototype"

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

PRJ026 / 05-design / prototype.md

## 🛠️ Návrh pre výrobu

- Nosné diely (základná doska, podpery, rameno) sú navrhnuté ako ploché diely z hliníkového plechu, aby sa dali vyfrézovať na portálovej CNC fréze s vákuovým stolom.
- Diely, ktoré potrebujú obrobiť hranu alebo upnúť zvislo, dokončujeme na stolovej fréze vo zveráku.
- Čap je do hliníkového disku zalisovaný na ručnom lise, takže nepotrebuje skrutkový spoj.
- Čepeľ a spojovací materiál nakupujeme.

Postup výroby s fotkami a videami je v [06 Implementation](../06-implementation/code-links.md).

## 🧪 Prvý prototyp – skúšobné zloženie (9. 12. 2026)

Vyrobené diely sme poskladali na základnú dosku, aby sme overili, či do seba zapadajú a sedia otvory pre skrutky.

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(240px, 1fr))', gap: '1rem', margin: '1rem 0 1.5rem'}}>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-18-diely-pred-montazou.jpg').default} alt="Hliníková základná doska, podpery a pásik ramena na stole" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Vyrobené diely pred montážou.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-19-skusobne-zlozenie.jpg').default} alt="Diely šúpača skúšobne poskladané na základnej doske vrátane disku s čapom" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Skúšobné zloženie na základnej doske.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-17-disk-s-capom.jpg').default} alt="Hliníkový disk so zalisovaným čapom v ruke" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Disk so zalisovaným čapom.</em></figcaption>
  </figure>
</div>

:::info Doplniť
Zistenia zo skúšobného zloženia (čo sedelo, čo treba upraviť) a fotka zmontovaného prototypu.
:::
