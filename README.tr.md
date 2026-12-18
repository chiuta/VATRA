# VATRA — Hayatta Kalma Ansiklopedisi

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.3.4 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı · **Çevrimdışı:** tam

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Canlı / demo:** https://chiuta.github.io/VATRA/

![VATRA — ekran görüntüsü](screenshot.en.png)

Tek bir HTML dosyasında (`index.html`) 8 dilde bir hayatta kalma rehberi: ~21 bölüm (su, ateş, barınak, yiyecek, düğümler, ilk yardım, işaret verme, GPS olmadan yön bulma, hava durumu, ortamlar, afetler, tehlikeli hayvanlar, Romanya için kaynaklar), etkileşimli bir acil durum çantası, hesaplayıcılar (su, kalori, hipotermi/hipertermi, azimut), bir pusula, bir sözlük ve bir bilgi sınavı.

**Diller:** rehberin tüm bölümleri, sözlük ve bilgi sınavı 8 dilde mevcuttur; resmî özel adlar (Salvamont, RO-ALERT vb.), Mors sembolleri, sayılar/kodlar ve Latince bilimsel adlar olduğu gibi kalır. Çeviriler otomatiktir ve anadili konuşanlar tarafından doğrulanmamıştır; **ilk yardım içeriği (CPR, kanama/turnike, hipotermi, hipertermi, yanıklar, yılan/kene ısırıkları, şok), su arıtma dozları (iyot, klor, SODIS), yenilebilir bitkiler/mantarlar ve yenilebilirlik testi ile Romanya'nın yasal kuralları ve acil durum numaraları (112, SMS 113, Salvamont, RO-ALERT) uzman incelemesi gerektirir**; bunlar, hiçbir tavsiye eklenmemiş sadık çevirilerdir. Geçerli sınav sorusu yalnızca dil değişikliğinden sonraki bir sonraki soruda yenilenir.

**Genel eğitim içeriğidir; sertifikalı bir ilk yardım veya hayatta kalma kursunun, yerel kurtarma ekibinin veya uzman tıbbi değerlendirmenin yerini almaz.** Acil bir durumda, Romanya'da 112'yi arayın. Rehberdeki bilgiler (rakamlar, iletişim numaraları, yaban hayatı veya mevzuata ilişkin veriler dahil) güncelliğini yitirebilir; resmî kaynakları kontrol edin. Hesaplayıcılar yaklaşık değerler verir.

## Kullanım
Tüm rehberde kenar çubuğundaki alandan arama yapın (kısayol `/`).
`index.html` dosyasını bir tarayıcıda açın (veya GitHub Pages ile yayımlanan sürümü); çevrimdışı çalışır. Kenar çubuğunda "Gece"/"Gündüz" teması (seçim hatırlanır). Çantadaki işaretler, kendi notlarınız, sınav ilerlemesi ve tema otomatik olarak, tarayıcıda yerel olarak kaydedilir (`localStorage`, anahtar `vatra:v1`); bunları kenar çubuğundan ("Tarayıcıda kayıtlı verileri sil") silebilir veya bir dosya olarak dışa/içe aktarabilirsiniz.

## Yenilikler (v1.1.0, 14 Ekim 2026)

Bu sürümde yeni öğrenme özelliği yoktur: **aralıklı tekrar zaten mevcuttur** (§19 Bilgi sınavı, "Mod: Aralıklı tekrar", ilerlemeyi dışa/içe aktarma ile) ve tekrarlanmamıştır. Tek ek aşağıdaki kittir.

### Şeffaflık ve yedekleme (fff-kit)

