# VATRA — Enciklopedija preživljavanja

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.3.4 · **Zadnje ažuriranje:** 22. studenoga 2026.

**Status:** stabilno · **Izvan mreže (offline):** potpuno

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Uživo / demo:** https://chiuta.github.io/VATRA/

![VATRA — snimka zaslona](screenshot.en.png)

Vodič za preživljavanje u jednoj HTML datoteci (`index.html`), na 8 jezika: ~21 odjeljak (voda, vatra, sklonište, hrana, čvorovi, prva pomoć, signalizacija, orijentacija bez GPS-a, vrijeme, okoliši, katastrofe, opasne životinje, izvori za Rumunjsku), interaktivni komplet za hitne slučajeve, kalkulatori (voda, kalorije, hipotermija/hipertermija, azimut), kompas, pojmovnik i kviz znanja.

**Jezici:** svi odjeljci vodiča, pojmovnik i kviz znanja dostupni su na 8 jezika; službena vlastita imena (Salvamont, RO-ALERT itd.), morseovi znakovi, brojevi/kodovi i latinska znanstvena imena ostaju nepromijenjeni. Prijevodi su automatski i nisu provjereni od izvornih govornika; **sadržaj o prvoj pomoći (oživljavanje, krvarenje/podvezivanje, hipotermija, hipertermija, opekline, ugrizi zmija/krpelja, šok), doze za pročišćavanje vode (jod, klor, SODIS), jestive biljke/gljive i test jestivosti te rumunjski pravni propisi i brojevi za hitne slučajeve (112, SMS 113, Salvamont, RO-ALERT) zahtijevaju stručnu provjeru**; riječ je o vjernim prijevodima bez dodanih savjeta. Trenutačno pitanje kviza osvježava se tek pri sljedećem pitanju nakon promjene jezika.

**Opći obrazovni sadržaj; ne zamjenjuje ovjereni tečaj prve pomoći ili preživljavanja, lokalnu službu spašavanja niti stručnu medicinsku procjenu.** U hitnom slučaju u Rumunjskoj nazovite 112. Informacije u vodiču (uključujući brojke, kontaktne brojeve, podatke o fauni ili zakonodavstvu) mogu zastarjeti; provjerite službene izvore. Kalkulatori su okvirni.

## Upotreba
Pretražujte cijeli vodič iz polja na bočnoj traci (prečac `/`).
Otvorite `index.html` u pregledniku (ili inačicu objavljenu putem GitHub Pages); radi izvan mreže. Tema „Noć”/„Dan” na bočnoj traci (izbor se pamti). Oznake u kompletu, vaše bilješke, napredak u kvizu i tema spremaju se automatski, lokalno u pregledniku (`localStorage`, ključ `vatra:v1`); možete ih izbrisati s bočne trake („Izbriši podatke spremljene u pregledniku”) ili izvesti/uvesti kao datoteku.

## Nove značajke (v1.1.0, 14. listopada 2026.)

U ovoj inačici nema novih značajki učenja: **razmaknuto ponavljanje već postoji** (§19 Kviz znanja, „Način: razmaknuto ponavljanje”, s izvozom/uvozom napretka) i nije udvostručeno. Jedini dodatak je donji komplet.

### Transparentnost i sigurnosna kopija (fff-kit)

Klik (ili Enter) na prikazanu inačicu (`v 1.1.0 · 2026-10-14`) otvara prozor „Transparentnost”: deklarirani mrežni poslužitelji (0 vanjskih zahtjeva), ključevi lokalne pohrane s veličinama, korištena sučelja (API-ji), veličina i SHA-256 datoteke (s provjerom za preuzetu datoteku) te **sigurnosna kopija** podataka aplikacije u datoteku `.fff.json` (po želji šifrirana zaporkom, AES-GCM 256 / PBKDF2; zaporka se ne može povratiti), uvoz uz potvrdu i brisanje podataka aplikacije. Komplet (`fff-kit`, moduli: core, label, bundle) zalijepljen je u `index.html`, ne šalje mrežne zahtjeve i ne mijenja postojeće podatke; bez njega aplikacija radi jednako. Sigurnosna kopija kompleta obuhvaća neobvezni ključ pohrane aplikacije (ako ste uključili čuvanje podataka na uređaju), a ne napredak u kvizu, koji se izvozi putem „Izvezi napredak”. Tekstovi kompleta dostupni su na 8 jezika (ro, en, fr, it, es, pt, hu, de); **prijevodi fr/it/es/pt/hu/de su automatski i nisu provjereni od izvornih govornika**. Vlastito sučelje i sadržaj aplikacije također su dostupni na 8 jezika (vidi napomenu o jezicima pri vrhu); prijevodi sadržaja su automatski i nisu provjereni od izvornih govornika.

## Nove značajke (v2.0.0, 26. listopada 2026.)

