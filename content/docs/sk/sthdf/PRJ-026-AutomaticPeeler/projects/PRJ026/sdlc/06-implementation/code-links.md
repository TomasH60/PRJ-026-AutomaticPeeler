---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.703661+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "0e746627-6639-40ab-8d6b-3e97ba36eef1"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "code links"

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

PRJ026 / 06-implementation / code-links.md

## 🔗 Podklady

| Podklad | Odkaz |
|---|---|
| Repozitár projektu | doplniť |
| CAD model (zostava a diely) | doplniť |
| Výrobné podklady pre CNC (DXF / G-kód) | doplniť |

:::info Doplniť
Odkazy na repozitár, CAD súbory a výrobné podklady (napr. priečinok v repozitári alebo zdieľaný disk).
:::

## 🏭 Výroba dielov – 9. 12. 2026 {#vyroba}

Prvé diely šúpača sme vyrobili z hliníkového plechu. Väčšinu obrysov sme vyfrézovali na portálovej CNC fréze s vákuovým stolom, menšie operácie sme dokončili na stolovej fréze a čap sme do disku zalisovali na ručnom lise. Na konci dňa sme diely skúšobne poskladali.

### 1. Príprava frézy a upnutie plechu

Plech drží na stole podtlak. Tesniacou šnúrou v drážkach stola sme ohraničili plochu, na ktorej má vákuum pôsobiť, aby sa nestrácalo cez nezakrytú časť stola. Pod plech sme vložili podkladovú dosku, aby fréza pri prerezávaní nepoškodila stôl.

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(260px, 1fr))', gap: '1rem', margin: '1rem 0 1.5rem'}}>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-01-vakuovy-stol.jpg').default} alt="Prázdny vákuový stôl CNC frézy s rastrom drážok" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Vákuový stôl portálovej CNC frézy pred upnutím.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-02-tesniaca-snura.jpg').default} alt="Ukladanie bielej tesniacej šnúry do drážok stola" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Ukladanie tesniacej šnúry do drážok stola.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-03-ohranicenie-plochy.jpg').default} alt="Šnúrou ohraničený obdĺžnik na vákuovom stole" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Uzavretý obrys vymedzuje plochu, ktorú bude nasávať vákuum.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-04-upnutie-plechu.jpg').default} alt="Hliníkový plech položený na podkladovej doske na stole frézy" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Hliníkový plech na podkladovej doske, pripravený na obrábanie.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-05-nulovanie-ovladacom.jpg').default} alt="Ruky držiace ručný ovládač frézy pri stroji" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Nastavenie nulového bodu obrobku ručným ovládačom.</em></figcaption>
  </figure>
</div>

### 2. Frézovanie obrysov a drážok

Fréza vyrezáva obrysy dielov a drážky v plechu. Hliník sa pri obrábaní lepí na nástroj, preto sme rezné miesto chladili hmlou z dvoch trysiek po stranách vretena. Diely sme nechali v plechu, kým fréza nedokončila všetky dráhy.

<video controls muted playsInline preload="metadata" width="100%" poster={require('../../media/vyroba/video-01-frezovanie-drazky-poster.jpg').default}>
  <source src={require('../../media/vyroba/video-01-frezovanie-drazky.mp4').default} type="video/mp4" />
</video>

*Video: frézovanie drážky v hliníkovom plechu s chladením hmlou.*

<video controls muted playsInline preload="metadata" width="100%" poster={require('../../media/vyroba/video-02-frezovanie-dielov-poster.jpg').default}>
  <source src={require('../../media/vyroba/video-02-frezovanie-dielov.mp4').default} type="video/mp4" />
</video>

*Video: priebeh obrábania – výmena nástrojov zo zásobníka, frézovanie obrysov a otvorov.*

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(260px, 1fr))', gap: '1rem', margin: '1rem 0 1.5rem'}}>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-06-frezovanie-chladenie.jpg').default} alt="Vreteno frézy s dvomi tryskami chladenia nad plechom" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Vreteno s tryskami chladenia hmlou.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-07-frezovanie-drazky.jpg').default} alt="Detail frézovania pozdĺžnej drážky v plechu" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Detail frézovania pozdĺžnej drážky.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-08-vyfrezovane-diely.jpg').default} alt="Vyfrézované obdĺžnikové diely ešte uložené v plechu" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Vyfrézované diely po dokončení programu.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-09-zvysok-plechu.jpg').default} alt="Zvyšok hliníkového plechu s vyrezanými otvormi po dieloch" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Zvyšok plechu po vybratí dielov.</em></figcaption>
  </figure>
</div>

### 3. Druhé upnutie a riadenie stroja

