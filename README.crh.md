# VATRA — Ayatta qalma ansiklopediyası

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.3.4 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** tüzgün · **Oflayn:** tam

Yüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Canlı / demo:** https://chiuta.github.io/VATRA/

![VATRA — ekran körünişi](screenshot.en.png)

Bir HTML dosyasında (`index.html`) 8 tilde ayatta qalma rehberi: ~21 bölük (suv, ateş, barınaq, azıq, düğümler, evelgi yardım, işaret berüv, GPS olmadan yön tapuv, hava, muhitler, afetler, tehlikeli hayvanlar, Romaniya içün menbalar), etkileşimli acil vaziyet çantası, hesaplayıcılar (suv, kaloriya, hipotermiya/hipertermiya, azimut), bir pusula, bir lugat ve bilgi imtihanı.

**Tiller:** rehberniñ barlıq bölükleri, lugat ve bilgi imtihanı 8 tilde mevcuttır; resmiy hususiy adlar (Salvamont, RO-ALERT ve ilâh.), Morze işaretleri, sanlar/kodlar ve Latin ilmiy adları oldığı kibi qalalar. Tercümeler avtomatiktir ve ana tili ile söyleşkenler tarafından tasdıqlanmağan; **evelgi yardım mündericesi (CPR, qan ketüv/turniket, hipotermiya, hipertermiya, yanıqlar, yılan/qana çaqmaları, şok), suv arıtuv dozaları (yod, xlor, SODIS), yeyilir ösümlikler/mantarlar ve yeyilirlik sınavı, hem de Romaniyanıñ yuridik qaideleri ve acil telefon sanları (112, SMS 113, Salvamont, RO-ALERT) mutaxassıs teşkerüvini talap etelder**; olar, hiç bir añlatma qoşulmağan sadıq tercümelerdir. Cari imtihan suali tek til deñişkeninden soñki areket suali ile yañartılır.

**Umumiy telim mündericesidir; şahadetnameli evelgi yardım yaki ayatta qalma kursınıñ, yerli qurtarıcı qadronıñ yaki mutaxassıs tıbbiy bahalavnıñ yerini tutmay.** Acil vaziyette, Romaniyada, 112'ge telefon etiñiz. Rehberdeki malümat (rakamlar, bağlantı sanları, yabanıy hayvanat yaki qanunçılıqqa ait malümat da) eskirip ola bilir; resmiy menbalarnı teşkeriñiz. Hesaplayıcılar yaqınlaştırılğan netice berelder.

## Qullanuv
Bütün rehberde yan taqtadaki saadan qıdırıñız (qısqa yol `/`).
`index.html` dosyasını brauzerde açıñız (yaki GitHub Pages vasıtasından neşir etilgen sürümni); oflayn çalışa. Yan taqtada "Gece"/"Kün" teması (saylav ihtiyatta saqlanır). Çantadaki işaretler, öz notlarıñız, imtihan ilerleyişi ve tema avtomatik olaraq brauzerde yerli saqlanır (`localStorage`, açar `vatra:v1`); olarnı yan taqtadan ("Brauzerde saqlanğan malümatnı sil") silip yaki dosya olaraq çıqarıp/kirsetip olasıñız.

## Yañılıqlar (v1.1.0, 14 Ekim 2026)

Bu sürümde yañı öğrenüv hususiyeti yoq: **aralıqlı tekrarlav oldan da bar** (§19 Bilgi imtihanı, "Rejim: Aralıqlı tekrarlav", ilerleyişni çıqaruv/kirsetüv ile) ve ikilenmegen. Yalnız qoşulğan şey aşağıdaki kittir.

### Şeffaflıq ve ihtiyat nusqa (fff-kit)

