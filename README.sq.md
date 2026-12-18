# VATRA — Enciklopedia e mbijetesës

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.3.4 · **Përditësuar së fundi:** 2026-11-22

**Statusi:** i qëndrueshëm · **Jashtë linje (offline):** i plotë

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Drejtpërdrejt / demo:** https://chiuta.github.io/VATRA/

![VATRA — pamje ekrani](screenshot.en.png)

Një udhëzues mbijetese në një skedar të vetëm HTML (`index.html`), në 8 gjuhë: ~21 seksione (uji, zjarri, strehimi, ushqimi, nyjet, ndihma e parë, sinjalizimi, orientimi pa GPS, moti, mjediset, fatkeqësitë, fauna e rrezikshme, burime për Rumaninë), një çantë interaktive urgjence, kalkulatorë (uji, kalori, hipotermia/hipertermia, azimuti), një busull, një fjalor dhe një kuiz njohurish.

**Gjuhët:** të gjitha seksionet e udhëzuesit, fjalori dhe kuizi i njohurive janë të disponueshme në 8 gjuhë; emrat e përveçëm zyrtarë (Salvamont, RO-ALERT etj.), simbolet Morse, numrat/kodet dhe emrat shkencorë latinë mbeten siç janë. Përkthimet janë automatike dhe nuk janë verifikuar nga folës amtarë; **përmbajtja e ndihmës së parë (CPR, gjakderdhja/garroja, hipotermia, hipertermia, djegiet, kafshimet e gjarprit/rriqrës, shoku), dozat e pastrimit të ujit (jod, klor, SODIS), bimët/kërpudhat e ngrënshme dhe testi i ngrënshmërisë, si dhe rregullat ligjore rumune dhe numrat e urgjencës (112, SMS 113, Salvamont, RO-ALERT) kërkojnë rishikim nga specialistë**; janë përkthime besnike pa asnjë këshillë të shtuar. Pyetja aktuale e kuizit rifreskohet vetëm në pyetjen e radhës pas ndryshimit të gjuhës.

**Përmbajtje e përgjithshme edukative; nuk zëvendëson një kurs të certifikuar të ndihmës së parë ose të mbijetesës, ekipin vendor të shpëtimit apo vlerësimin mjekësor të specialistit.** Në rast urgjence, në Rumani, telefononi 112. Informacioni në udhëzues (përfshirë shifrat, numrat e kontaktit, të dhënat mbi faunën ose legjislacionin) mund të vjetërohet; kontrolloni burimet zyrtare. Kalkulatorët janë orientues.

## Përdorimi
Kërkoni në të gjithë udhëzuesin nga fusha në shiritin anësor (shkurtorja `/`).
Hapni `index.html` në një shfletues (ose versionin e publikuar përmes GitHub Pages); funksionon jashtë linje. Tema "Natë"/"Ditë" në shiritin anësor (zgjedhja mbahet mend). Shenjat e çantës, shënimet tuaja, përparimi në kuiz dhe tema ruhen automatikisht, lokalisht në shfletues (`localStorage`, çelësi `vatra:v1`); mund t'i fshini nga shiriti anësor ("Fshi të dhënat e ruajtura në shfletues") ose t'i eksportoni/importoni si skedar.

## Veçori të reja (v1.1.0, 14 tetor 2026)

Asnjë veçori e re mësimore në këtë version: **përsëritja e hapësuar ekziston tashmë** (§19 Kuizi i njohurive, "Modaliteti: Përsëritje e hapësuar", me eksport/import të përparimit) dhe nuk u dyfishua. I vetmi shtesë është çanta më poshtë.

### Transparenca dhe kopja rezervë (fff-kit)

