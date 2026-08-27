# 🕹️ Совместимость с играми и плагины телеметрии

> 🌐 **Language / Язык:** [[English|Game-Compatibility-and-Plugins]] | **Русский**

**vWheel Hub** спроектирован с двухуровневой архитектурой: универсальный эмулятор игрового контроллера **Universal DirectInput Virtual Controller**, совместимый со всеми гоночными играми на ПК, и высокоскоростные **драйверы телеметрии** для ведущих автосимуляторов.

---

## 🏎️ Универсальный режим совместимости

Поскольку vWheel Hub эмулирует стандартный игровой контроллер Windows DirectInput через **vJoy Device #1**, вы можете играть в **ЛЮБУЮ** гоночную игру, симулятор или авиасимулятор прямо «из коробки» с высокой точностью мыши и клавиатурными педалями — даже без передачи телеметрии:

* **Хардкорные симуляторы:** Assetto Corsa Competizione, Assetto Corsa EVO, Le Mans Ultimate, rFactor 2, iRacing, Assetto Corsa, Automobilista 2, RaceRoom Racing Experience, Live for Speed.
* **Физические песочницы:** BeamNG.drive, City Car Driving.
* **Ралли и бездорожье:** EA Sports WRC, Dirt Rally 2.0, Richard Burns Rally, Dakar Desert Rally.
* **Симкейды и аркады:** Forza Motorsport, Forza Horizon 4 / 5, F1 23 / 24, Wreckfest, Need for Speed, The Crew Motorfest.

---

## 🔍 Матрица автоопределения процессов и телеметрии

Встроенная служба **Game Detection Service** непрерывно сканирует запущенные процессы Windows. При запуске поддерживаемой игры vWheel Hub автоматически активирует соответствующий контекст профиля, загружает индивидуальные кривые руления/педалей и подключается к потокам телеметрии.

| Game Title | Process Name(s) | Detection Mode | Telemetry Transport | Telemetry Capabilities | Recommended Polling Rate | Telemetry Setup Required |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Assetto Corsa Competizione (ACC)** | `AC2-Win64-Shipping.exe`<br/>`AC2.exe`, `ACC.exe`<br/>`AssettoCorsaCompetizione.exe` | ✅ Auto-Detect | Shared Memory (MMF) | **Full Telemetry** (ABS, TC, Slip Audio, SpeedSens, Menu Pause, Auto-Unlock) | 400 Hz | **Zero Setup** (Встроенная Shared Memory) |
| **Assetto Corsa EVO (AC EVO / ACE)** | `AssettoCorsaEVO.exe`<br/>`AssettoCorsaEvo.exe`<br/>`ACE.exe` | ✅ Auto-Detect | Shared Memory (MMF) | **Full Telemetry** (ABS, TC, Slip Audio, SpeedSens, Menu Pause, Auto-Unlock) | 1000 Hz | **Zero Setup** (Встроенная Shared Memory) |
| **Le Mans Ultimate (LMU)** | `Le Mans Ultimate.exe`<br/>`LeMansUltimate.exe` | ✅ Auto-Detect | Shared Memory Plugin | **Full Telemetry** (ABS, TC, Slip Audio, SpeedSens, Menu Pause, Auto-Unlock) | **1000 Hz** (с DirectInput Fix)<br/>200 Hz (устаревший) | 1-Click Telemetry Plugin +<br/>1-Click DirectInput Fix |
| **BeamNG.drive** | `BeamNG.drive.x64.exe`<br/>`BeamNG.drive.exe` | ✅ Auto-Detect | UDP Socket (4445 / 4444) | **Full Telemetry** (ABS, TC, Slip Audio, SpeedSens, Menu Pause, Auto-Unlock) | 200 Hz | 1-Click Lua Mod Installer на Dashboard |
| **rFactor 2** | `rFactor2.exe` | ✅ Auto-Detect | Shared Memory Plugin | **Full Telemetry** (ABS, TC, Slip Audio, SpeedSens, Menu Pause, Auto-Unlock) | 1000 Hz / 200 Hz | 1-Click Telemetry Plugin Installer |
| **iRacing** | `iRacingSim64DX11.exe` | ✅ Auto-Detect | DirectInput Universal | Базовое руление мышью и педали с клавиатуры | 1000 Hz | Назначение осей vJoy в игре |
| **Assetto Corsa (AC1)** | `acs.exe` | ✅ Auto-Detect | DirectInput Universal | Базовое руление мышью и педали с клавиатуры | 1000 Hz | Назначение осей vJoy в игре |
| **Dirt Rally 2.0** | `dirtrally2.exe` | ✅ Auto-Detect | DirectInput Universal | Базовое руление мышью и педали с клавиатуры | 1000 Hz | Назначение осей vJoy в игре |
| **EA Sports WRC** | `WRC.exe` | ✅ Auto-Detect | DirectInput Universal | Базовое руление мышью и педали с клавиатуры | 1000 Hz | Назначение осей vJoy в игре |
| **Richard Burns Rally** | `RichardBurnsRally_SSE.exe` | ✅ Auto-Detect | DirectInput Universal | Базовое руление мышью и педали с клавиатуры | 1000 Hz | Назначение осей vJoy в игре |
| **Universal / Любая игра** | Любой `.exe` | Ручной выбор | DirectInput Universal | Базовое руление мышью и педали с клавиатуры | 50–1000 Hz | Назначение осей vJoy в игре |

