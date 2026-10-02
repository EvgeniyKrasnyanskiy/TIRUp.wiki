# 🩸 TIRUp Knowledge Base & Documentation

<div align="center">

[ 🇬🇧 English ](#-english) • [ 🇷🇺 На русском ](#-на-русском)

</div>

---

## 🇬🇧 English

Welcome to the official documentation and knowledge base for **TIRUp (Time-In-Range Up)** — an advanced, privacy-first, 100% offline open-source Android application for Continuous Glucose Monitoring (CGM) analytics, emergency safety alerts, and automated clinical AGP medical reporting.

### 📚 Wiki Navigation

1. **[Data Sources Setup](Data-Sources-Setup)**
   * **Local xDrip+ Broadcast**: Intercept real-time glucose, Active Insulin (IoB), and Active Carbs (CoB) on a single phone.
   * **Direct Wi-Fi LAN Follower (`:17580`)**: Receive telemetry from the master phone via local Wi-Fi or mobile Hotspot completely without internet.
   * **Juggluco & GlucoDataHandler**: Native intent bridge compatibility.
2. **Family BLE Bridge (Bluetooth Low Energy)**
   * Zero-internet, zero-pairing telemetry broadcast between Child and Caregiver.
   * **Family PIN** privacy protection.
   * **Bluetooth 5.0 Long Range (LE Coded PHY)**: Penetrates 2–3 concrete walls up to 30–50 meters.
3. **Safety Alarms & Emergency SOS**
   * **Smart 4-Tier Alarms**: Predictive trend alerts (15 min), confirmed deviations, and prolonged alarms.
   * **Critical Hypo Siren (<3.0 mmol/L)**: 50-second GDH civil-defense siren with lockscreen wakeup.
   * **Caregiver SOS SMS**: Automated GPS dispatch to emergency contacts during unacknowledged severe hypoglycemia.
4. **Android Battery Optimization**
   * How to prevent MIUI/HyperOS (Xiaomi), OneUI (Samsung), and ColorOS from killing background CGM services.
5. **Clinical AGP Metrics Reference**
   * Medical breakdown of 12 clinical metrics (TIR, TING, TBR, TAR, %CV, SD, GRI, GMI) compliant with ATTD and ADA consensus standards.

---

## 🇷🇺 На русском

Добро пожаловать в официальную базу знаний **TIRUp (Time-In-Range Up)** — автономного Android-приложения для непрерывного мониторинга гликемии (CGM), клинического анализа и защиты пациентов с диабетом.

### 📚 Разделы руководства

1. **[Подключение источников данных (Data Sources Setup)](Data-Sources-Setup)**
   * **Локальный Broadcast xDrip+**: приём сахара, активного инсулина (IoB) и углеводов (CoB) на одном телефоне.
   * **Прямой Wi-Fi LAN Follower (`:17580`)**: приём телеметрии через домашний Wi-Fi или точку доступа Hotspot без интернета.
   * **Совместимость с Juggluco и GlucoDataHandler**.
2. **Семейный BLE-мост (Family BLE Bridge)**
   * Прямая передача данных по Bluetooth Low Energy без сопряжения и без сотовой связи.
   * Защита 3-значным **Family PIN**.
   * **Bluetooth 5.0 Long Range (LE Coded PHY)**: связь сквозь 2–3 стены на 30–50 метров.
3. **Система безопасности и тревог**
   * **4 уровня тревог**: предиктивный тренд за 15 минут, подтверждённый выход из диапазона, затяжные и критические сирены.
   * **Критическая сирена ГО (<3.0 ммоль/л)** с пробуждением экрана поверх блокировки.
   * **Экстренный SOS SMS**: автоматическая отправка GPS-координат близким при потере сознания.
4. **Оптимизация работы в фоне на Android**
   * Настройка энергосбережения в MIUI/HyperOS (Xiaomi), OneUI (Samsung) и ColorOS.
5. **Клинический справочник AGP (ATTD / ADA)**
   * Формулы и нормы 12 параметров: TIR, TING, TBR, TAR, %CV, GRI, eA1c/GMI.

---

### 💬 Community & Feedback
* **Telegram Channel:** [@diakia](https://t.me/diakia)
* **GitHub Repository:** [EvgeniyKrasnyanskiy/TIRUp](https://github.com/EvgeniyKrasnyanskiy/TIRUp)
