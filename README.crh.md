# Inforenergetica — interaktiv kurs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.1.3 · **Soñki yañartma:** 2026 senesi 22 noyabr

**Vaziyet:** sabit; tasvirleyici tedqiqat (terapevtik iddiasız) · **Oflayn:** tam (şebeke talapları yoq)

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bir HTML dosyasında, inforenergetika (inforenergetics) aqqında oflayn talim kursu (13 derece ve IOS seviyesi); SWOT/TOWS tahlili, lügat ve özünü qıymetlendirme ihtiva etir.

**Canlı ilova:** https://chiuta.github.io/Inforenergetica/

![Screenshot](screenshot.en.png)

## Mesuliyetten voz keçme

Inforenergetika (inforenergetics) — **ilmiy isbatı olmağan** an'anevi olmağan bir amelniñ özüdir: tasvirlengen mexanizmler kontrol etilgen tedqiqatlar ile tasdiqlanmağan ve ilim cemaatı onı yalan ilim (psevdoilim) olaraq sayıp. İlova bir an'aneni talim ve medeniy maqsatlar ile tasvirleyir. **Tıbbiy tavsiye, teşhis yaki tedavi degil** ve doktornıñ yerini tutmay. Tayin etilgen tedavini keçiktirmeñiz yaki yarımda kesmeñiz. Oşa ihtar ilovada er bir bölümde daimiy olaraq köstere.

## Bu nedir

Romen tilinde yazılğan, 13 ketme-ket derecege ve "eñ yüksek" seviye IOS'a bölünğen, Romaniyadaki bir ihtisaslaşqan mektepniñ tarkibini ketken talim sentezi (tarihiy atıf ilovada keltirilgen, bu yerde müstaqil olaraq tekşerilmedi). İlova, hiç bir mektepniñ resmiy materialını temsil etmegenini bildire.

## İmkânlar

Kodta ve tarayıcıda tekşerilgen:
- Bölümler boyunca yürüş: Baş saife, Tarih ve bağlam, SWOT / TOWS tahlili, Esas añlayışlar, I–XIII dereceler, IOS, Şahsiy gündelik, Kalibrasyon testi, Lügat, Özünü qıymetlendirme, Resurslar.
- Saanıñ SWOT tahlili ve TOWS matritsası (8 kart: 4 SWOT + 4 TOWS strategiyası).
- Kalibrasyon testi: dört mevqe, er turda biri tesadüfiy tanlanır (`crypto.getRandomValues` ürettirici, `Math.random` zapas variant olaraq); turlarnı, tuşuvlarnı ve tesadüf ile beklengen standart sapmanı köstere. Hiç bir enerjini yaki qabiliyetni ölçmey.
- Bölümlerge doğrudan bağlantılar (`#grad-3`, `#swot` ve ilh.) ve bölümler arasında çalışqan tarayıcı "Keri"/"İleri" tüymeleri; adres şahsiy malümat ihtiva etmey ve hiç bir şey saqlanmay.
- Bütün kurs ve lügat boyunca, diakritik işaretlerini esapqa almadan qıdırma.
- 12 suallik özünü qıymetlendirme.
- Şahsiy gündelik (.txt endirme, panoğa kopiyalama, temizleme); istege bağlı olaraq "Gündelikni bu tarayıcıda saqla" işaretleme qutusı (kelişilgen olaraq sönük); ne endirilgen ne de saqlanğan metin olsa saifeden çıqqanda ihtar.
- Metin ölçüsi: üst çubuqtaki "Aa" tüymesi 100% / 115% / 130% arasında aylana.
- Açıq/qaranğı tema, sesli oqumaq (tarayıcınıñ lâf sintezi), ekranı açıq tutuv (Wake Lock), tam ekran, bütün kursnıñ basması / PDF'ke ihraç etilmesi.

## Qullanıcı rehberi

