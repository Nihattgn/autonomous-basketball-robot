# ELE 495 Otonom Basketbol Robotu - Resmi Proje Planı (Yaz 2026)
*(Activity/Task-Based MECE Plan - Ver: 1.1)*

Bu belge, ders kriterlerine uygun olarak iş paketleri, sorumlular, süreler, maliyetler ve öncelik ilişkilerini içeren nihai plan dosyasıdır.

## 1. İş Kırılım Yapısı (WBS)

| WP ID | İş Paketi (Work Package) | Sorumlu Kişi(ler) | Kapsam (Scope) | Süre (Duration) | Maliyet (Cost) | Öncül (Precedence) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WP1** | Ön Hazırlık ve Planlama | **Ceren** (Tüm Ekip) | Literatür taraması, blok diyagram çizimi ve malzeme seçimi. | 10 Gün | 0 TL | - |
| **WP2** | Mekanik Bileşen Montajı | **Nihad** | Robot şasesi, tekerlek ve motorların fiziksel birleşimi. | 7 Gün | 4.000 TL | WP1 |
| **WP3** | Şut ve Besleme Ünitesi | **Nihad** | Fırlatıcı mekanizma ve top haznesi üretimi/testi. | 12 Gün | 3.000 TL | WP2 |
| **WP4** | Donanım ve Güç Sistemi | **Musab** | Batarya, regülatör ve sensör (Mesafe/Renk) bağlantıları. | 10 Gün | 6.000 TL | WP1 |
| **WP5** | Navigasyon Yazılımı | **Arda** | Zone algılama (30sn kuralı) ve PID sürüş kodları. | 15 Gün | 0 TL | WP4 |
| **WP6** | Şut ve Hizalanma Kodu | **Arda** | Pota tespiti ve fırlatma tetikleme yazılımı. | 12 Gün | 0 TL | WP5 |
| **WP7** | GUI ve Haberleşme | **Ceren** | PyQt5 arayüz tasarımı ve TCP/UDP protokol kurulumu. | 10 Gün | 0 TL | WP4 |
| **WP8** | Entegrasyon ve Test | **Tüm Ekip** | 10 puan denemeleri, kalibrasyon ve hata giderme. | 10 Gün | 1.000 TL | WP3, WP6, WP7 |

---

## 2. Gantt Şeması (Zaman Çizelgesi)

```mermaid
gantt
    title ELE 495 Proje Takvimi (Yaz 2026)
    dateFormat  YYYY-MM-DD
    axisFormat  W%W
    
    section Yönetim & Planlama
    WP1: Planlama (Ceren)        :a1, 2026-05-12, 10d
    1. Gelişme Raporu Teslimi     :milestone, m1, 2026-05-25, 1d

    section Mekanik & Şase
    WP2: Montaj (Nihad)          :b1, after a1, 7d
    WP3: Şut Mekanizması (Nihad) :b2, after b1, 12d

    section Donanım & Güç
    WP4: Elektronik (Musab)      :c1, after a1, 10d

    section Yazılım & Kontrol
    WP5: Navigasyon (Arda)       :d1, after c1, 15d
    WP6: Şut Algoritması (Arda)  :d2, after d1, 12d
    WP7: Arayüz/GUI (Ceren)      :d3, after c1, 10d

    section Entegrasyon
    WP8: Final Testleri (Ekip)   :f1, after d2, 10d
    Final DEMO                   :milestone, m2, 2026-07-09, 1d
```

## 3. Finansal Kaynaklar (Öngörülen Harcama Planı)
*   **Planlanan Toplam Maliyet:** 14.000 TL
*   **Maliyet Kalemleri:**
    *   **WP2 (Mekanik):** 4.000 TL (Şase, 4x Motor, Tekerlek Seti)
    *   **WP3 (Mekanizma):** 3.000 TL (Servo Motorlar, Fırlatma Rayı, Materyaller)
    *   **WP4 (Donanım):** 6.000 TL (Li-Po Bataryalar, Sensörler, Kontrol Kartı, Regülatörler)
    *   **WP8 (Test):** 1.000 TL (Saha Kurulumu, Pinpon Topları, Sarf Malzeme)
    *   **Diğer WP'ler (WP1, WP5, WP6, WP7):** Maliyet = 0 TL (Yazılım ve Planlama odaklı).

---
*Not: Bu WBS, "Sequence and Precedence" kurallarına göre sıralanmış olup, her iş paketinin sorumlusu ve finansal kaynağı belirtilmiştir.*
