# 🕹️ Поддерживаемые игры и плагины

> 🌐 **Language / Язык:** [[English|Game-Compatibility-and-Plugins]] | **Русский**

**vWheel Hub** спроектирован для работы практически со всеми существующими автосимуляторами и гоночными играми на ПК.

---

> 📸 **Место для скриншота:**
> *Строка выбора игры на панели управления с активным тумблером Auto-Detect и распознанным процессом игры.*

---

## 🏎️ Универсальный режим совместимости

Поскольку vWheel Hub эмулирует стандартный игровой контроллер Windows DirectInput (через драйвер vJoy), **вы можете играть в ЛЮБУЮ игру с рулением мышью и клавиатурными педалями**, даже если игра не передает телеметрию:

* **Хардкорные симуляторы:** Assetto Corsa, Le Mans Ultimate, rFactor 2, iRacing, Assetto Corsa Competizione, Automobilista 2, RaceRoom, Live for Speed.
* **Физические песочницы:** BeamNG.drive, City Car Driving.
* **Ралли:** Dirt Rally 2.0, EA Sports WRC, Richard Burns Rally, Dakar Desert Rally.
* **Симкейды и аркады:** Forza Motorsport, Forza Horizon 5, F1 23 / 24, Wreckfest, Need for Speed.

---

## 🔍 Автоопределение запущенных игр и статус телеметрии

Служба **Game Detection Service** периодически сканирует запущенные процессы Windows. При запуске поддерживаемой игры vWheel Hub автоматически активирует профиль этой игры с вашими индивидуальными настройками.

### Список предустановленных процессов и статус телеметрии:

| Игра | Имя процесса | Автоопределение | Поддержка телеметрии |
| :--- | :--- | :---: | :---: |
| **Le Mans Ultimate (LMU)** | `Le Mans Ultimate.exe` | ✅ Поддерживается | ✅ Полная телеметрия |
| **rFactor 2** | `rFactor2.exe` | ✅ Поддерживается | ✅ Полная телеметрия |
| **Assetto Corsa Competizione** | `acc.exe` | ✅ Поддерживается | ❌ Отсутствует |
| **Assetto Corsa** | `acs.exe` | ✅ Поддерживается | ❌ Отсутствует |
| **iRacing** | `iRacingSim64DX11.exe` | ✅ Поддерживается | ❌ Отсутствует |
| **Dirt Rally 2.0** | `dirtrally2.exe` | ✅ Поддерживается | ❌ Отсутствует |
| **EA Sports WRC** | `WRC.exe` | ✅ Поддерживается | ❌ Отсутствует |
| **Richard Burns Rally** | `RichardBurnsRally_SSE.exe`| ✅ Поддерживается | ❌ Отсутствует |

---

## 🔌 Установка плагина телеметрии (LMU и rFactor 2)

Чтобы активировать живую телеметрию для работы **ABS Helper**, **TC Helper**, **Speed-Sensitive Steering** и **Slip Audio** в Le Mans Ultimate и rFactor 2:

### Автоматическая установка в 1 клик (Pro-версия)
В **vWheel Hub Pro** программа автоматически находит папку игры в библиотеках Steam через встроенный `SteamLibraryLocator`. Достаточно нажать кнопку **«Install Telemetry Plugin»** — программа сама скопирует DLL-плагин Shared Memory и обновит файл `CustomPluginVariables.JSON`.

### Ручная установка плагина
1. Перейдите в папку плагинов игры (например, `Steam\steamapps\common\Le Mans Ultimate\Plugins`).
2. Убедитесь в наличии DLL-плагина Shared Memory.
3. В файле `UserData\player\CustomPluginVariables.JSON` проверьте параметр:
   ```json
   "rFactor2SharedMemoryMapPlugin64.dll": {
       "Enabled": 1
   }
   ```
4. Запустите vWheel Hub, запустите игру и выезжайте на трассу. Индикатор телеметрии на дашборде загорится **зеленым цветом**!
