# Rovira — Çapraz Platform Teknik Rapor

**Tarih:** 2026-12-02  
**Depolar:**  
- Android (`terra_atlas`): `https://github.com/YigitEXP/rovira-android`  
- iOS (`rovira_ios`): `https://github.com/YigitEXP/rovira-ios`  

---

## 1. Mimari Özet
Rovira, seyahat geçmişini cihaz içinde işleyen, **Sakin Teknoloji (Calm Technology)** ve **wabi-sabi mürekkep estetiği** ilkeleriyle geliştirilmiş çevrimdışı bir seyahat atlasıdır.

| Özellik | Android (`terra_atlas`) | iOS (`rovira_ios`) |
| --- | --- | --- |
| Dil / Çerçeve | Kotlin, Jetpack Compose | Swift 5.9, SwiftUI (iOS 17+) |
| Kaynak Dosya Sayısı | 55 ana `.kt`, 5 test `.kt` | 22 `.swift` |
| Yerel Veritabanı | Room (`RoviraDatabase`, `RoviraDao`) | SwiftData (`SwiftDataModels`) |
| Harita Motoru | MapLibre (Data-driven `Ink Bleed`) | Apple MapKit (`MKGeoJSONDecoder`) |
| EXIF Tarama | WorkManager (`PhotoExifScannerWorker`) | `Photos` (`PHAsset`) + `ImageIO` |
| Çoklu Duyu | `SensorManager` + `SoundPool` | `CoreMotion` + `CoreHaptics` + `AVFoundation` |

---

## 2. Veri Katmanı ve Çapraz Platform JSON Köprüsü (`schemaVersion: 2`)
Android ve iOS arasındaki yedekleme uyumluluğu `TravelBackupManager` üzerinden sağlanır:
- **Ortak Kök Anahtarlar:** `schemaVersion` (`2`), `exportedAt` (ISO-8601 UTC), `exportedAtEpochMillis`, `userInkColor`, `visits`, `wishlist`, `photos`, `earnedBadges`.
- **Ziyaret Nesnesi (`visits`):** `cityId`, `cityName`, `countryCode`, `visitedAtEpochMillis`, `visitedAt`, `xpEarned`, `source`, `note`, `tripTag`.
- **Geriye Dönük Uyumluluk:** `schemaVersion: 1` anahtarları (`exportedAtEpochMs`, `visitedAtEpochMs`, `personalNote`, `travelTag`) opsiyonel fallback ile kayıpsız içe aktarılır.
- **Hata Yönetimi:** Bozuk veya okunamayan JSON dosyalarında her iki platformda da uygulama çökmeden kullanıcıya durum mesajı gösterilir (Android: `BackupUiStatus.Failed`; iOS: `RoviraApp` profil yedekleme durum bildirimi).

---

## 3. Paylaşılan Domain Motorları
Her iki platformda da birebir matematiksel ve mantıksal pariteyle çalışan modüller:
1. **`TripClusterer`:** Ziyaretleri zaman ve coğrafi yakınlığa göre yolculuk kümelerine ayırır.
2. **`RoviraXpEngine`:** Şehir ziyaretleri ve kazanılan rozetler üzerinden deneyim puanı hesaplar.
3. **`GeoHaversine`:** Harita dokunuşlarında 250 km yarıçapı içindeki en yakın şehri bulur.
4. **`SensoryTimeMapper`:** Fotoğraf EXIF saat ve mevsim verisini duyusal zaman etiketlerine (*"Güz, Gün Batımı"* vb.) çevirir.
5. **`OnThisDayFinder`:** Geçmiş yıllardaki ±3 günlük pencerede eşleşen fotoğraf anılarını bulur; ana haritada kilitleyici olmayan tek satırlık anı yankısı olarak gösterilir ve dokunulduğunda ilgili `LivingCityBottomSheet` sayfasını açar.
6. **`CircadianRhythm`:** 23:00–06:00 saatleri arasında otomatik `Deep Ink` modunu etkinleştirir.
7. **`WanderlustPaceAnalyzer`:** Kullanıcının seyahat ritmini analiz eder.

---

## 4. Görsel Kimlik, Sakin Teknoloji ve Erişilebilirlik
- **Renk Kuralları:** Saf siyah (`#000000`) ve saf beyaz (`#FFFFFF`) kullanılmaz. Açık modda Sıcak Parşömen (`#F7F5F0`), koyu modda Mürekkep Taşı (`#1A1A19`), gece `Deep Ink` modunda `#141312` zemin uygulanır.
- **Hokka Paleti (`UserInkColor`):** `SUNSET_TERRACOTTA`, `AEGEAN_BLUE`, `TAURUS_GREEN`, `STEPPE_YELLOW`, `LAVENDER_NIGHT` seçenekleri cihaz tercihlerinde saklanır ve `schemaVersion: 2` yedeklemesiyle taşınır.
- **Hareket Hassasiyeti (`Reduce Motion`):**
  - **Android:** `Settings.Global.ANIMATOR_DURATION_SCALE == 0f` durumunda `GyroParallax`, mühür sıçraması ve mürekkep açılışı anında `snap` durumuna geçer.
  - **iOS:** `@Environment(\.accessibilityReduceMotion)` aktifken `GyroParallaxModifier` CoreMotion güncellemelerini durdurur ve `PassportStampView` animasyonu sade opaklık geçişine indirgenir.

---

## 5. Ücretsiz / İmzasız Dağıtım ve Bulut Derleme (iOS)
- **Entitlements Temizliği:** `rovira_ios` içinde ücretli Apple Developer hesabı gerektiren `iCloud/CloudKit`, `Push Notifications` (`aps-environment`) veya `Sign in with Apple` yetkileri bulunmaz.
- **GitHub Actions (`.github/workflows/ios.yml`):** `macos-latest` runner üzerinde `xcodegen generate` ve `xcodebuild ... CODE_SIGNING_ALLOWED=NO -quiet build` adımlarıyla `Rovira-iOS-Unsigned.ipa` üretilir; `v*` etiketi veya `workflow_dispatch` ile `softprops/action-gh-release@v2` üzerinden GitHub Releases'a yüklenir.
- **Sideload Kurulumu:** Üretilen `.ipa` paketi Sideloadly, SideStore, AltStore veya TrollStore ile cihaza kurulabilir.

---

## 6. Doğrulama Özeti
- **Android Derleme ve Birim Testleri:** `.\gradlew.bat testDebugUnitTest assembleDebug --no-daemon` komutu `EXIT_CODE: 0` ve `BUILD SUCCESSFUL` ile tamamlandı.
- **iOS Statik Analiz:** 22 `.swift` dosyasında eksik framework importu ve parantez/süslü parantez dengesizliği bulunmadı (`MISSING_IMPORTS: []`, `BALANCE_ERRORS: []`). Tam Xcode derlemesi GitHub Actions `macos-latest` üzerinde gerçekleşir.
- **Metin Kaynakları:** `values/strings.xml`, `values-tr/strings.xml`, `en.lproj/Localizable.strings` ve `tr.lproj/Localizable.strings` dosyalarında emoji ve yapay zeka klişesi taraması temiz sonuç verdi.
