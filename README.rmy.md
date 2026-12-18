# VATRA — Enciklopedia e Dživdipnaskiri

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.3.4 · **Palutni nevipen:** 22 novembre 2026

**Statuso:** stabilo · **Offline:** sasto

Čhiba e interfaćakiri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Dromendar / demo:** https://chiuta.github.io/VATRA/

![VATRA — pozha e ekranoskiri](screenshot.en.png)

Jekh vodič vaś o dživdipen ani jekh HTML fajla (`index.html`), pe 8 čhibja: ~21 sekcie (paji, jag, avri-pe-garavipaske than, xaben, ćhandle, ikjuto e sastipnaskiro, signalura, navigacia bi GPS-eskiri, vremea, thema, katastrofe, nasul džungale zivinđa, resurse vaś e Romania), jekh interaktivno kompleto vaś e phari situacie, kalkulatora (paji, kalorie, hipotermia/hipertermia, azimuto), jekh kompaso, jekh glosaro thaj jekh kvizo vaś e džanipen.

**Čhibja:** sa e sekcie e vodičeskere, o glosaro thaj o kvizo si ande 8 čhibja; e oficiale ađukere nava (Salvamont, RO-ALERT thaj aver), e simbolura e Morseskere, e numere/kodura thaj e latinske nauka nava ačhon sar si. E prevodura si automatikane thaj nane dikhle katar e manuša save e čhib džanen sar dajakiri; **o sadržaji vaś o ikjuto e sastipnaskiro (CPR, curipen e ratesko/tourniquet, hipotermia, hipertermia, phabaripen, dandipen e sapesko/e kušnjakoro, šoko), e dozi vaś o ćistipen e paňakoro (jodo, hloro, SODIS), e xaben e rukhendar/e gribendar thaj o test vaś o xaben, sar i e romanutne legalne pravila thaj e numere vaś e phari situacie (112, SMS 113, Salvamont, RO-ALERT) trebuin specialisto dikhipen**; si pravo prevodura, bi dodavipen e ćhibjakoro sfato. O akanutno pučhipen e kvizoskoro bućharel nevo numa ando aver pučhipen pala e ćhibjakiri paruvipen.

**Generalno edukativno sadržaji; nae ćhinel o sertifikuime kurso vaś o ikjuto e sastipnaskiro vaj dživdipen, e lokalno spašavaćko ekipa vaj e specialisto sastipnaskiri valuacia.** Ande jekh phari situacia, ando Romania, vičin pe 112. E informacie ando vodič (ande lende e numera, e kontaktura, e datumi pe zivinđa vaj pe zakoni) šaj ačhon purane; dikh e oficiale izvora. E kalkulatora si indikativne.

## Ćeraripen
Rod ando sasto vodič katar o kotor ando thaneskiro bar (shortcut `/`).
Putar o `index.html` ande jekh browseri (vaj i versia publikuime pe GitHub Pages); bućharel offline. O tema "Rat"/"Džives" ando thaneskiro bar (i alosarda ćerel-pe duma). O ćidipena e kompleteskere, ćire personale beležke, o progreso e kvizoskoro thaj o tema garaven-pe automatikane, lokalno ando browseri (`localStorage`, ključo `vatra:v1`); šaj ćhinen len andar o thaneskiro bar ("Ćhin e datumi garade ando browseri") vaj te eksportuines/importuines len sar fajla.

## Neve funkcie (v1.1.0, 14 oktombre 2026)

Nane neve sikljovne funkcie ande custi versia: **i spaced repetition (ćerdi-ćerdi pale sikljovipen) si dija** (§19 Kvizo vaś e džanipen, "Mod: Spaced repetition", save eksportuime/importuime e progresoske) thaj nae duplikuime. O jekh dodavipen si o kompleto tele.

### Transparenca thaj kopia vaś sigurancia (fff-kit)

