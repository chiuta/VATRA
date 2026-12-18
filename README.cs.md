# VATRA — Encyklopedie přežití

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.3.4 · **Poslední aktualizace:** 22. listopadu 2026

**Stav:** stabilní · **Offline:** úplný

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Živě / demo:** https://chiuta.github.io/VATRA/

![VATRA — snímek obrazovky](screenshot.en.png)

Příručka přežití v jediném souboru HTML (`index.html`), v 8 jazycích: ~21 oddílů (voda, oheň, přístřeší, jídlo, uzly, první pomoc, signalizace, orientace bez GPS, počasí, prostředí, katastrofy, nebezpečná fauna, zdroje pro Rumunsko), interaktivní nouzová souprava, kalkulátory (voda, kalorie, hypotermie/hypertermie, azimut), kompas, slovníček a znalostní kvíz.

**Jazyky:** všechny oddíly příručky, slovníček a znalostní kvíz jsou k dispozici v 8 jazycích; oficiální vlastní jména (Salvamont, RO-ALERT atd.), morseovy znaky, čísla/kódy a latinské vědecké názvy zůstávají beze změny. Překlady jsou automatické a nebyly ověřeny rodilými mluvčími; **obsah o první pomoci (resuscitace, krvácení/škrtidlo, hypotermie, hypertermie, popáleniny, kousnutí hady/klíšťaty, šok), dávky pro úpravu vody (jód, chlor, SODIS), jedlé rostliny/houby a test jedlosti a rumunská právní pravidla a čísla tísňového volání (112, SMS 113, Salvamont, RO-ALERT) vyžadují odbornou kontrolu**; jsou to věrné překlady bez přidaných rad. Aktuální otázka kvízu se po změně jazyka obnoví až u další otázky.

**Obecný vzdělávací obsah; nenahrazuje akreditovaný kurz první pomoci či přežití, místní záchranný tým ani odborné lékařské posouzení.** V případě nouze volejte v Rumunsku 112. Informace v příručce (včetně údajů, kontaktních čísel, dat o fauně či legislativě) mohou zastarat; ověřte si oficiální zdroje. Kalkulátory jsou orientační.

## Použití
Prohledávejte celou příručku z pole na postranním panelu (zkratka `/`).
Otevřete `index.html` v prohlížeči (nebo verzi zveřejněnou přes GitHub Pages); funguje offline. Motiv „Noc”/„Den” na postranním panelu (volba se zapamatuje). Zaškrtnutí v soupravě, vaše vlastní poznámky, postup v kvízu a motiv se ukládají automaticky, lokálně v prohlížeči (`localStorage`, klíč `vatra:v1`); můžete je smazat na postranním panelu („Smazat data uložená v prohlížeči”) nebo exportovat/importovat jako soubor.

## Nové funkce (v1.1.0, 14. října 2026)

V této verzi nejsou žádné nové výukové funkce: **rozložené opakování už existuje** (§19 Znalostní kvíz, „Režim: rozložené opakování”, s exportem/importem postupu) a nebylo zdvojeno. Jediným přírůstkem je níže uvedená souprava.

### Transparentnost a záloha (fff-kit)

Kliknutí (nebo Enter) na zobrazenou verzi (`v 1.1.0 · 2026-10-14`) otevře okno „Transparentnost”: deklarované síťové hostitele (0 externích požadavků), klíče lokálního úložiště s velikostmi, použitá rozhraní API, velikost a SHA-256 souboru (s kontrolou staženého souboru) a **zálohu** dat aplikace do souboru `.fff.json` (volitelně šifrovanou heslem, AES-GCM 256 / PBKDF2; heslo nelze obnovit), import s potvrzením a smazání dat aplikace. Souprava (`fff-kit`, moduly: core, label, bundle) je vložena do `index.html`, neprovádí žádné síťové požadavky a nemění existující data; bez ní aplikace funguje stejně. Záloha soupravy zahrnuje volitelný klíč úložiště aplikace (pokud jste zapnuli uchovávání dat v zařízení), nikoli postup v kvízu, který se exportuje přes „Exportovat postup”. Texty soupravy jsou v 8 jazycích (ro, en, fr, it, es, pt, hu, de); **překlady fr/it/es/pt/hu/de jsou automatické a nebyly ověřeny rodilými mluvčími**. Vlastní rozhraní a obsah aplikace jsou také k dispozici v 8 jazycích (viz poznámka o jazycích nahoře); překlady obsahu jsou automatické a nebyly ověřeny rodilými mluvčími.

## Nové funkce (v2.0.0, 26. října 2026)

