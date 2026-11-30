# VATRA — Encyklopédia prežitia

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.3.4 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná · **Offline:** úplne

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Naživo / demo:** https://chiuta.github.io/VATRA/

![VATRA — snímka obrazovky](screenshot.en.png)

Sprievodca prežitím v jedinom súbore HTML (`index.html`), v 8 jazykoch: ~21 sekcií (voda, oheň, úkryt, jedlo, uzly, prvá pomoc, signalizácia, navigácia bez GPS, počasie, prostredia, katastrofy, nebezpečná zver, zdroje pre Rumunsko), interaktívna núdzová súprava, kalkulačky (voda, kalórie, podchladenie/prehriatie, azimut), kompas, slovník a vedomostný kvíz.

**Jazyky:** všetky sekcie sprievodcu, slovník a vedomostný kvíz sú dostupné v 8 jazykoch; oficiálne vlastné mená (Salvamont, RO-ALERT atď.), morzeovky, čísla/kódy a latinské vedecké názvy zostávajú nezmenené. Preklady sú automatické a neoverili ich rodení hovoriaci; **obsah o prvej pomoci (KPR, krvácanie/škrtidlo, podchladenie, prehriatie, popáleniny, uštipnutia hadom/kliešťom, šok), dávky na úpravu vody (jód, chlór, SODIS), jedlé rastliny/huby a test jedlosti, ako aj rumunské právne predpisy a čísla tiesňových liniek (112, SMS 113, Salvamont, RO-ALERT) vyžadujú odbornú kontrolu**; ide o verné preklady bez pridaných rád. Aktuálna otázka kvízu sa obnoví až pri ďalšej otázke po zmene jazyka.

**Všeobecný vzdelávací obsah; nenahrádza certifikovaný kurz prvej pomoci alebo prežitia, miestny záchranný tím ani odborné lekárske posúdenie.** V núdzi v Rumunsku volajte 112. Informácie v sprievodcovi (vrátane čísel, kontaktných telefónov, údajov o zveri alebo legislatíve) môžu zastarať; overte si oficiálne zdroje. Kalkulačky sú orientačné.

## Použitie
Prehľadávajte celého sprievodcu z poľa v bočnom paneli (skratka `/`).
Otvorte `index.html` v prehliadači (alebo verziu zverejnenú cez GitHub Pages); funguje offline. Téma „Noc“/„Deň“ v bočnom paneli (voľba sa zapamätá). Zaškrtnutia v súprave, vaše poznámky, postup v kvíze a téma sa ukladajú automaticky, lokálne v prehliadači (`localStorage`, kľúč `vatra:v1`); môžete ich vymazať z bočného panela („Vymazať údaje uložené v prehliadači“) alebo exportovať/importovať ako súbor.

## Novinky (v1.1.0, 14. október 2026)

V tejto verzii nie sú žiadne nové vzdelávacie funkcie: **opakovanie v rozostupoch už existuje** (§19 Vedomostný kvíz, „Režim: opakovanie v rozostupoch“, s exportom/importom postupu) a neduplikovalo sa. Jediným doplnkom je nižšie uvedená súprava.

### Transparentnosť a záloha (fff-kit)

Kliknutie (alebo Enter) na zobrazenú verziu (`v 1.1.0 · 2026-10-14`) otvorí okno „Transparentnosť“: deklarované sieťové hostiteľské servery (0 externých požiadaviek), kľúče lokálneho úložiska s veľkosťami, použité API, veľkosť a SHA-256 súboru (s kontrolou stiahnutého súboru) a **záloha** údajov aplikácie do súboru `.fff.json` (voliteľne zašifrovaná heslom, AES-GCM 256 / PBKDF2; heslo nemožno obnoviť), import s potvrdením a vymazanie údajov aplikácie. Súprava (`fff-kit`, moduly: core, label, bundle) je vložená do `index.html`, nevykonáva žiadne sieťové požiadavky a nemení existujúce údaje; bez nej aplikácia funguje rovnako. Záloha súpravy zahŕňa voliteľný kľúč úložiska aplikácie (ak ste povolili ukladanie údajov v zariadení), nie postup v kvíze, ktorý sa exportuje cez „Exportovať postup“. Texty súpravy sú v 8 jazykoch (ro, en, fr, it, es, pt, hu, de); **preklady fr/it/es/pt/hu/de sú automatické a neoverili ich rodení hovoriaci**. Vlastné rozhranie a obsah aplikácie sú tiež dostupné v 8 jazykoch (pozri poznámku o jazykoch na začiatku); preklady obsahu sú automatické a neoverili ich rodení hovoriaci.

## Novinky (v2.0.0, 26. október 2026)

