# Inforenergetica — etkileşimli kurs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.1.3 · **Son güncelleme:** 22 Kasım 2026

**Durum:** kararlı; betimleyici çalışma (terapötik iddia içermez) · **Çevrimdışı:** tam (ağ isteği yok)

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Tek bir HTML dosyasında, bilgi-enerjetik (inforenergetics) üzerine çevrimdışı bir eğitim kursu (13 derece artı IOS düzeyi); SWOT/TOWS analizi, sözlük ve öz değerlendirme içerir.

**Canlı uygulama:** https://chiuta.github.io/Inforenergetica/

![Screenshot](screenshot.en.png)

## Sorumluluk reddi

Bilgi-enerjetik (inforenergetics), **bilimsel olarak doğrulanmamış** geleneksel olmayan bir uygulamadır: anlatılan mekanizmalar kontrollü çalışmalarla doğrulanmamıştır ve bilim camiası onu sahte bilim olarak görür. Uygulama, eğitsel ve kültürel amaçlarla bir geleneği anlatır. **Tıbbi tavsiye, tanı veya tedavi değildir** ve bir doktorun yerini tutmaz. Reçete edilmiş bir tedaviyi geciktirmeyin veya yarıda kesmeyin. Aynı uyarı uygulamada her bölümde kalıcı olarak görüntülenir.

## Nedir

Romence yazılmış, 13 ardışık dereceye ve "en yüksek" düzey olan IOS'a ayrılmış, Romanya'daki uzmanlaşmış bir okulun yapısını izleyen eğitsel bir sentez (tarihsel atıf uygulamada sunulmuştur, burada bağımsız olarak doğrulanmamıştır). Uygulama, herhangi bir okulun resmî materyalini temsil etmediğini belirtir.

## Özellikler

Kodda ve tarayıcıda doğrulanmıştır:
- Bölümlere göre gezinme: Ana sayfa, Tarih ve bağlam, SWOT / TOWS analizi, Temel kavramlar, I–XIII dereceler, IOS, Kişisel günlük, Kalibrasyon testi, Sözlük, Öz değerlendirme, Kaynaklar.
- Alanın SWOT analizi ve TOWS matrisi (8 kart: 4 SWOT + 4 TOWS stratejisi).
- Kalibrasyon testi: dört konum, her turda biri rastgele seçilir (`crypto.getRandomValues` üreteci, yedek olarak `Math.random`); turları, isabetleri ve rastlantıyla beklenen standart sapmayı gösterir. Hiçbir enerjiyi veya yeteneği ölçmez.
- Bölümlere doğrudan bağlantılar (`#grad-3`, `#swot` vb.) ve bölümler arasında çalışan tarayıcı "Geri"/"İleri" düğmeleri; adres kişisel veri içermez ve hiçbir şey saklanmaz.
- Tüm kurs ve sözlükte, aksan işaretleri yok sayılarak arama.
- 12 soruluk öz değerlendirme.
- Kişisel günlük (.txt indirme, panoya kopyalama, temizleme); isteğe bağlı olarak "Günlüğü bu tarayıcıda sakla" onay kutusu (varsayılan olarak kapalı); ne indirilmiş ne de saklanmış metin varsa sayfadan ayrılırken uyarı.
- Metin boyutu: üst çubuktaki "Aa" düğmesi %100 / %115 / %130 arasında döngüyle geçiş yapar.
- Açık/koyu tema, sesli okuma (tarayıcının konuşma sentezi), ekranı açık tutma (Wake Lock), tam ekran, tüm kursun yazdırılması / PDF olarak dışa aktarılması.

## Kullanım kılavuzu

1. Sayfayı açın ve üstteki uyarıyı okuyun.
2. Soldaki menüden bir bölüm seçin (mobilde: ☰ düğmesi; Escape kapatır).
3. Dereceleri sırayla izleyin veya "Tüm kursta ara" ile bir terim arayın.
4. "Kalibrasyon testi"nde bir konuma basın; sonuç tamamen istatistikseldir, uzun vadede ~%25.
5. "Kişisel günlük"te notlarınızı yazın ve sayfayı kapatmadan önce "Günlüğü indir"e basın.
6. "Öz değerlendirme" yalnızca kurs materyalini anlayışınızı sınar.
7. Yazıcı düğmesi tüm kurs için yazdırma iletişim kutusunu açar.

## Gizlilik ve ağ

- Depolama: varsayılan olarak uygulama hiçbir şey saklamaz (`sessionStorage`, IndexedDB veya çerez de yok). Tek istisna, sizin etkinleştirdiğiniz "Günlüğü bu tarayıcıda sakla" seçeneğidir: bu durumda günlük metni yalnızca bu cihazda `localStorage` içine (`inforenergetica-jurnal` ve `inforenergetica-jurnal-pastrat` anahtarları) kaydedilir; onay kutusunu kaldırmak veya "Temizle" onu siler. Seçenek kapalıysa günlük ve ilerleme kapatma/yeniden yükleme sırasında kaybolur, günlük de yalnızca indirirseniz korunur. Metin boyutu hatırlanmaz.
- Ağ: kodda hiçbir `fetch`, betik, yazı tipi, görsel veya harici bağlantı bulmadım; harici sunucu (host) yok. Sayfanın CSP'si her türlü harici bağlantıyı engeller.
- İzinler: uygulama hiçbirini istemez. İsteğe bağlı olarak, düğmelere bastığınızda: konuşma sentezi, Wake Lock, tam ekran, pano, titreşim (olan cihazlarda), yerel paylaşım ("Sonucu paylaş" düğmesi, yalnızca tarayıcı sunuyorsa).
- Sıfır telemetri, hesap yok.