Jekh klik (vaj Enter) pe i versia sikavdi (`v 1.1.0 · 2026-10-14`) putarel o prozori "Transparenca": e deklarime mrežakere hosturi (0 avrutne cirdipena), e ključura e lokalne garavipaskere save e baripnasa, e API save si ćerde, o baripen thaj o SHA-256 e fajlako (save jekh kontrolaši vaś jekh tele-lino fajla) thaj i **kopia vaś sigurancia** e datenđi e aplikaciakere ande jekh fajla `.fff.json` (opcionalno šifruime e parolasa, AES-GCM 256 / PBKDF2; i parola našti ćidel-pe palpale), importo e konfirmaciasa thaj ćhinipen e datenđengo e aplikaciakere. O kompleto (`fff-kit`, moduli: core, label, bundle) si pastuime ando `index.html`, na ćerel nisave mrežakere cirdipena thaj na paruvel e datenđa so si; bi leste i aplikacia bućharel jekh sar. I kopia vaś sigurancia e kompleteskiri ćhidel o opcionalno ključo e garavipaskoro e aplikaciakoro (te ćan putardo o garavipen e datenđengo pe aparato), na o progreso e kvizoskoro, savo si eksportuime prekal "Export progress". E teksturi e kompleteskere si ande 8 čhibja (ro, en, fr, it, es, pt, hu, de); **e prevodura fr/it/es/pt/hu/de si automatikane thaj nane dikhle katar e manuša save e čhib džanen sar dajakiri**. O interfejso thaj o sadržaji e aplikaciakoro si ađahar ande 8 čhibja (dikh i nota vaś e čhibja pasha o bokh); e prevodura e sadržajeskere si automatikane thaj nane dikhle katar e manuša save e čhib džanen sar dajakiri.

## Neve funkcie (v2.0.0, 26 oktombre 2026)

- **§21 Personalo plano**: alos o thema (e 7 andar o §13), o sezono thaj o alati save ličhares; o vodič redin e prioriteturen e Regulasa e 3 (§3), sikavel so ćan thaj so naćan, thaj sikavel pe e čače pagine (§4–§11). E bazne teksturi avenpe andar e paragrafura so si ando vodič; nae dodine neve medicinale datenđa vaj numere. Numa edukativno materialo - nae ćhinel o sikljovipen, thaj o dikhipen "vičin pe 112" ačhel dikhlo.
- **Printabilo bilježka vaś e phari situacie** (kontaktura, medicinale informacie, drom thaj ora e boldipnaskiri): ačhel numa ando browseri, si kotor e sasto kopiako vaś sigurancia thaj printuil-pe jekhetane e planosa. **Zuralo test** katar 5 pučhipena andar o kvizo so si.
- Nisavo neva mrežakoro access; e ključura e garavipaskere nane paruvde (o plano thaj i bilježka bešen ando `vatra:v1`).

## Datenđa thaj privatnost
Verificuime katar audito: i pagina na ćerel nisave mrežakere cirdipena (0 cirdipena ando čhutipen, bi `fetch`/CDN/avrutne fontura) thaj ni ćhivel khanči khaj; o jekh garavipen si o lokalno `localStorage` (ključo `vatra:v1`, e ćidipenca e kompleteskere, e bilježkenca, o progreso e kvizoskoro thaj o tema), ađahar privatno sar o fajla korkoro. I geolokacia (o buton ando kalkulatori e azimutoskoro) si ćerdi numa pe mangipen, lokalno. E avrutne linkura (Salvamont, RO-ALERT, e Loli Kruće thaj aver) putaren-pe numa pe klik. Si les jekh strikto CSP politika (meta): nisave mrežakere ćhandipena (`connect-src 'none'`), skripta alosarda numa e SHA-256 hashesa (bi `unsafe-inline` vaś e skripta), inline stilura.

## Limite
- E izvora si citime numa dolde-dolde (bi detaljna bibliografikane referenci); i estimacia e međvedenđi populaciakiri akana si les jekh izvoro (AGERPRES, 10 aprile 2025); i legislacia vaś e intervencia pal e međvedi paruvel-pe but drom (GEO 60/2025 thaj o paluno zakoni) thaj nae citime artikolo pe artikolo: dikh legislatie.just.ro.
- O test e xabnaskoro thaj e procedure e ikjuto e sastipnaskere si generalne rezimeja, na medicinale protokoluri.

## Licenca

