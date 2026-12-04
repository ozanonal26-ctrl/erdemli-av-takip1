# Erdemli Av Takip

Erdemli sahili için canlı hava/deniz koşulları ve kıyı avı uygunluk göstergesi.

## Özellikler
- Open-Meteo Marine API: dalga yüksekliği, yönü ve periyodu
- Open-Meteo Forecast API: rüzgâr, sıcaklık, yağış ve bulutluluk
- Hedef balıklar: levrek, lüfer ve kofana
- Yem/yöntem: canlı kefal (8–10 cm), kıyıdan surf / canlı yem
- Dalga ve rüzgâra dayalı açıklanabilir 0–100 uygunluk puanı
- Uygulama içinden elle canlı veri yenileme

## GitHub üzerinden APK üretme
1. ZIP içeriğini GitHub deposunun köküne yükleyin (mevcut proje dosyalarını değiştirin).
2. `.github/workflows/android.yml` dosyasının bu konumda olduğundan emin olun.
3. Actions sekmesinden **Build Erdemli Av Takip APK** iş akışını çalıştırın.
4. Başarılı çalışmanın Artifacts bölümünden `Erdemli-Av-Takip-APK` dosyasını indirin.
5. ZIP içindeki `app-debug.apk` dosyasını Android telefona kurun.

## Teknik bilgiler
- Android minSdk 23, targetSdk 35
- Kotlin, Android Gradle Plugin 8.7.3, JDK 17, Gradle 8.9
- İnternet bağlantısı ve INTERNET izni gerektirir

## Sınırlamalar
Uygulama balıkların gerçek konumunu veya deniz akıntısını ölçmez. Servislerin hava/deniz tahminlerini gösterir. Av puanı bilimsel balık bulunurluk tahmini veya av garantisi değildir. Deniz güvenliğini sahada ayrıca değerlendir.