- **§21 Osobní plán**: zvolte prostředí (7 z §13), roční období a vybavení, které nesete; příručka seřadí priority podle Pravidla tří (§3), ukáže, co máte a co chybí, a odkáže na správné stránky (§4–§11). Základní texty pocházejí z existujících odstavců příručky; nebyla přidána žádná nová lékařská data ani čísla. Pouze vzdělávací materiál - nenahrazuje školení a upozornění „volejte 112” zůstává viditelné.
- **Tisknutelný nouzový lístek** (kontakty, zdravotní údaje, trasa a čas návratu): zůstává pouze v prohlížeči, je součástí úplné zálohy a tiskne se spolu s plánem. **Rychlý test** o 5 otázkách z existujícího kvízu.
- Žádný nový přístup k síti; klíče úložiště beze změny (plán a lístek jsou uloženy v `vatra:v1`).

## Data a soukromí
Ověřeno auditem: stránka neprovádí žádné síťové požadavky (0 požadavků při načtení, žádné `fetch`/CDN/externí písma) a nic nikam neodesílá; jediným úložištěm je lokální `localStorage` (klíč `vatra:v1`, se zaškrtnutími soupravy, poznámkami, postupem v kvízu a motivem), stejně soukromý jako samotný soubor. Geolokace (tlačítko v kalkulátoru azimutu) se používá pouze na vyžádání, lokálně. Externí odkazy (Salvamont, RO-ALERT, Červený kříž atd.) se otevřou pouze po kliknutí. Má přísnou politiku CSP (meta): žádná síťová spojení (`connect-src 'none'`), skript povolen pouze podle hashe SHA-256 (bez `unsafe-inline` pro skripty), vložené styly.

## Omezení
- Zdroje jsou uvedeny jen částečně (bez podrobných bibliografických odkazů); odhad populace medvědů má nyní zdroj (AGERPRES, 10. dubna 2025); legislativa o zásazích ohledně medvědů se často mění (GEO 60/2025 a následný zákon) a není citována článek po článku: ověřte na legislatie.just.ro.
- Test jedlosti a postupy první pomoci jsou obecné shrnutí, nikoli lékařské protokoly.

## Licence

