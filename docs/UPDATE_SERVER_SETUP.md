# Android uygulama içi güncelleme

Android sürümü herkese açık HTTPS manifestini okur, daha yeni versionCode varsa APK'yı indirir, SHA-256 değerini kontrol eder ve Android kurulum onay ekranını açar.

## Güncelleme akışı

1. app/build.gradle.kts içindeki versionCode değerini artır ve versionName değerini güncelle.
2. Yeni APK'yı aynı applicationId ve aynı imzalama anahtarıyla derle.
3. GitHub Release'i vX.Y.Z etiketiyle yayımla ve içine tek APK ekle.
4. .github/workflows/update-manifest.yml sürüm numaralarını ve APK'nın SHA-256 özetini okuyup updates.json dosyasını günceller.

Workflow aynı Release'te tam olarak bir APK bulamazsa manifest değişmeden kalır. Android, son kurulum onayını kullanıcıdan ister.

## İmza anahtarı

APK'nın imza anahtarı değişirse Android mevcut uygulamanın üzerine güncellemeye izin vermez. Depodaki mevcut APK debug imzasıyla hazırlanmıştır; yeni sürümü aynı anahtarla imzalamak gerekir. Kalıcı dağıtım için özel release anahtarını güvenli bir yerde sakla ve depoya veya parola dosyalarına ekleme.

## Manifest adresi

Android'in kullandığı manifest URL'si gradle.properties içindeki epicUpdateManifestUrl ile ayarlanır. Depo adresi veya varsayılan dal değişirse adresi güncelleyip APK'yı yeniden derle.

## OAuth derleme ayarı

Android için epicOAuthClientSecret değerini kullanıcının Gradle yapılandırmasına veya EPIC_CLIENT_SECRET ortam değişkenine; iOS için yerel ios/EpicLibraryIOS/Secrets.xcconfig dosyasına koy. Bu değerleri Git'e ekleme. Derlenmiş mobil paketlerde uygulama istemci değerleri çıkarılabilir; kullanıcı parolası değildir ve gizli sunucu anahtarı gibi korunamaz.
