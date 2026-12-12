# EpicLibrary iOS

EpicLibrary'nin SwiftUI uygulaması iOS 16 ve üzerini destekler. Mağaza gezinmesi, oyun kütüphanesi, dil seçimi ve Keychain tabanlı oturum içerir.

## Xcode ile derleme

1. Mac'te Xcode'u kur ve EpicLibraryIOS.xcodeproj dosyasını aç.
2. EpicLibraryIOS/Secrets.xcconfig.example dosyasını aynı klasörde Secrets.xcconfig adıyla kopyala; EPIC_CLIENT_SECRET değerini yerel dosyada ayarla. Gerçek dosya Git tarafından yok sayılır.
3. Xcode'da EpicLibraryIOS hedefinin Signing & Capabilities bölümünde Apple geliştirme ekibini seç.
4. Bir iPhone veya iOS Simulator seçip Run düğmesine bas.
5. İlk açılışta Epic giriş sayfasını aç, tek kullanımlık yetkilendirme kodunu uygulamaya gir ve hesabı bağla.

Bu depoda imzalı IPA bulunmaz. Gerçek iPhone'a dağıtım için Mac, Xcode ve Apple imzalama hesabı gerekir. iOS kaynak kodu Windows/Linux üzerinde derlenemez.

## Sınırlar

- Mağaza WebView çerezleri kütüphane API oturumundan ayrıdır.
- Bazı kütüphane ve koleksiyon sorguları Epic'in belgelenmemiş servislerine dayanır; Epic değişiklik yaparsa veri görünümü etkilenebilir.
- Her oyunda oynanma süresi bulunmayabilir.
- iOS uygulaması Android APK'sı kurmaz ve GitHub'dan kendi kendine güncellenmez.
- Satın alma akışı Epic'in mağaza sayfası ve ödeme sağlayıcısında yürütülür.