Kösterilgen sürümge (`v 1.1.0 · 2026-10-14`) basuv (yaki Enter) "Şeffaflıq" penceresini açar: ilân etilgen tarmaq sunucıları (0 haricî talap), ölçemleri ile yerli saqlav açarları, qullanılğan API'ler, dosyanıñ ölçemi ve SHA-256 değeri (endirilgen dosya içün teşkerici ile) ve app'nıñ malümatınıñ `.fff.json` dosyasına **ihtiyat nusqası** (istege köre paro ile şifrelengen, AES-GCM 256 / PBKDF2; paro keri qaytarılamaz), tasdıq ile kirsetüv ve app malümatını silüv. Kit (`fff-kit`, modüller: core, label, bundle) `index.html` içine yapıştırılğan, hiç bir tarmaq talabı yapmay ve bar olğan malümatnı deñiştirmey; kitsiz de app aynı çalışa. Kitniñ ihtiyat nusqası app'nıñ istege köre saqlav açarını (malümatnı cihazda saqlavnı açqan olsañız) qaplay, "İlerleyişni çıqar" ile çıqarılğan imtihan ilerleyişini qaplamay. Kitniñ metinleri 8 tilde (ro, en, fr, it, es, pt, hu, de); **fr/it/es/pt/hu/de tercümeleri avtomatiktir ve ana tili ile söyleşkenler tarafından tasdıqlanmağan**. App'nıñ öz yüzü ve mündericesi de 8 tilde mevcuttır (yuqarıdaki til notuna baqıñız); münderice tercümeleri avtomatiktir ve ana tili ile söyleşkenler tarafından tasdıqlanmağan.

## Yañılıqlar (v2.0.0, 26 Ekim 2026)

- **§21 Şahsiy plan**: muhitni (§13'teki 7), mevsimni ve yanıñızda taşığan cihazlarnı saylañız; rehber ög alıqlarnı 3 Qaide'ge (§3) köre tizer, neñiz bar ve neñiz yoq ekenini kösterir ve doğru saifelerge (§4–§11) yollay. Esas metinler rehberniñ bar olğan abzaslarından alına; yañı tıbbiy malümat yaki rakamlar qoşulmağan. Yalnız telim içündir - mektepniñ yerini tutmay ve "112'ge telefon etiñiz" ihtarı körüngen qala.
- **Basılıp olğan acil vaziyet notası** (şahıslar, tıbbiy malümat, yol ve qaytuv vaqtı): yalnız brauzerde qala, tam ihtiyat nusqanıñ bir parçasıdır ve plan ile birge basıla. Bar olğan imtihandan 5 sualli **tez sınav**.
- Yañı tarmaq irişimi yoq; saqlav açarları deñişmedi (plan ve nota `vatra:v1` içinde yaşay).

## Malümat ve mahremiyet
Teşkerüv ile tasdıqlanğan: saife hiç bir tarmaq talabı yapmay (yüklenüvde 0 talap, `fetch`/CDN/haricî şriftler yoq) ve hiç yerge bir şey yollamay; yalnız saqlav yerli `localStorage`'dır (açar `vatra:v1`; çanta işaretleri, notalar, imtihan ilerleyişi ve tema ile), dosyanıñ öziniñ kibi mahremdir. Coğrafiy yer tapuv (azimut hesaplayıcısındaki töymece) yalnız talap ile, yerli qullanılır. Haricî bağlantılar (Salvamont, RO-ALERT, Qızıl Haç ve ilâh.) yalnız basqanda açıla. Qatı CSP siyaseti (meta) bar: tarmaq bağlantısı yoq (`connect-src 'none'`), skript yalnız SHA-256 hash ile mümkün (skript içün `unsafe-inline` yoq), satır içi stiller.

## Sınırlamalar
- Menbalar yalnız qısmen körsetilgen (ayrıntılı bibliyografik añılmalar yoq); ayu nüfus taqdiriniñ endi menbası bar (AGERPRES, 10 Nisan 2025); ayularğa müdaale etüv boyunca qanunçılıq çoq deñişe (GEO 60/2025 ve soñraki qanun) ve madde-madde körsetilmey: legislatie.just.ro'nı teşkeriñiz.
- Yeyilirlik sınavı ve evelgi yardım usulları umumiy hulâsalar olıp, tıbbiy protokollar degil.

## Lisenziya

MIT — `LICENSE` dosyasına baqıñız. © 2026 Alexandru-Ionuț Chiuță (Alexio). Dosyağa qoşulğan üçünci taraf kitaphaneleri öz lisenziyalarını saqlaylar.

"Hata haqqında bildir" bağlantısı (GitHub) endi `chiuta/vatra`'nı köstere. Tıbbiy/ayatta qalma rehberligi (“yalnız ösümlikler, soñki çare” olaraq işaretlengen umumiy yeyilirlik sınavı da) müellifniñ mündericesi olıp qala, saifedeki ve yuqarıdaki mesuliyetten feragat ile.

Teşkerüv: 2026-10-10

## Ceb kartı ve quruv (v2.1.0)

**Ceb kartını bas** töymesi (yan taqta) saylanğan tilde 3 Qaide, qarar tertibi, işaretler ve 112 telefon metni ile bir ceb kartını (A4, noqtalı sızıq boyunca kesiñiz) basa; rehberniñ qalğanı basılmay. Metinler rehberden alına, şuña köre bir-birine uyğun qala. **App olaraq quruv (PWA):** manifest ve service worker oldan da bar edi; brauzer teklif etkende endi **App olaraq qur** töymesi peyda ola, aksı halde metin ipucı kösterile (yalnız neşir etilgen https saifesinden çalışa, yerli dosyadan degil). Satır içi (blob) manifest qullanılmadı: `manifest-src` şartını yımşatmaq lâzim olur edi.

## Öz malümatıñız ile ceb kartı (2.2.0)

App'te **acil vaziyet notasını** (ad, şahıslar, tıbbiy tafsilâtlar, yol, vasıta) toldurğan olsañız ve/yaki **planını** yaratqan olsañız, ceb kartı basılğanda "Malümatım (VATRA'da siz tarafıñızdan toldurılğan; rehberniñ bir parçası degil)" blokını qoşa: toldurılğan saalar ve plan hulâsası (muhit, mevsim, işaretlengen cihazlar). Blok basuvdan soñ boşaltıla (`afterprint`); malümat evelki kibi yalnız app'te qala ve hiç yerge yollanmay. Metniñiz qaçışlana (HTML olaraq añlatılmay). Hiç bir şey toldurılmağanda kart 2.1 ile aynıdır.

