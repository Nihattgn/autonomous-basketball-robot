# BasketBot Otonom Rota Geliştirme Raporu (Hilesiz & Hassas Yönelim)

Bu raporda, sahanın ortasına mukavva koyma hilesine (çizgi takibi/hizalama) ihtiyaç duymadan, mevcut donanım mimarisini (MPU6050 Jiroskop + Çift Renk Sensörü) kullanarak otonom rotayı nasıl en güvenilir ve hassas hale getirebileceğimiz açıklanmıştır.

---

## 💡 Öneri Rota Tasarımı: "Tek Açılı Doğrudan Yönelim"

Mukavva hilesini kaldırmak için önerilen en sade ve kararlı yöntem, **başlangıç noktasından potaya doğru tek bir açı ile dönüp, hedefe dümdüz ilerlemektir.**

Çoklu dönüşler (90° sola dön, ilerle, 90° sağa dön) tekerlek kayması (slip) ve jiroskop entegral hatasını katlayarak artırır. **Tek bir dönüş** yapmak ise hatayı minimuma indirir.

```mermaid
flowchart TD
    Start([Başlangıç - Düz Hizalı]) --> GyroReset[Jiroskop Sıfırla]
    GyroReset --> TurnDirect[1. Potaya Doğru Dön - Örn: Sola 20°]
    TurnDirect --> DriveStraight[2. Düz İlerleme - Gyro Destekli Düz Sürüş]
    DriveStraight --> FindRed[3. Ön Sensör Kırmızı Algılayınca Dur]
    
    subgraph Atış Döngüsü [Sonsuz Atış Döngüsü]
        FindRed --> FireRed[4. Kırmızıda Atış Yap]
        FireRed --> DriveBack[5. Yeşil Algılayana Kadar Düz Geri Git]
        DriveBack --> FireGreen[6. Yeşilde Atış Yap]
        FireGreen --> DriveForward[7. Kırmızı Algılayana Kadar Düz İleri Git]
        DriveForward --> FireRed
    end
```

---

## 🎯 Hassasiyet ve Doğruluk Çözümleri

Jiroskobun sapmasından (drift) ve dönüş hassasiyetinden emin olmak için aşağıdaki 3 yazılımsal önlem uygulanmalıdır:

### 1. Dinamik Açı Kalibrasyonu (Web UI Üzerinden)
Fiziksel zemin sürtünmesi ve pil voltajı değiştikçe dönüş açısı etkilenebilir. Bu yüzden açıyı kodda sabitlemek (`#define TURN_TARGET 90`) yerine **Web Arayüzünden değiştirilebilir ve Flash belleğe (`Preferences`) kaydedilebilir** hale getirmeliyiz. Testler sırasında robot sola/sağa kaçırırsa, bilgisayardan veya telefondan tek tıkla açıyı 1-2 derece kaydırarak ince ayar yapabilirsiniz.

### 2. Jiroskop Destekli Düz Sürüş (Gyro-Assisted Straight Drive)
Robot düz ilerlerken veya geri giderken, motorların güç farkı ya da tekerlek kayması nedeniyle yönü bozulabilir. İlerleme esnasında jiroskobu sürekli okuyarak küçük hız düzeltmeleri (P-Controller) uygulayabiliriz:
*   Robot sola saparsa (`açı < hedef`): Sağ motoru hızlandır, sol motoru yavaşlat.
*   Robot sağa saparsa (`açı > hedef`): Sol motoru hızlandır, sağ motoru yavaşlat.
Bu yöntem robotun cetvel gibi dümdüz gitmesini sağlar.

### 3. Fiziksel Başlangıç Hizalaması
Robot başlangıç kutusuna yerleştirilirken elle arka/yan duvara tam yaslanmalıdır. Böylece jiroskop sıfırlandığı andaki referans açısı her denemede %100 aynı kalır.

---

## 🛠️ Uygulama Kod Değişiklikleri

