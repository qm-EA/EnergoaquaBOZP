# BOZP Strážce v5.0 — ENERGOAQUA, a.s.
## Ochrana osamělého pracovníka
**Vytvořil: Pavel Ryboň · ENERGOAQUA, a.s. · Rožnov pod Radhoštěm**

---

## Novinky v5.0

### 🔐 Ochrana nastavení (jméno + heslo)
- Nastavení je chráněno **jménem a heslem správce**
- Výchozí: jméno `admin`, heslo `1234` — **ZMĚŇTE IHNED!**
- Po přihlášení je přístup aktivní **5 minut**, pak automatické zamčení
- Každá změna nastavení je zaznamenána v Logu (záložka "Změny nastavení")
- 3 neúspěšné pokusy = zamčení na 60 sekund

### 🆘 Velké červené SOS tlačítko
- Výrazné tlačítko 210×210dp na hlavní obrazovce
- **Nastavitelná doba přidržení** 1–10 sekund (výchozí 3s)
- Vizuální zpětná vazba při přidržení (scale efekt, červené záření)
- **Aktivace tlačítkem hlasitosti (Vol−):** volitelné v nastavení
  - APK: přímý přístup k `KEYCODE_VOLUME_DOWN` — potlačení změny hlasitosti
  - PWA: zachytí klávesovou událost v prohlížeči

### ⚡ Automatická pauza při nabíjení
- Telefon na nabíječce = pracovník není v terénu
- Připojení nabíječky → hlídání automaticky **pozastaveno**, banner na hlavní obrazovce
- Odpojení nabíječky → hlídání automaticky **obnoveno**
- Přepínač v nastavení: "Pauza hlídání při nabíjení"
- V APK: `BatteryManager.ACTION_AC_CONNECTED` / `ACTION_AC_DISCONNECTED`
- V PWA: `navigator.getBattery()` + `chargingchange` event

### ⚙️ Log změn nastavení
- Každá změna hodnoty je zaznamenána: co, kdy, kdo, stará/nová hodnota
- Hesla a PIN jsou maskována jako `****`
- Viditelné v Log → záložka "Změny nastavení"
- Součástí měsíčního email reportu

---

## Instalace APK

### Požadavky
- Android 8.0+ (API 26)
- Telefon s akcelerometrem (povinné)
- GPS, mobilní síť

### Oprávnění
```
CALL_PHONE    — automatické volání BEZ potvrzení (APK výhoda)
SEND_SMS      — automatické SMS BEZ aplikace zpráv (APK výhoda)
ACCESS_FINE_LOCATION — GPS poloha
FOREGROUND_SERVICE   — běh na pozadí
RECEIVE_BOOT_COMPLETED — start po restartu
POST_NOTIFICATIONS   — notifikace (Android 13+)
WAKE_LOCK            — zamezení uspání displeje
VIBRATE              — vibrace při alarmu
```

### První spuštění
1. Nainstalujte APK (povolte "Instalace z neznámých zdrojů")
2. Udělte všechna oprávnění
3. Jděte do **Nastavení** → přihlaste se (`admin` / `1234`)
4. **ZMĚŇTE HESLO** (tlačítko "Změnit přihlašovací údaje")
5. Vyplňte jméno pracovníka a nouzové kontakty
6. Nastavte EmailJS pro měsíční reporty (volitelné)

---

## Klíčové rozdíly APK vs PWA

| Funkce | APK | PWA |
|--------|-----|-----|
| Automatické volání | ✅ ACTION_CALL, bez dialeru | ⚠️ Otevře dialer |
| Automatické SMS | ✅ SmsManager, bez aplikace | ⚠️ Otevře SMS aplikaci |
| Běh na pozadí | ✅ ForegroundService, START_STICKY | ⚠️ Závislé na prohlížeči |
| Tlačítko Vol− SOS | ✅ Přímý HW přístup | ⚠️ Keyboard events |
| Nabíjení detekce | ✅ BatteryManager receiver | ✅ getBattery() API |
| GPS 24/7 | ✅ LocationManager v service | ⚠️ Vyžaduje otevřenou kartu |
| Start po restartu | ✅ BootReceiver | ❌ Vyžaduje ruční spuštění |

---

## Struktura projektu

```
app/
├── src/main/
│   ├── AndroidManifest.xml
│   ├── java/cz/energoaqua/bozp/
│   │   ├── MainActivity.java       — Hlavní obrazovka + SOS + Volume Key
│   │   ├── MonitoringService.java  — Foreground service (senzory, GPS, eskalace)
│   │   ├── SettingsActivity.java   — Nastavení s PIN ochranou + logováním změn
│   │   ├── AlarmActivity.java      — Fullscreen overlay alarmů
│   │   ├── LogActivity.java        — Log událostí a změn nastavení
│   │   ├── PinDialog.java          — Reusable PIN/heslo dialog
│   │   ├── BozpLogger.java         — Centrální log (main/cfg/battery)
│   │   ├── EmailReporter.java      — Měsíční email report
│   │   └── BootReceiver.java       — Auto-start po restartu
│   └── res/
│       ├── layout/
│       │   ├── activity_main.xml
│       │   ├── activity_settings.xml
│       │   ├── activity_log.xml
│       │   ├── activity_alarm.xml
│       │   ├── dialog_pin.xml
│       │   └── dialog_setpin.xml
│       ├── drawable/
│       │   ├── logo_energoaqua.png
│       │   └── sos_btn_bg.xml
│       └── values/
│           ├── strings.xml
│           ├── colors.xml
│           └── styles.xml
```

---

## EmailJS konfigurace

1. Zaregistrujte se na [emailjs.com](https://emailjs.com) (zdarma 200 emailů/měsíc)
2. Vytvořte Email Service (Gmail/Outlook)
3. Vytvořte šablonu se proměnnými:
   - `{{worker}}` — jméno pracovníka
   - `{{month}}` — měsíc reportu
   - `{{log_text}}` — obsah logu
   - `{{to_email}}` — cílová adresa
4. Zadejte Service ID, Template ID a Public Key do nastavení

---

*BOZP Strážce v5.0 · Vytvořil: Pavel Ryboň · ENERGOAQUA, a.s.*
