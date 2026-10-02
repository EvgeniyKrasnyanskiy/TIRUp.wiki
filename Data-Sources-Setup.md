# 📡 Data Sources & xDrip+ Integration Guide

<div align="center">

[ 🇬🇧 English ](#-english) • [ 🇷🇺 На русском ](#-на-русском)

</div>

---

## 🇬🇧 English

TIRUp is architected with a **100% Offline & Privacy-First** philosophy — telemetry stays strictly on your devices without transmitting sensitive medical data to third-party cloud servers.

### 1. Local Broadcast (TIRUp and Sensor on the Same Device)
Used when **xDrip+**, **Juggluco**, or **GlucoDataHandler** is installed on the same smartphone reading your CGM sensor (Dexcom, Libre, Sibionics, etc.).

#### Step-by-Step xDrip+ Configuration:
1. Open **xDrip+** ➔ go to **Settings**.
2. Navigate to **Inter-app settings**.
3. Enable **Broadcast locally** (`com.eveningoutpost.dexdrip.BgEstimate`).
4. Enable **Broadcast Service API** (transmits Active Insulin `IoB`, Active Carbs `CoB`, and treatments).
5. **Automatic Supplies Lifecycle Tracking**: 
   When logging notes in xDrip+ (e.g. `cannula`, `extend sensor 7`, `restart cannula 3`, `lancet +7`), TIRUp automatically detects the event and resets or extends the respective cycle in the Supplies Tracker.

---

### 2. Direct Wi-Fi / Hotspot LAN Follower (100% Offline)
Allows a caregiver phone to follow the patient phone via local Wi-Fi or mobile Hotspot. **Requires zero internet connectivity!**

#### On Master Phone (Patient):
1. In **xDrip+** ➔ **Settings** ➔ **Inter-app settings**.
2. Enable **Local Web Server** (default port `17580`).
3. Set an `API Secret` if password protection is desired.

#### On Follower Phone (Caregiver):
1. In **TIRUp** ➔ open **Settings** tab.
2. Locate **"📡 Direct xDrip+ Polling (Wi-Fi LAN)"** and toggle it on.
3. Tap **"🔍 Search Master"**:
   * TIRUp conducts a parallel coroutine scan across the subnet (`192.168.x.1–254`) in 1.2 seconds and auto-fills the master IP.
   * If using a mobile Hotspot, enter the gateway IP manually (usually `192.168.43.1`).
4. Enter `API Secret` if configured.
5. The Wi-Fi chip on the Home screen will turn green, indicating active real-time telemetry.

---

### 3. Family BLE Bridge (Zero Wi-Fi, Zero Cellular)
Direct Bluetooth Low Energy transmission every 60 seconds. Ideal for outdoors, travel, or school environments without shared Wi-Fi.

1. **Master (Patient)**: Enable bridge in Settings, select **Broadcaster**, and set a 3-digit **Family PIN** (e.g., `777`).
2. **Follower (Caregiver)**: Enable bridge, select **Observer**, and set the matching **Family PIN** (`777`).
3. **Range**: Standard Legacy 1M spans **10–15m**; Bluetooth 5.0 Long Range (LE Coded PHY) penetrates 2–3 concrete walls up to **30–50m**.

---

### 4. Android Battery Optimization Settings ⚠️
To prevent modern Android skins (MIUI, HyperOS, OneUI, ColorOS) from killing background services:
1. Go to **Android Settings ➔ Apps ➔ TIRUp**.
2. Set Battery Usage to **"Unrestricted"**.
3. Lock TIRUp in the recent apps / task switcher menu.

---

---

## 🇷🇺 На русском

TIRUp спроектирован по принципу **100% Offline & Privacy-First** — данные обрабатываются локально без риска утечки на облачные серверы.

### 1. Локальный Broadcast (TIRUp и сенсор на одном смартфоне)
Используется, если **xDrip+**, **Juggluco** или **GlucoDataHandler** считывает сенсор на том же телефоне.

#### Настройка в xDrip+:
1. Откройте **xDrip+** ➔ **Настройки** ➔ **«Межпрограммная интеграция»**.
2. Включите **«Широковещательный показ данных»** (Broadcast locally).
3. Включите **«API службы трансляции»** (Broadcast Service API) для передачи IoB, CoB и Treatments.
4. **Автоучёт расходников**: при вводе в xDrip+ заметок (`канюля`, `продлить сенсор 7`, `рестарт канюли 3`, `ланцет +7`) TIRUp автоматически обновит таймеры расходников.

---

### 2. Прямой приём по Wi-Fi / Hotspot (LAN Follower, 100% Offline)
Удалённое наблюдение родителя за ребёнком через домашний Wi-Fi или точку доступа Hotspot без интернета.

#### На телефоне Мастера (ребёнок):
1. В **xDrip+** ➔ **Настройки** ➔ **Межпрограммная интеграция** ➔ включите **Локальный веб-сервер** (порт `17580`).
2. Задайте `API Secret` (при необходимости).

#### На телефоне Фоловера (родитель):
1. В **TIRUp** ➔ **Настройки** ➔ активируйте **«📡 Прямой приём от xDrip+ (Wi-Fi LAN)»**.
2. Нажмите **«🔍 Найти мастера»** для автопоиска за 1.2 секунды (или укажите IP вручную, например `192.168.43.1` для точки доступа).
3. Введите `API Secret`. Чип Wi-Fi на главном экране загорится зелёным.

---

### 3. Семейный BLE-мост (без Wi-Fi и сотовой связи)
Связь через Bluetooth Low Energy каждые 60 секунд.
1. На телефоне ребёнка: режим **«Вещатель»** и 3-значный **Family PIN** (например, `777`).
2. На телефоне родителя: режим **«Приёмник»** и тот же **Family PIN** (`777`).
3. Дальность: 10–15 метров (Legacy 1M) и до **30–50 метров сквозь стены** в режиме Long Range (LE Coded PHY).

---

### 4. Оптимизация батареи Android ⚠️
1. В настройках телефона откройте **Приложения ➔ TIRUp ➔ Батарея**.
2. Выберите режим **«Без ограничений»** (Unrestricted).
3. Закрепите TIRUp замочком в списке запущенных приложений.