- **§21 Osobný plán**: vyberte prostredie (7 z §13), ročné obdobie a výstroj, ktorú nosíte; sprievodca zoradí priority podľa Pravidla troch (§3), ukáže, čo máte a čo chýba, a odkáže na správne stránky (§4–§11). Základné texty pochádzajú z existujúcich odsekov sprievodcu; neboli pridané žiadne nové lekárske údaje ani čísla. Len vzdelávací materiál – nenahrádza školenie a upozornenie „volajte 112“ ostáva viditeľné.
- **Tlačiteľný núdzový lístok** (kontakty, zdravotné informácie, trasa a čas návratu): zostáva len v prehliadači, je súčasťou úplnej zálohy a tlačí sa spolu s plánom. **Rýchly test** z 5 otázok z existujúceho kvízu.
- Žiadny nový sieťový prístup; kľúče úložiska sa nezmenili (plán a lístok sú uložené v `vatra:v1`).

## Údaje a súkromie
Overené auditom: stránka nevykonáva žiadne sieťové požiadavky (0 požiadaviek pri načítaní, žiadne `fetch`/CDN/externé písma) a nikam nič neposiela; jediné úložisko je lokálne `localStorage` (kľúč `vatra:v1`, so zaškrtnutiami súpravy, poznámkami, postupom v kvíze a témou), rovnako súkromné ako samotný súbor. Geolokácia (tlačidlo v kalkulačke azimutu) sa používa iba na požiadanie, lokálne. Externé odkazy (Salvamont, RO-ALERT, Červený kríž atď.) sa otvoria iba po kliknutí. Má prísnu politiku CSP (meta): žiadne sieťové pripojenia (`connect-src 'none'`), skript povolený iba podľa hashu SHA-256 (bez `unsafe-inline` pre skripty), vložené štýly.

## Obmedzenia
- Zdroje sú uvedené len čiastočne (bez podrobných bibliografických odkazov); odhad populácie medveďov má teraz zdroj (AGERPRES, 10. apríl 2025); legislatíva o zásahoch proti medveďom sa často mení (GEO 60/2025 a následný zákon) a nie je citovaná článok po článku: skontrolujte legislatie.just.ro.
- Test jedlosti a postupy prvej pomoci sú všeobecné zhrnutia, nie lekárske protokoly.

## Licencia