**Deñişmegenler ve sebebi:** "satır içi" (blob) PWA manifesti YAPILMADI: `manifest.webmanifest` ve `sw.js` oldan da bar ve satır içi manifest CSP'de `manifest-src`nı yımşatmaq lâzim olur edi. Harita ve kit kartta yoq. A4'ke sığuv hakiqiy printer ile degil, `print` medya emülâsiyası ile teşkerildi. fr/it/es/pt/de/hu tillerindeki yañı yazı maşina tercümesidir.

## Tarih / Deñişiklikler jurnalı

### 2.2.0 — 2026-10-27
- Ceb kartı istege köre qullanıcınıñ acil vaziyet notasını ve plan hulâsasını ihtiva ete.

- **2.1.0 — 2026-10-27:** basılıp olğan ceb kartı (CSS `@media print`) ve PWA quruv töymesi; Vaziyet/Oflayn satırları; CHANGELOG.md (evelki: v2.0.0).

### 1.3.10 — 2026-10-23
- Issılıq indeksi: endi tam NWS algoritmini taqip ete (evel sade formula, Rothfusz regressiyası yalnız 80 °F'ke yetkende, hem de pek tüşük ve pek yüksek nemlik içün tasdıqlanğan eki tüzetme); evel 27 °C eşigine yaqın değerler ve nemlik < %13 yaki > %85 olğanda değerler az-çoq yañlış edi.
- Şahsiy notalar: eñ çoq 500 nota (keri yüklev, kirsetüv ve qolnen qoşuv), şuña köre zararlı dosya yaki ihtiyat nusqa saifeni qatırıp yaki saqlavnı toldurıp olamaz.
- Tuşlı ekranlarda (`pointer: coarse`) menü, tema ve til idare etüvleriniñ 44 px tuş nişanı bar.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: "çanta işaretlerini sıfırla" tasdığı endi kitniñ umumiy irişilir diyalogını (FFF.dialog) qullana; app'nıñ öz diyalog kodu (yerli `confirm` ihtiyat yolı da) çıqarıldı. Areket ve tercümeler deñişmedi.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: tuş nişanları ve eñ kiçik metin ölçemi; tuş nişanları/metin tüzetildi

### 1.3.6 — 2026-10-22
- Irişilirlik: qıdıruv saası endi hem gece, hem kün temasında açıq odaq halqasını (eñ az 3:1 qontrast) köstere.

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 tekrarlav, clickjacking'ge qarşı qorçalav.

### 1.3.4 — 2026-10-22
- Çanta işaretlerini sıfırlav tasdığı brauzerniñ confirm() yerine tercüme etilgen modal diyaloğıdır.
- Irişilirlik: tört kirsetüv dosya saasınıñ (ihtiyat nusqa, tizme, ilerleyiş, notalar) ekran oquvcıları tarafından añdırılğan adları bar.
- Mobil: dar ekranlarda metin eñ az 12 px ve töymeler ile saalarnıñ tuş nişanları büyükçedir.

### 1.3.3 — 2026-10-22
- Romen yüzünde, İngliz tilinde qalğan lugat terminleri, düğümler ve imtihan variantları (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB ve ilâh.) endi parantez içinde İngliz termini ile Romen adlarğa saip; İtalyan navigatsiyasındaki "Home" endi "Inizio".

### 1.3.2 — 2026-10-22
- Meta tasvir ve fff-kit şeffaflıq panelindeki tasvir endi yüz tilini taqip ete (evel yalnız Romen tilinde).

### 1.3.1 — 2026-10-19
- Bütün rehber, lugat ve imtihan en, fr, it, es, pt, de, hu tillerine tercüme etildi (dosya ~1,5 MB'ğa deyin büyüy); yüz endi yalnız Romen tilinde degil. Tıbbiy/ayatta qalma mündericesi mutaxassıs teşkerüvini talap ete.

### 1.2.0 — 2026-10-19
- Yañı: "Azimut ve mesafe" hesaplayıcısında "↗ Köv şimdi, Bolta'da" bağlantısı (mevqi saalardan alına, ~1 km'ge yuvarlaqlana; yañı sekmede açıla; tarih ihtarı).

### 1.1.0 — 2026-10-14
- fff-kit: "Şeffaflıq" penceresi (sürümge basıñız) ve birleşken `.fff.json` ihtiyat nusqası. Münderice ve aralıqlı tekrarlav deñişmedi.

### 1.0.4 — 2026-10-12
- Sürüm ve soñki yañartma tarihı app'te kösterile (yan taqta).

### 1.0.3 — 11 Ekim 2026 (7-nci devre)
- Yañı: bütün rehberde qıdıruv (yan taqtadaki saa, qısqa yol `/`; diakritikke baqmay, parça ile netice ve tapılğan yerge atlav).
- Tüzetildi: Baş saifeden başqa bölüklerde saifede birinci derece başlıq yoq edi (axe-core `page-has-heading-one`); endi yan taqtadaki "VATRA" başlığı Baş saifeden tışta birinci derece başlıq ola.

### 1.0.2 — 11 Ekim 2026 (6-ncı devre)
- Qoşuldı: çantanıñ, notalarnıñ, imtihan ilerleyişiniñ ve temanıñ avtomatik yerli saqlanuvı (silüv töymesi ile); hash boyunca `script-src` ile CSP.

### 1.0.1 — 11 Ekim 2026
- Tüzetildi: baş başlıq endi animatsiya vaqtında tesadüfiy işaretler köstermey (açılış tesiri; soñki metin saifede daima bar).
- Tüzetildi: irişilirlik: mobil üst qısım `<header>`, alt qısım başlıqları h3 (doğru tertip); 1280 ve 360 px'te 0 axe-core bozuluvı.
- Qoşuldı: qatı CSP siyaseti; 1.0.1 sürümi yan taqtada kösterile.
- Yañartıldı: ayu malümatı 11.10.2026 tarihinde tasdıqlandı (menba: AGERPRES, 10.04.2025); qanunçılıq haqqındaki ifade endi 2026 senesi Mayısından tasdıqlanmağan deñişikni iddia etmey. Menbalar 11.10.2026 tarihinde tasdıqlandı.