MIT — viz soubor `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Případné knihovny třetích stran zahrnuté v souboru si ponechávají vlastní licence.

Odkaz „Nahlásit chybu” (GitHub) nyní vede na `chiuta/vatra`. Lékařské pokyny a pokyny k přežití (včetně univerzálního testu jedlosti, označeného „pouze rostliny, poslední možnost”) zůstávají autorovým obsahem, s upozorněním na stránce a výše.

Audit: 2026-10-10

## Kapesní karta a instalace (v2.1.0)

Tlačítko **Vytisknout kapesní kartu** (postranní panel) vytiskne jednu kapesní kartu (A4, stříhat podél tečkované čáry) s Pravidlem tří, pořadím rozhodnutí, signály a scénářem volání na 112, ve zvoleném jazyce; zbytek příručky se nevytiskne. Texty pocházejí z příručky, takže zůstávají synchronizované. **Instalace jako aplikace (PWA):** manifest a service worker již existovaly; tlačítko **Instalovat jako aplikaci** se nyní objeví, když ho prohlížeč nabízí, jinak se zobrazí textová nápověda (funguje pouze ze zveřejněné stránky https, nikoli z lokálního souboru). Vložený (blob) manifest nebyl použit: vyžadoval by uvolnění `manifest-src`.

## Kapesní karta s vašimi vlastními údaji (2.2.0)

Pokud jste v aplikaci vyplnili **nouzový lístek** (jméno, kontakty, zdravotní údaje, trasa, vozidlo) a/nebo vytvořili **plán**, kapesní karta při tisku přidá blok „Moje údaje (vyplnili jste je ve VATRA; nejsou součástí příručky)”: vyplněná pole a shrnutí plánu (prostředí, roční období, zaškrtnuté vybavení). Blok se po tisku vyprázdní (`afterprint`); data zůstávají pouze v aplikaci, jako dříve, a nikam se neodesílají. Váš text je escapován (neinterpretuje se jako HTML). Pokud není nic vyplněno, karta je shodná s verzí 2.1.

**Beze změny a proč:** „vložený” (blob) manifest PWA NEBYL vytvořen: `manifest.webmanifest` a `sw.js` již existují a vložený manifest by vyžadoval uvolnění `manifest-src` v CSP. Mapa a souprava na kartě nejsou. Vejití na A4 bylo ověřeno emulací média `print`, nikoli skutečnou tiskárnou. Nový popisek v fr/it/es/pt/de/hu je strojový překlad.

## Historie / Seznam změn

### 2.2.0 — 2026-10-27
- Kapesní karta volitelně obsahuje nouzový lístek uživatele a shrnutí plánu.

- **2.1.0 — 2026-10-27:** tisknutelná kapesní karta (CSS `@media print`) a tlačítko instalace PWA; řádky Status/Offline; CHANGELOG.md (předchozí: v2.0.0).

### 1.3.10 — 2026-10-23
- Index horka: nyní sleduje úplný algoritmus NWS (nejprve jednoduchý vzorec, Rothfuszova regrese až po dosažení 80 °F, plus dvě zdokumentované korekce pro velmi nízkou a velmi vysokou vlhkost); dříve byly hodnoty u prahu 27 °C a při vlhkosti < 13 % nebo > 85 % mírně nepřesné.
- Osobní poznámky: nejvýše 500 poznámek (obnovení, import a ruční přidání), takže nepřátelský soubor nebo záloha nemůže zablokovat stránku ani zaplnit úložiště.
- Na dotykových obrazovkách (`pointer: coarse`) mají ovládací prvky nabídky, motivu a jazyka dotykovou plochu 44 px.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: potvrzení „obnovit kontrolní seznam” nyní používá sdílený přístupný dialog soupravy (FFF.dialog); vlastní kopie kódu dialogu v aplikaci (včetně nativní záložní varianty `confirm`) byla odstraněna. Chování a překlady beze změny.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimální velikost textu; opraveny dotykové plochy/text

### 1.3.6 — 2026-10-22
- Přístupnost: vyhledávací pole nyní zobrazuje jasný rámeček zaměření (kontrast nejméně 3:1) v nočním i denním motivu.

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterací, ochrana proti clickjackingu.

### 1.3.4 — 2026-10-22
- Potvrzení obnovení kontrolního seznamu je přeložený modální dialog namísto prohlížečového confirm().
- Přístupnost: čtyři pole pro import souboru (záloha, kontrolní seznam, postup opakování, poznámky) mají názvy oznamované čtečkami obrazovky.
- Mobilní zařízení: text má nejméně 12 px a tlačítka a pole mají na úzkých obrazovkách větší dotykové plochy.

### 1.3.3 — 2026-10-22
- v rumunském rozhraní mají pojmy slovníčku, uzly a možnosti kvízu, které zůstaly v angličtině (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB atd.), nyní rumunské názvy s anglickým pojmem v závorce; „Home” v italské navigaci je nyní „Inizio”.

### 1.3.2 — 2026-10-22
- Meta popis a popis v panelu transparentnosti fff-kit nyní sledují jazyk rozhraní (dříve pouze rumunsky).

### 1.3.1 — 2026-10-19
- Celá příručka, slovníček a kvíz jsou přeloženy do en, fr, it, es, pt, de, hu (soubor naroste na přibližně 1,5 MB); rozhraní už není pouze rumunské. Lékařský obsah a obsah o přežití vyžaduje odbornou kontrolu.

### 1.2.0 — 2026-10-19
- Nové: v kalkulátoru „Azimut a vzdálenost” odkaz „↗ Obloha právě teď, v Bolta” (poloha z polí, zaokrouhlená na ~1 km; otevře se na nové kartě; upozornění na historii).

### 1.1.0 — 2026-10-14
- fff-kit: okno „Transparentnost” (kliknutí na verzi) a jednotná záloha `.fff.json`. Obsah a rozložené opakování se nezměnily.

### 1.0.4 — 2026-10-12
- Verze a datum poslední aktualizace se zobrazují v aplikaci (postranní panel).

### 1.0.3 — 11. října 2026 (kolo 7)
- Nové: vyhledávání v celé příručce (pole na postranním panelu, zkratka `/`; bez ohledu na diakritiku, výsledky s úryvkem a skokem na nalezenou pasáž).
- Opraveno: v jiných oddílech než Domů neměla stránka nadpis první úrovně (axe-core `page-has-heading-one`); nyní se nadpis „VATRA” na postranním panelu mimo domovskou stránku stává nadpisem první úrovně.

### 1.0.2 — 11. října 2026 (kolo 6)
- Přidáno: automatické lokální ukládání soupravy, poznámek, postupu v kvízu a motivu (s tlačítkem pro smazání); CSP se `script-src` podle hashe.

### 1.0.1 — 11. října 2026
- Opraveno: úvodní nadpis již během animace nezobrazuje náhodné znaky (efekt odhalení; konečný text je na stránce vždy).
- Opraveno: přístupnost: mobilní záhlaví je `<header>`, nadpisy zápatí jsou h3 (správné pořadí); 0 porušení axe-core při 1280 a 360 px.
- Přidáno: přísná politika CSP; verze 1.0.1 zobrazena na postranním panelu.
- Aktualizováno: údaje o medvědech ověřeny 11. 10. 2026 (zdroj: AGERPRES, 10. 4. 2025); formulace o legislativě již netvrdí neověřenou změnu z května 2026. Zdroje ověřeny 11. 10. 2026.