MIT — pozri súbor `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Všetky knižnice tretích strán zahrnuté v súbore si ponechávajú vlastné licencie.

Odkaz „Nahlásiť chybu“ (GitHub) teraz smeruje na `chiuta/vatra`. Lekárske rady a rady na prežitie (vrátane univerzálneho testu jedlosti, označeného „len rastliny, posledná možnosť“) zostávajú obsahom autora, s upozornením na stránke a vyššie.

Audit: 2026-10-10

## Vrecková karta a inštalácia (v2.1.0)

Tlačidlo **Vytlačiť vreckovú kartu** (bočný panel) vytlačí jednu vreckovú kartu (A4, vystrihnúť podľa bodkovanej čiary) s Pravidlom troch, poradím rozhodnutí, signálmi a scenárom hovoru na 112 vo zvolenom jazyku; zvyšok sprievodcu sa netlačí. Texty pochádzajú zo sprievodcu, takže ostávajú synchronizované. **Inštalácia ako aplikácie (PWA):** manifest a service worker už existovali; tlačidlo **Nainštalovať ako aplikáciu** sa teraz zobrazí, keď ho prehliadač ponúkne, inak sa zobrazí textová nápoveda (funguje len zo zverejnenej stránky https, nie z lokálneho súboru). Vložený (blob) manifest sa nepoužil: vyžadoval by uvoľnenie `manifest-src`.

## Vrecková karta s vlastnými údajmi (2.2.0)

Ak ste v aplikácii vyplnili **núdzový lístok** (meno, kontakty, zdravotné údaje, trasa, vozidlo) a/alebo vytvorili **plán**, vrecková karta pri tlači pridá blok „Moje údaje (vyplnené vami vo VATRA; nie sú súčasťou sprievodcu)“: vyplnené polia a súhrn plánu (prostredie, ročné obdobie, zaškrtnutá výstroj). Blok sa po tlači vyprázdni (`afterprint`); údaje zostávajú len v aplikácii, ako predtým, a nikam sa neposielajú. Váš text je escapovaný (neinterpretuje sa ako HTML). Ak nie je nič vyplnené, karta je rovnaká ako v 2.1.

**Nezmenené a prečo:** „vložený“ (blob) manifest PWA sa NEUROBIL: `manifest.webmanifest` a `sw.js` už existujú a vložený manifest by vyžadoval uvoľnenie `manifest-src` v CSP. Mapa a súprava nie sú na karte. Zmestenie na A4 sa overilo emuláciou média `print`, nie na skutočnej tlačiarni. Nový popis vo fr/it/es/pt/de/hu je strojový preklad.

## História / Zoznam zmien

### 2.2.0 — 2026-10-27
- Vrecková karta voliteľne obsahuje používateľov núdzový lístok a súhrn plánu.

- **2.1.0 — 2026-10-27:** tlačiteľná vrecková karta (CSS `@media print`) a tlačidlo inštalácie PWA; riadky Stav/Offline; CHANGELOG.md (predchádzajúca: v2.0.0).

### 1.3.10 — 2026-10-23
- Index tepla: teraz sleduje úplný algoritmus NWS (najprv jednoduchý vzorec, Rothfuszova regresia až pri dosiahnutí 80 °F, plus dve zdokumentované korekcie pre veľmi nízku a veľmi vysokú vlhkosť); predtým boli hodnoty blízko prahu 27 °C a pri vlhkosti < 13 % alebo > 85 % mierne nepresné.
- Osobné poznámky: najviac 500 poznámok (obnova, import a ručné pridanie), aby škodlivý súbor alebo záloha nemohli zamrznúť stránku ani zaplniť úložisko.
- Na dotykových obrazovkách (`pointer: coarse`) majú ovládacie prvky ponuky, témy a jazyka dotykovú plochu 44 px.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: potvrdenie „obnoviť zaškrtnutia súpravy“ teraz používa zdieľaný prístupný dialóg súpravy (FFF.dialog); vlastná kópia kódu dialógu aplikácie (vrátane záložného natívneho `confirm`) bola odstránená. Správanie a preklady sa nezmenili.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu; dotykové plochy/text opravené

### 1.3.6 — 2026-10-22
- Prístupnosť: vyhľadávacie pole teraz zobrazuje jasný krúžok zamerania (kontrast aspoň 3:1) v nočnej aj dennej téme.

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu.

### 1.3.4 — 2026-10-22
- Potvrdenie obnovenia zaškrtnutí súpravy je preložený modálny dialóg namiesto confirm() prehliadača.
- Prístupnosť: štyri polia na import súborov (záloha, kontrolný zoznam, postup opakovania, poznámky) majú názvy oznamované čítačkami obrazovky.
- Mobil: na úzkych obrazovkách má text aspoň 12 px a tlačidlá a polia majú väčšie dotykové plochy.

### 1.3.3 — 2026-10-22
- V rumunskom rozhraní majú pojmy slovníka, uzly a možnosti kvízu, ktoré zostali v angličtine (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB atď.), teraz rumunské názvy s anglickým pojmom v zátvorke; „Home“ v talianskej navigácii je teraz „Inizio“.

### 1.3.2 — 2026-10-22
- Meta popis a popis v paneli transparentnosti fff-kit teraz sledujú jazyk rozhrania (predtým len rumunčina).

### 1.3.1 — 2026-10-19
- Celý sprievodca, slovník a kvíz sú preložené do en, fr, it, es, pt, de, hu (súbor narastie na približne 1,5 MB); rozhranie už nie je len rumunské. Lekársky obsah a obsah o prežití vyžaduje odbornú kontrolu.

### 1.2.0 — 2026-10-19
- Nové: v kalkulačke „Azimut a vzdialenosť“ odkaz „↗ Obloha práve teraz, v Bolte“ (poloha z polí, zaokrúhlená na ~1 km; otvára sa v novej karte; upozornenie na históriu).

### 1.1.0 — 2026-10-14
- fff-kit: okno „Transparentnosť“ (kliknutie na verziu) a jednotná záloha `.fff.json`. Obsah a opakovanie v rozostupoch sa nezmenili.

### 1.0.4 — 2026-10-12
- Verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii (bočný panel).

### 1.0.3 — 11. október 2026 (7. kolo)
- Nové: vyhľadávanie v celom sprievodcovi (pole v bočnom paneli, skratka `/`; bez ohľadu na diakritiku, výsledky s úryvkom a skokom na nájdené miesto).
- Opravené: v sekciách iných ako Domov nemala stránka nadpis prvej úrovne (axe-core `page-has-heading-one`); teraz sa nadpis „VATRA“ v bočnom paneli mimo domovskej stránky stáva nadpisom prvej úrovne.

### 1.0.2 — 11. október 2026 (6. kolo)
- Pridané: automatické lokálne ukladanie súpravy, poznámok, postupu v kvíze a témy (s tlačidlom na vymazanie); CSP so `script-src` podľa hashu.

### 1.0.1 — 11. október 2026
- Opravené: hlavný nadpis už počas animácie nezobrazuje náhodné znaky (efekt odhalenia; konečný text je vždy na stránke).
- Opravené: prístupnosť: mobilná hlavička je `<header>`, nadpisy pätičky sú h3 (správne poradie); 0 porušení axe-core pri 1280 a 360 px.
- Pridané: prísna politika CSP; verzia 1.0.1 sa zobrazuje v bočnom paneli.
- Aktualizované: údaje o medveďoch overené 11.10.2026 (zdroj: AGERPRES, 10.04.2025); formulácia o legislatíve už netvrdí neoverenú zmenu z mája 2026. Zdroje overené 11.10.2026.

