---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.704825+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "fb2522d3-1e2c-4017-9721-18c80f343956"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "slides"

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

[🏠 Domov](../../../index.md) · [⬅️ Nahor](../)
# PRJ026 — Presentation


<img src={require('../media/vyroba/foto-22-produkt-celkovy-pohlad.jpg').default} alt="Hotový šúpač AutomaticPeeler – hliníková podstava, podpery so závitovou tyčou, kľuka, disk s hrotmi a rameno s čepeľou" style={{maxHeight: '480px', width: 'auto', maxWidth: '100%', display: 'block', margin: '0 auto 1rem', borderRadius: '8px'}} />

**AutomaticPeeler – ručný šúpač jabĺk**

*Marek Fiľo (ST056), Tomáš Horička (ST057)*

## 🍎 AutomaticPeeler – ručný šúpač jabĺk {#riesenie}

### Problém
Na trhu vnímame priestor pre kompaktný ručný šúpač s prémiovým spracovaním – taký, ktorý vydrží, dobre vyzerá a v kuchyni pôsobí ako estetický doplnok. Tento predpoklad overujeme porovnaním existujúcich produktov a spätnou väzbou používateľov.

### Riešenie
Jablko sa nasadí na hroty disku upevneného na hriadeli. Otáčaním kľuky sa jablko točí a šúpacie rameno s čepeľou pri tom sleduje jeho obrys. Konštrukcia je prevažne z hliníka obrábaného na CNC fréze.

### Komponenty

| Diel | Funkcia | Materiál / výroba |
|---|---|---|
| Základná doska | Nesie celú zostavu | Hliník, 25 × 13 cm, CNC frézovanie |
| Dve podpery | Vedú hriadeľ nad základňou | Hliník, CNC frézovanie |
| Hriadeľ | Nesie držiak ovocia a prenáša otáčanie z kľuky | Závitová tyč Ø 8 mm, uchytená maticami v podperách |
| Držiak ovocia | Hroty, na ktoré sa nasadí jablko | Hliníkový disk so zalisovanými hrotmi |
| Kľuka | Ručný pohon hriadeľa | Hliníková páka s kolíkovou rúčkou, pripevnená maticou na konci závitovej tyče |
| Šúpacie rameno s čepeľou | Prikladá čepeľ k jablku | Hliníkové rameno na priečnom čape, priskrutkovaná čepeľ |

**Rozmery podstavy:** 25 × 13 cm · **Hriadeľ:** Ø 8 mm

### Tím

| ST ID | Meno | Rola |
|---|---|---|
| ST056 | Marek Fiľo | Project Lead, Designer – koordinácia a návrh |
| ST057 | Tomáš Horička | Developer, Machinist – výroba a montáž |

## 🔍 Požiadavky a analýza {#analyza}

Z cieľa projektu sme odvodili hlavné požiadavky a ku každej sme určili, ako ju overíme:

| Požiadavka | Plánované overenie |
|---|---|
| Kompaktné rozmery | Zmeranie zostavy a porovnanie s dohodnutým limitom |
| Pohodlné ručné ovládanie | Praktická skúška a spätná väzba používateľa |
| Opakovane funkčné šúpanie | Skúšky na vopred dohodnutých druhoch ovocia a zeleniny |
| Kvalitné spracovanie | Kontrola povrchu a zostavenia dielov |
| Jednoduché čistenie | Skúška čistenia po použití |

Úplný zoznam požiadaviek a úloh je v [Analysis – backlog](../sdlc/04-analysis/backlog.md).

## 📐 Návrh {#navrh}

V CAD modeli sme porovnávali dva spôsoby uchytenia šúpacieho ramena.

| Rameno s pružinou | Rameno na priečnom čape |
|---|---|
| ![CAD zostava s ramenom otočným okolo zvislého čapu a pružinou](../media/cad/rameno-pruzina.png) | ![CAD zostava so šikmým ramenom medzi dvoma stojkami](../media/cad/rameno-cap.png) |
| Rameno sa otáča okolo zvislého čapu, pružina pritláča čepeľ k jablku. | Rameno je uložené medzi dvoma stojkami na priečnom čape, zelená časť ukazuje polohu čepele. |

Na výrobu sme zvolili variant **rameno na priečnom čape**. Rameno sa sklápa okolo čapu pri základnej doske a čepeľ je priskrutkovaná na jeho hornom konci.

## 🏭 Výroba {#vyroba}

Diely sme vyfrézovali z hliníkového plechu na portálovej CNC fréze s vákuovým stolom. Hranu tenkého dielu sme obrobili na stolovej fréze a čap sme do disku zalisovali na ručnom lise. Celý postup s fotkami a videami je v [Implementation – výroba dielov](../sdlc/06-implementation/code-links.md#vyroba).

<video controls muted playsInline preload="metadata" width="100%" poster={require('../media/vyroba/video-02-frezovanie-dielov-poster.jpg').default}>
  <source src={require('../media/vyroba/video-02-frezovanie-dielov.mp4').default} type="video/mp4" />
</video>

*Video: frézovanie dielov na CNC fréze s chladením hmlou.*

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(260px, 1fr))', gap: '1rem', margin: '1rem 0 1.5rem'}}>
  <figure style={{margin: 0}}>
    <img src={require('../media/vyroba/foto-04-upnutie-plechu.jpg').default} alt="Hliníkový plech na vákuovom stole frézy" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Upnutie plechu na vákuový stôl.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../media/vyroba/foto-08-vyfrezovane-diely.jpg').default} alt="Vyfrézované diely ešte uložené v plechu" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Vyfrézované diely.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../media/vyroba/foto-16-upnutie-vo-zveraku.jpg').default} alt="Tenký diel upnutý zvislo vo zveráku" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Obrábanie hrany na stolovej fréze.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../media/vyroba/foto-17-disk-s-capom.jpg').default} alt="Hliníkový disk so zalisovaným čapom" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Disk so zalisovaným čapom.</em></figcaption>
  </figure>
