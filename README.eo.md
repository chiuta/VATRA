# VATRA — La Postvivada Enciklopedio

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.3.4 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete (offline):** plene

Lingvoj de la interfaco: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Rete / demo:** https://chiuta.github.io/VATRA/

![VATRA — ekrankopio](screenshot.en.png)

Postvivada gvidilo en unu sola HTML-dosiero (`index.html`), en 8 lingvoj: ~21 sekcioj (akvo, fajro, ŝirmejo, manĝaĵo, nodoj, unua helpo, signalado, navigado sen GPS, vetero, medioj, katastrofoj, danĝeraj bestoj, rimedoj por Rumanio), interaktiva krizpakaĵo, kalkuliloj (akvo, kalorioj, hipotermio/hipertermio, azimuto), kompaso, glosaro kaj scioquiz.

**Lingvoj:** ĉiuj sekcioj de la gvidilo, la glosaro kaj la scioquiz estas haveblaj en la 8 lingvoj; oficialaj propraj nomoj (Salvamont, RO-ALERT ktp.), Morse-simboloj, nombroj/kodoj kaj latinaj sciencaj nomoj restas senŝanĝaj. La tradukoj estas aŭtomataj kaj ne kontrolitaj de denaskaj parolantoj; **la enhavo pri unua helpo (CPR, sangado/turniketo, hipotermio, hipertermio, brulvundoj, mordoj de serpentoj/iksodoj, ŝoko), la dozoj por akvopurigado (jodo, kloro, SODIS), la manĝeblaj plantoj/fungoj kaj la manĝebleco-testo, kaj la rumanaj juraj reguloj kaj urĝaj telefonnumeroj (112, SMS 113, Salvamont, RO-ALERT) bezonas fakan kontrolon**; ili estas fidelaj tradukoj sen aldonitaj konsiloj. La aktuala demando de la quiz refreŝiĝas nur ĉe la sekva demando post lingvoŝanĝo.

**Ĝenerala eduka enhavo; ĝi ne anstataŭas atestitan kurson pri unua helpo aŭ postvivado, la lokan savteamon nek fakan medicinan takson.** En krizo, en Rumanio, telefonu 112. La informoj en la gvidilo (inkluzive de ciferoj, kontakttelefonoj, datenoj pri faŭno aŭ leĝaro) povas malaktuali; kontrolu la oficialajn fontojn. La kalkuliloj estas nur indikaj.

## Uzado
Serĉu en la tuta gvidilo per la kampo en la flanka breto (mallongigo `/`).
Malfermu `index.html` en retumilo (aŭ la version publikigitan per GitHub Pages); ĝi funkcias senrete. Temo "Nokto"/"Tago" en la flanka breto (la elekto estas memorata). La markoj de la pakaĵo, viaj propraj notoj, la progreso de la quiz kaj la temo estas konservataj aŭtomate, loke en la retumilo (`localStorage`, ŝlosilo `vatra:v1`); vi povas forigi ilin el la flanka breto ("Forigi datenojn konservitajn en la retumilo") aŭ eksporti/importi ilin kiel dosieron.

## Novaj funkcioj (v1.1.0, 14 oktobro 2026)

Neniuj novaj lernfunkcioj en ĉi tiu versio: **intervala ripetado jam ekzistas** (§19 Scioquiz, "Reĝimo: Intervala ripetado", kun eksporto/importo de progreso) kaj ne estis duobligita. La sola aldono estas la ilaro sube.

### Travidebleco kaj sekurkopio (fff-kit)

