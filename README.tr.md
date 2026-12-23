<p align="center">
  <img src="docs/hero-tr.jpg" alt="Televizyonda Sade TV Nature: dağ gölü manzarası üzerinde uygulamalar" width="100%">
</p>

<p align="center">
  <a href="https://github.com/mecakmak/sade-tv-nature/releases/latest"><img src="https://img.shields.io/github/v/release/mecakmak/sade-tv-nature?style=flat-square&color=0a8ea6&label=s%C3%BCr%C3%BCm" alt="sürüm"></a>
  <img src="https://img.shields.io/badge/Android%20TV-6.0%2B-3ddc84?style=flat-square" alt="Android TV 6.0+">
  <img src="https://img.shields.io/badge/boyut-537%20KB-7a3cf0?style=flat-square" alt="boyut: 537 KB">
  <img src="https://img.shields.io/badge/dil-6-25c5ff?style=flat-square" alt="dil: 6">
</p>

<p align="center">
  <a href="https://github.com/mecakmak/sade-tv-nature/releases/latest/download/Sade-TV-Nature.apk"><b>⬇ APK indir</b></a>
  &nbsp;·&nbsp; <a href="#kurulum">Kurulum</a> &nbsp;·&nbsp; <a href="#performans">Performans</a> &nbsp;·&nbsp; <a href="README.md">English</a>
</p>

## Neden yaptık?

Uygun fiyatlı birçok televizyonda yaklaşık 1 GB bellek var ve reklam ve önerilerle dolu bir ana ekran onları yavaş hissettiriyor. Sade TV Nature yalnızca senin uygulamalarını, bakmaya değer bir manzaranın üzerinde gösterir.

## Öne çıkanlar

| | |
|---|---|
| ⚡ **Hızlı** | 1 GB RAM'li televizyonda kumandaya yaklaşık 36 ms'de tepki verir |
| 🪶 **Küçücük** | 537 KB, sade Java, kütüphane ve arka plan servisi yok |
| 🏔️ **Güzel** | Yedi temada ücretsiz manzara fotoğrafları, istersen her gün yenisi |
| 🗂️ **Sana göre** | Favoriler, kendi sıralaman, gizli uygulamalar, uygulama kaldırma |
| 🌍 **Altı dil** | Televizyonun dilini kullanır, istersen kendin seçersin |
| 🔄 **Güncel** | Yeni sürümü bulur, doğrular ve kurar |
| 🚫 **Sakin** | Reklam yok, hesap yok, öneri yok |

## Ekran görüntüleri

| Ayarlar | Duvar kağıtları |
|---|---|
| ![Ayarlar sayfası](docs/settings-tr.jpg) | ![Duvar kağıdı galerisi](docs/wallpapers.jpg) |
| **İlk açılışta kısa bir tur** | **Her bölüm tek cümleyle anlatılır** |
| ![Menü tanıtımı](docs/tour-tr.jpg) | ![Ayarlar tanıtımı](docs/tour-settings-tr.jpg) |

## Diller

Türkçe · English · Deutsch · Français · Español · Русский

![Ana ekran altı dilde](docs/languages.jpg)

Çeviriler ana dili konuşan kişilerce denetlenmedi, düzeltmeler memnuniyetle karşılanır.

## Performans

Onvo 42OV6000F üzerinde ölçüldü: Android 13, 1 GB RAM.

| Ne | Sonuç |
|---|---|
| Karttan karta geçiş, tuştan çizilen kareye | **36 ms** |
| Bu geçişte tek karenin çizimi | **3,4 ms** |
| Menüye geçiş | **38 ms** |
| Sayfa açma | **62 ms** |
| Sıfırdan açılışta her şeyin çizilmesi | **0,9 sn** |
| Başka uygulamalardan dönünce bellek kullanımı | **yaklaşık 26 MB** |
| İndirme boyutu (1.8.2) | **537 KB** |

<sub>\* 1.6.0 sürümüyle az sayıda ölçümün ortancasıdır. Görüntünün panele ulaşma süresi dahil değildir. Diğer televizyonlarda sonuç değişir.</sub>

Nasıl hızlı kalıyor: bütün ekranı tek bir özel görünüm çizer, belleği az televizyonlarda yalnızca değişen yerler yenilenir ve duvar kağıdı ekran boyutunda bir kez hazırlanır.

## Desteklenen televizyonlar

