# VATRA — Encyklopedia przetrwania

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.3.4 · **Ostatnia aktualizacja:** 22 listopada 2026

**Status:** stabilna · **Offline:** pełny

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Na żywo / demo:** https://chiuta.github.io/VATRA/

![VATRA — zrzut ekranu](screenshot.en.png)

Poradnik przetrwania w jednym pliku HTML (`index.html`), w 8 językach: ~21 sekcji (woda, ogień, schronienie, jedzenie, węzły, pierwsza pomoc, sygnalizacja, nawigacja bez GPS, pogoda, środowiska, katastrofy, niebezpieczna fauna, zasoby dla Rumunii), interaktywny zestaw awaryjny, kalkulatory (woda, kalorie, hipotermia/hipertermia, azymut), kompas, słowniczek i quiz wiedzy.

**Języki:** wszystkie sekcje poradnika, słowniczek i quiz wiedzy są dostępne w 8 językach; oficjalne nazwy własne (Salvamont, RO-ALERT itp.), symbole Morse’a, liczby/kody i łacińskie nazwy naukowe pozostają bez zmian. Tłumaczenia są automatyczne i nie zostały zweryfikowane przez rodzimych użytkowników języka; **treści dotyczące pierwszej pomocy (resuscytacja, krwotok/opaska uciskowa, hipotermia, hipertermia, oparzenia, ukąszenia węży/kleszczy, wstrząs), dawki do uzdatniania wody (jod, chlor, SODIS), jadalne rośliny/grzyby i test jadalności oraz rumuńskie przepisy prawne i numery alarmowe (112, SMS 113, Salvamont, RO-ALERT) wymagają specjalistycznej weryfikacji**; są to wierne tłumaczenia bez dodanych porad. Bieżące pytanie quizu odświeża się dopiero przy następnym pytaniu po zmianie języka.

**Ogólne treści edukacyjne; nie zastępują certyfikowanego kursu pierwszej pomocy lub przetrwania, lokalnej służby ratunkowej ani specjalistycznej oceny medycznej.** W nagłym wypadku w Rumunii dzwoń pod numer 112. Informacje w poradniku (w tym liczby, numery kontaktowe, dane o faunie lub prawodawstwie) mogą się zdezaktualizować; sprawdzaj oficjalne źródła. Kalkulatory mają charakter orientacyjny.

## Użycie
Przeszukuj cały poradnik z pola na pasku bocznym (skrót `/`).
Otwórz `index.html` w przeglądarce (lub wersję opublikowaną przez GitHub Pages); działa offline. Motyw „Noc”/„Dzień” na pasku bocznym (wybór jest zapamiętywany). Zaznaczenia w zestawie, własne notatki, postęp w quizie i motyw zapisują się automatycznie, lokalnie w przeglądarce (`localStorage`, klucz `vatra:v1`); można je usunąć z paska bocznego („Usuń dane zapisane w przeglądarce”) lub wyeksportować/zaimportować jako plik.

## Nowe funkcje (v1.1.0, 14 października 2026)

W tej wersji nie ma nowych funkcji nauki: **powtarzanie w odstępach już istnieje** (§19 Quiz wiedzy, „Tryb: powtarzanie w odstępach”, z eksportem/importem postępu) i nie zostało zdublowane. Jedynym dodatkiem jest poniższy zestaw.

### Przejrzystość i kopia zapasowa (fff-kit)

