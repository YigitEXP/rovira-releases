# Rovira

**Rovira**, seyahat geçmişini yalnızca cihaz içinde işleyen, arka plan GPS tüketmeyen, **Sakin Teknoloji (Calm Technology)** ve **wabi-sabi mürekkep estetiği** ile tasarlanmış çapraz platform (Android & iOS) seyahat atlasıdır.

> Kaynak kod depoları gizli (private) olduğundan, tüm mimari detaylar, veri şemaları ve kurulum yönergeleri doğrudan bu depo içinde sunulmaktadır.

---

## Temel Mimari Yaklaşım

```mermaid
flowchart LR
    EXIF["Yerel Fotoğraf EXIF (MediaStore / PHAsset)"] --> Scanner["Artımlı Tarayıcı (PhotoExifScanner)"]
    Scanner --> DB["Yerel Veritabanı (Room / SwiftData)"]
    Seed["Gömülü Katalog (rovira_seed.bin + world_countries.geojson)"] --> DB
    DB --> Domain["Domain Motorları (TripClusterer, XP, Haversine, SensoryTime, OnThisDay)"]
    Domain --> UI["Arayüz (Atlas, Defter, Şehir Kartı, Profil)"]
    DB <--> Backup["Çapraz Platform Yedekleme (schemaVersion: 2 JSON)"]
```

### 1. Sıfır Arka Plan GPS & Artımlı EXIF Okuma
- **Android:** `PhotoExifScannerWorker` (WorkManager) üzerinden `MediaStore` görsellerini okur; daha önce taranmış kayıtları `ScannedMediaEntity` ile atlar.
- **iOS:** `PhotoExifScanner` (`PHAsset` + `ImageIO`) üzerinden yalnızca yerel koordinat ve tarih meta verisini okur; ekran görüntülerini (`photoScreenshot`) ve konumu `nil` olan görselleri otomatik eler.
- **Gizlilik:** Ham fotoğraflar buluta yüklenmez; tüm eşleştirmeler cihaz içi `rovira_seed.bin` şehir kataloğu ve `world_countries.geojson` sınır verisiyle yapılır.

### 2. Mürekkep Yoğunluğu (Ink Bleed) ve Üç Modlu Harita
- **Veri Odaklı Görselleştirme:** Ziyaret sıklığına göre haritadaki şehir pinleri ve büyük daire rota yayları (Great-Circle Arcs) logaritmik olarak kalınlaşır ve opaklaşır; çok gidilen rotalar parşömen üzerinde mürekkebi kağıda işlemiş organik bir hat gibi görünür.
- **Harita Modları:** Uydu, Sokak ve Kağıt Atlası (`world_countries.geojson` poligon katmanları).
- **Serendipity (250 km Fısıltısı):** Haritada boş bir noktaya dokunulduğunda 250 km yarıçapındaki en yakın şehrin kültürel/coğrafi fısıltısı gösterilir.

### 3. Duyusal Zaman Algısı ve "Tarihte Bugün"
- **SensoryTimeMapper:** Fotoğrafların EXIF saat ve ay verisini makine saati yerine editoryal ifadelere çevirir:
  - `05:00 – 07:00`: Şafak Vakti
  - `17:30 – 19:30`: Gün Batımı
  - `23:00 – 04:00`: Gece Yarısı
  - Mevsimler: Güz, Kış, İlkbahar, Yaz ortası (güney yarımküre enlem düzeltmesi dahil).
- **OnThisDayFinder:** Geçmiş yıllardaki ±3 günlük pencerede çekilmiş gerçek EXIF fotoğraflarını bularak harita üst şeridinde tek satırlık sakin bir anı yankısı gösterir; dokunulduğunda ilgili şehrin detay kartını açar.

### 4. Nöro-Tasarım, Sirkadiyen Ritim ve Erişilebilirlik
- **Renk Disiplini:** Saf siyah (`#000000`) ve saf beyaz (`#FFFFFF`) kullanılmaz. Açık modda Sıcak Parşömen (`#F7F5F0`), koyu modda Mürekkep Taşı (`#1A1A19`), 23:00–06:00 arasında otomatik `Deep Ink` (`#141312`) paleti uygulanır.
- **Hokka Paleti (`UserInkColor`):** Günbatımı Terakota, Ege Mavisi, Toros Yeşili, Bozkır Sarısı ve Lavantalı Gece.
- **Hareket Hassasiyeti (`Reduce Motion`):** Android'de `ANIMATOR_DURATION_SCALE == 0f`, iOS'ta `@Environment(\.accessibilityReduceMotion)` etkin olduğunda jiroskop parallaksı (`GyroParallax`) durdurulur ve mühür sıçramaları sade geçişe indirgenir.

### 5. Çapraz Platform JSON Yedekleme (`schemaVersion: 2`)
Android ve iOS arasında kayıpsız veri aktarımı için ortak JSON şeması kullanılır:

```json
{
  "schemaVersion": 2,
  "exportedAt": "2026-12-02T12:00:00Z",
  "exportedAtEpochMillis": 1796212800000,
  "userInkColor": "SUNSET_TERRACOTTA",
  "visits": [
    {
      "cityId": "tr_antalya",
      "cityName": "Antalya",
      "countryCode": "TR",
      "visitedAtEpochMillis": 1760457900000,
      "visitedAt": "2025-10-14T16:05:00Z",
      "xpEarned": 100,
      "source": "EXIF_SCAN",
      "note": "Gün batımı yürüyüşü",
      "tripTag": "Yaz Rotası"
    }
  ],
  "wishlist": [
    {
      "cityId": "jp_kyoto",
      "addedAtEpochMillis": 1796212800000,
      "addedAt": "2026-12-02T12:00:00Z"
    }
  ]
}
```

### 6. İleri Teknik Detaylar ve Kurulum
- Ayrıntılı modül tablosu, çoklu duyu motoru ve imzasız iOS sideload (`.ipa`) kurulum adımları için [TEKNIK_RAPOR.md](TEKNIK_RAPOR.md) dosyasını inceleyin.