---

## 🏎️ Настройка Assetto Corsa Competizione (ACC)

**Assetto Corsa Competizione** обладает нативной интеграцией через разделяемую память Windows (Shared Memory) без необходимости ручной настройки.

### Принцип работы:
* **Транспорт:** Считывает файлы проецируемой памяти .
* **Телеметрические данные:** Передает угловые скорости колес, коэффициент скольжения шин (Slip Ratio), продольную и поперечную скорости ($m/s$), положение руля и педалей, температуры полотна и воздуха, динамический радиус шины ($0.3303\text{ м}$) и сход колес с трассы.
* **Автоматическое определение классов:** Автоматически классифицирует автомобили по категориям: `GT3`, `GT4`, `GT2`, `ST` (Super Trofeo), `CUP` (Porsche Cup), `CHALLENGE` (Ferrari Challenge), `TCX`, `TCR`.
* **Обнаружение меню:** Надежно фиксирует нахождение в пит-лейн, меню сетапа и паузы , блокируя случайное нажатие педалей и освобождая курсор мыши.

> [!TIP]
> **Zero Configuration:** Вам не нужно устанавливать сторонние DLL или редактировать конфиги. Просто запустите ACC, войдите в сессию — vWheel Hub мгновенно подключится к телеметрии!

---

## ⚡ Настройка Assetto Corsa EVO (AC EVO / ACE)

**Assetto Corsa EVO** использует разделяемую память Shared Memory нового поколения.

### Принцип работы:
* **Транспорт:** Считывает Memory-Mapped Files .
* **Телеметрические данные:** Считывает скорости вращения колес, продольные и поперечные перегрузки G, углы увода шин (Slip Angle), давление в тормозной системе, температуры и выезды за пределы полотна.
* **Определение классов:** Распознает категории `Hypercar`, `LMP2`, `GT3`, `GT4`, `GT2`, `ST`, `CUP`, `CHALLENGE`, `TCX`, `TCR`, а также дорожные спорткары `Road`.
* **Настройка:** Включена по умолчанию в AC EVO. Запустите vWheel Hub, начните заезд в AC EVO и наслаждайтесь управлением!

---

## 🏆 Настройка Le Mans Ultimate (LMU) и rFactor 2

Le Mans Ultimate и rFactor 2 используют высокоскоростной интерфейс **rFactor 2 Shared Memory Plugin** для передачи телеметрии сессии и физики болида.

### 1. Автоматическая установка плагина телеметрии (Pro-версия)
1. Откройте vWheel Hub и перейдите на **Dashboard**.
2. В карточке Le Mans Ultimate или rFactor 2 нажмите **«Install Telemetry Plugin»**.
3. vWheel Hub автоматически найдет папку игры через Steam, скопирует `rFactor2SharedMemoryMapPlugin64.dll` в `<GamePath>\Plugins\` и активирует его в `UserData\player\CustomPluginVariables.JSON`:
   ```json
   "rFactor2SharedMemoryMapPlugin64.dll": {
       " Enabled": 1
   }
   ```

### 2. 🚀 Исправление ввода в LMU (Разблокировка частоты опроса 1000 Гц)

```mermaid
flowchart TD
    Issue[LMU High Precision Input Sampler] -->|Опрос vJoy на частоте > 200 Hz| Stutter[Рывки ввода и пропуски кадров]
    Fix[vWheel Hub 1-Click Fix] -->|Устанавливает DirectInput Fallback: true| DirectInput[Стандартный опрос DirectInput]
    DirectInput --> Result[Идеально плавное руление на 1000 Hz без рывков!]