Görüntülenen sürüme (`v 1.1.0 · 2026-10-14`) tıklamak (veya Enter'a basmak) "Şeffaflık" penceresini açar: bildirilen ağ sunucuları (0 harici istek), boyutlarıyla yerel depolama anahtarları, kullanılan API'ler, dosyanın boyutu ve SHA-256 değeri (indirilmiş bir dosya için bir denetleyiciyle) ve uygulama verilerinin bir `.fff.json` dosyasına **yedeklenmesi** (isteğe bağlı olarak bir parolayla şifrelenmiş, AES-GCM 256 / PBKDF2; parola geri alınamaz), onayla içe aktarma ve uygulama verilerinin silinmesi. Kit (`fff-kit`, modüller: core, label, bundle) `index.html` içine yapıştırılmıştır, hiçbir ağ isteği yapmaz ve mevcut verileri değiştirmez; kit olmadan da uygulama aynı şekilde çalışır. Kitin yedeği, uygulamanın isteğe bağlı depolama anahtarını (verilerin cihazda tutulmasını etkinleştirdiyseniz) kapsar, "İlerlemeyi dışa aktar" ile dışa aktarılan sınav ilerlemesini kapsamaz. Kitin metinleri 8 dildedir (ro, en, fr, it, es, pt, hu, de); **fr/it/es/pt/hu/de çevirileri otomatiktir ve anadili konuşanlar tarafından doğrulanmamıştır**. Uygulamanın kendi arayüzü ve içeriği de 8 dilde mevcuttur (üstteki dil notuna bakın); içerik çevirileri otomatiktir ve anadili konuşanlar tarafından doğrulanmamıştır.

## Yenilikler (v2.0.0, 26 Ekim 2026)

- **§21 Kişisel plan**: ortamı (§13'teki 7 ortam), mevsimi ve yanınızda taşıdığınız ekipmanı seçin; rehber öncelikleri 3 Kuralı'na (§3) göre sıralar, neyiniz olduğunu ve neyin eksik olduğunu gösterir ve doğru sayfalara (§4–§11) yönlendirir. Temel metinler rehberin mevcut paragraflarından gelir; yeni tıbbi veri veya rakam eklenmemiştir. Yalnızca eğitim amaçlıdır - eğitimin yerini almaz ve "112'yi arayın" uyarısı görünür kalır.
- **Yazdırılabilir acil durum notu** (kişiler, tıbbi bilgiler, güzergâh ve dönüş saati): yalnızca tarayıcıda kalır, tam yedeğin parçasıdır ve plan ile birlikte yazdırılır. Mevcut sınavdan **5 soruluk hızlı test**.
- Yeni ağ erişimi yoktur; depolama anahtarları değişmedi (plan ve not `vatra:v1` içinde yaşar).

## Veriler ve gizlilik
Denetimle doğrulanmıştır: sayfa hiçbir ağ isteği yapmaz (yüklemede 0 istek; `fetch`/CDN/harici yazı tipi yok) ve hiçbir yere hiçbir şey göndermez; tek depolama yerel `localStorage`'dır (anahtar `vatra:v1`; çanta işaretleri, notlar, sınav ilerlemesi ve tema ile), dosyanın kendisi kadar özeldir. Konum belirleme (azimut hesaplayıcısındaki düğme) yalnızca istek üzerine, yerel olarak kullanılır. Harici bağlantılar (Salvamont, RO-ALERT, Kızılhaç vb.) yalnızca tıklamayla açılır. Katı bir CSP politikası (meta) vardır: ağ bağlantısı yok (`connect-src 'none'`), betik yalnızca SHA-256 özetiyle izinlidir (betik için `unsafe-inline` yok), satır içi stiller.

## Sınırlamalar
- Kaynaklar yalnızca kısmen belirtilmiştir (ayrıntılı bibliyografik atıf yok); ayı popülasyonu tahmininin artık bir kaynağı var (AGERPRES, 10 Nisan 2025); ayılara müdahaleye ilişkin mevzuat sık değişir (GEO 60/2025 ve sonraki kanun) ve madde madde belirtilmemiştir: legislatie.just.ro adresini kontrol edin.
- Yenilebilirlik testi ve ilk yardım prosedürleri genel özetlerdir, tıbbi protokol değildir.

## Lisans

MIT — `LICENSE` dosyasına bakın. © 2026 Alexandru-Ionuț Chiuță (Alexio). Dosyaya dahil edilen üçüncü taraf kütüphaneleri kendi lisanslarını korur.

"Hata bildir" bağlantısı (GitHub) artık `chiuta/vatra` adresini gösteriyor. Tıbbi/hayatta kalma rehberliği (“yalnızca bitkiler, son çare” olarak işaretlenmiş evrensel yenilebilirlik testi dahil) yazarın içeriği olmaya devam eder; sayfadaki ve yukarıdaki sorumluluk reddi ile birlikte.

Denetim: 2026-10-10

## Cep kartı ve kurulum (v2.1.0)

**Cep kartını yazdır** düğmesi (kenar çubuğu), seçilen dilde 3 Kuralı, karar sırası, sinyaller ve 112 arama metni ile tek bir cep kartı (A4, noktalı çizgiden kesin) yazdırır; rehberin geri kalanı yazdırılmaz. Metinler rehberden gelir, böylece eşzamanlı kalır. **Uygulama olarak kurulum (PWA):** manifest ve service worker zaten vardı; tarayıcı sunduğunda artık bir **Uygulama olarak kur** düğmesi görünür, aksi halde bir metin ipucu gösterilir (yalnızca yayımlanmış https sayfasından çalışır, yerel bir dosyadan çalışmaz). Satır içi (blob) manifest kullanılmadı: `manifest-src` kısıtının gevşetilmesini gerektirirdi.

## Kendi bilgilerinizle cep kartı (2.2.0)

Uygulamada **acil durum notunu** (ad, kişiler, tıbbi ayrıntılar, güzergâh, araç) doldurduysanız ve/veya **planı** oluşturduysanız, cep kartı yazdırırken bir "Bilgilerim (VATRA'da sizin tarafınızdan girildi; rehberin parçası değildir)" bloğu ekler: doldurulan alanlar ve plan özeti (ortam, mevsim, işaretlenen ekipman). Blok yazdırmadan sonra boşaltılır (`afterprint`); veriler önceki gibi yalnızca uygulamada kalır ve hiçbir yere gönderilmez. Metniniz kaçışlanır (HTML olarak yorumlanmaz). Hiçbir şey doldurulmadığında kart 2.1 ile aynıdır.

**Değişmeyenler ve nedeni:** "satır içi" (blob) PWA manifesti YAPILMADI: `manifest.webmanifest` ve `sw.js` zaten var ve satır içi bir manifest CSP'de `manifest-src` kısıtının gevşetilmesini gerektirirdi. Harita ve kit kartta yer almaz. A4'e sığma, gerçek bir yazıcıyla değil, `print` ortam emülasyonuyla kontrol edildi. fr/it/es/pt/de/hu dillerindeki yeni etiket makine çevirisidir.

## Geçmiş / Değişiklik günlüğü

### 2.2.0 — 2026-10-27
- Cep kartı isteğe bağlı olarak kullanıcının acil durum notunu ve plan özetini içerir.

- **2.1.0 — 2026-10-27:** yazdırılabilir cep kartı (CSS `@media print`) ve PWA kurulum düğmesi; Durum/Çevrimdışı satırları; CHANGELOG.md (önceki: v2.0.0).

### 1.3.10 — 2026-10-23
- Isı indeksi: artık tam NWS algoritmasını izler (önce basit formül, Rothfusz regresyonu yalnızca 80 °F'ye ulaşıldığında, ayrıca çok düşük ve çok yüksek nem için belgelenmiş iki düzeltme); daha önce 27 °C eşiğine yakın değerler ve nemin < %13 veya > %85 olduğu değerler hafifçe hatalıydı.
- Kişisel notlar: en fazla 500 not (geri yükleme, içe aktarma ve elle ekleme), böylece kötü niyetli bir dosya veya yedek sayfayı donduramaz veya depolamayı dolduramaz.
- Dokunmatik ekranlarda (`pointer: coarse`) menü, tema ve dil denetimlerinin dokunma hedefi 44 px'tir.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: "çanta işaretlerini sıfırla" onayı artık kitin ortak erişilebilir iletişim kutusunu (FFF.dialog) kullanır; uygulamanın kendi iletişim kutusu kodu (yerel `confirm` yedeği dahil) kaldırıldı. Davranış ve çeviriler değişmedi.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: dokunma hedefleri ve en küçük metin boyutu; dokunma hedefleri/metin düzeltildi

### 1.3.6 — 2026-10-22
- Erişilebilirlik: arama alanı artık hem gece hem gündüz temasında net bir odak halkası gösterir (en az 3:1 kontrast).

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 yineleme, tıklama saldırılarına (clickjacking) karşı koruma.

### 1.3.4 — 2026-10-22
- Çanta işaretlerini sıfırlama onayı, tarayıcının confirm() yerine çevrilmiş bir kalıcı iletişim kutusudur.
- Erişilebilirlik: dört içe aktarma dosya alanının (yedek, kontrol listesi, tekrar ilerlemesi, notlar) ekran okuyucular tarafından seslendirilen adları vardır.
- Mobil: dar ekranlarda metin en az 12 px'tir ve düğmeler ile alanların dokunma hedefleri daha büyüktür.

### 1.3.3 — 2026-10-22
- Romence arayüzde, İngilizce kalmış sözlük terimleri, düğümler ve sınav seçenekleri (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB vb.) artık parantez içinde İngilizce terimle birlikte Romence adlara sahiptir; İtalyanca gezinmedeki "Home" artık "Inizio".

### 1.3.2 — 2026-10-22
- Meta açıklaması ve fff-kit şeffaflık panelindeki açıklama artık arayüz dilini izler (daha önce yalnızca Romence).

### 1.3.1 — 2026-10-19
- Tüm rehber, sözlük ve sınav en, fr, it, es, pt, de, hu dillerine çevrildi (dosya yaklaşık 1,5 MB'a büyür); arayüz artık yalnızca Romence değildir. Tıbbi/hayatta kalma içeriği uzman incelemesi gerektirir.

### 1.2.0 — 2026-10-19
- Yeni: "Azimut ve mesafe" hesaplayıcısında "↗ Gökyüzü şu anda, Bolta'da" bağlantısı (konum alanlardan alınır, ~1 km'ye yuvarlanır; yeni sekmede açılır; geçmiş uyarısı).

### 1.1.0 — 2026-10-14
- fff-kit: "Şeffaflık" penceresi (sürüme tıklayın) ve birleşik `.fff.json` yedeği. İçerik ve aralıklı tekrar değişmedi.

### 1.0.4 — 2026-10-12
- Sürüm ve son güncelleme tarihi uygulamada gösterilir (kenar çubuğu).

### 1.0.3 — 11 Ekim 2026 (7. tur)
- Yeni: tüm rehberde arama (kenar çubuğundaki alan, kısayol `/`; aksan duyarsız, parçacıklı sonuçlar ve bulunan pasaja atlama).
- Düzeltildi: Ana Sayfa dışındaki bölümlerde sayfada birinci düzey başlık yoktu (axe-core `page-has-heading-one`); artık kenar çubuğundaki "VATRA" başlığı Ana Sayfa dışında birinci düzey başlık olur.

### 1.0.2 — 11 Ekim 2026 (6. tur)
- Eklendi: çantanın, notların, sınav ilerlemesinin ve temanın otomatik yerel kaydı (silme düğmesiyle); özet ile `script-src` içeren CSP.

### 1.0.1 — 11 Ekim 2026
- Düzeltildi: ana başlık artık animasyon sırasında rastgele karakterler göstermez (ortaya çıkma efekti; nihai metin her zaman sayfadadır).
- Düzeltildi: erişilebilirlik: mobil üst bilgi `<header>` olarak ayarlandı, alt bilgi başlıkları h3 (doğru sıra); 1280 ve 360 px'te 0 axe-core ihlali.
- Eklendi: katı CSP politikası; sürüm 1.0.1 kenar çubuğunda gösterilir.
- Güncellendi: ayı verileri 11.10.2026 tarihinde doğrulandı (kaynak: AGERPRES, 10.04.2025); mevzuat hakkındaki ifade artık Mayıs 2026'dan doğrulanmamış bir değişikliği öne sürmez. Kaynaklar 11.10.2026 tarihinde doğrulandı.

