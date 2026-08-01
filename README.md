# 📱 Veresiye Defteri & Müşteri Borç Takip - Flutter Mobil Uygulaması

Bu proje, esnaflar ve küçük işletmeler için özel olarak geliştirilmiş Material Design 3 arayüzlü tam kapsamlı Flutter mobil uygulamasıdır.

---

## 🚀 Proje Yapısı ve Özellikleri

- **SQLite Yerel Veritabanı:** Çevrimdışı (Offline) çalışma garantisi. `sqflite` paketi ile yüksek performans.
- **Provider State Management:** Reaktif veri güncelleme ve temiz mimari.
- **PDF Ekstre Üretimi & Yazdırma:** Müşteri ekstrelerini tek tıkla PDF olarak oluşturma ve yazıcıya gönderme (`pdf` ve `printing` paketleri).
- **WhatsApp ve Telefon Entegrasyonu:** Tek dokunuşla müşteriyi arama veya WhatsApp borç hatırlatma mesajı gönderme (`url_launcher`).
- **Google AdMob Entegrasyonu:** Reklam gelir modeli için Banner reklam desteği (`google_mobile_ads`).
- **Google Fonts Entegrasyonu:** `Plus Jakarta Sans` modern tipografi desteği.

---

## 🛠️ Derleme ve Çalıştırma Adımları

### 1. Bağımlılıkları Yükleyin
```bash
flutter pub get
```

### 2. Uygulamayı Emülatör veya Gerçek Cihazda Çalıştırın
```bash
flutter run
```

### 3. Android APK Dosyası Oluşturma (Cihazlara Doğrudan Yüklemek İçin)
```bash
flutter build apk --release
```
Oluşturulan APK dosyası konumdadır:
`build/app/outputs/flutter-apk/app-release.apk`

### 4. Google Play Store İçin AAB (Android App Bundle) Oluşturma
```bash
flutter build appbundle --release
```
Oluşturulan AAB dosyası konumdadır:
`build/app/outputs/bundle/release/app-release.aab`

---

## 📋 Gerekli Paketler (pubspec.yaml)
- `provider`: ^6.1.1
- `sqflite`: ^2.3.0
- `google_fonts`: ^6.1.0
- `pdf`: ^3.10.8
- `printing`: ^5.12.0
- `url_launcher`: ^6.2.4
- `google_mobile_ads`: ^5.0.0
