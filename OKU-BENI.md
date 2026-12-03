# Pilot Rutin – Android Studio projesi

## Açma ve çalıştırma
1. Android Studio'yu aç → **Open** → bu klasörü (`PilotRutin-Android`) seç.
2. "Gradle Sync" kendiliğinden başlar (ilk seferde internet gerekir, birkaç dakika sürer).
3. Telefonda **Geliştirici seçenekleri → USB hata ayıklama** açık olsun, USB ile bağla, üstteki ▶ (Run) düğmesine bas.
4. APK dosyası için: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
   Çıktı: `app/build/outputs/apk/debug/app-debug.apk` (telefona atıp kurabilirsin).

## Uygulama içinde yapılacaklar
- Ayarlar → Gemini API anahtarını yaz, şehri seç (ya da "Konumumu kullan").
- Bildirim iznini ver.
- Alarmların kapalıyken de çalması için: Android Ayarlar → Uygulamalar → Pilot Rutin → Pil → **Kısıtlama yok**.
  (Xiaomi/Samsung/Huawei gibi telefonlarda "otomatik başlatma" iznini de aç.)

## Yapı
- `app/src/main/assets/index.html` → tüm arayüz ve mantık (program, takip, analiz, Gemini, hava durumu).
- `AlarmScheduler.kt` → web arayüzünden gelen 10 günlük alarm listesini saklar, sıradaki alarmı `AlarmManager.setAlarmClock` ile kurar.
- `AlarmReceiver.kt` → alarm saatinde bildirim + alarm sesi + titreşim; sonra sıradaki alarmı kurar.
- `BootReceiver.kt` → telefon yeniden açılınca alarmları tekrar kurar.
- `MainActivity.kt` → WebView, izinler, web ↔ Android köprüsü.

Programı değiştirmek için uygulamadaki Program sekmesini kullan; kodu değiştirmeden saat, süre ve alarm düzenlenebilir.
Alarmlar uygulama her açıldığında ve her işaretlemede yenilenir; 10 günden uzun açmazsan alarm listesi biter.