Një klikim (ose Enter) mbi versionin e shfaqur (`v 1.1.0 · 2026-10-14`) hap dritaren "Transparenca": hostet e rrjetit të deklaruar (0 kërkesa të jashtme), çelësat e ruajtjes lokale me madhësitë, API-t e përdorura, madhësinë dhe SHA-256 të skedarit (me një kontrollues për një skedar të shkarkuar) dhe **kopjen rezervë** të të dhënave të aplikacionit në një skedar `.fff.json` (opsionalisht e enkriptuar me fjalëkalim, AES-GCM 256 / PBKDF2; fjalëkalimi nuk mund të rikuperohet), importin me konfirmim dhe fshirjen e të dhënave të aplikacionit. Kiti (`fff-kit`, modulet: core, label, bundle) është ngjitur në `index.html`, nuk bën kërkesa rrjeti dhe nuk ndryshon të dhënat ekzistuese; pa të aplikacioni funksionon njëlloj. Kopja rezervë e kitit përfshin çelësin opsional të ruajtjes së aplikacionit (nëse keni aktivizuar mbajtjen e të dhënave në pajisje), jo përparimin në kuiz, i cili eksportohet përmes "Eksporto përparimin". Tekstet e kitit janë në 8 gjuhë (ro, en, fr, it, es, pt, hu, de); **përkthimet fr/it/es/pt/hu/de janë automatike dhe nuk janë verifikuar nga folës amtarë**. Ndërfaqja dhe përmbajtja e vetë aplikacionit janë gjithashtu të disponueshme në 8 gjuhë (shihni shënimin mbi gjuhët pranë fillimit); përkthimet e përmbajtjes janë automatike dhe nuk janë verifikuar nga folës amtarë.

## Veçori të reja (v2.0.0, 26 tetor 2026)

- **§21 Plani personal**: zgjidhni mjedisin (7 nga §13), stinën dhe pajisjet që mbani; udhëzuesi i rendit prioritetet sipas Rregullit të 3-ve (§3), tregon çfarë keni dhe çfarë ju mungon, dhe orienton te faqet e duhura (§4–§11). Tekstet bazë vijnë nga paragrafët ekzistues të udhëzuesit; nuk u shtuan të dhëna ose shifra të reja mjekësore. Vetëm material edukativ - nuk zëvendëson trajnimin, dhe paralajmërimi "telefononi 112" mbetet i dukshëm.
- **Shënim urgjence i printueshëm** (kontakte, informacion mjekësor, itinerari dhe ora e kthimit): mbetet vetëm në shfletues, është pjesë e kopjes rezervë të plotë dhe printohet së bashku me planin. **Test i shpejtë** me 5 pyetje nga kuizi ekzistues.
- Asnjë qasje e re në rrjet; çelësat e ruajtjes të pandryshuar (plani dhe shënimi ndodhen në `vatra:v1`).

## Të dhënat dhe privatësia
Verifikuar me auditim: faqja nuk bën kërkesa rrjeti (0 kërkesa gjatë ngarkimit, pa `fetch`/CDN/shkronja të jashtme) dhe nuk dërgon asgjë askund; i vetmi ruajtje është `localStorage` lokal (çelësi `vatra:v1`, me shenjat e çantës, shënimet, përparimin në kuiz dhe temën), aq privat sa vetë skedari. Gjeolokalizimi (butoni në kalkulatorin e azimutit) përdoret vetëm me kërkesë, lokalisht. Lidhjet e jashtme (Salvamont, RO-ALERT, Kryqi i Kuq etj.) hapen vetëm me klikim. Ka një politikë të rreptë CSP (meta): pa lidhje rrjeti (`connect-src 'none'`), skript i lejuar vetëm me hash SHA-256 (pa `unsafe-inline` për skriptin), stile inline.

## Kufizime
- Burimet citohen vetëm pjesërisht (pa referenca bibliografike të hollësishme); vlerësimi i popullatës së arinjve tani ka një burim (AGERPRES, 10 prill 2025); legjislacioni mbi ndërhyrjen ndaj arinjve ndryshon shpesh (GEO 60/2025 dhe ligji pasues) dhe nuk citohet nen për nen: kontrolloni legislatie.just.ro.
- Testi i ngrënshmërisë dhe procedurat e ndihmës së parë janë përmbledhje të përgjithshme, jo protokolle mjekësore.

## Licenca