Kliknięcie (lub Enter) na wyświetlonej wersji (`v 1.1.0 · 2026-10-14`) otwiera okno „Przejrzystość”: zadeklarowane hosty sieciowe (0 żądań zewnętrznych), klucze pamięci lokalnej z rozmiarami, używane API, rozmiar i SHA-256 pliku (z weryfikatorem pobranego pliku) oraz **kopię zapasową** danych aplikacji do pliku `.fff.json` (opcjonalnie szyfrowaną hasłem, AES-GCM 256 / PBKDF2; hasła nie można odzyskać), import z potwierdzeniem i usunięcie danych aplikacji. Zestaw (`fff-kit`, moduły: core, label, bundle) jest wklejony do `index.html`, nie wykonuje żądań sieciowych i nie zmienia istniejących danych; bez niego aplikacja działa tak samo. Kopia zapasowa zestawu obejmuje opcjonalny klucz pamięci aplikacji (jeśli włączono przechowywanie danych na urządzeniu), a nie postęp w quizie, który eksportuje się przez „Eksportuj postęp”. Teksty zestawu są w 8 językach (ro, en, fr, it, es, pt, hu, de); **tłumaczenia fr/it/es/pt/hu/de są automatyczne i nie zostały zweryfikowane przez rodzimych użytkowników języka**. Własny interfejs i treść aplikacji są również dostępne w 8 językach (zob. uwagę o językach na początku); tłumaczenia treści są automatyczne i nie zostały zweryfikowane przez rodzimych użytkowników języka.

## Nowe funkcje (v2.0.0, 26 października 2026)

- **§21 Plan osobisty**: wybierz środowisko (7 z §13), porę roku i sprzęt, który niesiesz; poradnik porządkuje priorytety według Reguły trójek (§3), pokazuje, co masz, a czego brakuje, i wskazuje właściwe strony (§4–§11). Teksty bazowe pochodzą z istniejących akapitów poradnika; nie dodano nowych danych medycznych ani liczb. Wyłącznie materiał edukacyjny - nie zastępuje szkolenia, a ostrzeżenie „zadzwoń pod 112” pozostaje widoczne.
- **Notatka alarmowa do wydruku** (kontakty, informacje medyczne, trasa i godzina powrotu): pozostaje tylko w przeglądarce, wchodzi w skład pełnej kopii zapasowej i drukuje się razem z planem. **Szybki test** z 5 pytań z istniejącego quizu.
- Brak nowego dostępu do sieci; klucze pamięci bez zmian (plan i notatka znajdują się w `vatra:v1`).

## Dane i prywatność
Zweryfikowane audytem: strona nie wykonuje żądań sieciowych (0 żądań przy ładowaniu, brak `fetch`/CDN/zewnętrznych czcionek) i niczego nigdzie nie wysyła; jedyną pamięcią jest lokalny `localStorage` (klucz `vatra:v1`, z zaznaczeniami zestawu, notatkami, postępem w quizie i motywem), tak prywatny jak sam plik. Geolokalizacja (przycisk w kalkulatorze azymutu) jest używana tylko na żądanie, lokalnie. Linki zewnętrzne (Salvamont, RO-ALERT, Czerwony Krzyż itp.) otwierają się tylko po kliknięciu. Ma ścisłą politykę CSP (meta): brak połączeń sieciowych (`connect-src 'none'`), skrypt dozwolony tylko według skrótu SHA-256 (bez `unsafe-inline` dla skryptów), style wbudowane.

## Ograniczenia
- Źródła są cytowane tylko częściowo (brak szczegółowych odwołań bibliograficznych); szacunek liczebności niedźwiedzi ma teraz źródło (AGERPRES, 10 kwietnia 2025); przepisy dotyczące interwencji w sprawie niedźwiedzi często się zmieniają (GEO 60/2025 i późniejsza ustawa) i nie są cytowane artykuł po artykule: sprawdź legislatie.just.ro.
- Test jadalności i procedury pierwszej pomocy to ogólne streszczenia, a nie protokoły medyczne.

## Licencja

