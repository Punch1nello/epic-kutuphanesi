<p align="center">
  <img src="docs/assets/epic-library-banner.svg" alt="EpicLibrary" width="100%">
</p>

<h1 align="center">EpicLibrary</h1>
<p align="center">
  <img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" alt="EpicLibrary Android uygulama simgesi" width="144">
</p>
<p align="center"><strong>Hakkında:</strong> Epic Games hesabındaki kütüphane ve mağazayı Android ve iOS'ta görüntüleyen mobil uygulama.</p>
<p align="center">Epic Games kütüphaneni ve mağazanı Android'de; eşlik eden yerel uygulamayla iOS'ta görüntüle.</p>

<p align="center">
  <a href="https://github.com/Punch1nello/epic-kutuphanesi/releases/latest">Android APK'yı indir</a>
  · Android + iOS kaynak kodu
  · Türkçe / English / Deutsch / Español / Русский
</p>

## Uygulama

![EpicLibrary hesap, kütüphane ve mağaza akışı](docs/assets/epic-library-overview.svg)

EpicLibrary, Epic hesabındaki oyunları ve araçları tek yerde listeler. Android sürümü mağaza, kütüphane ve ayarları sekmeler halinde sunar. iOS tarafında aynı projede SwiftUI uygulaması bulunur.

### Kütüphane

- Tümü, Oyunlar ve Araçlar görünümleri; görünen kategoriye göre güncellenen sayaç.
- A–Z ve Z–A sıralaması; Epic yanıtında süre bilgisi varsa süreye göre sıralama.
- Yinelenen kayıtlar tekilleştirilir. Süre bilgisi yoksa süre etiketi gösterilmez.
- Bilinen Epic/Unreal geliştirme araçları Araçlar'da görünür.

### Mağaza

- Epic Games Store uygulama içi web görünümünde açılır.
- İleri/geri, ana sayfa ve yenile kontrolleri; yeni ürün pencereleri aynı gezinme alanında açılır.
- Sekme değiştirince mağaza sayfası korunur. Satın alma işlemleri Epic'in kendi sayfasında tamamlanır.

### Hesap ve görünüm

- İlk bağlantıda Epic'in giriş sayfasında oturum açılır ve tek kullanımlık yetkilendirme kodu uygulamaya girilir. Uygulama Epic hesap parolasını istemez.
- Android oturumu Android Keystore, iOS oturumu Apple Keychain ile cihazda saklanır. Mağaza web oturumu bu kütüphane oturumundan ayrıdır.
- Türkçe, İngilizce, Almanca, İspanyolca ve Rusça arayüz; Sistem, Açık ve Koyu tema.
- Android uygulama içi güncelleme kaynağındaki APK'yı indirir, SHA-256 özetini doğrular ve Android'in kurulum ekranını açar.

## Platformlar

![Android ve iOS özellikleri](docs/assets/epic-library-platforms.svg)

| | Android | iOS |
|---|---|---|
| Uygulama | Kotlin + Jetpack Compose | SwiftUI |
| En düşük sürüm | Android 8.0 (API 26) | iOS 16 |
| Dağıtım | APK, [Releases](https://github.com/Punch1nello/epic-kutuphanesi/releases) sayfasında | Xcode kaynak projesi; imzalı IPA yayımlanmıyor |
| Güncelleme | Manifest ve SHA-256 doğrulamalı APK akışı | Xcode, TestFlight veya App Store |

## Android'i derleme

Android Studio ve Android SDK 37 gerekir. Projede Gradle Wrapper bulunur; Gradle 9.4.1, Android Gradle Plugin 9.2.0 ve JDK 25 ayarları depoda tanımlıdır.

~~~bash
bash ./gradlew assembleDebug
~~~

Windows PowerShell'de:

~~~powershell
.\gradlew.bat assembleDebug
~~~

Debug APK şu konumda oluşur: app/build/outputs/apk/debug/app-debug.apk.

Epic OAuth istemci değeri kaynak dosyaya yazılmaz. Derlemeden önce değeri kullanıcının ~/.gradle/gradle.properties dosyasına epicOAuthClientSecret=... olarak ekle veya EPIC_CLIENT_SECRET ortam değişkenini kullan. Değeri projeye, commit'e ya da paylaşılabilir bir dosyaya ekleme.

## iOS'u derleme

iOS uygulamasını derlemek için Mac ve Xcode gerekir. İlk kurulum, imzalama ve yerel OAuth ayarı için [iOS yönergelerine](ios/README.md) bak.

## Kaynak yapısı

- app/: Android uygulaması, arayüz, API, kimlik doğrulama ve güncelleme akışı.
- ios/: SwiftUI uygulaması ve Xcode projesi.
- docs/: mimari ve Android güncelleme sunucusu yönergeleri.
- .github/workflows/update-manifest.yml: yayımlanan Android APK'sının SHA-256 bilgisini updates.json dosyasına işler.

## Bilinen sınırlar

Kütüphane/koleksiyon verileri Epic'in belgelenmemiş servis uçlarına dayanabilir; Epic bunları değiştirebilir. Epic her oyun için oynanma süresi sağlamaz. Ödeme akışını Epic'in WebView ve ödeme sağlayıcısı yönetir; uygulama kendi satın alma API'sini kullanmaz.

Android/iOS'a derlenen OAuth istemci değeri uygulama paketinin içinden çıkarılabilir. Yerel yapılandırmada tutmak değeri kaynak deposundan ayırır, ikili dosyanın içinde gizlemez.