Menšie diely sme upli na stôl znova a dorobili na nich otvory. Na obrazovke riadiaceho systému sme pred spustením kontrolovali dráhy nástroja.

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(260px, 1fr))', gap: '1rem', margin: '1rem 0 1.5rem'}}>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-10-druhe-upnutie.jpg').default} alt="Ukladanie menšieho kusu plechu na vákuový stôl" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Upnutie menšieho dielu na druhú operáciu.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-11-frezovanie-otvoru.jpg').default} alt="Frézovanie kruhového otvoru v diele" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Frézovanie otvoru v diele.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-12-zasobnik-nastrojov.jpg').default} alt="Zásobník nástrojov frézy s viacerými držiakmi" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Zásobník nástrojov – fréza mení nástroje automaticky.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-13-obsluha-stroja.jpg').default} alt="Člen tímu obsluhuje CNC frézu ručným ovládačom" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Obsluha frézy počas obrábania.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-14-drahy-nastroja.jpg').default} alt="Monitor riadiaceho systému so zobrazenými dráhami nástroja" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Náhľad dráh nástroja v riadiacom systéme.</em></figcaption>
  </figure>
</div>

<video controls muted playsInline preload="metadata" style={{maxWidth: '420px', width: '100%', display: 'block'}} poster={require('../../media/vyroba/video-03-riadiaci-softver-poster.jpg').default}>
  <source src={require('../../media/vyroba/video-03-riadiaci-softver.mp4').default} type="video/mp4" />
</video>

*Video: simulácia pohybu nástroja v riadiacom systéme frézy.*

### 4. Obrábanie hrany na stolovej fréze

Tenký diel sme upli zvislo do zveráka na menšej fréze a obrobili jeho hranu. Na veľkej fréze by sa diel v tejto polohe upnúť nedal.

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(260px, 1fr))', gap: '1rem', margin: '1rem 0 1.5rem'}}>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-15-mensia-freza.jpg').default} alt="Pracovný priestor menšej CNC frézy s upínačmi" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Pracovný priestor stolovej frézy.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-16-upnutie-vo-zveraku.jpg').default} alt="Tenký hliníkový diel upnutý zvislo vo zveráku" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Diel upnutý zvislo vo zveráku.</em></figcaption>
  </figure>
</div>

<video controls muted playsInline preload="metadata" width="100%" poster={require('../../media/vyroba/video-04-obrabanie-hrany-poster.jpg').default}>
  <source src={require('../../media/vyroba/video-04-obrabanie-hrany.mp4').default} type="video/mp4" />
</video>

*Video: obrábanie hrany dielu upnutého vo zveráku.*

### 5. Lisovanie čapu

Čap sme do hliníkového disku zalisovali na ručnom pákovom lise. Disk sme uložili do prípravku, aby čap vošiel do otvoru kolmo.

<video controls muted playsInline preload="metadata" width="100%" poster={require('../../media/vyroba/video-05-lis-priprava-poster.jpg').default}>
  <source src={require('../../media/vyroba/video-05-lis-priprava.mp4').default} type="video/mp4" />
</video>

*Video: uloženie dielu a čapu pod piest lisu.*

<video controls muted playsInline preload="metadata" width="100%" poster={require('../../media/vyroba/video-06-lisovanie-capu-poster.jpg').default}>
  <source src={require('../../media/vyroba/video-06-lisovanie-capu.mp4').default} type="video/mp4" />
</video>

*Video: zalisovanie čapu pákou lisu.*

<video controls muted playsInline preload="metadata" width="100%" poster={require('../../media/vyroba/video-07-lisovanie-disku-poster.jpg').default}>
  <source src={require('../../media/vyroba/video-07-lisovanie-disku.mp4').default} type="video/mp4" />
</video>

*Video: lisovanie disku v prípravku a hotový diel.*

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(260px, 1fr))', gap: '1rem', margin: '1rem 0 1.5rem'}}>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-17-disk-s-capom.jpg').default} alt="Hliníkový disk so zalisovaným čapom v ruke" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Hliníkový disk so zalisovaným čapom.</em></figcaption>
  </figure>
</div>

### 6. Skúšobné zloženie

Vyrobené diely sme poskladali na základnú dosku, aby sme overili, či do seba zapadajú a sedia otvory pre skrutky.

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(260px, 1fr))', gap: '1rem', margin: '1rem 0 1.5rem'}}>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-18-diely-pred-montazou.jpg').default} alt="Hliníková základná doska, podpery a pásik ramena na stole" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Vyrobené diely pred montážou.</em></figcaption>
  </figure>
  <figure style={{margin: 0}}>
    <img src={require('../../media/vyroba/foto-19-skusobne-zlozenie.jpg').default} alt="Diely šúpača skúšobne poskladané na základnej doske vrátane disku s čapom" loading="lazy" style={{width: '100%', aspectRatio: '4 / 3', objectFit: 'contain', background: 'var(--ifm-color-emphasis-100)', borderRadius: '6px'}} />
    <figcaption><em>Skúšobné zloženie dielov na základnej doske.</em></figcaption>
  </figure>
</div>

