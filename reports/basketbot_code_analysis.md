# BasketBot Projesi Kod Analizi (19 Haziran Sürümü)

Bu raporda, `G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main` dizinindeki 19 Haziran tarihli kod tabanı ayrıntılı bir şekilde incelenmiş, mimarisi çözümlenmiş, önceki sürümlerle farkları karşılaştırılmış ve tespit edilen kritik hatalar (bug'lar) çözüm önerileriyle birlikte sunulmuştur.

---

## 📂 Dosya Yapısı ve Görevleri

Proje, ESP32-S3 mikrodenetleyicisi üzerinde çalışan bir PlatformIO projesidir ve aşağıdaki dosya mimarisine sahiptir:

*   **[platformio.ini](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/platformio.ini)**: ESP32-S3 DevKit kartı yapılandırması, LEDC PWM frekans/çözünürlük ayarları ve kütüphane bağımlılıkları (Async WebServer, Servo, MPU6050).
*   **[include/config.h](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/include/config.h)**: Robotun GPIO pin haritası, motor/mancınık hız limitleri, dönme ve mesafe tolerans sabitleri.
*   **[include/motor.h](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/include/motor.h)**: L298N motor sürücü entegrasyonu. Diferansiyel sürüş fonksiyonları (`forward`, `backward`, `turnLeft`, `turnRight`) ve hizalama için küçük yön düzeltme (`nudge`) mekanizması.
*   **[include/gyro.h](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/include/gyro.h)**: MPU6050 jiroskop entegrasyonu. Özel I2C pinleri (SDA=11, SCL=12) üzerinden yaw (Z-ekseni) açısı hesabı ve 500 örnekli ilk kalibrasyon.
*   **[include/catapult.h](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/include/catapult.h)**: Çift servo kullanan mancınık mekanizması. Non-blocking (zamanlayıcı tabanlı) atış ve yeniden yükleme (`PHASE_FIRE`, `PHASE_RELOAD`) durum yönetimi.
*   **[include/sensors/tcs3200.h](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/include/sensors/tcs3200.h)**: TCS3200 renk sensörü sürücüsü. Zemin üzerindeki renk zone'larını (Yeşil, Mavi, Kırmızı, Mukavva) RGB uzayında Öklid mesafesiyle (`minDist < 6400`) sınıflandırır ve kalibrasyon verilerini ESP32'nin flash belleğinde (`Preferences`) saklar.
*   **[include/sensors/hcsr04.h](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/include/sensors/hcsr04.h)**: 3'lü HC-SR04 mesafe sensörü yapısı. Medyan filtresi ve sol-sağ sensör farkıyla duvar hizalama hata hesabı (`alignError()`). *(Kullanılmıyor)*
*   **[include/sensors/tcrt5000.h](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/include/sensors/tcrt5000.h)**: 5 kanallı TCRT5000 zemin/kenar algılama sensörü sürücüsü. *(Kullanılmıyor)*
*   **[include/state_machine.h](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/include/state_machine.h)**: Otonom görev kontrolcüsü. Jiroskop ve renk sensörlerini kullanarak robotu hedeflere yönlendirir ve atış döngüsünü yönetir.
*   **[src/main.cpp](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/src/main.cpp)**: FreeRTOS ile çoklu çekirdek (Core 0: WiFi/Web arayüzü, Core 1: Robot kontrolcü ve Sensörler) mimarisinde çalışan ana uygulama.

---

## ⚡ 19 Haziran Sürümü ile Gelen Yenilikler

`robotv1.zip` (veya 6 Haziran sürümü) ile karşılaştırıldığında, 19 Haziran sürümünde yapılan önemli güncellemeler şunlardır:

1.  **Servo Açı Kalibrasyonu**: Arayüze mancınık servoları için hazırlık açısı ayar sürgüsü (`SR` komutu) eklenmiştir. Bu sayede fiziksel olarak servoların başlangıç pozisyonu arayüzden ince ayar yapılabilmektedir.
2.  **Ön ve Yan Renk Sensörü RGB Değerleri**: Arayüzde hem ön hem yan sensörün anlık RGB renk kareleri ve ham değerleri gösterilmeye başlanmıştır.
3.  **Hatalı Sensör Eşleşmesinin Giderilmesi**: Ön renk sensörünün kalibrasyon komutlarında (`FCALIB_`), yan sensörün RGB değerlerinin (`g_rgb_r` vb.) kaydedilmesi hatası düzeltilmiş; artık ön sensörün kendi okuduğu RGB değerleri (`g_frgb_r` vb.) kaydedilmektedir.
4.  **`/basket` Skorbord Entegrasyonu**: Potadaki bir dış sensörden gelebilecek basket sinyalini almak için HTTP `/basket` endpoint'i eklenmiştir.

---

## 🔍 Tespit Edilen Kritik Hatalar ve Çözümleri

### 1. Durum Makinesi Arayüz Skorunun Sürekli Sıfırlanması (Kritik Bug)
**Sorun**:
Durum makinesinde atış yapıldığında `sm.score` güncellenir ve `sm.onScore` callback'i tetiklenir:
```cpp
sm.onScore = [](int sc) { broadcast("Skor: "+String(sc), sc, "Zone tamam"); };
```
Bu lambda arayüze yeni skoru anlık olarak iletir. Ancak **global `score` değişkenini güncellemez**. 
`robotTask` loop'u içerisinde her 300 ms'de bir sensör bilgileriyle birlikte global `score` değişkeni gönderilir:
```cpp
if (millis() - lastSensor > 300) {
    ...
    broadcast("", score); // global score değişkeni gönderiliyor
}
```
Bu durum, otonom modda atış sonrası skor artsa bile, 300 ms sonra arayüzdeki skorun anında eski değerine geri sıçramasına neden olur.

**Çözüm**:
`main.cpp:508` satırındaki lambda fonksiyonunun global `score` değişkenini de güncellemesi sağlanmalıdır:
```diff
-    sm.onScore = [](int sc) { broadcast("Skor: "+String(sc), sc, "Zone tamam"); };
+    sm.onScore = [](int sc) { score = sc; broadcast("Skor: "+String(sc), sc, "Zone tamam"); };
```

---

### 2. Çift Skor Hesaplama Riski (Mantıksal Hata)
**Sorun**:
Projede iki farklı skor artırma mekanizması bir arada bulunmaktadır:
1.  **Basket Sensörü**: `/basket` tetiklendiğinde `handleBasketHit()` çağrılır ve robota göre bulunduğu zone tespit edilip skor doğru puanla artırılır (Yeşil=5, Mavi=3, Kırmızı=2).
2.  **Otomatik Atış Puanı**: `state_machine.h`'taki `_tickFire` fonksiyonu, mancınık her tetiklendiğinde atışın başarılı olup olmadığına bakılmaksızın skoru otomatik artırır:
    ```cpp
    if (state == STATE_FIRE_GREEN_1 || state == STATE_FIRE_GREEN_2) pts = 2;
    if (state == STATE_FIRE_RED_1 || state == STATE_FIRE_RED_2)     pts = 3;
    ```
Eğer fiziksel testlerde potada gerçek bir basket sensörü kullanılacaksa, bu iki mekanizma çakışacak ve her başarılı atışta çift puan (hem atış anında otomatik, hem de top potadan geçerken sensörden) yazılacaktır. Ayrıca kaçan atışlar da durum makinesi yüzünden skora eklenecektir.

**Çözüm**:
Gerçek yarışma senaryosunda durum makinesindeki otomatik puanlama pasif edilmeli ve skor sadece pota sensöründen (`/basket` endpoint'inden) gelen veriye göre güncellenmelidir:
```diff
        if (catapult->isReady()) {
-           int pts = 0;
-           // Kırmızıda mıyız yoksa yeşilde mi?
-           if (state == STATE_FIRE_GREEN_1 || state == STATE_FIRE_GREEN_2) pts = 2;
-           if (state == STATE_FIRE_RED_1 || state == STATE_FIRE_RED_2)     pts = 3;
-           if (pts > 0) {
-               score += pts;
-               if (onScore) onScore(score);
-               _log("Skor: " + String(score));
-           }
            _setState(next);
        }
```

---

### 3. Çelişkili ve Hatalı Skor Dağılımları
**Sorun**:
Kod tabanındaki farklı dosyalarda puanlama sistemleri birbiriyle çelişmektedir:
*   **Pota Endpoint (`main.cpp` - `handleBasketHit()`)**: Yeşil = 5 Puan, Mavi = 3 Puan, Kırmızı = 2 Puan. *(Proje Kriterleri v3'e uygundur)*
*   **Arayüz Kalibrasyon Butonları (`main.cpp` - `HTML`)**: Yeşil (3p), Mavi (2p), Kırmızı (0p).
*   **Renk Sensörü Sınıfı (`tcs3200.h` - `zoneScore()`)**: Yeşil = 3 Puan, Mavi = 2 Puan, Kırmızı = 0 Puan.
*   **Durum Makinesi Otomatik Puanlama (`state_machine.h` - `_tickFire`)**: Yeşil = 2 Puan, Kırmızı = 3 Puan *(Ters eşleşme!)*

**Çözüm**:
Tüm puanlama tanımları en güncel kurallara (Yeşil = 5, Mavi = 3, Kırmızı = 2) göre eşitlenmelidir.
*   **`tcs3200.h`:**
    ```cpp
    int zoneScore(Zone z) {
        switch(z) {
            case ZONE_5: return 5;
            case ZONE_3: return 3;
            case ZONE_2: return 2;
            default:     return 0;
        }
    }
    ```
*   **Arayüz Butonları (`main.cpp` HTML):**
    ```html
    <button onclick="s('CALIB_1')" ...>Yesil (5p)</button>
    <button onclick="s('CALIB_2')" ...>Mavi (3p)</button>
    <button onclick="s('CALIB_3')" ...>Kirmizi (2p)</button>
    ```

---

### 4. Boşta Duran Fiziksel Sensörler (HC-SR04 ve TCRT5000)
**Sorun**:
Projede fiziksel olarak bağlı olan ve başlatılan (`us.begin()`, `lineSensor.begin()`) mesafe ve kenar sensörleri, robotun otonom sürüş algoritmasında (`state_machine.h`) hiç okunmamaktadır.
*   **Güvenlik Riski**: Robot yüksek bir masada çalışıyorsa ve otonom navigasyonda renk okuma veya jiroskop hatasıyla masanın dışına çıkarsa aşağı düşebilir. TCRT5000 kenar sensörleri bunu engelleyebilirdi.
*   **Hizalama Performansı**: Mesafe sensörleri ile duvarlar arasındaki fark ölçülüp (`alignError()`), motorlara `nudge()` düzeltmesi verilerek potaya tam düz bakma özelliği aktif edilebilirdi.

**Çözüm/Öneri**:
Masa sınırlarını korumak için durum makinesine acil stop koruması eklenmelidir:
```cpp
// state_machine.h - tick() fonksiyonunun başına eklenebilir
if (lineSensor.isEdge()) {
    motors->stop();
    _setState(STATE_EMERGENCY_STOP);
    _log("ACIL DURUM: Kenar algilandi!");
    return;
}
```
