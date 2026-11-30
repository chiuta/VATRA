# VATRA — Encyclopaedia Superstitis

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.3.4 · **Novissime renovatum:** 2026-11-22

**Status:** stabilis · **Sine retiaculo (offline):** plene

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**In vivo / specimen:** https://chiuta.github.io/VATRA/

![VATRA — imago tabulae](screenshot.en.png)

Manuale ad superstitem manendum in uno tantum documento HTML (`index.html`), in 8 linguis: ~21 partes (aqua, ignis, tegumentum, cibus, nodi, prima auxilia, signa, navigatio sine GPS, tempestas, loca, calamitates, fera periculosa, subsidia pro Romania), sarcina interactiva pro necessitate, calculatores (aqua, caloriae, hypothermia/hyperthermia, azimuthum), pyxis nautica, glossarium et quaestionarium scientiae.

**Linguae:** omnes manualis partes, glossarium et quaestionarium scientiae in 8 linguis praesto sunt; nomina propria officialia (Salvamont, RO-ALERT, etc.), signa Morsiana, numeri/codices et nomina scientifica Latina immutata manent. Versiones automaticae sunt nec a locutoribus nativis comprobatae; **contenta primorum auxiliorum (CPR, sanguinis profluvium/tourniquet, hypothermia, hyperthermia, ustiones, morsus serpentium/ricinorum, shock), doses purgandae aquae (iodum, chlorum, SODIS), plantae/fungi esculenti et experimentum edulitatis, itemque regulae iuridicae Romaniae et numeri necessitatis (112, SMS 113, Salvamont, RO-ALERT) recognitionem peritorum requirunt**; fideles sunt versiones sine consiliis additis. Quaestio quaestionarii praesens ad proximam tantum quaestionem post mutationem linguae renovatur.

**Contentum generale ad educationem; non substituit cursum probatum primorum auxiliorum vel superstitis manendi, nec turmam salvationis localem, nec aestimationem medicam peritam.** In necessitate, in Romania, voca 112. Notitiae in manuali (inclusis numeris, numeris contactus, datis de fera vel legibus) obsolescere possunt; fontes officiales inspice. Calculatores indicativi sunt.

## Usus
Totum manuale quaere ex campo in margine laterali (compendium `/`).
Aperi `index.html` in navigatro (vel versionem per GitHub Pages publicatam); sine retiaculo operatur. Thema "Nox"/"Dies" in margine laterali (electio memoriae mandatur). Signa sarcinae, notae tuae, progressus quaestionarii et thema automatice, localiter in navigatro servantur (`localStorage`, clavis `vatra:v1`); ea ex margine laterali delere potes ("Data in navigatro servata dele") vel ut documentum exportare/importare.

## Novae facultates (v1.1.0, 14 Octobris 2026)

Nullae novae facultates discendi in hac versione: **repetitio intervallata iam exstat** (§19 Quaestionarium scientiae, "Modus: Repetitio intervallata", cum exportatione/importatione progressus) nec duplicata est. Sola accessio est instrumentarium infra.

### Perspicuitas et exemplar subsidiarium (fff-kit)

Ictus (vel Enter) in versione exhibita (`v 1.1.0 · 2026-10-14`) fenestram "Perspicuitas" aperit: hospites retis declarati (0 petitiones externae), claves repositionis localis cum magnitudinibus, API adhibitae, magnitudo et SHA-256 documenti (cum probatore pro documento delato) et **exemplar subsidiarium** datorum applicationis in documentum `.fff.json` (facultative cum signo arcano cryptatum, AES-GCM 256 / PBKDF2; signum arcanum recuperari non potest), importatio cum confirmatione et deletio datorum applicationis. Instrumentarium (`fff-kit`, moduli: core, label, bundle) in `index.html` insertum est, nullas petitiones retis facit et data exstantia non mutat; sine eo applicatio eodem modo operatur. Exemplar subsidiarium instrumentarii claviem facultativam repositionis applicationis comprehendit (si conservationem datorum in machina activasti), non progressum quaestionarii, qui per "Exporta progressum" exportatur. Textus instrumentarii in 8 linguis sunt (ro, en, fr, it, es, pt, hu, de); **versiones fr/it/es/pt/hu/de automaticae sunt nec a locutoribus nativis comprobatae**. Ipsa interfacies et contenta applicationis etiam in 8 linguis praesto sunt (vide notam de linguis prope initium); versiones contentorum automaticae sunt nec a locutoribus nativis comprobatae.

## Novae facultates (v2.0.0, 26 Octobris 2026)