</div>

<video controls muted playsInline preload="metadata" width="100%" poster={require('../media/vyroba/video-04-obrabanie-hrany-poster.jpg').default}>
  <source src={require('../media/vyroba/video-04-obrabanie-hrany.mp4').default} type="video/mp4" />
</video>

*Video: obrábanie hrany dielu upnutého vo zveráku na stolovej fréze.*

<video controls muted playsInline preload="metadata" width="100%" poster={require('../media/vyroba/video-05-lis-priprava-poster.jpg').default}>
  <source src={require('../media/vyroba/video-05-lis-priprava.mp4').default} type="video/mp4" />
</video>

*Video: uloženie dielu a čapu pod piest lisu.*

<video controls muted playsInline preload="metadata" width="100%" poster={require('../media/vyroba/video-06-lisovanie-capu-poster.jpg').default}>
  <source src={require('../media/vyroba/video-06-lisovanie-capu.mp4').default} type="video/mp4" />
</video>

*Video: zalisovanie čapu na ručnom lise.*

## 🧪 Testovanie {#testovanie}

Plán skúšok a výsledky sú v [Testing & Verification – test report](../sdlc/07-testing-verification/test-report.md).

## 📖 Návod na použitie {#navod}

Podrobný návod, čistenie a bezpečnosť sú v [Operation – operations](../sdlc/08-operation/operations.md).

1. Nasaď jablko na hroty disku na hriadeli.
2. Sklop rameno s čepeľou k jablku.
3. Otáčaj kľukou, kým čepeľ neprejde celý povrch jablka.
4. Odklop rameno a zlož ošúpané jablko.
5. Po použití diely opláchni a utri; dávaj pozor na ostrú čepeľ.

## 🏆 Finálny produkt {#prototyp}

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(220px, 1fr))', gap: '1rem', margin: '1rem 0 1.5rem'}}>
  <figure style={{margin: 0}}>
    <img src={require('../media/vyroba/foto-22-produkt-celkovy-pohlad.jpg').default} alt="Hotový šúpač – celkový pohľad s kľukou, podperami a ramenom s čepeľou" loading="lazy" style={{width: '100%', aspectRatio: '3 / 4', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Celkový pohľad.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../media/vyroba/foto-21-produkt-strana-cepele.jpg').default} alt="Šúpač zo strany ramena s čepeľou" loading="lazy" style={{width: '100%', aspectRatio: '3 / 4', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Strana ramena s čepeľou.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../media/vyroba/foto-23-produkt-kluka.jpg').default} alt="Detail kľuky na konci závitovej tyče" loading="lazy" style={{width: '100%', aspectRatio: '3 / 4', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Kľuka na konci závitovej tyče.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../media/vyroba/foto-24-produkt-rameno-s-cepelou.jpg').default} alt="Rameno s čepeľou a disk s hrotmi" loading="lazy" style={{width: '100%', aspectRatio: '3 / 4', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Rameno s čepeľou a disk s hrotmi.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../media/vyroba/foto-25-produkt-pohlad-zhora.jpg').default} alt="Šúpač pri pohľade zhora" loading="lazy" style={{width: '100%', aspectRatio: '3 / 4', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Pohľad zhora.</em></figcaption>
  </figure>
</div>

Hotový šúpač stojí na hliníkovej podstave 25 × 13 cm. V dvoch podperách je maticami uchytená závitová tyč Ø 8 mm, ktorá nesie disk s hrotmi na nasadenie jablka. Oproti nemu je na priečnom čape uložené rameno s priskrutkovanou čepeľou. Na druhom konci tyče je kľuka s kolíkovou rúčkou.

<video controls muted playsInline preload="metadata" style={{maxWidth: '420px', width: '100%', display: 'block', margin: '0 auto'}} poster={require('../media/vyroba/video-08-otacanie-klukou-poster.jpg').default}>
  <source src={require('../media/vyroba/video-08-otacanie-klukou.mp4').default} type="video/mp4" />
</video>

*Video: otáčanie kľukou a detail ramena s čepeľou pri disku s hrotmi.*


## 🧭 Záver a ďalšia práca {#zaver}

**Podrobnosti po fázach:** [Business](../sdlc/01-business/notes.md) · [Solution Architecture](../sdlc/03-solution-architecture/design.md) · [Analysis](../sdlc/04-analysis/backlog.md) · [Design](../sdlc/05-design/prototype.md) · [Implementation](../sdlc/06-implementation/code-links.md) · [Testing](../sdlc/07-testing-verification/test-report.md) · [Operation](../sdlc/08-operation/operations.md)

**Ďalšie kroky:**
- otestovať šúpanie na rôznych druhoch ovocia a zeleniny,
- získať spätnú väzbu od používateľov k ovládaniu a čisteniu,
- podľa výsledkov upraviť mechanizmus, ergonómiu alebo povrchovú úpravu,
- odhadnúť výrobné náklady pre prípadnú malú sériu.