```

* **Проблема:** По умолчанию LMU использует внутренний поток «High Precision Input», который заикается, пропускает пакеты или ступенчато перемещает оси при подаче частых обновлений от виртуального джойстика (vJoy) на частотах свыше 200 Гц.
* **Решение:** На Dashboard в vWheel Hub нажмите **«Apply LMU Input Compatibility Fix»**.
* **Что делает фикс:** Безопасно обновляет файл `<GamePath>\UserData\player\current controls.json`, прописывая параметр:
   ```json
   "DirectInput Fallback": true
   ```
* **Безопасность и откат:** Автоматически создает резервную копию с таймстемпом (`current controls.json.vwh-backup-*.json`), проверяет SHA256 и позволяет вернуть исходное состояние в 1 клик.
* **Результат:** **LMU теперь работает на полной частоте опроса 1000 Гц** с кристально плавным откликом руля и педалей!

---

## 🚗 Телеметрический Lua-мод для BeamNG.drive

vWheel Hub взаимодействует с физическим движком BeamNG.drive через выделенный высокоскоростной Lua-мод.

### 1. Автоматическая установка Lua-мода
1. На Dashboard в vWheel Hub нажмите **«Install BeamNG Telemetry Mod»**.
2. Программа автоматически сформирует и установит пакет мода в директорию BeamNG.drive.
3. Включит поддержку расширенных протоколов в настройках BeamNG.
4. Перезапустите BeamNG.drive после установки.

### 2. Принцип работы
* **Высокоточная телеметрия:** Передает в реальном времени скорость вращения каждого отдельного колеса, состояние шин, параметры сцепления и модель авто для полноценной работы всех телеметрических ассистентов (ABS, TC, адаптивный зацеп).
* **Резервный режим OutGauge:** Поддерживает стандартный протокол скорости OutGauge при неактивном Lua-моде.

---

## 📊 Матрица паузы управления в меню и авто-разблокировки курсора

При нахождении в меню сетапа, боксах или режиме паузы vWheel Hub автоматически нейтрализует педали и освобождает курсор мыши:

| Game | In-Menu Control Neutralization | Auto-Unlock Cursor in Menu | Game-Exit Cursor Unlock |
| :--- | :---: | :---: | :---: |
| **Assetto Corsa Competizione** | ✅ Да (Газ/Тормоз -> 0%, Передачи -> 0) | ✅ Да (Авто-разблокировка и захват) | ✅ Да |
| **Assetto Corsa EVO** | ✅ Да (Газ/Тормоз -> 0%, Передачи -> 0) | ✅ Да (Авто-разблокировка и захват) | ✅ Да |
| **Le Mans Ultimate** | ✅ Да (Газ/Тормоз -> 0%, Передачи -> 0) | ✅ Да (Авто-разблокировка и захват) | ✅ Да |
| **BeamNG.drive** | ✅ Да (Газ/Тормоз -> 0%, Передачи -> 0) | ✅ Да (Авто-разблокировка и захват) | ✅ Да |
| **rFactor 2** | ✅ Да (Газ/Тормоз -> 0%, Передачи -> 0) | ✅ Да (Авто-разблокировка и захват) | ✅ Да |
| **Universal / Неподдерживаемая** | Вручную клавишей Hold-to-Unlock | Вручную клавишей Hold-to-Unlock | ✅ Да |

---

## ⏭️ Следующие шаги

* **[[📡 Телеметрические ассистенты (ABS, Smart TC и адаптивный зацеп)|RU-Telemetry-Helpers]]**
* **[[🎮 Настройка рулевого управления|RU-Steering-Configuration]]**
* **[[⚡ Динамика педалей (Газ и Тормоз)|RU-Pedal-Dynamics]]**