MIT — dikh o fajla `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Sa e biblioteki e trito rigakere so si ande fajla ačhaven peskere licence.

O link "Report an error" (GitHub) akana ledžal pe `chiuta/vatra`. O medicinalo/dživdipnaskiro sfato (ande lende o universalo test e xabnaskoro, markuime "numa rukha, paluno pućhipen") ačhel o sadržaji e autoriskoro, e upozorenjesa pe i pagina thaj opral.

Audito: 2026-10-10

## Dzepno kartela thaj instalacia (v2.1.0)

O buton **Printuin e dzepno kartela** (thaneskiro bar) printuil jekh dzepno kartela (A4, ćhin pal i punktuime linija) e Regulasa e 3, e redosa e odlukenđo, e signalenca thaj o skripto vaś o vičipen pe 112, ando alosardo čhib; o aver vodič na printuil-pe. E teksturi aven andar o vodič, ađahar ačhon sinkronizuime. **Instalacia sar aplikacia (PWA):** o manifesto thaj o service worker si dija; jekh buton **Instaluin sar aplikacia** akana ikljol kana o browseri le sikavel, aver ke jekh teksturalo sfato (bućharel numa katar i publikuime https pagina, na katar jekh lokalno fajla). Jekh inline (blob) manifesto na ulo ćerdo: ka mangel te ćhutel mek o `manifest-src`.

## Dzepno kartela e ćire detalenca (2.2.0)

Te pherdan i **bilježka vaś e phari situacie** (nav, kontaktura, medicinale detalje, drom, vozilo) thaj/vaj ćerdan o **plano** ande aplikacia, i dzepno kartela dodel kana printuil-pe jekh blokos "Mande detalje (pherde tut ando VATRA; nane kotor e vodičeskoro)": e pherde thana thaj o rezimeo e planosko (thema, sezono, ćidipe alati). O blokos ćhalavel-pe pal o printipen (`afterprint`); e datenđa ačhen numa ando aplikacia, sar angleder, thaj ni bičhalen-pe khaj. Ćiro teksto si escapuime (na tolkuil-pe sar HTML). Te nane pherdo khanči, i kartela si jekh sar o 2.1.

**Na paruvdo thaj sostar:** o "inline" (blob) PWA manifesto NA ulo ćerdo: `manifest.webmanifest` thaj `sw.js` si dija, thaj jekh inline manifesto ka mangel te ćhutel mek o `manifest-src` ando CSP. I karta thaj o kompleto nane pe i kartela. O A4 pherdipen ulo dikhlo e `print` media emulaciasa, na jekh čačo printeriha. O neva etiketa ande fr/it/es/pt/de/hu si mašinsko prevodo.

## Istoria / Changelog

### 2.2.0 — 2026-10-27
- I dzepno kartela opcionalno ćhidel i bilježka vaś e phari situacie e ćirakoro thaj o rezimeo e planosko.

- **2.1.0 — 2026-10-27:** printabilo dzepno kartela (CSS `@media print`) thaj buton vaś instalacia PWA; rjanda Statuso/Offline; CHANGELOG.md (angluni: v2.0.0).

### 1.3.10 — 2026-10-23
- Indekso e tatipnaskoro: akana ćalavel o sasto NWS algoritmo (angle i sasti formula, i Rothfusz regresia numa kana ikljol pe 80 °F, thaj e duj dokumentuime korekcie vaś but tele thaj but opral vlaga); angleder, e vrednosti paše o prago 27 °C thaj kana i vlaga si < 13 % vaj > 85 % sas cikno ćorre.
- Personale bilježke: maksimum 500 bilježke (restauracia, importo thaj ručno dodavipen), hem jekh dušmanuno fajla vaj kopia te na šaj te phandel i pagina vaj te pherel o garavipen.
- Pe e ekrani save pipin-pe (`pointer: coarse`) o meni, o tema thaj e čhibjakere kontroli si les jekh 44 px pipaskiro cilji.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: i konfirmacia "resetuin i lista" akana lel o zajedničko pristupačno dijalogo e kompleteskoro (FFF.dialog); i aplikaciakiri korkoro kopia e dijalogoskere kodoskiri (ande lende pesko nativo `confirm` fallback) ulo ćhindo. O ćeripen thaj e prevodura na paruvde.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: pipaskere cilje thaj minimalo baripen e tekstoskoro; pipaskere cilje/teksto sarde

### 1.3.6 — 2026-10-22
- Pristupačnost: o rodipnaskiro than akana sikavel jekh zuralo fokus-kolo (kontrasto bar 3:1) ande e duj temi, rat thaj džives.

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 iteracie, zaštita pal clickjacking.

### 1.3.4 — 2026-10-22
- I konfirmacia e listakere resetosko si jekh prevodo modalo dijalogo ando than e browserakere `confirm()`.
- Pristupačnost: e štar importoskere fajla-thana (kopia vaś sigurancia, lista, progreso e pale-sikljovipnaskoro, bilježke) si len nava save čhona e ekranoskere čitači.
- Mobilo: o teksto si bar 12 px thaj e butonura thaj e thana si len maj bare pipaskere cilje pe e cikne ekrani.

### 1.3.3 — 2026-10-22
- ando romanutno interfejso, e termeni e glosaroskere, e ćhandle thaj e kvizoskere opcie save ačhile ande anglikani čhib (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB thaj aver) akana si len romanutne nava e anglikane termenesa ande zagrade; "Home" ando italikano navigacia akana si "Inizio".

### 1.3.2 — 2026-10-22
- O meta-opis thaj o opis ando panelo e transparencakoro e fff-kit-eskoro akana phiren pala i čhib e interfejsoskiri (angleder numa romanutno).

### 1.3.1 — 2026-10-19
- Sasto vodič, o glosaro thaj o kvizo si prevodime ande en, fr, it, es, pt, de, hu (o fajla bararel pe cca 1,5 MB); o interfejso nae maj numa romanutno. O medicinalo/dživdipnaskiro sadržaji mangel specialisto dikhipen.

### 1.2.0 — 2026-10-19
- Neve: ando kalkulatori "Azimuto thaj dur", o link "↗ O nebo akana, ando Bolta" (i pozicia katar e thana, kruglime pe ~1 km; putarel-pe ande nevo tab; upozorenje vaś e istoria).

### 1.1.0 — 2026-10-14
- fff-kit: o prozori "Transparenca" (klik pe i versia) thaj jekhetano `.fff.json` kopia vaś sigurancia. O sadržaji thaj i spaced repetition na paruvde.

### 1.0.4 — 2026-10-12
- I versia thaj o datumo e palutne nevipnaskoro sikaven-pe ande aplikacia (thaneskiro bar).

### 1.0.3 — 11 oktombre 2026 (runda 7)
- Neve: rodipen ande sasto vodič (o than ando thaneskiro bar, shortcut `/`; bi diakritike, rezultate e snippetosa thaj prasaripen ko arakhlo than).
- Sarde: pe e sekcie save nane Home i pagina nas les nisavo kothor e ghesiko nivelosko (axe-core `page-has-heading-one`); akana o "VATRA" kotor ando thaneskiro bar ačhel kotor e ghesiko nivelosko avri katar i Home pagina.

### 1.0.2 — 11 oktombre 2026 (runda 6)
- Dodino: automatikano lokalno garavipen e kompleteskoro, e bilježkenđo, e progresoskoro e kvizoskoro thaj e temako (e butonesa vaś ćhinipen); CSP e `script-src` pal hash.

### 1.0.1 — 11 oktombre 2026
- Sardo: o heroiskoro kotor na sikavel maj hazarde ćorre karakteri ande animacia (reveal efekto; o paluno teksto si sa ando pagina).
- Sardo: pristupačnost: o mobilo kotor opral si `<header>`, e kotora tele si h3 (sasti redos); 0 axe-core pharipena pe 1280 thaj 360 px.
- Dodino: strikto CSP politika; i versia 1.0.1 sikavdi ando thaneskiro bar.
- Nevo kerdo: e datenđa vaś e međvedi verificuime pe 11.10.2026 (izvoro: AGERPRES, 10.04.2025); o vorbavipen pal i legislacia na tvrdinel maj nisavo ne-verificuime paruvipen katar o maj 2026. E izvora verificuime pe 11.10.2026.