Klako (aŭ Enter) sur la montrata versio (`v 1.1.0 · 2026-10-14`) malfermas la fenestron "Travidebleco": la deklaritaj retaj gastigantoj (0 eksteraj petoj), la lokaj konservoŝlosiloj kun grandoj, la uzitaj API-oj, la grando kaj SHA-256 de la dosiero (kun kontrolilo por elŝutita dosiero) kaj la **sekurkopio** de la datenoj de la aplikaĵo en `.fff.json`-dosieron (laŭvole ĉifrita per pasvorto, AES-GCM 256 / PBKDF2; la pasvorto ne rehaveblas), importon kun konfirmo kaj forigon de la datenoj de la aplikaĵo. La ilaro (`fff-kit`, moduloj: core, label, bundle) estas algluita en `index.html`, ne faras retajn petojn kaj ne ŝanĝas ekzistantajn datenojn; sen ĝi la aplikaĵo funkcias same. La sekurkopio de la ilaro kovras la laŭvolan konservoŝlosilon de la aplikaĵo (se vi ebligis konservadon de datenoj sur la aparato), ne la progreson de la quiz, kiu eksportiĝas per "Eksporti progreson". La tekstoj de la ilaro estas en 8 lingvoj (ro, en, fr, it, es, pt, hu, de); **la tradukoj fr/it/es/pt/hu/de estas aŭtomataj kaj ne kontrolitaj de denaskaj parolantoj**. La propra interfaco kaj enhavo de la aplikaĵo estas ankaŭ haveblaj en la 8 lingvoj (vidu la lingvonoton proksime al la komenco); la tradukoj de la enhavo estas aŭtomataj kaj ne kontrolitaj de denaskaj parolantoj.

## Novaj funkcioj (v2.0.0, 26 oktobro 2026)

- **§21 Persona plano**: elektu la medion (la 7 el §13), la sezonon kaj la ilaron, kiun vi portas; la gvidilo ordigas prioritatojn laŭ la Regulo de 3 (§3), montras kion vi havas kaj kio mankas, kaj direktas al la taŭgaj paĝoj (§4–§11). La bazaj tekstoj venas el la ekzistantaj alineoj de la gvidilo; neniuj novaj medicinaj datenoj aŭ ciferoj estis aldonitaj. Nur eduka materialo - ĝi ne anstataŭas trejnadon, kaj la averto "telefonu 112" restas videbla.
- **Presebla kriznoto** (kontaktoj, medicinaj informoj, itinero kaj reveno-horo): restas nur en la retumilo, estas parto de la plena sekurkopio kaj presiĝas kune kun la plano. **Rapida testo** de 5 demandoj el la ekzistanta quiz.
- Neniu nova reta aliro; la konservoŝlosiloj senŝanĝaj (la plano kaj la noto loĝas en `vatra:v1`).

## Datenoj kaj privateco
Kontrolita per revizio: la paĝo faras neniujn retajn petojn (0 petoj ĉe ŝargo, neniu `fetch`/CDN/ekstera tiparo) kaj nenion sendas ien; la sola konservejo estas loka `localStorage` (ŝlosilo `vatra:v1`, kun la markoj de la pakaĵo, notoj, progreso de la quiz kaj temo), tiel privata kiel la dosiero mem. Geolokado (la butono en la azimuta kalkulilo) estas uzata nur laŭpete, loke. Eksteraj ligiloj (Salvamont, RO-ALERT, la Ruĝa Kruco ktp.) malfermiĝas nur per klako. Ĝi havas striktan CSP-politikon (meta): neniuj retaj konektoj (`connect-src 'none'`), skripto permesata nur per SHA-256-haketo (sen `unsafe-inline` por skripto), enliniaj stiloj.

## Limigoj
- Fontoj estas citataj nur parte (sen detalaj bibliografiaj referencoj); la takso de la ursa populacio nun havas fonton (AGERPRES, 10 aprilo 2025); la leĝaro pri intervenoj rilate al ursoj ofte ŝanĝiĝas (GEO 60/2025 kaj la posta leĝo) kaj ne estas citata artikolo post artikolo: kontrolu legislatie.just.ro.
- La manĝebleco-testo kaj la unuhelpaj proceduroj estas ĝeneralaj resumoj, ne medicinaj protokoloj.

## Licenco