| Cihaz | Durum |
|---|---|
| Onvo 42OV6000F (Android 13) | 1.6.0 sürümüyle denendi |
| Android TV 13 emülatörü | 1.8.2 sürümüyle denendi |
| Android 6 veya üstü, **Android TV** ya da **Google TV** kullanan diğer televizyon ve kutular | Çalışması beklenir, tek tek denenmedi |
| Amazon Fire TV | Denenmedi, Fire TV ana ekranın değiştirilmesini kısıtlar |
| Samsung (Tizen), LG (webOS), VIDAA, Roku | Desteklenmez, bunlar Android değildir |

Markası değil, sistemi önemlidir. Televizyonunda çalıştı mı? [Modelini bize yaz](https://github.com/mecakmak/sade-tv-nature/issues).

## Kurulum

Android 6 veya üstü gerekir.

1. [Releases sayfasından](https://github.com/mecakmak/sade-tv-nature/releases/latest) `Sade-TV-Nature.apk` dosyasını USB belleğe ya da doğrudan televizyona indir.
2. Dosya yöneticisiyle aç. Android sorarsa bu dosya yöneticisine bilinmeyen uygulama kurma izni ver.
3. Sade TV Nature'ı aç. HOME tuşuna bastığında onu seçip **Her zaman** de. Bazı televizyonlarda bu seçenek Ayarlar → Uygulamalar → Varsayılan uygulamalar → Ana ekran altındadır.

Televizyon seçenek sunmuyorsa [adb](https://developer.android.com/tools/adb) ile ayarlayabilirsin:

```
adb shell cmd package set-home-activity tr.sadetv.nature/.Home
```

Televizyonla gelen ana ekranı kaldırma. Geri dönmek için gerekir.

## Kumanda

| Tuş | İşlev |
|---|---|
| Yön tuşları | Gezinme. İlk sıradan yukarı menüye gider |
| OK | Aç |
| OK basılı tut | Favori, taşıma, gizleme, bilgi, kaldırma |
| Geri | Kapat veya ana sayfaya dön |

## Güncellemeler

Resmi sürümler, ana ekran görünürken günde bir kez burada yeni sürüm arar. Android, Sade TV'nin uygulama kurması için bir kez izin ister. Sonrasında Android 12 ve üstü güncellemeyi genellikle sormadan, sen başka bir uygulama açınca kurar. Daha eski sürümler her seferinde onay gösterir. Ayarlar → Sürüm ve güncelleme altından otomatik güncellemeyi kapatabilir veya elle denetleyebilirsin. Android yalnızca aynı anahtarla imzalanmış güncellemeyi kabul eder.

## Kullanım istatistiği

Resmi sürümler ülkeyi, televizyon modelini, platformu, Android ve uygulama sürümünü, dili ve bellek boyutunu rastgele bir kurulum numarasıyla sayar. Uygulama ilk açılışta, hiçbir şey göndermeden önce bunu açıklar. Orada veya Ayarlar'da kapatabilirsin, kapatınca kayıtlar da silinir. IP adresi, yüklü uygulamalar ve izlenenler kaydedilmez. Ayrıntılar: [PRIVACY.md](PRIVACY.md).

## Geri bildirim

Sorun mu buldun, fikrin mi var? Televizyon modelini ve Ayarlar → Sürüm ve güncelleme altındaki sürümü yazarak [kayıt aç](https://github.com/mecakmak/sade-tv-nature/issues).

## Kullanım koşulları

Sade TV Nature ücretsiz kullanılabilir. Kaynak kodu yayınlanmaz. Herkes resmi sürümü alsın diye lütfen APK yerine bu sayfanın bağlantısını paylaş.

## Teşekkür

Hazır göl manzarası yapay zekâ ile üretildi. Çevrimiçi fotoğrafların hakları [Wikimedia Commons](https://commons.wikimedia.org)'taki sahiplerine aittir. Fotoğrafçı ve lisans galeride ve Ayarlar → Sürüm ve güncelleme bölümünde yazar.

<sub>Galeri görüntüsündeki fotoğraflar: Nikolaos Dresos (CC BY-SA 4.0), Jakub Hałun (CC BY 4.0), chensiyuan (CC BY-SA 4.0), John D. (CC BY 2.0), Jorge Franganillo (CC BY 4.0), Janusz Sobolewski (CC BY 2.0), Radek Kucharski (CC BY 2.0). Uygulama adları ve logoları sahiplerine aittir.</sub>