Bu tasarımı hayata geçirmek için [main.cpp](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/src/main.cpp) ve [state_machine.h](file:///G:/Desktop/ele_495/2026_yaz_bitirme/temp/basketbot-main19haz/basketbot-main/include/state_machine.h) dosyalarında yapılması gereken değişiklikler aşağıdadır:

### 1. Durum Makinesinin Basitleştirilmesi (`state_machine.h`)

Durum makinesindeki gereksiz ara durumlar kaldırılmış ve yön bulma işlemi tek adıma düşürülmüştür. Ayrıca sapma açısını sıfırlamak için jiroskop yöneltmeli düz sürüş entegre edilmiştir.

```cpp
// state_machine.h içindeki RobotState enum'ı şu şekilde basitleştirilmelidir:
enum RobotState {
    STATE_IDLE,

    // Yeni Sadeleştirilmiş Navigasyon
    STATE_NAV_TURN_TO_BASKET,   // Başlangıçtan potaya doğru dönme (örn: -20° veya +20°)
    STATE_NAV_FIND_RED,         // Ön sensör kırmızı görene kadar düz gitme

    // Kırmızı atış döngüsü
    STATE_WAIT_RED_1,
    STATE_FIRE_RED_1,
    STATE_WAIT_RED_2,
    STATE_FIRE_RED_2,

    // Geri -> yeşil
    STATE_FIND_GREEN_BACK,

    // Yeşil atış döngüsü
    STATE_WAIT_GREEN_1,
    STATE_FIRE_GREEN_1,
    STATE_WAIT_GREEN_2,
    STATE_FIRE_GREEN_2,

    // İleri -> kırmızı (döngü)
    STATE_FIND_RED_LOOP,

    STATE_DONE,
    STATE_EMERGENCY_STOP
};
```

Durum makinesi yönelim adımları (`tick()` fonksiyonu içi):
```cpp
// state_machine.h -> tick() içindeki switch-case güncellemesi:
switch (state) {
    case STATE_NAV_TURN_TO_BASKET:
        // turnTargetAngle pozitifse sola, negatifse sağa döner
        _tickTurn(STATE_NAV_FIND_RED, (turnTargetAngle > 0)); 
        break;
        
    case STATE_NAV_FIND_RED:
        // Düz git (jiroskop açısını koruyarak)
        _tickPulseStraight(front, ZONE_2, STATE_WAIT_RED_1, false); 
        break;

    // ... Diğer atış ve döngü durumları aynen kalır ...
}
```

Jiroskop Destekli Düz Sürüş Fonksiyonu (`state_machine.h` private alanına eklenebilir):
```cpp
// Jiroskop geri beslemeli sürüş pulse fonksiyonu
void _tickPulseStraight(TCS3200* sensor, Zone target, RobotState nextState, bool backward) {
    if (_pulsing) {
        if (millis() - _pulseStart >= PULSE_ON_MS) {
            motors->stop();
            _pulsing         = false;
            _pauseAfterPulse = true;
            _pulseStart      = millis();
        }
        return;
    }

    if (_pauseAfterPulse) {
        if (millis() - _pulseStart < 40) return;
        _pauseAfterPulse = false;
    }

    Zone z = sensor->detectZone();
    if (z == target) {
        motors->stop();
        _log(stateName() + String(" - bulundu"));
        _setState(nextState);
        return;
    }

    // Jiroskop ile yön düzeltme hesabı
    // Robotun düz gitmesi gereken açı: turnTargetAngle (dönüş bittiğinde bu açıda olmalı)
    float currentAngle = gyro ? gyro->angle : 0;
    float error = currentAngle - turnTargetAngle; 
    float Kp = 3.5; // Düzeltme hassasiyeti (deneyerek optimize edilebilir)
    int correction = (int)(error * Kp);

    int leftSpd = backward ? (BACK_SPEED + correction) : (PULSE_SPEED - correction);
    int rightSpd = backward ? (BACK_SPEED - correction) : (PULSE_SPEED + correction);

    // Motor hızlarını sınırlar içinde tut
    leftSpd = constrain(leftSpd, 100, 255);
    rightSpd = constrain(rightSpd, 100, 255);

    // Motorları sür
    if (backward) {
        motors->_left(leftSpd, true);   // Ters sürüş yönleri göz önünde bulundurularak
        motors->_right(rightSpd, true);
    } else {
        motors->_left(leftSpd, false);
        motors->_right(rightSpd, false);
    }

    _pulseStart = millis();
    _pulsing    = true;
}
```

---

### 2. Arayüzün ve Açı Ayarlarının Entegrasyonu (`main.cpp`)

Açı değerinin Web UI üzerinden ayarlanabilmesi ve kapatıldığında sıfırlanmaması için ESP32'nin flash hafızasına (`Preferences`) kaydedilmesi gerekir.

*   **`main.cpp` global değişkenlere ekleme:**
    ```cpp
    float g_target_angle = -20.0f; // Varsayılan: sağa 20 derece (sola dönüş için +20.0f)
    ```

*   **`main.cpp` setup / başlatma esnasında hafızadan okuma (`robotTask` içine):**
    ```cpp
    Preferences prefs;
    prefs.begin("basketbot", true);
    g_target_angle = prefs.getFloat("tgt_angle", -20.0f);
    prefs.end();
    sm.turnTargetAngle = g_target_angle; // Durum makinesine aktar
    ```

*   **`main.cpp` komut işleme (`handleCommand` içine):**
    ```cpp
    else if (cmd.startsWith("SET_ANGLE_")) {
        g_target_angle = cmd.substring(10).toFloat();
        sm.turnTargetAngle = g_target_angle;
        
        Preferences prefs;
        prefs.begin("basketbot", false);
        prefs.putFloat("tgt_angle", g_target_angle);
        prefs.end();
        
        Serial.printf("[CONFIG] Hedef aci guncellendi: %.1f\n", g_target_angle);
        broadcast("Hedef Aci: " + String(g_target_angle), score, "Aci kaydedildi");
    }
    ```

*   **`main.cpp` HTML arayüzüne ekleme:**
    HTML içindeki `<div id="mpanel">` veya ayarlar alanına aşağıdaki ayar barı eklenebilir:
    ```html
    <div style="width:100%;max-width:400px;margin-bottom:14px;background:#2a2a28;border-radius:10px;padding:12px;border:.5px solid #3a3a38">
      <div style="font-size:11px;color:#73726c;margin-bottom:10px">Otonom Donus Acisi Ayari</div>
      <div style="display:flex;justify-content:space-between;font-size:11px;color:#73726c;margin-bottom:4px">
        <span>Aci Degeri (Derece)</span><span id="ang_val">-20&#176;</span>
      </div>
      <!-- -90 ile +90 derece arası ayar imkanı -->
      <input type="range" min="-90" max="90" value="-20" id="ang_slider"
        oninput="document.getElementById('ang_val').textContent=this.value+'&#176;';s('SET_ANGLE_'+this.value)">
    </div>
    ```
    Ve `ws.onmessage` script fonksiyonu içine gelen açı bilgisini ekrana basacak bir güncelleme eklenebilir.
