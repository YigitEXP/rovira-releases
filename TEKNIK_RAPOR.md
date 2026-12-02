# Rovira — Çapraz Platform Teknik Rapor

**Tarih:** 2026-12-02  
**Kapsam:** Rovira Android ve Rovira iOS (iOS 17+)

---

## 1. Platform Karşılaştırması

| Katman | Android | iOS |
| --- | --- | --- |
| Dil / Arayüz | Kotlin, Jetpack Compose | Swift 5.9, SwiftUI (iOS 17+) |
| Kod Hacmi | 55 ana `.kt`, 5 test `.kt` | 22 `.swift` |
| Kalıcılık | Room (`RoviraDatabase`, `RoviraDao`, `RoviraEntities`) | SwiftData (`CountryRecord`, `CityCatalogItem`, `CityVisit`, `LocalPhoto`, `CityWishlist`, `EarnedBadge`) |
| Harita | MapLibre (`InkBleedDensity` veri odaklı stil) | Apple MapKit (`MKGeoJSONDecoder` ile `MKPolygon` & `MKMultiPolygon`) |
| EXIF Tarama | WorkManager (`PhotoExifScannerWorker`) | `Photos` (`PHAsset`) + `ImageIO` (`CGImageSourceCopyPropertiesAtIndex`) |
| Dinamik Renk | AndroidX `Palette` (`MemoryPaletteExtractor`) | `CoreImage` baskın renk çıkarımı (`JournalView`) |
| Hareket & Ses | `SensorManager` (`GyroParallax`) + `SoundPool` (`SonicAffordancePlayer`) | `CoreMotion` (`GyroParallaxModifier`) + `CoreHaptics` + `AVFoundation` (`SonicAndHapticEngine`) |
| Dışa Aktarım | `TravelPassportExporter` / `PostcardExporter` | `PostcardExporter` (`ImageRenderer` + `UIActivityViewController`) |

---

## 2. Çapraz Platform Domain Motorları
Her iki platformda da aynı matematiksel kurallarla çalışan modüller:
- **`TripClusterer`:** Ziyaret kayıtlarını zaman aralığı ve coğrafi mesafeye göre yolculuk kümelerine böler.
- **`RoviraXpEngine`:** Şehir ziyaretleri ve rozet kazanımlarından toplam deneyim puanını hesaplar.
- **`GeoHaversine`:** İki koordinat arasındaki küresel mesafeyi (km) hesaplar; harita dokunuşlarında 250 km yarıçaplı en yakın şehir eşleştirmesini yapar.
- **`SensoryTimeMapper`:** EXIF saat ve enlem/ay bilgisini editoryal zaman dilimlerine (*Şafak Vakti*, *Gün Batımı*, *Gece Yarısı*) ve mevsimlere dönüştürür.
- **`OnThisDayFinder`:** Geçmiş yıllardaki ±3 günlük pencerede eşleşen fotoğraf anılarını bulur ve tek satırlık anı yankısı olarak sunar.
- **`CircadianRhythm`:** 23:00–06:00 saatleri arasında otomatik `Deep Ink` paletini etkinleştirir.
- **`WanderlustPaceAnalyzer`:** Ziyaret tarihleri arasındaki tempoyu analiz eder.

---

## 3. Veri Köprüsü ve Hata Dayanıklılığı (`TravelBackupManager`)
- **Şema Sürümü (`schemaVersion: 2`):** Android ve iOS aynı JSON anahtarlarını (`schemaVersion`, `exportedAt`, `exportedAtEpochMillis`, `userInkColor`, `visits`, `wishlist`, `photos`, `earnedBadges`) üretir.
- **Geriye Dönük Uyumluluk:** `schemaVersion: 1` yedeklerindeki `exportedAtEpochMs`, `visitedAtEpochMs`, `personalNote` ve `travelTag` alanları opsiyonel fallback ile okunur.
- **Bozuk Veri Koruması:** Geçersiz veya eksik JSON dosyaları içe aktarılırken uygulama çökmez; Android'de `BackupUiStatus.Failed`, iOS'ta ise kullanıcı dostu durum mesajı gösterilir.

---

## 4. Ücretsiz Apple ID / İmzasız Dağıtım (iOS)
- **Entitlements Temizliği:** Ücretli Apple Developer hesabı gerektiren `iCloud/CloudKit`, `Push Notifications` (`aps-environment`) ve `Sign in with Apple` yetkileri projede yer almaz.
- **Bulut Derleme:** `macos-latest` runner üzerinde `xcodegen generate` ve `xcodebuild ... CODE_SIGNING_ALLOWED=NO -quiet build` adımlarıyla `Rovira-iOS-Unsigned.ipa` üretilir; `v*` etiketi veya `workflow_dispatch` ile GitHub Releases'a yüklenir.
- **Kurulum:** `.ipa` paketi Sideloadly, SideStore, AltStore veya TrollStore kullanılarak kişisel Apple ID ile cihazlara yüklenebilir.

---

## 5. Doğrulama Sonuçları
- **Android:** `.\gradlew.bat testDebugUnitTest assembleDebug --no-daemon` komutu `EXIT_CODE: 0` ve `BUILD SUCCESSFUL` ile tamamlandı.
- **iOS:** 22 `.swift` dosyasında eksik import ve parantez/süslü parantez hatası bulunmadı (`MISSING_IMPORTS: []`, `BALANCE_ERRORS: []`).
- **Metin ve Renk Denetimi:** Tüm yerel metin dosyalarında sıfır emoji ve sıfır yapay zeka klişesi; tema dosyalarında sıfır `#000000` / `#FFFFFF` kullanımı doğrulandı.