MIT — shihni skedarin `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Çdo bibliotekë e palëve të treta e përfshirë në skedar ruan licencat e veta.

Lidhja "Raporto një gabim" (GitHub) tani drejton te `chiuta/vatra`. Udhëzimet mjekësore/të mbijetesës (përfshirë testin universal të ngrënshmërisë, shënuar "vetëm bimë, mjeti i fundit") mbeten përmbajtje e autorit, me paralajmërimin në faqe dhe më sipër.

Auditi: 2026-10-10

## Karta e xhepit dhe instalimi (v2.1.0)

Butoni **Printo kartën e xhepit** (shiriti anësor) printon një kartë të vetme xhepi (A4, priteni përgjatë vijës me pika) me Rregullin e 3-ve, rendin e vendimeve, sinjalet dhe skriptin e thirrjes në 112, në gjuhën e zgjedhur; pjesa tjetër e udhëzuesit nuk printohet. Tekstet vijnë nga udhëzuesi, kështu që mbeten të sinkronizuara. **Instalimi si aplikacion (PWA):** manifesti dhe service worker ekzistonin tashmë; tani shfaqet një buton **Instalo si aplikacion** kur shfletuesi e ofron, përndryshe një sugjerim me tekst (funksionon vetëm nga faqja e publikuar https, jo nga një skedar lokal). Nuk u përdor një manifest inline (blob): do të kërkonte lehtësimin e `manifest-src`.

## Karta e xhepit me të dhënat tuaja (2.2.0)

Nëse keni plotësuar **shënimin e urgjencës** (emri, kontaktet, të dhënat mjekësore, itinerari, automjeti) dhe/ose keni gjeneruar **planin** në aplikacion, karta e xhepit shton gjatë printimit një bllok "Të dhënat e mia (plotësuar nga ju në VATRA; nuk është pjesë e udhëzuesit)": fushat e plotësuara dhe përmbledhjen e planit (mjedisi, stina, pajisjet e shënuara). Blloku boshatiset pas printimit (`afterprint`); të dhënat mbeten vetëm në aplikacion, si më parë, dhe nuk dërgohen askund. Teksti juaj është i escape-uar (nuk interpretohet si HTML). Pa asgjë të plotësuar, karta është identike me 2.1.

**E pandryshuar dhe pse:** manifesti PWA "inline" (blob) NUK u bë: `manifest.webmanifest` dhe `sw.js` ekzistojnë tashmë, dhe një manifest inline do të kërkonte lehtësimin e `manifest-src` në CSP. Harta dhe kiti nuk janë në kartë. Përshtatja në A4 u kontrollua me emulim të medias `print`, jo me një printer real. Etiketa e re në fr/it/es/pt/de/hu është përkthim automatik.

## Historiku / Regjistri i ndryshimeve

### 2.2.0 — 2026-10-27
- Karta e xhepit përfshin opsionalisht shënimin e urgjencës së përdoruesit dhe përmbledhjen e planit.

- **2.1.0 — 2026-10-27:** karta e xhepit e printueshme (CSS `@media print`) dhe butoni i instalimit PWA; rreshtat Statusi/Jashtë linje; CHANGELOG.md (e mëparshmja: v2.0.0).

### 1.3.10 — 2026-10-23
- Indeksi i nxehtësisë: tani ndjek algoritmin e plotë NWS (formula e thjeshtë së pari, regresioni Rothfusz vetëm kur arrin 80 °F, plus dy korrigjimet e dokumentuara për lagështi shumë të ulët dhe shumë të lartë); më parë vlerat pranë pragut 27 °C dhe në lagështi < 13 % ose > 85 % ishin paksa të gabuara.
- Shënimet personale: maksimumi 500 shënime (rikthim, import dhe shtim manual), që një skedar ose kopje rezervë keqdashëse të mos mund ta ngrijë faqen ose ta mbushë ruajtjen.
- Në ekranet me prekje (`pointer: coarse`) kontrollet e menysë, temës dhe gjuhës kanë një objektiv prekjeje 44 px.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: konfirmimi "rivendos listën e kontrollit" tani përdor dialogun e aksesueshëm të përbashkët të kitit (FFF.dialog); kopja e vetë aplikacionit e kodit të dialogut (përfshirë rezervën e tij native `confirm`) u hoq. Sjellja dhe përkthimet janë të pandryshuara.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit; objektivat e prekjes/teksti u rregulluan

### 1.3.6 — 2026-10-22
- Aksesueshmëria: fusha e kërkimit tani shfaq një unazë të qartë fokusi (kontrast të paktën 3:1) si në temën e natës ashtu edhe në atë të ditës.

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking.

### 1.3.4 — 2026-10-22
- Konfirmimi i rivendosjes së listës së kontrollit është një dialog modal i përkthyer në vend të `confirm()` të shfletuesit.
- Aksesueshmëria: katër fushat e importit të skedarëve (kopje rezervë, listë kontrolli, përparimi i përsëritjes, shënime) kanë emra që shpallen nga lexuesit e ekranit.
- Celulari: teksti është të paktën 12 px dhe butonat e fushat kanë objektiva prekjeje më të mëdhenj në ekrane të ngushta.

### 1.3.3 — 2026-10-22
- në ndërfaqen rumune, termat e fjalorit, nyjet dhe opsionet e kuizit që kishin mbetur në anglisht (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB etj.) tani kanë emra rumunë me termin anglisht në kllapa; "Home" në navigimin italian tani është "Inizio".

### 1.3.2 — 2026-10-22
- Përshkrimi meta dhe përshkrimi në panelin e transparencës së fff-kit tani ndjekin gjuhën e ndërfaqes (më parë vetëm rumanisht).

### 1.3.1 — 2026-10-19
- I gjithë udhëzuesi, fjalori dhe kuizi janë përkthyer në en, fr, it, es, pt, de, hu (skedari rritet në rreth 1,5 MB); ndërfaqja nuk është më vetëm rumanisht. Përmbajtja mjekësore/e mbijetesës kërkon rishikim nga specialistë.

### 1.2.0 — 2026-10-19
- E re: në kalkulatorin "Azimuti dhe distanca", lidhja "↗ Qielli tani, në Bolta" (pozicioni nga fushat, i rrumbullakosur në ~1 km; hapet në skedë të re; paralajmërim për historikun).

### 1.1.0 — 2026-10-14
- fff-kit: dritarja "Transparenca" (klikim mbi versionin) dhe kopja rezervë e unifikuar `.fff.json`. Përmbajtja dhe përsëritja e hapësuar nuk ndryshuan.

### 1.0.4 — 2026-10-12
- Versioni dhe data e përditësimit të fundit shfaqen në aplikacion (shiriti anësor).

### 1.0.3 — 11 tetor 2026 (raundi 7)
- E re: kërkim në të gjithë udhëzuesin (fusha në shiritin anësor, shkurtorja `/`; pa ndjeshmëri ndaj diakritikëve, rezultate me copëz teksti dhe kalim te pjesa e gjetur).
- Rregulluar: në seksionet e tjera përveç Fillimit faqja nuk kishte titull të nivelit 1 (axe-core `page-has-heading-one`); tani titulli "VATRA" në shiritin anësor bëhet titull i nivelit 1 jashtë faqes Fillim.

### 1.0.2 — 11 tetor 2026 (raundi 6)
- Shtuar: ruajtje automatike lokale e çantës, shënimeve, përparimit në kuiz dhe temës (me buton fshirjeje); CSP me `script-src` sipas hash-it.

### 1.0.1 — 11 tetor 2026
- Rregulluar: titulli i hero-s nuk shfaq më karaktere të rastësishme gjatë animacionit (efekt zbulimi; teksti përfundimtar është gjithmonë në faqe).
- Rregulluar: aksesueshmëria: koka mobile është `<header>`, titujt e fundfaqes janë h3 (rend i saktë); 0 shkelje axe-core në 1280 dhe 360 px.
- Shtuar: politikë e rreptë CSP; versioni 1.0.1 shfaqet në shiritin anësor.
- Përditësuar: të dhënat për arinjtë u verifikuan më 11.10.2026 (burimi: AGERPRES, 10.04.2025); formulimi mbi legjislacionin nuk pohon më një ndryshim të paverifikuar të majit 2026. Burimet u verifikuan më 11.10.2026.