- **§21 Osobni plan**: odaberite okoliš (7 iz §13), godišnje doba i opremu koju nosite; vodič poredava prioritete prema Pravilu broja 3 (§3), prikazuje što imate, a što nedostaje, i upućuje na odgovarajuće stranice (§4–§11). Osnovni tekstovi preuzeti su iz postojećih odlomaka vodiča; nisu dodani novi medicinski podaci ni brojke. Samo obrazovni materijal - ne zamjenjuje obuku, a upozorenje „nazovite 112” ostaje vidljivo.
- **Ispisiva bilješka za hitne slučajeve** (kontakti, medicinski podaci, ruta i vrijeme povratka): ostaje samo u pregledniku, dio je potpune sigurnosne kopije i ispisuje se zajedno s planom. **Brzi test** od 5 pitanja iz postojećeg kviza.
- Nema novog mrežnog pristupa; ključevi pohrane nepromijenjeni (plan i bilješka nalaze se u `vatra:v1`).

## Podaci i privatnost
Provjereno revizijom: stranica ne šalje mrežne zahtjeve (0 zahtjeva pri učitavanju, bez `fetch`/CDN-a/vanjskih fontova) i nigdje ništa ne šalje; jedina pohrana je lokalni `localStorage` (ključ `vatra:v1`, s oznakama kompleta, bilješkama, napretkom u kvizu i temom), privatan koliko i sama datoteka. Geolokacija (gumb u kalkulatoru azimuta) koristi se samo na zahtjev, lokalno. Vanjske veze (Salvamont, RO-ALERT, Crveni križ itd.) otvaraju se samo klikom. Ima strogu CSP politiku (meta): bez mrežnih veza (`connect-src 'none'`), skripta dopuštena samo prema SHA-256 sažetku (bez `unsafe-inline` za skripte), ugrađeni stilovi.

## Ograničenja
- Izvori su navedeni samo djelomično (bez detaljnih bibliografskih referenci); procjena populacije medvjeda sada ima izvor (AGERPRES, 10. travnja 2025.); propisi o intervencijama u vezi s medvjedima često se mijenjaju (GEO 60/2025 i naknadni zakon) i nisu navedeni članak po članak: provjerite legislatie.just.ro.
- Test jestivosti i postupci prve pomoći opći su sažeci, a ne medicinski protokoli.

## Licencija