MIT — zob. plik `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Ewentualne biblioteki stron trzecich zawarte w pliku zachowują własne licencje.

Link „Zgłoś błąd” (GitHub) wskazuje teraz na `chiuta/vatra`. Wskazówki medyczne i dotyczące przetrwania (w tym uniwersalny test jadalności, oznaczony jako „tylko rośliny, ostateczność”) pozostają treścią autora, z zastrzeżeniem na stronie i powyżej.

Audyt: 2026-10-10

## Karta kieszonkowa i instalacja (v2.1.0)

Przycisk **Drukuj kartę kieszonkową** (pasek boczny) drukuje jedną kartę kieszonkową (A4, wyciąć wzdłuż linii kropkowanej) z Regułą trójek, kolejnością decyzji, sygnałami i scenariuszem rozmowy z numerem 112, w wybranym języku; reszta poradnika nie jest drukowana. Teksty pochodzą z poradnika, więc pozostają zsynchronizowane. **Instalacja jako aplikacja (PWA):** manifest i service worker już istniały; przycisk **Zainstaluj jako aplikację** pojawia się teraz, gdy przeglądarka go oferuje, w przeciwnym razie pojawia się wskazówka tekstowa (działa tylko z opublikowanej strony https, nie z pliku lokalnego). Nie użyto wbudowanego (blob) manifestu: wymagałby on osłabienia `manifest-src`.

## Karta kieszonkowa z własnymi danymi (2.2.0)

Jeśli w aplikacji wypełniono **notatkę alarmową** (imię i nazwisko, kontakty, dane medyczne, trasa, pojazd) i/lub wygenerowano **plan**, karta kieszonkowa przy druku dodaje blok „Moje dane (wypełnione przez Ciebie w VATRA; nie są częścią poradnika)”: wypełnione pola i podsumowanie planu (środowisko, pora roku, zaznaczony sprzęt). Blok jest opróżniany po wydruku (`afterprint`); dane pozostają tylko w aplikacji, jak dotąd, i nie są nigdzie wysyłane. Twój tekst jest escapowany (nie jest interpretowany jako HTML). Gdy nic nie wypełniono, karta jest identyczna jak w 2.1.

**Bez zmian i dlaczego:** „wbudowany” (blob) manifest PWA NIE został wykonany: `manifest.webmanifest` i `sw.js` już istnieją, a wbudowany manifest wymagałby osłabienia `manifest-src` w CSP. Mapy i zestawu nie ma na karcie. Dopasowanie do A4 sprawdzono emulacją mediów `print`, a nie prawdziwą drukarką. Nowa etykieta w fr/it/es/pt/de/hu jest tłumaczeniem maszynowym.

## Historia / Dziennik zmian

### 2.2.0 — 2026-10-27
- Karta kieszonkowa opcjonalnie zawiera notatkę alarmową użytkownika i podsumowanie planu.

- **2.1.0 — 2026-10-27:** karta kieszonkowa do druku (CSS `@media print`) i przycisk instalacji PWA; wiersze Status/Offline; CHANGELOG.md (poprzednia: v2.0.0).

### 1.3.10 — 2026-10-23
- Indeks ciepła: teraz stosuje pełny algorytm NWS (najpierw prosty wzór, regresja Rothfusza dopiero po osiągnięciu 80 °F, plus dwie udokumentowane poprawki dla bardzo niskiej i bardzo wysokiej wilgotności); wcześniej wartości w pobliżu progu 27 °C oraz przy wilgotności < 13 % lub > 85 % były nieco niedokładne.
- Notatki osobiste: najwyżej 500 notatek (przywracanie, import i ręczne dodawanie), aby wrogi plik lub kopia zapasowa nie mogły zawiesić strony ani zapełnić pamięci.
- Na ekranach dotykowych (`pointer: coarse`) kontrolki menu, motywu i języka mają obszar dotyku 44 px.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: potwierdzenie „zresetuj listę kontrolną” używa teraz wspólnego, dostępnego okna dialogowego zestawu (FFF.dialog); własna kopia kodu okna dialogowego w aplikacji (w tym natywne rozwiązanie zapasowe `confirm`) została usunięta. Zachowanie i tłumaczenia bez zmian.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: obszary dotyku i minimalny rozmiar tekstu; poprawiono obszary dotyku/tekst

### 1.3.6 — 2026-10-22
- Dostępność: pole wyszukiwania pokazuje teraz wyraźną ramkę fokusu (kontrast co najmniej 3:1) w motywie nocnym i dziennym.

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem.

### 1.3.4 — 2026-10-22
- Potwierdzenie resetu listy kontrolnej jest przetłumaczonym oknem modalnym zamiast przeglądarkowego confirm().
- Dostępność: cztery pola importu plików (kopia zapasowa, lista kontrolna, postęp powtórek, notatki) mają nazwy odczytywane przez czytniki ekranu.
- Urządzenia mobilne: tekst ma co najmniej 12 px, a przyciski i pola mają większe obszary dotyku na wąskich ekranach.

### 1.3.3 — 2026-10-22
- w rumuńskim interfejsie terminy słowniczka, węzły i opcje quizu, które pozostały po angielsku (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB itp.), mają teraz rumuńskie nazwy z angielskim terminem w nawiasie; „Home” we włoskiej nawigacji to teraz „Inizio”.

### 1.3.2 — 2026-10-22
- Opis meta i opis w panelu przejrzystości fff-kit podążają teraz za językiem interfejsu (wcześniej tylko po rumuńsku).

### 1.3.1 — 2026-10-19
- Cały poradnik, słowniczek i quiz są przetłumaczone na en, fr, it, es, pt, de, hu (plik rośnie do ok. 1,5 MB); interfejs nie jest już tylko rumuński. Treści medyczne i dotyczące przetrwania wymagają specjalistycznej weryfikacji.

### 1.2.0 — 2026-10-19
- Nowość: w kalkulatorze „Azymut i odległość” link „↗ Niebo w tej chwili, w Bolta” (pozycja z pól, zaokrąglona do ~1 km; otwiera się w nowej karcie; ostrzeżenie o historii).

### 1.1.0 — 2026-10-14
- fff-kit: okno „Przejrzystość” (kliknięcie na wersji) i ujednolicona kopia zapasowa `.fff.json`. Treść i powtarzanie w odstępach nie zmieniły się.

### 1.0.4 — 2026-10-12
- Wersja i data ostatniej aktualizacji są wyświetlane w aplikacji (pasek boczny).

### 1.0.3 — 11 października 2026 (runda 7)
- Nowość: wyszukiwanie w całym poradniku (pole na pasku bocznym, skrót `/`; niewrażliwe na znaki diakrytyczne, wyniki z fragmentem i przejściem do znalezionego miejsca).
- Naprawiono: w sekcjach innych niż Start strona nie miała nagłówka pierwszego poziomu (axe-core `page-has-heading-one`); teraz nagłówek „VATRA” na pasku bocznym poza stroną Start staje się nagłówkiem pierwszego poziomu.

### 1.0.2 — 11 października 2026 (runda 6)
- Dodano: automatyczny lokalny zapis zestawu, notatek, postępu w quizie i motywu (z przyciskiem usuwania); CSP z `script-src` według skrótu.

### 1.0.1 — 11 października 2026
- Naprawiono: tytuł sekcji głównej nie pokazuje już losowych znaków podczas animacji (efekt odsłaniania; tekst końcowy jest zawsze na stronie).
- Naprawiono: dostępność: nagłówek mobilny to `<header>`, nagłówki stopki to h3 (poprawna kolejność); 0 naruszeń axe-core przy 1280 i 360 px.
- Dodano: ścisła polityka CSP; wersja 1.0.1 wyświetlana na pasku bocznym.
- Zaktualizowano: dane o niedźwiedziach zweryfikowano 11.10.2026 (źródło: AGERPRES, 10.04.2025); sformułowanie o prawodawstwie nie twierdzi już niezweryfikowanej zmiany z maja 2026. Źródła zweryfikowano 11.10.2026.