## Sınırlar ve uyarılar

- İçerik, geleneğin iddialarını onun ifade ettiği biçimde sunar; bunlar bilimsel olarak kanıtlanmamıştır.
- "Bilgi-enerjetik güç", "tanı" ve "uzaktan belirleme" (teledetermination) fiziksel ölçümler değildir.
- "Tarih ve bağlam" bölümündeki kişi ve kuruluşlara ilişkin tarihsel göndermeler metinden gelir ve bağımsız olarak doğrulanmamıştır.
- İlerleme ("X / 14 derece") yalnızca geçerli oturumda açılan bölümleri gösterir.

## Yerel olarak / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın; ne internete ne de bir sunucuya ihtiyaç duyar.

## Kanıt paneli: kaynaklar (2026-10-27)

**"Kanıtlar ne diyor"** notu (anahtar `ev_html`, 8 dil) artık kalıcı sorumluluk reddinin altında yer alır: bilgi-enerjetiğin kendisi için yayımlanmış meta-analiz, sistematik derleme veya kontrollü çalışma bulunamadı ("kaynak tamamlanacak"); ilgili "biyoalan" uygulamaları Jain & Mills, *Int J Behav Med* 2010;17(1):1-16 üzerinden anılır. Terapötik iddia yoktur.

### Kaynak denetimi (2026-10-27, 2.0.2)

- **Jain & Mills, Int J Behav Med 2010**: başlık ve DOI 10.1007/s12529-009-9062-4 doğrulandı (eScholarship kaydı; özet: ağrı gruplarında ağrı azalması için güçlü kanıt, bazı gruplarda orta düzeyde, diğerlerinde belirsiz, "daha fazla yüksek kaliteli çalışmaya ihtiyaç"). Cilt/sayı/sayfalar `17(1):1-16` açabildiğim sayfalarda görünmüyordu, bu yüzden doğrulanmamış kalır.
- **Eklendi** (ilgili uygulama, bilgi-enerjetiğin kendisi değil): Memorial Sloan Kettering Cancer Center, "BioResonance Therapy" (sayfa 25 Şub 2021'de güncellendi): "Biyorezonans tedavileri kanıtlanmamış kuramlara dayanır." Sayfa açıldı ve içeriği okundu; biyorezonansı kapsar, bu da kursun öğrettiğiyle ilişkili ancak aynı değildir.
- Bilgi-enerjetiğin kendisi için: hâlâ meta-analiz, sistematik derleme veya kontrollü çalışma bulunamadı; "kaynak tamamlanacak" olarak işaretlendi.

## Geçmiş / Değişiklik günlüğü

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu. Dokunma hedefleri/metin uygulamada düzeltildi.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: 600.000 yinelemeli PBKDF2, tıklama gasbına (clickjacking) karşı koruma.

### 1.2.2 — 2026-10-22
- Tarayıcının yerel confirm()/prompt() kutuları, 8 dile çevrilmiş kendi iletişim kutularıyla değiştirildi (günlüğü temizleme); mobilde en az 12 px metin.

### 1.1.0 — 2026-10-14
- Yedekleme ve veri etiketleme (fff-kit).

### 12 Ekim 2026 — sürüm 1.0.0
- 1.0.0 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada görüntülenir

### 11 Ekim 2026 (rev. 3)
- Bölümler arası gezinme adrese yansıtılır (`#id`): doğrudan bağlantılar, çalışan "Geri"/"İleri" düğmesi, geçersiz veya bilinmeyen bir hash Ana sayfaya götürür. Hiçbir depolama eklenmedi. CSP: hash yeniden hesaplandı.

### 11 Ekim 2026 (rev. 2)
- Günlük: isteğe bağlı (opt-in) yerel depolama ve kaydedilmemiş metinle sayfadan ayrılırken uyarı; durum alanı ekran okuyucular tarafından duyurulur (`role="status"`).
- Metin boyutu için "Aa" düğmesi (%100/115/130); üst çubuk 360 px'te genişliği aşmaz.
- Bilimsel doğrulama eksikliğine ilişkin uyarı değişmeden kalır.

### 11 Ekim 2026
- Kişisel günlük: metin alanının altında artık karakter sayısı ve metnin otomatik olarak kaydedilmediği bilgisi kalıcı olarak görüntülenir (önceden durum alanı bir eylem yapılana kadar boş kalıyordu).
- Erişilebilirlik: üst çubuk bir `<header>` öğesidir; axe-core 1280 ve 360 px'te 0 ihlal bildirir.
- CSP: `script-src`, `'unsafe-inline'` yerine bir SHA-256 hash'i kullanır (uygulamada satır içi işleyici yoktur).
- Bilimsel doğrulama eksikliğine ilişkin uyarı değişmeden kalır.

## Lisans

MIT — LICENSE dosyasına bakın.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

## Özet

Inforenergetica, "bilgi-enerjetik" üzerine, bilimsel doğrulaması olmayan (bilim camiasınca sahte bilim sayılan) geleneksel olmayan bir uygulamaya dair, tek dosyalık, çevrimdışı, Romence bir eğitim kursudur. 13 derece ile bir üst düzey, SWOT/TOWS analizi, sözlük, bir sınav ve hiçbir şeyi ölçmeyen, şansa dayalı bir "kalibrasyon" oyunu içerir. Kalıcı bir sorumluluk reddi bunun tıbbi tavsiye olmadığını belirtir. Depolama yok, harici istek yok, telemetri yok.