1. Saifeni açıñız ve üstteki ihtarnı oquñız.
2. Sol menüden bir bölüm tanlañız (telefonda: ☰ tüymesi; Escape onı yapa).
3. Dereceler sıra ile keçiñiz yaki "Bütün kurs boyunca qıdırma"da bir terminni qıdırıñız.
4. "Kalibrasyon testi"nde bir mevqeni basıñız; netice sadece statistik, uzun müddette ~25%.
5. "Şahsiy gündelik"te notlarıñıznı yazıñız ve saifeni yapmazdan evel "Gündelikni endir"ni basıñız.
6. "Özünü qıymetlendirme" yalıñız kurs materialını añlağanıñıznı tekşere.
7. Yazdırıcı tüymesi bütün kurs içün basma diyalogını aça.

## Mahremiyet ve şebeke

- Saqlav: kelişilgen olaraq ilova hiç bir şey saqlamay (`sessionStorage`, IndexedDB yaki cookie de yoq). Yekâne istisna, siz özüñiz açqan "Gündelikni bu tarayıcıda saqla" saylavıdır: bu halda gündelik metni sadece bu cihazda `localStorage`'ge (`inforenergetica-jurnal` ve `inforenergetica-jurnal-pastrat` açarları) yazılır; işaretni çıqarmaq yaki "Temizle" onı sile. Saylav sönük olsa, gündelik ve ilerleme yapqanda/yañıdan yüklegende yoq ola, gündelik de yalıñız endirseñiz saqlana. Metin ölçüsi hatırlanmay.
- Şebeke: kodta hiç bir `fetch`, skript, şrift, resim yaki haricî bağlantı tapmadım; haricî hostlar yoq. Saifeniñ CSP'si er türlü haricî bağlanıtını bloklay.
- Ruhsatlar: ilova hiç birini istemey. İstege bağlı olaraq, tüymelerni basqanıñızda: lâf sintezi, Wake Lock, tam ekran, pano, titreme (olğan cihazlarda), yerli paylaşuv ("Neticeni paylaş" tüymesi, yalıñız tarayıcı teklif etse).
- Sıfır telemetriya, hesap yoq.

## Sıñırlar ve ihtarlar

- Münderice an'aneniñ iddialarını onıñ özü ifade etkeni kibi taqdim ete; olar ilmiy olaraq isbatlanmağan.
- "Inforenergetik küç", "teşhis" ve "uzaqtan belgileme" (teledeterminatsiya) fizikiy ölçüvler degil.
- "Tarih ve bağlam" bölümündeki şahıslar ve teşkilâtlar aqqındaki tarihiy işaretler metinden alınğan ve müstaqil olaraq tekşerilmegen.
- İlerleme ("X / 14 derece") yalıñız cari seansta açılğan bölümlerni köstere.

## Yerli olaraq / oflayn çalıştırma

`index.html` dosyasını endiriñiz ve tarayıcıda açıñız; ne internetke ne de serverge muhtaç degil.

## Delil paneli: menbalar (2026-10-27)

**"Delillerniñ aytqanı"** notası (açar `ev_html`, 8 til) şimdi daimiy mesuliyetten voz keçmeniñ astında yerleşe: inforenergetikanıñ özü içün neşir etilgen meta-tahlil, sistematik tenqit yaki kontrol etilgen sınav tapılmadı ("menba tamamlanacaq"); munasebetli "biyosaa" amelleri Jain & Mills, *Int J Behav Med* 2010;17(1):1-16 vasıtasıyla añılır. Terapevtik iddia yoq.

### Menbalarnı tekşerüv (2026-10-27, 2.0.2)