- **§21 Consilium personale**: elige locum (septem ex §13), anni tempus et instrumenta quae portas; manuale prioritates secundum Regulam Trium (§3) ordinat, quid habeas et quid desit ostendit, et ad paginas aptas (§4–§11) ducit. Textus fundamentales ex paragraphis manualis exstantibus sumuntur; nulla nova data medica neque numeri addita sunt. Materia tantum educativa - institutionem non substituit, et monitio "voca 112" conspicua manet.
- **Nota necessitatis imprimibilis** (contacta, notitiae medicae, iter et hora reditus): in navigatro tantum manet, pars est exemplaris subsidiarii pleni et cum consilio imprimitur. **Experimentum breve** quinque quaestionum ex quaestionario exstanti.
- Nullus novus aditus ad rete; claves repositionis immutatae (consilium et nota in `vatra:v1` vivunt).

## Data et secretum
Auditu comprobatum: pagina nullas petitiones retis facit (0 petitiones in onerando, nullum `fetch`/CDN/litterae externae) et nihil usquam mittit; sola repositio est `localStorage` locale (clavis `vatra:v1`, cum signis sarcinae, notis, progressu quaestionarii et themate), tam secreta quam ipsum documentum. Geolocatio (pulsator in calculatore azimuthi) tantum ad petitionem, localiter, adhibetur. Nexus externi (Salvamont, RO-ALERT, Crux Rubra, etc.) tantum ictu aperiuntur. Politicam CSP severam (meta) habet: nullae nexus retis (`connect-src 'none'`), scriptum tantum per SHA-256 hash permissum (sine `unsafe-inline` pro scripto), stili inline.

## Limitationes
- Fontes tantum ex parte citantur (sine referentiis bibliographicis accuratis); aestimatio multitudinis ursorum nunc fontem habet (AGERPRES, 10 Aprilis 2025); lex de interventu circa ursos saepe mutatur (GEO 60/2025 et lex subsequens) nec articulatim citatur: legislatie.just.ro inspice.
- Experimentum edulitatis et procedurae primorum auxiliorum summaria generalia sunt, non protocolla medica.

## Licentia