MIT — vidi datoteku `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Sve biblioteke trećih strana uključene u datoteku zadržavaju vlastite licencije.

Poveznica „Prijavi pogrešku” (GitHub) sada upućuje na `chiuta/vatra`. Medicinske upute i upute za preživljavanje (uključujući univerzalni test jestivosti, označen kao „samo biljke, posljednja mogućnost”) ostaju autorov sadržaj, uz izjavu o odricanju odgovornosti na stranici i gore.

Revizija: 2026-10-10

## Džepna kartica i instalacija (v2.1.0)

Gumb **Ispiši džepnu karticu** (bočna traka) ispisuje jednu džepnu karticu (A4, rezati po točkastoj crti) s Pravilom broja 3, redoslijedom odluka, signalima i skriptom poziva na 112, na odabranom jeziku; ostatak vodiča se ne ispisuje. Tekstovi dolaze iz vodiča, pa ostaju usklađeni. **Instalacija kao aplikacije (PWA):** manifest i service worker već su postojali; gumb **Instaliraj kao aplikaciju** sada se pojavljuje kad ga preglednik nudi, inače se prikazuje tekstualna napomena (radi samo s objavljene https stranice, ne iz lokalne datoteke). Ugrađeni (blob) manifest nije korišten: zahtijevao bi ublažavanje `manifest-src`.

## Džepna kartica s vlastitim podacima (2.2.0)

Ako ste u aplikaciji ispunili **bilješku za hitne slučajeve** (ime, kontakti, medicinski podaci, ruta, vozilo) i/ili izradili **plan**, džepna kartica pri ispisu dodaje blok „Moji podaci (ispunili ste ih u VATRI; nisu dio vodiča)”: ispunjena polja i sažetak plana (okoliš, godišnje doba, označena oprema). Blok se nakon ispisa prazni (`afterprint`); podaci ostaju samo u aplikaciji, kao i prije, i nigdje se ne šalju. Vaš tekst je escapiran (ne tumači se kao HTML). Ako ništa nije ispunjeno, kartica je identična onoj iz 2.1.

**Nepromijenjeno i zašto:** „ugrađeni” (blob) PWA manifest NIJE izrađen: `manifest.webmanifest` i `sw.js` već postoje, a ugrađeni manifest zahtijevao bi ublažavanje `manifest-src` u CSP-u. Karta i komplet nisu na kartici. Uklapanje na A4 provjereno je emulacijom medija `print`, a ne stvarnim pisačem. Nova oznaka na fr/it/es/pt/de/hu strojni je prijevod.

## Povijest / Dnevnik promjena

### 2.2.0 — 2026-10-27
- Džepna kartica po želji uključuje korisnikovu bilješku za hitne slučajeve i sažetak plana.

- **2.1.0 — 2026-10-27:** ispisiva džepna kartica (CSS `@media print`) i gumb za instalaciju PWA; retci Status/Offline; CHANGELOG.md (prethodno: v2.0.0).

### 1.3.10 — 2026-10-23
- Toplinski indeks: sada slijedi puni NWS algoritam (prvo jednostavna formula, Rothfuszova regresija tek kad dosegne 80 °F, plus dva dokumentirana ispravka za vrlo nisku i vrlo visoku vlažnost); prije su vrijednosti blizu praga od 27 °C i pri vlažnosti < 13 % ili > 85 % bile neznatno netočne.
- Osobne bilješke: najviše 500 bilješki (vraćanje, uvoz i ručno dodavanje), pa zlonamjerna datoteka ili sigurnosna kopija ne mogu zamrznuti stranicu ni napuniti pohranu.
- Na zaslonima osjetljivima na dodir (`pointer: coarse`) kontrole izbornika, teme i jezika imaju površinu dodira od 44 px.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: potvrda „vrati kontrolni popis na početno” sada koristi zajednički pristupačni dijalog kompleta (FFF.dialog); aplikacijina vlastita kopija koda dijaloga (uključujući izvorni `confirm` kao zamjenu) uklonjena je. Ponašanje i prijevodi nepromijenjeni.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: površine dodira i najmanja veličina teksta; ispravljene površine dodira/tekst

### 1.3.6 — 2026-10-22
- Pristupačnost: polje za pretraživanje sada prikazuje jasan okvir fokusa (kontrast od najmanje 3:1) u noćnoj i dnevnoj temi.

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracija, zaštita od clickjackinga.

### 1.3.4 — 2026-10-22
- Potvrda vraćanja kontrolnog popisa na početno je prevedeni modalni dijalog umjesto preglednikova confirm().
- Pristupačnost: četiri polja za uvoz datoteka (sigurnosna kopija, kontrolni popis, napredak ponavljanja, bilješke) imaju nazive koje čitači zaslona izgovaraju.
- Mobilni uređaji: tekst je najmanje 12 px, a gumbi i polja imaju veće površine dodira na uskim zaslonima.

### 1.3.3 — 2026-10-22
- u rumunjskom sučelju pojmovi iz pojmovnika, čvorovi i opcije kviza koji su ostali na engleskom (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB itd.) sada imaju rumunjske nazive s engleskim pojmom u zagradama; „Home” u talijanskoj navigaciji sada je „Inizio”.

### 1.3.2 — 2026-10-22
- Meta opis i opis u ploči transparentnosti fff-kita sada prate jezik sučelja (prije samo rumunjski).

### 1.3.1 — 2026-10-19
- Cijeli vodič, pojmovnik i kviz prevedeni su na en, fr, it, es, pt, de, hu (datoteka naraste na oko 1,5 MB); sučelje više nije samo rumunjsko. Medicinski sadržaj i sadržaj o preživljavanju zahtijeva stručnu provjeru.

### 1.2.0 — 2026-10-19
- Novo: u kalkulatoru „Azimut i udaljenost” veza „↗ Nebo upravo sada, u Bolti” (položaj iz polja, zaokružen na ~1 km; otvara se u novoj kartici; upozorenje o povijesti).

### 1.1.0 — 2026-10-14
- fff-kit: prozor „Transparentnost” (klik na inačicu) i jedinstvena sigurnosna kopija `.fff.json`. Sadržaj i razmaknuto ponavljanje nisu se promijenili.

### 1.0.4 — 2026-10-12
- Inačica i datum zadnjeg ažuriranja prikazuju se u aplikaciji (bočna traka).

### 1.0.3 — 11. listopada 2026. (krug 7)
- Novo: pretraživanje cijelog vodiča (polje na bočnoj traci, prečac `/`; neosjetljivo na dijakritike, rezultati s isječkom i skokom na pronađeni odlomak).
- Ispravljeno: u odjeljcima koji nisu Početna stranica nije imala naslov prve razine (axe-core `page-has-heading-one`); sada naslov „VATRA” na bočnoj traci izvan početne stranice postaje naslov prve razine.

### 1.0.2 — 11. listopada 2026. (krug 6)
- Dodano: automatsko lokalno spremanje kompleta, bilješki, napretka u kvizu i teme (s gumbom za brisanje); CSP s `script-src` prema sažetku.

### 1.0.1 — 11. listopada 2026.
- Ispravljeno: naslov na uvodnom prikazu više ne pokazuje nasumične znakove tijekom animacije (efekt otkrivanja; konačni tekst uvijek je na stranici).
- Ispravljeno: pristupačnost: mobilno zaglavlje je `<header>`, naslovi podnožja su h3 (ispravan redoslijed); 0 prekršaja axe-corea pri 1280 i 360 px.
- Dodano: stroga CSP politika; inačica 1.0.1 prikazana na bočnoj traci.
- Ažurirano: podaci o medvjedima provjereni 11. 10. 2026. (izvor: AGERPRES, 10. 4. 2025.); formulacija o zakonodavstvu više ne tvrdi neprovjerenu izmjenu iz svibnja 2026. Izvori provjereni 11. 10. 2026.