- **Jain & Mills, Int J Behav Med 2010**: serlevha ve DOI 10.1007/s12529-009-9062-4 tasdiqlandı (eScholarship yazısı; qısqa münderice: ağrı çekken toplularda ağrınıñ azalması içün küçlü delil, bazı toplularda orta, qalğanlarında belisiz, "ilerisi içün yüksek sıfatlı tedqiqatlarğa ihtiyac"). Cilt/sayı/saifeler `17(1):1-16` açıla bilgen saifelerde körünmedi, onıñ içün tasdiqlanmağan qala.
- **Ilâve etildi** (munasebetli amel, inforenergetikanıñ özü degil): Memorial Sloan Kettering Cancer Center, "BioResonance Therapy" (saife 25 fev. 2021'de yañartıldı): "Biyorezonans tedavileri isbatlanmağan nazariyelerge dayana." Saife açıldı ve mündericesi oqundı; o biyorezonansnı ihtiva ete, bu kurs oqutqanına munasebetli, amma ayniy degil.
- Inforenergetikanıñ özü içün: aman da meta-tahlil, sistematik tenqit yaki kontrol etilgen sınav tapılmadı; "menba tamamlanacaq" dep işaretlendi.

## Tarih / Deñişiklikler jurnalı

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: tokunuv maqsatları ve eñ az metin ölçüsi. Tokunuv maqsatları/metin ilovada tüzetildi.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: 600 000 tekrarlı PBKDF2, clickjacking'ge qarşı qorçalav.

### 1.2.2 — 2026-10-22
- Tarayıcınıñ yerli confirm()/prompt() qutuları 8 tilge tercime etilgen öz diyaloglar ile deñiştirildi (gündelikni temizleme); telefonda eñ az 12 px metin.

### 1.1.0 — 2026-10-14
- Yedek kopiya ve malümatnıñ etiketlenmesi (fff-kit).

### 12 oktyabr 2026 — versiya 1.0.0
- 1.0.0 — 2026-10-12: versiya ve soñki yañartma tarihi ilovada köstere

### 11 oktyabr 2026 (red. 3)
- Bölümler arası yürüş adreste aks etile (`#id`): doğrudan bağlantılar, çalışqan "Keri"/"İleri" tüymesi, yañlış yaki belgisiz hash Baş saifege alıp bara. Hiç bir saqlav ilâve etilmedi. CSP: hash yañıdan esaplandı.

### 11 oktyabr 2026 (red. 2)
- Gündelik: istege bağlı (opt-in) yerli saqlav ve saqlanmağan metin ile saifeden çıqqanda ihtar; vaziyet saası ekran oquyıcılar tarafından bildirile (`role="status"`).
- Metin ölçüsi içün "Aa" tüymesi (100/115/130%); üst çubuq 360 px'te enni aşmay.
- İlmiy isbat yoqluğı aqqındaki ihtar deñişmegen qala.

### 11 oktyabr 2026
- Şahsiy gündelik: metin saasınıñ astında endi harf sayısı ve metnin avtomatik saqlanmağanı daimiy köstere (evelce vaziyet saası bir areketke qadar boş qala edi).
- Erişilebilirlik: üst çubuq bir `<header>`'dir; axe-core 1280 ve 360 px'te 0 bozuv bildire.
- CSP: `script-src`, `'unsafe-inline'` yerine SHA-256 hash qullana (ilovada içki işleyiciler yoq).
- İlmiy isbat yoqluğı aqqındaki ihtar deñişmegen qala.

## Lisenziya

MIT — LICENSE dosyasına baqıñız.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: alexio@trom.tf

## Hulâsa

Inforenergetica — "inforenergetika" aqqında, ilmiy isbatı olmağan (ilim cemaatınen yalan ilim sayılğan) an'anevi olmağan bir amel aqqında, bir dosyalıq, oflayn, Romen tilindeki talim kursudur. 13 derece ve bir yüksek seviye, SWOT/TOWS tahlili, lügat, bir viktorina ve hiç bir şeyni ölçmegen, tesadüfke dayanğan bir "kalibrasyon" oyunını ihtiva ete. Daimiy mesuliyetten voz keçme bunıñ tıbbiy tavsiye olmağanını bildire. Saqlav yoq, haricî talap yoq, telemetriya yoq.