MIT — vide documentum `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Quaelibet bibliotheca tertiarum partium in documento inclusa suas licentias proprias servat.

Nexus "Errorem nuntia" (GitHub) nunc ad `chiuta/vatra` ducit. Consilia medica/superstitis manendi (inclusum experimento universali edulitatis, notato "tantum plantae, ultimum remedium") contentum auctoris manent, cum monitione in pagina et supra.

Auditus: 2026-10-10

## Charta pera et institutio (v2.1.0)

Pulsator **Imprime chartam perae** (margo lateralis) unam chartam perae imprimit (A4, secanda secundum lineam punctatam) cum Regula Trium, ordine decisionum, signis et exemplari vocationis 112, in lingua electa; reliquum manualis non imprimitur. Textus ex manuali sumuntur, itaque synchroni manent. **Institutio ut applicatio (PWA):** manifestum et service worker iam exstabant; pulsator **Instituere ut applicationem** nunc apparet cum navigatrum eum offert, alioquin monitum textuale (operatur tantum ex pagina https publicata, non ex documento locali). Manifestum inline (blob) non adhibitum est: laxationem `manifest-src` requireret.

## Charta pera cum tuis datis (2.2.0)

Si **notam necessitatis** (nomen, contacta, singula medica, iter, vehiculum) impleveris et/vel **consilium** in applicatione generaveris, charta pera in imprimendo caudicem addit "Mea data (a te in VATRA completa; non pars manualis)": campos completos et summarium consilii (locus, anni tempus, instrumenta signata). Caudex post impressionem vacuatur (`afterprint`); data in applicatione tantum manent, ut antea, et nusquam mittuntur. Textus tuus escapatur (non ut HTML interpretatur). Nulla re completa, charta cum versione 2.1 idem est.

**Immutatum et cur:** manifestum PWA "inline" (blob) NON factum est: `manifest.webmanifest` et `sw.js` iam exstant, et manifestum inline laxationem `manifest-src` in CSP requireret. Tabula et instrumentarium in charta non sunt. Aptatio ad A4 emulatione medii `print` comprobata est, non impressore vero. Titulus novus in fr/it/es/pt/de/hu versio machinalis est.

## Historia / Acta mutationum

### 2.2.0 — 2026-10-27
- Charta pera facultative notam necessitatis usoris et summarium consilii comprehendit.

- **2.1.0 — 2026-10-27:** charta perae imprimibilis (CSS `@media print`) et pulsator institutionis PWA; lineae Status/Sine retiaculo; CHANGELOG.md (praecedens: v2.0.0).

### 1.3.10 — 2026-10-23
- Index caloris: nunc plenum algorithmum NWS sequitur (prius formula simplex, regressio Rothfusz tantum cum 80 °F attingit, praeterea duae correctiones documentatae pro umiditate valde humili et valde alta); antea valores prope limen 27 °C et in umiditate < 13 % vel > 85 % paulo erant incorrecti.
- Notae personales: maxime 500 notae (restitutio, importatio et additio manualis), ne documentum malignum vel exemplar subsidiarium paginam congelare vel repositionem implere possit.
- In screenis tactilibus (`pointer: coarse`) regimina menu, thematis et linguae scopum tactus 44 px habent.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: confirmatio "restitue indicem controlli" nunc dialogo accessibili communi instrumentarii utitur (FFF.dialog); exemplar proprium codicis dialogi applicationis (inclusa eius native `confirm` fallback) remotum est. Mores et versiones immutati sunt.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: scopi tactus et magnitudo textus minima; scopi tactus/textus correcti

### 1.3.6 — 2026-10-22
- Accessibilitas: campus quaerendi nunc anulum focus clarum ostendit (contrastus saltem 3:1) in themate noctis et diei.

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, tutela contra clickjacking.

### 1.3.4 — 2026-10-22
- Confirmatio restitutionis indicis controlli est dialogus modalis translatus loco `confirm()` navigatri.
- Accessibilitas: quattuor campi importationis documentorum (exemplar subsidiarium, index controlli, progressus repetitionis, notae) nomina habent a lectoribus screeni enuntiata.
- Mobile: textus saltem 12 px est et pulsatores et campi maiores scopos tactus in screenis angustis habent.

### 1.3.3 — 2026-10-22
- in interfacie Romanica, termini glossarii, nodi et optiones quaestionarii quae Anglice relicti erant (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB etc.) nunc nomina Romanica cum termino Anglico in parenthesi habent; "Home" in navigatione Italica nunc est "Inizio".

### 1.3.2 — 2026-10-22
- Descriptio meta et descriptio in tabula perspicuitatis fff-kit nunc linguam interfaciei sequuntur (antea Romanice tantum).

### 1.3.1 — 2026-10-19
- Totum manuale, glossarium et quaestionarium in en, fr, it, es, pt, de, hu translata sunt (documentum ad circiter 1,5 MB crescit); interfacies non iam solum Romanica est. Contentum medicum/superstitis manendi recognitionem peritorum requirit.

### 1.2.0 — 2026-10-19
- Novum: in calculatore "Azimuthum et distantia", nexus "↗ Caelum nunc, in Bolta" (positio ex campis, ad ~1 km rotundata; in nova tabella aperitur; monitio de historia).

### 1.1.0 — 2026-10-14
- fff-kit: fenestra "Perspicuitas" (ictus in versione) et exemplar subsidiarium unificatum `.fff.json`. Contentum et repetitio intervallata non mutata sunt.

### 1.0.4 — 2026-10-12
- Versio et dies novissimae renovationis in applicatione exhibentur (margo lateralis).

### 1.0.3 — 11 Octobris 2026 (circuitus 7)
- Novum: quaestio per totum manuale (campus in margine laterali, compendium `/`; diacriticis non sensibilis, eventus cum fragmento et saltu ad locum inventum).
- Correctum: in partibus praeter Domum pagina titulum gradus 1 non habebat (axe-core `page-has-heading-one`); nunc titulus "VATRA" in margine laterali extra paginam Domus fit titulus gradus 1.

### 1.0.2 — 11 Octobris 2026 (circuitus 6)
- Additum: conservatio automatica localis sarcinae, notarum, progressus quaestionarii et thematis (cum pulsatore deletionis); CSP cum `script-src` per hash.

### 1.0.1 — 11 Octobris 2026
- Correctum: titulus heroicus non iam litteras fortuitas in animatione ostendit (effectus revelationis; textus finalis semper in pagina est).
- Correctum: accessibilitas: caput mobile est `<header>`, tituli pedis paginae sunt h3 (ordo rectus); 0 violationes axe-core ad 1280 et 360 px.
- Additum: politica CSP severa; versio 1.0.1 in margine laterali exhibita.
- Renovatum: data de ursis comprobata die 11.10.2026 (fons: AGERPRES, 10.04.2025); formula de lege non iam mutationem non comprobatam Maii 2026 asserit. Fontes comprobati die 11.10.2026.

