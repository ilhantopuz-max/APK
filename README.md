# İsn Academy — Android WebView

Bu Android uygulaması açıldığında `https://isnb.corvis.tech/` adresini WebView içinde açar. Adres `app/src/main/java/com/isnacademy/app/MainActivity.java` dosyasındaki `START_URL` sabitinde tanımlıdır. JavaScript ve DOM storage açıktır; yalnızca HTTPS kullanılmasına izin verilir. İzin verilen web alanı dışındaki HTTP/HTTPS bağlantıları telefonun tarayıcısında açılır.

## GitHub Actions ile debug APK

`.github/workflows/build.yml` GitHub Actions’ta debug APK derler ve `isn-academy-debug-apk` adıyla 30 günlük bir artifact yükler.

1. Bu klasörün **içindeki dosyaları** GitHub deposunun köküne yükleyin. Depoda `.github/workflows/build.yml`, `settings.gradle`, `build.gradle` ve `app/` görünmelidir. Klasörün tamamını başka bir klasörün altına koyarsanız workflow proje kökünü otomatik arar.
2. GitHub’da **Actions → Build Android debug APK → Run workflow** adımlarını izleyin. `main` dalına push yapılınca da workflow otomatik çalışır.
3. Başarılı çalışmanın sayfasındaki **Artifacts → isn-academy-debug-apk** paketini indirin. ZIP’in içindeki `app-debug.apk` dosyasını Android telefona kurun.

Debug APK test içindir; Play Store dağıtımı için release anahtarıyla imzalanmış APK/AAB değildir.

## Veritabanı ve gizli bilgiler

Android APK’sı kullanıcı tarafından indirilebildiği için içine yazılan parola/API anahtarı çıkarılabilir. Bu projede veritabanı kullanıcı adı veya parolası APK’ya, `build.yml` dosyasına ya da GitHub kaynak koduna eklenmez. Android uygulaması veritabanına doğrudan bağlanmaz; HTTPS web sitesi açılır ve web uygulamasının backend’i sunucu tarafında veritabanına bağlanır.

Veritabanı bilgileri, barındırma sağlayıcısının sunucu tarafındaki özel yapılandırmasına (ör. cPanel uygulama `.env`/PHP config alanı) eklenmelidir. Bu ZIP’te web sunucusunun backend kaynak kodu veya barındırma erişimi olmadığı için o sunucu yapılandırmasını buradan düzenleyemiyorum. Daha önce sohbet içinde paylaşılan gerçek bir parola hâlen kullanılıyorsa güvenlik için değiştirin.

## Yerel derleme

JDK 17, Android SDK 35 ve Gradle 8.9 ile proje kökünden:

```bash
gradle assembleDebug
```

Çıktı: `app/build/outputs/apk/debug/app-debug.apk`.