MIT — vidu la dosieron `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Ĉiuj triaflankaj bibliotekoj inkluzivitaj en la dosiero konservas siajn proprajn licencojn.

La ligilo "Raporti eraron" (GitHub) nun montras al `chiuta/vatra`. La medicinaj/postvivadaj konsiloj (inkluzive de la universala manĝebleco-testo, markita "nur plantoj, lasta rimedo") restas enhavo de la aŭtoro, kun la averto sur la paĝo kaj supre.

Revizio: 2026-10-10

## Poŝkarto kaj instalo (v2.1.0)

La butono **Presi la poŝkarton** (flanka breto) presas unu poŝkarton (A4, tranĉenda laŭ la punktita linio) kun la Regulo de 3, la ordo de decidoj, signaloj kaj la voka skripto por 112, en la elektita lingvo; la cetero de la gvidilo ne presiĝas. La tekstoj venas el la gvidilo, do ili restas sinkronaj. **Instalo kiel aplikaĵo (PWA):** la manifesto kaj la service worker jam ekzistis; butono **Instali kiel aplikaĵon** nun aperas kiam la retumilo ofertas ĝin, alie tekstoindiko (funkcias nur de la publikigita https-paĝo, ne de loka dosiero). Enlinia (blob) manifesto ne estis uzata: ĝi postulus malstriktigon de `manifest-src`.

## Poŝkarto kun viaj propraj detaloj (2.2.0)

Se vi plenigis la **krizoton** (nomo, kontaktoj, medicinaj detaloj, itinero, veturilo) kaj/aŭ generis la **planon** en la aplikaĵo, la poŝkarto aldonas ĉe presado blokon "Miaj detaloj (plenigitaj de vi en VATRA; ne parto de la gvidilo)": la plenigitajn kampojn kaj la resumon de la plano (medio, sezono, markita ilaro). La bloko malplenigiĝas post presado (`afterprint`); la datenoj restas nur en la aplikaĵo, kiel antaŭe, kaj estas senditaj nenien. Via teksto estas eskapita (ne interpretata kiel HTML). Kun nenio plenigita, la karto estas identa al 2.1.

**Senŝanĝa kaj kial:** la "enlinia" (blob) PWA-manifesto NE estis farita: `manifest.webmanifest` kaj `sw.js` jam ekzistas, kaj enlinia manifesto postulus malstriktigon de `manifest-src` en la CSP. La mapo kaj la ilaro ne estas sur la karto. La taŭgeco por A4 estis kontrolita per emulado de la `print`-medio, ne per reala presilo. La nova etikedo en fr/it/es/pt/de/hu estas maŝintradukita.

## Historio / Ŝanĝprotokolo

### 2.2.0 — 2026-10-27
- La poŝkarto laŭvole inkluzivas la krizoton de la uzanto kaj la resumon de la plano.

- **2.1.0 — 2026-10-27:** presebla poŝkarto (CSS `@media print`) kaj instalbutono de PWA; linioj Stato/Senrete; CHANGELOG.md (antaŭa: v2.0.0).

### 1.3.10 — 2026-10-23
- Varmindekso: nun sekvas la plenan NWS-algoritmon (unue la simpla formulo, regreso de Rothfusz nur kiam ĝi atingas 80 °F, plus la du dokumentitaj korektoj por tre malalta kaj tre alta humido); antaŭe la valoroj proksime al la sojlo de 27 °C kaj ĉe humido < 13 % aŭ > 85 % estis iomete malĝustaj.
- Personaj notoj: maksimume 500 notoj (restaŭro, importo kaj mana aldono), por ke malica dosiero aŭ sekurkopio ne povu frostigi la paĝon aŭ plenigi la konservejon.
- Sur tuŝekranoj (`pointer: coarse`) la kontroloj de menuo, temo kaj lingvo havas tuŝcelon de 44 px.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: la konfirmo "restarigi la kontrollliston" nun uzas la komunan alireblan dialogon de la ilaro (FFF.dialog); la propra kopio de la dialogkodo de la aplikaĵo (inkluzive de ĝia native `confirm` fallback) estis forigita. Konduto kaj tradukoj estas senŝanĝaj.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: tuŝceloj kaj minimuma teksta grando; tuŝceloj/teksto korektitaj

### 1.3.6 — 2026-10-22
- Alirebleco: la serĉkampo nun montras klaran fokusan ringon (kontrasto de almenaŭ 3:1) en la nokta kaj taga temoj.

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking.

### 1.3.4 — 2026-10-22
- La konfirmo de rekomencigo de la kontrollisto estas tradukita modala dialogo anstataŭ la `confirm()` de la retumilo.
- Alirebleco: la kvar dosierimportaj kampoj (sekurkopio, kontrollisto, ripetprogreso, notoj) havas nomojn anoncatajn de ekranlegiloj.
- Poŝtelefono: la teksto estas almenaŭ 12 px kaj butonoj kaj kampoj havas pli grandajn tuŝcelojn sur mallarĝaj ekranoj.

### 1.3.3 — 2026-10-22
- en la rumana interfaco, glosaraj terminoj, nodoj kaj quiz-opcioj, kiuj restis en la angla (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB ktp.), nun havas rumanajn nomojn kun la angla termino inter krampoj; "Home" en la itala navigado nun estas "Inizio".

### 1.3.2 — 2026-10-22
- La meta-priskribo kaj la priskribo en la travidebleca panelo de fff-kit nun sekvas la lingvon de la interfaco (antaŭe nur la rumanan).

### 1.3.1 — 2026-10-19
- La tuta gvidilo, la glosaro kaj la quiz estas tradukitaj en en, fr, it, es, pt, de, hu (la dosiero kreskas al ĉirkaŭ 1,5 MB); la interfaco jam ne estas nur rumana. La medicina/postvivada enhavo bezonas fakan kontrolon.

### 1.2.0 — 2026-10-19
- Nova: en la kalkulilo "Azimuto kaj distanco", la ligilo "↗ La ĉielo nun, en Bolta" (pozicio el la kampoj, rondigita al ~1 km; malfermiĝas en nova langeto; averto pri historio).

### 1.1.0 — 2026-10-14
- fff-kit: la fenestro "Travidebleco" (klako sur la versio) kaj unuigita sekurkopio `.fff.json`. La enhavo kaj la intervala ripetado ne ŝanĝiĝis.

### 1.0.4 — 2026-10-12
- La versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo (flanka breto).

### 1.0.3 — 11 oktobro 2026 (rondo 7)
- Nova: serĉo en la tuta gvidilo (kampo en la flanka breto, mallongigo `/`; senatenta pri supersignoj, rezultoj kun eltiraĵo kaj salto al la trovita loko).
- Riparita: en aliaj sekcioj ol Hejmo la paĝo ne havis nivelon-1-titolon (axe-core `page-has-heading-one`); nun la titolo "VATRA" en la flanka breto fariĝas nivelo-1-titolo ekster la Hejma paĝo.

### 1.0.2 — 11 oktobro 2026 (rondo 6)
- Aldonita: aŭtomata loka konservado de la pakaĵo, notoj, progreso de la quiz kaj temo (kun forigbutono); CSP kun `script-src` laŭ haketo.

### 1.0.1 — 11 oktobro 2026
- Riparita: la heroa titolo ne plu montras hazardajn signojn dum la animacio (malkaŝa efekto; la fina teksto ĉiam estas en la paĝo).
- Riparita: alirebleco: la poŝtelefona kapo estas `<header>`, la piedaj titoloj estas h3 (ĝusta ordo); 0 malobservoj de axe-core ĉe 1280 kaj 360 px.
- Aldonita: strikta CSP-politiko; versio 1.0.1 montrata en la flanka breto.
- Ĝisdatigita: datenoj pri ursoj kontrolitaj la 11.10.2026 (fonto: AGERPRES, 10.04.2025); la formulado pri leĝaro ne plu asertas nekontrolitan ŝanĝon de majo 2026. Fontoj kontrolitaj la 11.10.2026.

