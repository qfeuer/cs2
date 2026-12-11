# Полное руководство по диагностике и устранению лагов CS2 (Ryzen 9 9950X3D + RTX 5090 + Windows 11)

Документ состоит из двух связанных частей:
1. **Часть 1 (`[D0]`-`[D6]`):** пошаговый сбор состояния системы и локализация причины (какой софт использовать, как тестировать, на какие метрики смотреть).
2. **Часть 2 (`[F-...]`):** точечные исправления со скриптами, командами отката, настройками BIOS, Windows, GPU, сетевой карты, роутера и CS2. Каждый красный флаг в Части 1 ведёт на конкретный код фикса `[F-...]`.

**Базовые правила перед началом:**
- Не меняйте настройки во время снятия первичного замера (Baseline) — сначала соберите все данные.
- После диагностики меняйте **по одному параметру за раз** и перепроверяйте метрики.
- Закройте фоновый мониторинг и RGB-софт перед тестами — особенно **MSI Afterburner** (опрос `GPU Power` / `Power Percent` вызывает микростаттеры на связке Ryzen X3D + NVIDIA даже при выключенном оверлее).
- **Важно для игроков FACEIT:** с 14 октября 2026 года FACEIT Anti-Cheat требует **Windows 11, UEFI, TPM 2.0, Secure Boot, IOMMU (AMD-Vi), SVM и VBS/HVCI (Целостность памяти)**. Если вы играете FACEIT — **не отключайте** эти механизмы безопасности, не используйте `-vulkan` и не используйте RTSS (`-allow_third_party_software`).

---

# ЧАСТЬ 1: ПОЛНЫЙ СБОР ДАННЫХ И ДИАГНОСТИКА

## [D0] Автосбор базового состояния системы (PowerShell, 10 секунд)

**Инструмент:** встроенный Windows PowerShell (Запуск от имени администратора).
**Как использовать:** скопируйте скрипт ниже, запустите в PowerShell (Админ). Он ничего не меняет в системе и сохранит полный отчёт в файл `cs2_diag_report.txt` на Рабочем столе.

```powershell
$ReportPath = "$env:USERPROFILE\Desktop\cs2_diag_report.txt"
Start-Transcript -Path $ReportPath -Force

Write-Host "`n=== 1. WINDOWS BUILD ==="
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion" | Select-Object ProductName, DisplayVersion, CurrentBuild, UBR | Format-List

Write-Host "`n=== 2. CPU CORES & THREADS ==="
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors | Format-List

Write-Host "`n=== 3. GPU & DRIVER & REFRESH ==="
Get-CimInstance Win32_VideoController | Select-Object Name, DriverVersion, CurrentRefreshRate, VideoModeDescription | Format-List
if (Get-Command nvidia-smi -ErrorAction SilentlyContinue) {
    nvidia-smi --query-gpu=name,driver_version,pcie.link.gen.current,pcie.link.gen.max,pcie.link.width.current,pcie.link.width.max --format=csv
}

Write-Host "`n=== 4. VBS / HVCI (MEMORY INTEGRITY) ==="
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard | Select-Object VirtualizationBasedSecurityStatus, SecurityServicesRunning | Format-List

Write-Host "`n=== 5. POWER PLAN, USB SUSPEND & PCIE ASPM ==="
powercfg /getactivescheme
powercfg /q scheme_current 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226
powercfg /q scheme_current 501a4d13-42af-4429-9fd1-a8218c268e20 ee12f906-d277-404b-b6da-e5fa1a576df5

Write-Host "`n=== 6. AMD 3D V-CACHE & NVIDIA SERVICES ==="
Get-Service | Where-Object {$_.Name -match "AMD|3D|NVDisplay|FrameView" -or $_.DisplayName -match "3D V-Cache|NVIDIA"} | Select-Object Name, DisplayName, Status, StartType | Format-Table -AutoSize

Write-Host "`n=== 7. TIMER RESOLUTION & NVTOPPS REGISTRY ==="
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\kernel" -Name GlobalTimerResolutionRequests -ErrorAction SilentlyContinue
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\NVDisplay.ContainerLocalSystem\Parameters\LocalSystem\_nvtopps" -Name DisableLoad -ErrorAction SilentlyContinue

Write-Host "`n=== 8. WIRELESS DISPLAY CAPABILITY & CS2 CFG ==="
Get-WindowsCapability -Online | Where-Object {$_.Name -like "*WirelessDisplay*"} | Select-Object Name, State | Format-Table -AutoSize
Get-ProcessMitigation -Name cs2.exe -ErrorAction SilentlyContinue

Write-Host "`n=== 9. NETWORK ADAPTERS, DISCARDS & RSC ==="
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status, LinkSpeed, DriverVersion | Format-Table -AutoSize
Get-NetAdapterStatistics | Select-Object Name, ReceivedDiscardedPackets, OutboundDiscardedPackets | Format-Table -AutoSize
Get-NetAdapterRsc | Select-Object Name, IPv4Enabled, IPv6Enabled | Format-Table -AutoSize
Get-NetAdapterPowerManagement -Name "Ethernet*" -ErrorAction SilentlyContinue

Write-Host "`n=== 10. EVENT VIEWER ERRORS (LAST 7 DAYS) ==="
Get-WinEvent -FilterHashtable @{LogName='System'; StartTime=(Get-Date).AddDays(-7)} -ErrorAction SilentlyContinue |
    Where-Object {$_.ProviderName -match 'nvlddmkm|WHEA|mtkwecx|WLAN-AutoConfig' -or $_.Id -in 14,153,5002,10002} |
    Select-Object -First 20 TimeCreated, ProviderName, Id, Message | Format-Table -Wrap
Get-WinEvent -FilterHashtable @{LogName='Application'; StartTime=(Get-Date).AddDays(-7)} -ErrorAction SilentlyContinue |
    Where-Object {$_.ProviderName -match 'Perflib|WmiApRpl'} |
    Select-Object -First 10 TimeCreated, ProviderName, Id, Message | Format-Table -Wrap

Write-Host "`n=== 11. PATH MTU TEST (1500 / 1492 / 1480) ==="
ping -n 2 -f -l 1472 1.1.1.1
ping -n 2 -f -l 1464 1.1.1.1
ping -n 2 -f -l 1452 1.1.1.1

Stop-Transcript
Write-Host "`nГотово! Отчёт сохранён: $ReportPath"
```

**На что смотреть в `cs2_diag_report.txt`:**
- `UBR < 9711` (или `DisplayVersion = 24H2` Home/Pro) -> не установлен патч бага статтера мыши Windows 11 -> **`[F-WIN-1]`**.
- `NumberOfCores = 8` / `NumberOfLogicalProcessors = 8` вместо **16 / 32** -> в BIOS включён `X3D Gaming Mode` или отключён `CCD1` -> **`[F-CPU-1]`**.
- `CurrentRefreshRate = 60` (проверьте также в меню Видео CS2) -> слетела герцовка монитора -> выставить максимум в Windows и CS2.
- `VirtualizationBasedSecurityStatus = 2` и `SecurityServicesRunning = {2}` -> VBS/HVCI активны (норма для FACEIT; для чистых серверов Valve см. **`[F-WIN-2]`**).
- `USB selective suspend` или `Link State Power Management (ASPM)` != `0x00000000` -> энергосбережение портов активно -> **`[F-WIN-2]`**.
- Служба `AMD 3D V-Cache Performance Optimizer` не `Running`, либо при нативной парковке активен план `High/Ultimate Performance` -> **`[F-CPU-2]`**.
- `App.WirelessDisplay.Connect` = `Installed` -> известный источник сетевого джиттера в CS2 -> **`[F-WIN-3]`**.
- `ReceivedDiscardedPackets` / `OutboundDiscardedPackets > 0` или `RSC IPv4Enabled = True` -> локальные потери/джиттер сетевой карты -> **`[F-NET-1]`**.
- В Event Viewer есть `nvlddmkm` (ID 14/153) -> **`[F-GPU-1]`**, **`[F-GPU-2]`**; `WHEA` -> **`[F-CPU-3]`**; `Perflib/WmiApRpl` -> **`[F-WIN-3]`** (MSI Center и др.); `mtkwecx` (ID 5002) / `WLAN-AutoConfig` (ID 10002) -> **`[F-NET-1]`**.
- `ping -f -l 1472` выдал `Требуется фрагментация пакета` -> заниженный MTU (PPPoE/VLAN) -> **`[F-NET-2]`**.

---

## [D1] Разделение типа лага: локальный ПК vs ввод мыши vs сеть

**Софт:** встроенная консоль CS2 + оффлайн-тренировка с ботами + карта Workshop **CS2 FPS Benchmark Dust2** (ID: `3240880604`).

**Как использовать:**
1. Включите консоль (`Настройки -> Игра -> Включить консоль разработчика`) и введите команды постоянной телеметрии:

```text
cl_hud_telemetry_frametime_show 2
cl_hud_telemetry_ping_show 2
cl_hud_telemetry_net_misdelivery_show 2
cl_hud_telemetry_net_detailed 2
cl_hud_telemetry_net_quality_graph_show 2
cl_hud_telemetry_serverrecvmargin_graph_show 2
cl_hud_telemetry_net_misdelivery_poor 0.5
```

2. **Бенчмарк Dust2:** прогоните карту `3240880604` **3 раза** подряд, запишите из консоли `Average` FPS и `P1` (1% Low).
3. **Тест «Стрейф vs Поворот мыши» (оффлайн с ботами):**
   - Не прикасаясь к мыши, плавно стрейфьтесь влево-вправо (`A`/`D`). Смотрите на плавность картинки и фреймтайм.
   - Остановитесь и делайте ровные горизонтальные движения мышью.

**На что смотреть:**
- Стрейф идеальный, а поворот мыши дёргается при высоком FPS -> рендер в норме, проблема в стеке ввода Windows 11, поллинге мыши, USB или Zen 5 LCLK -> **`[D4]`**, **`[D5]`**, затем **`[F-WIN-1]`**, **`[F-USB-1]`**, **`[F-CPU-4]`**.
- В оффлайне при стрейфе фреймтайм прыгает **>10-15 мс** или `P1` падает **<200-250 FPS** -> локальная проблема ПК (CPU/GPU/драйвер/ОС) -> **`[D2]`-`[D4]`**.
- В оффлайне всё идеально ровно, проблемы только на серверах -> сетевой стек / роутер / неткод -> **`[D6]`**.

---

## [D2] GPU-конвейер, Flip Mode и баг фоновой записи NVIDIA

### 2A. Intel PresentMon (или CapFrameX)
*(Использует системный ETW без DLL-инжекта — не требует `-allow_third_party_software` и не ломает Trusted Mode.)*

**Как использовать:**
1. Закройте **все** оверлеи (Discord, NVIDIA Overlay, Steam, сам HUD PresentMon — любой оверлей, особенно с DSC, может сам сбрасывать режим вывода).
2. Настройте захват CSV по горячей клавише и запишите **60 секунд** активной игры.

**На что смотреть в CSV:**
- `FrameTime` / `msBetweenPresents`: пики **>10-15 мс**.
- `CPU Busy` vs `GPU Busy` в момент пика: высокий `CPU Busy` (например, 30-75 мс) при низком `GPU Busy` (2-7 мс) = затык CPU, драйвера или ОС, а не нагрузка на видеокарту.
- `PresentMode`:
  - Норма: **`Hardware: Independent Flip`** или **`Hardware Composed: Independent Flip`**.
  - Красный флаг: **`Composed: Flip`** (DWM буферизирует кадры, добавляя 1-2 кадра задержки и рваный темп; частая причина — DSC отключает плоскости MPO или мешает оверлей/второй монитор) -> **`[F-GPU-3]`**.

### 2B. Монитор ресурсов (`resmon`) — проверка бага драйверов NVIDIA 621.14-621.47
*(Не проверяйте по колонке `I/O write bytes` в Диспетчере задач — она смешивает внутренний IPC с реальной записью на диск.)*

**Как использовать:** `Win + R` -> `resmon` -> вкладка **Диск** -> **Действия диска** -> сортировка по **Запись (Б/с)** в простое и сразу после Alt+Tab из CS2.

**На что смотреть:**
- `NVDisplay.Container.exe` постоянно пишет **3-45 МБ/с** в `C:\ProgramData\NVIDIA Corporation\nvtopps\nct\nvlog.nvlgstg` (или `backend.log` на `621.47`; норма на драйвере `621.01` — менее 2 МБ за 5 минут) -> подтверждён баг записи и фризов -> **`[F-GPU-1]`**.

---

## [D3] Аудит 9950X3D, шины памяти/FCLK, AVX-512 и PCIe RTX 5090

**Софт:** AMD Ryzen Master, HWiNFO64 (Sensors-only), GPU-Z, ZenTimings. *(Опционально при разгоне памяти/FCLK: Linpack Extreme, y-cruncher VT3, FurMark.)*

**Как использовать и на что смотреть:**
1. **AMD Ryzen Master (парковка CCD1):** запустите Ryzen Master и откройте CS2. Если используется нативная парковка AMD, ядра **CCD1** должны перейти в **`Sleep`**. Если CS2 нагружает оба CCD -> **`[F-CPU-2]`**.
2. **GPU-Z (под нагрузкой CS2 — нажмите `?` или проверьте в окне игры):**
   - `Bus Interface` должен показывать **`x16`** и **`PCIe 5.0` (32 GT/s)** либо **`PCIe 4.0` (16 GT/s)**.
   - Красный флаг **`x8`**: слот M.2 на материнской плате X870E делит линии с видеокартой -> **`[F-CPU-3]`**.
   - Красный флаг **`Gen 3` (8 GT/s)** после перезагрузки: баг тренировки PCIe 5.0 на AM5 + RTX 5090 -> **`[F-GPU-2]`**.
3. **HWiNFO64 (лог с интервалом 1000 мс во время теста):**
   - `CCD0 Core Clocks` vs `Effective Clocks`: буст >5 ГГц без троттлинга; если `Effective Clocks` заметно ниже `Core Clocks` — идёт clock-stretching от агрессивного Curve Optimizer -> **`[F-CPU-3]`**.
   - `Windows Hardware Errors (WHEA)`: строго **`0`**. Любое значение >0 -> **`[F-CPU-3]`**.
   - `GPU PCIe Errors`: растущий `Recovery Count` в простое — норма (переключение скоростей). Но рост **`NAKs Received`, `Bad TLP`, `Replay`, `CRC` или `PCIe Lane Errors`** в игре = проблемы сигнала Gen 5 / посадки карты -> **`[F-GPU-2]`**.
   - `GPU Core Clock` и `GPU Load`: провалы частоты между раундами или резкие падения нагрузки до 0% в момент фриза -> **`[F-GPU-2]`**.
4. **ZenTimings:** убедитесь, что DDR5-6000 работает в режиме 1:1 (**`UCLK = MCLK`**), а не 2:1, и FCLK не завышен за пределы экземпляра (обычно стабильный потолок 2100-2200 МГц) -> **`[F-CPU-3]`**.
5. **Проверка тихих ошибок FCLK *(только если разгоняли RAM или FCLK >2000 МГц)*:**
   - В Безопасном режиме Windows запустите **Linpack Extreme**. Цель: разброс **<=1.0-1.5 GFLOPs**. Разброс **>2 GFLOPs** = шина Infinity Fabric делает скрытые повторы коррекции ошибок без WHEA -> **`[F-CPU-3]`**.
   - В обычной Windows прогоните **y-cruncher VT3** (70+ итераций) вместе с **FurMark** при контроле `WHEA = 0` в HWiNFO64.
6. **A/B-тест инструкций AVX-512 (патч CS2 от 11 ноября 2026):**
   - После ноябрьского обновления детекции AVX/AVX-512 на Zen 5 X3D зафиксирована просадка ~3.5% FPS. Сравните 3 прогона Dust2 (`3240880604`) с `AVX-512 = Auto` и `Disabled` в BIOS -> **`[F-CPU-3]`**.

---

## [D4] Задержки ядра (DPC/ISR) и системный таймер Windows 11

### 4A. LatencyMon (Запуск от имени администратора)
**Как использовать:** нажмите Start, поводите мышью кругами и прогоните CS2 **5-10 минут** (до 30 минут для редких фризов). Откройте вкладки `Main` и `Drivers` (сортировка по `Highest execution time`).

**На что смотреть (красный флаг: >500-1000 мкс или много `Hard pagefaults`):**
- `nvlddmkm.sys` / `dxgkrnl.sys` -> драйвер NVIDIA (на RTX 50 есть открытая проблема `[5168553]` по DPC), Auto Shader Compilation или PCIe Gen 5 -> **`[F-GPU-1]`**, **`[F-GPU-2]`**.
- `ndis.sys` / `tcpip.sys` -> драйвер LAN/Wi-Fi или фильтры GameFirst / MSI LAN Manager / cFosSpeed -> **`[F-NET-1]`**, **`[F-WIN-3]`**.
- `usbxhci.sys` -> прерывания USB 4K/8K или USB-аудио на чипсете AM5 -> **`[F-USB-1]`**.
- `ACPI.sys` / `storport.sys` -> софт мониторинга/RGB материнской платы или накопитель -> **`[F-WIN-3]`**.
- `Wdf01000.sys` / `ntoskrnl.exe` -> обёртка, скрывающая реальный сторонний драйвер. Чтобы увидеть точный модуль, снимите 20-30 сек трассировку в момент фриза через CMD (Админ) и откройте `C:\dpc_trace.etl` в **Windows Performance Analyzer (WPA)**:

```cmd
wpr -start GeneralProfile -filemode
```

*(Поймайте статтер и остановите запись:)*

```cmd
wpr -stop C:\dpc_trace.etl
```

### 4B. Системный таймер (`powercfg /energy`)
**Как использовать:** при запущенной CS2 выполните в CMD (Админ) `powercfg /energy` (ждать 60 сек) и откройте созданный `energy-report.html`.

**На что смотреть:** если CS2 запрашивает период `5000` или `10000` (0.5-1.0 мс), а `Current Timer Resolution` системы остаётся **`156250`** (15.6 мс) — Windows 11 игнорирует глобальный запрос таймера -> A/B тест **`[F-WIN-2]`**.

---

## [D5] Стабильность поллинга мыши и топология USB/Аудио на AM5

### 5A. MouseTester (десктоп-версия v1.4 / v1.6)
*(Не используйте браузерные сайты проверки герцовки — браузеры склеивают события через `requestAnimationFrame`.)*

**Как использовать:**
1. Выставьте минимум **1600 DPI** (формула насыщения: `пакетов/сек = IPS * DPI`; для 8000 Гц при 1600 DPI нужно 5 IPS, а при 800 DPI уже 10 IPS).
2. Сначала снимите чистую базу на **1000 Гц**, затем (если используете) на **4000/8000 Гц**: плавные свайпы и круги 5-10 сек -> графики `Interval vs Time` и `Frequency vs Time`.

**На что смотреть:**
- **1000 Гц:** точки плотно около **1.0 мс**.
- **8000 Гц:** точки плотно около **0.125 мс** (средняя частота 7600-8000 Гц).
- **Красный флаг:** выбросы **>0.2 мс** на 8K или провалы до 125-500 Гц -> USB IRQ, USB Selective Suspend, помехи 2.4 ГГц от USB 3.0 или динамический сброс LCLK на Zen 5 -> **`[F-USB-1]`**, **`[F-CPU-4]`**.

### 5B. Карта USB-контроллеров и аудио-шины
**Как использовать:** откройте `Диспетчер устройств -> Вид -> Устройства по подключению` (плюс сверьтесь со схемой в мануале платы X870E или в AIDA64).
**На что смотреть:** на AM5 шина между чипсетом (FCH) и процессором — это обычный PCIe **без аппаратного QoS** (в отличие от Intel DMI). Если мышь 4K/8K или USB-аудио (включая встроенные Realtek ALC4080/4082) сидят на чипсетном USB, трафик NVMe/Wi-Fi вызывает DPC-задержки и треск -> **`[F-USB-1]`**.

---

## [D6] Сетевая форензика: почему 50 мс ок, а 80-100 мс как 300 мс

**Почему возникает резкий «обрыв» между 50 и 80-100 мс:**
1. На ~50 мс включённое по умолчанию предсказание киллов (`Kill Ragdolls`) показывает смерть врага локально за ~14 мс. При высоком пинге или потерях Valve автоматически отключает Damage Prediction (точный порог мс не опубликован, порог «плохого пинга» HUD — 100 мс), и задержка визуального килла скачком вырастает до полного цикла «клик -> сервер -> ответ -> кадр» (**~160-287 мс**).
2. `cl_ticktiming print` скрывает из итоговой суммы 1 базовый тик рендер-интерполяции (**15.625 мс**), а каждый ручной тик `cl_net_buffer_ticks` добавляет **31.25 мс** к полному циклу (15.625 мс на отправку + 15.625 мс на приём).
3. При малейшем джиттере на дальнем маршруте CS2 сама раздувает стоячую очередь на сервере (`Server recv margin` растёт с 6-8 до 16-31 мс), а откаты при попадании по вам (теггинг) на 80-100 мс с джиттером отбрасывают модель на 25-49 юнитов. Даже после обновления **AnimGraph 2** (20-21 апреля 2026), которое снизило средний размер пакетов (~33.7% исход / ~9.3% вход), ~89% серверных пакетов всё ещё идут размером 1280-1336 байт — поэтому CS2 мгновенно реагирует на джиттер NIC, буферблоат и фрагментацию MTU.

### 6A. Консоль CS2 (сравнить матч ~50 мс и матч ~80-100 мс)
**Как использовать:** сыграйте матч на ~50 мс и матч на 80-100 мс (лучше всего нагружает сеть 10v10 Casual). Сразу после задержки киллов или телепортации нажмите `Shift+Tab` (запишите код релея SDR) и введите в консоль:

```text
cl_ticktiming print
net_connections_stats
net_print_sdr_ping_times
```

*(Опционально `cl_ticktiming 320` печатает сводку каждые 320 тиков.)*

**На что смотреть (сравнивая 50 мс и 80-100 мс):**
- `FirstInput -> NetSend`: норма **9-15 мс** (выше = локальный затык CPU/FPS -> `[D2]`-`[D4]`).
- `Server recv margin` и `Client recv margin`: норма **6-9 мс**. Красный флаг **16-30+ мс** = авто-очередь из-за джиттера/потерь -> **`[F-NET-1]`**, **`[F-NET-2]`**, **`[F-NET-3]`**.
- `Server sim`: норма **1.5-8 мс** (выше = перегружен сам игровой сервер).
- `Jitter, 1-sec max (ms)` (`P50`/`P95`): норма **1-2 мс**. Красный флаг **>=15-20 мс** (красный потолок графика).
- `Tick messages: Missed` и стрелки HUD:
  - Растёт **стрелка вверх (↑)** = забит ваш аплоад, Wi-Fi или сбрасывает пакеты локальная NIC -> **`[F-NET-1]`**, **`[F-NET-2]`**.
  - Растёт **стрелка вниз (↓)** = проблемы на стороне провайдера, пиринга или релея SDR -> **`[F-NET-2]`**, **`[F-NET-3]`**.
- `net_print_sdr_ping_times` + `Shift+Tab`: проверьте, не гонит ли SDR трафик через далёкий транзитный город -> **`[F-NET-3]`**.
- Сразу после матча повторите в PowerShell проверку сбросов буфера NIC: `Get-NetAdapterStatistics -Name "Ethernet*" | Select-Object Name, ReceivedDiscardedPackets, OutboundDiscardedPackets`. Рост счётчиков -> **`[F-NET-1]`**.

### 6B. Waveform Bufferbloat Test (строго по кабелю Ethernet)
**Как использовать:** откройте тест Waveform Bufferbloat — прогоните 1 раз с отключёнными остальными устройствами дома и 1 раз при обычной домашней нагрузке.
**На что смотреть:** цель — **Grade A / A+**, `Active Download/Upload Jitter` **<=15 мс**. Оценка ниже A или скачки >15 мс -> **`[F-NET-2]`**. Если оценка A+, а потери в CS2 остались -> проблема у провайдера (**`[F-NET-3]`**).

### 6C. Изоляция Hop 1 (дом) vs Hop 2-3+ (провайдер)
**Софт:** **WinMTR** или **PingPlotter** + встроенный `ping`.
**Как использовать:** узнайте свой шлюз через `ipconfig` и запустите параллельно во время матча:

```cmd
ping -t <IP_вашего_шлюза>
ping -t 1.1.1.1
```

Для комьюнити-серверов дополнительно снимите маршрут:

```cmd
tracert /d <IP_сервера>
pathping /n <IP_сервера>
```

**На что смотреть:**
- Скачки >1-2 мс или потери на **Hop 1 (ваш роутер)** -> кабель, порт, драйвер NIC или «игровой QoS» роутера -> **`[F-NET-1]`**, **`[F-NET-2]`**.
- Hop 1 идеально ровный (0% потерь), джиттер/потери начинаются с **Hop 2-3+ и тянутся до конечного узла** -> проблема линии или пиринга провайдера -> **`[F-NET-3]`**. *(Потери только на одном промежуточном узле, которые исчезают на следующих хопах, — нормальное ограничение ICMP-ответов, игнорируйте.)*

---

# ЧАСТЬ 2: ИНТЕГРИРОВАННЫЕ ИСПРАВЛЕНИЯ, СКРИПТЫ И НАСТРОЙКИ

Применяйте только те блоки `[F-...]`, на которые указала диагностика в Части 1.

## [F-WIN-1] Патчи Windows 11 от бага статтера мыши

1. Если `winver` показал сборку ниже `.9711` (октябрьский `KB5127648`), установите через **Центр обновления Windows** накопительный патч **`KB5132061`** (ноябрь 2026, сборки `.9974`) или **`KB5135566`** (декабрь 2026, сборки `.10248`).
2. Если вы на **Windows 11 24H2 Home/Pro** (`26100.xxxx`), `KB5127648` был последним патчем для этой ветки — примите обновление до **25H2** или **26H2**.
3. *Примечание:* на `KB5135566` встречались сообщения о сбросе PIN/биометрии Windows Hello; если используете Windows Hello, `KB5132061` (`.9974`) уже содержит все исправления мыши без этой проблемы.

---

## [F-WIN-2] Скрипт системной гигиены Windows 11 (USB/PCIe питание, CFG для CS2, таймер)

Запустите в **PowerShell от имени администратора** (укажите свой реальный путь к `cs2.exe`):

```powershell
# 1. Отключить USB Selective Suspend в текущем плане питания (AC и DC)
powercfg /setacvalueindex scheme_current 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0
powercfg /setdcvalueindex scheme_current 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0

# 2. Отключить PCIe Link State Power Management (ASPM) в текущем плане питания
powercfg /setacvalueindex scheme_current 501a4d13-42af-4429-9fd1-a8218c268e20 ee12f906-d277-404b-b6da-e5fa1a576df5 0
powercfg /setdcvalueindex scheme_current 501a4d13-42af-4429-9fd1-a8218c268e20 ee12f906-d277-404b-b6da-e5fa1a576df5 0

# Применить активный план (ВАЖНО: повторить при смене плана питания!)
powercfg /setactive scheme_current

# 3. Отключить Control Flow Guard (CFG) точечно ТОЛЬКО для cs2.exe (безопасно для VAC/FACEIT)
$Cs2Path = "C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\game\bin\win64\cs2.exe"
if (Test-Path $Cs2Path) {
    Set-ProcessMitigation -Name $Cs2Path -Disable CFG
    Get-ProcessMitigation -Name $Cs2Path
} else {
    Write-Warning "Не найден cs2.exe по пути $Cs2Path — укажите свой путь и выполните Set-ProcessMitigation вручную."
}
```

**Опциональный A/B-тест глобального таймера (только если `[D4B]` показал `156250` в `powercfg /energy`):**
*(Увеличивает энергопотребление в простое на 10-25% при запущенных играх/браузерах; для стационарного ПК некритично. Требуется перезагрузка.)*

```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\kernel" /v GlobalTimerResolutionRequests /t REG_DWORD /d 1 /f
```

*Откат таймера:*
```cmd
reg delete "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\kernel" /v GlobalTimerResolutionRequests /f
```

**Ручные настройки Windows (GUI):**
- **Быстрый запуск (Fast Startup):** `Панель управления -> Электропитание -> Действия кнопок питания -> Изменение параметров, которые сейчас недоступны` -> **снять галочку** «Включить быстрый запуск» (чтобы старые состояния PCIe/NIC/GPU не переносились между включениями).
- **Auto HDR:** `Параметры -> Система -> Дисплей -> HDR` -> **Выкл** для Auto HDR.
- **Исключения Defender:** `Безопасность Windows -> Защита от вирусов и угроз -> Управление настройками -> Исключения` -> добавить папку `...\steamapps\common\Counter-Strike Global Offensive`.
- **Оптимизации для оконных игр и HAGS:** `Параметры -> Система -> Дисплей -> Графика` -> проверять в A/B-тесте по одному (HAGS оставьте **Вкл**, если используете DLSS Frame Generation в других играх).
- **VBS / Целостность памяти (HVCI):** если играете **FACEIT** — оставить **Вкл**. Если играете только официальные серверы Valve — можно протестировать отключение (`Безопасность Windows -> Безопасность устройства -> Изоляция ядра -> Целостность памяти = Выкл` + перезагрузка) и замерить `P1` на Dust2.

---

## [F-WIN-3] Зачистка фонового софта, мониторинга, оверлеев и Wireless Display

1. **Удалите на время отладки (или навсегда):** MSI Center (ломает `Perflib/WmiApRpl` и режет 1% Low на 9950X3D + 5090), ASUS Armoury Crate, Gigabyte GCC, Lian Li L-Connect, Corsair iCUE, MSI LAN Manager, ASUS GameFirst, Killer / cFosSpeed, виртуальные дисплеи Meta / Virtual Desktop.
2. **MSI Afterburner:** в настройках -> вкладка **Мониторинг** -> снимите галочки (не только с OSD, а полностью с самого графика!) у **`Power`** и **`Power percent`**, либо закрывайте Afterburner перед CS2.
3. **Оверлеи и GPU-ускорение:**
   - **Discord:** выключить внутриигровой оверлей + выключить аппаратное ускорение (`Внешний вид`); при заходе в голосовой канал проверьте в Диспетчере задач, не поднял ли Discord приоритет `discord.exe` на «Высокий» (верните «Обычный»).
   - **Steam:** `Настройки -> Интерфейс` -> отключить «Аппаратное ускорение рендеринга в веб-просмотре»; отключить запись игр Steam и Windows Game DVR.
   - **Браузеры:** отключить аппаратное ускорение или закрывать во время игры.
4. **Удаление `Wireless Display`** *(если `[D0]` показал `Installed`, в PowerShell от Админа + перезагрузка)*:

```powershell
Remove-WindowsCapability -Online -Name "App.WirelessDisplay.Connect~~~~0.0.1.0"
```

---

## [F-CPU-1] & [F-CPU-2] Планировщик Ryzen 9 9950X3D (выбрать СТРОГО ОДИН путь)

**Если `[D0]` показал 8 ядер / 8 потоков (`[F-CPU-1]`):**
- В BIOS переведите `X3D Gaming Mode` / `X3D Turbo Mode` -> **`Disabled`** и **вручную проверьте `CCD1 Core Control` -> `Auto`** (на части плат MSI этот параметр не возвращается в `Auto` сам). После перезагрузки в Диспетчере задач должно быть **16 ядер / 32 логических процессора**.

**Выберите либо Путь А, либо Путь Б (`[F-CPU-2]`). Никогда не смешивайте их!**

### Путь А: Нативная парковка AMD (рекомендуемая база)
1. Удалите Process Lasso / CPU Set Setter, чтобы не было конфликта с драйвером AMD.
2. Скачайте с официального сайта AMD (не через GCC/Windows Update) и установите **AMD Chipset Driver `8.11.26.148`** (вышел 3 декабря 2026; включает `3D V-Cache Performance Optimizer 1.0.0.12`). *(Избегайте `8.02.18.557` и `8.09.28.1124`; если на `8.11` есть странности — откатитесь на `7.11.26.2142` или `7.06.02.123`.)*
3. В `services.msc` убедитесь, что служба **`AMD 3D V-Cache Performance Optimizer Service`** в статусе **`Выполняется`** (Тип запуска: Автоматически).
4. В BIOS: `CPPC Dynamic Preferred Cores` = **`Driver`** (не `Auto`).
5. В Windows:
   - `Панель управления -> Электропитание` -> строго **Сбалансированный (Balanced)** (на High/Ultimate парковка НЕ работает!).
   - `Параметры -> Игры -> Игровой режим` -> **Вкл**.
   - **Xbox Game Bar** установлен и обновлён. Если в Ryzen Master при запущенной CS2 ядра CCD1 не уснули — нажмите `Win + G` в игре -> Настройки -> отметьте **«Запомнить как игру»**.

### Путь Б: Ручное закрепление через Process Lasso (если на фоне стрим/Discord/OBS или CCD1 не паркуется)
1. Отключите **Xbox Game Bar**, чтобы автоматическая парковка не пыталась усыпить CCD1 с фоновыми программами.
2. Переведите план питания Windows на **Высокая / Максимальная производительность** (или Process Lasso Performance Mode), чтобы все 16 ядер были активны.
3. В Process Lasso:
   - Для `cs2.exe`: ПКМ -> **CPU Sets -> Always -> `CCD0: cache` (CPU 0-15)**. *(Если античит блокирует прямое изменение `cs2.exe`, назначьте правило на родительский `steam.exe` — CS2 унаследует его автоматически.)*
   - Для фоновых приложений (Discord, OBS, браузеры, Steam WebHelper): **CPU Sets / Affinity -> Always -> `CCD1: freq` (CPU 16-31)**.
   - Опциональный A/B тест: уберите `CPU 0` и `CPU 1` (Core 0) из набора `cs2.exe`, чтобы развести главный поток игры и системные прерывания IRQ. **SMT в BIOS оставьте включённым.**

---

## [F-CPU-3] & [F-CPU-4] Таблица настроек BIOS AM5 (X870 / X870E)

Обновите BIOS до актуального стабильного AGESA (после апреля 2026), сбросьте на Optimized Defaults и сверьте параметры:

| Параметр BIOS | Значение для 9950X3D + CS2 | Зачем |
| --- | --- | --- |
| `X3D Gaming / Turbo Mode` | **Disabled** (`CCD1 Core Control = Auto`) | Не режет 9950X3D вдвое и сохраняет SMT |
| `Global C-State Control` | **Enabled** (явно, не `Auto`) | Устраняет ритмичные микростаттеры X3D и даёт PBO запас мощности для буста |
| `DF (Data Fabric) C-States` | **Disabled** | Убирает задержки выхода Infinity Fabric из сна |
| `PCIe ASPM` (`Native`, `CPU PCIe`) & `Spread Spectrum` | **Disabled** | Исключает DPC/Watchdog-паузы PCIe и держит BCLK ровно 100.000 МГц |
| `AVX-512 Support` (`AMD CBS -> CPU Common`) | **A/B тест: Disabled** | Проверяет обход просадки FPS патча CS2 от 11 ноя 2026 (верните `Auto`, если прироста нет или нужен софт с AVX-512) |
| Память (`EXPO`, `UCLK`, `FCLK`) | **2 планки DDR5-6000, `UCLK=MCLK` (1:1), `FCLK 2000`** | Убирает тихие повторы коррекции ошибок шины и WHEA (при разгоне FCLK/RAM обязательно проходить Linpack <1.5 GFLOPs) |
| `Curve Optimizer (PBO)` | **0 (сток) на время диагностики** | Агрессивный андервольт (-30) часто роняет 1% Low из-за clock-stretching; снижайте шаг за шагом (-10/-15) с замером P1 |
| Слот M.2 (если GPU-Z показал `x8`) | **SSD в `M.2_1` (CPU) + чипсетные `M.2_4`/`M.2_5`** | Освобождает `M.2_2`/`M.2_3`, которые на многих X870E делят линии с `PCIEX16` |
| `[F-CPU-4]` `Integrated Graphics (iGPU)` | **A/B тест: Disabled vs Forced** | На части систем Zen 5 отключение iGPU позволяет SMU сбрасывать LCLK до 150-400 МГц и рвать USB-мышь; режим `Forced` фиксирует LCLK около 1800 МГц без ручного разгона напряжений |
| `fTPM`, `Secure Boot`, `SVM`, `IOMMU` | **Enabled** | Обязательно для FACEIT; старый баг статтеров fTPM исправлен в свежих AGESA |

---

## [F-GPU-1], [F-GPU-2], [F-GPU-3] RTX 5090: драйвер, PCIe, Reflex и Flip Mode

### [F-GPU-1] Устранение бага записи SSD (621.14-621.47) и DPC-спайков
- **Вариант 1 (надёжнее всего):** загрузитесь в Безопасный режим, удалите драйвер через **DDU**, установите **`621.01 WHQL`** (или **`617.42 WHQL`**). При установке через **NVCleanstall** уберите **NVIDIA App Overlay/Highlights** и **NVIDIA Virtual Audio (WDM)**. В `services.msc` отключите **`NVIDIA FrameView SDK Service`**. Если в настройках драйвера включена **Auto Shader Compilation (ASC)** — отключите на время теста (даёт DPC-спайки на драйверах `595.97+`).
- **Вариант 2 (остаться на свежем `621.x` и отключить проблемный модуль `_nvtopps.dll` — PowerShell от Админа):**

```powershell
New-Item 'HKLM:\SYSTEM\CurrentControlSet\Services\NVDisplay.ContainerLocalSystem\Parameters\LocalSystem\_nvtopps' -Force | New-ItemProperty -Name DisableLoad -PropertyType DWord -Value 1 -Force
Restart-Service NVDisplay.ContainerLocalSystem
```

*Откат после выхода исправленного драйвера NVIDIA:*
```powershell
Remove-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\NVDisplay.ContainerLocalSystem\Parameters\LocalSystem\_nvtopps' -Name DisableLoad
Restart-Service NVDisplay.ContainerLocalSystem
```

### [F-GPU-2] Питание, даунклокинг и стабильность PCIe 5.0
- **NVCP (профиль `cs2.exe`):**
  - `Режим управления электропитанием` -> **`Предпочтителен режим максимальной производительности`** (убирает сброс частот RTX 5090 при низкой нагрузке в CS2).
  - `Размер кэша шейдеров` -> **`По умолчанию для драйвера`** (текущий дефолт NVIDIA — **16 ГБ**) либо **`Неограниченно`**.
- **При ошибках `NAKs`/`Bad TLP`, `nvlddmkm` 14/153 или падении в `Gen 3`:**
  1. В BIOS переведите слот GPU из `Auto`/`Gen 5` в **`PCIe Gen 4`** (потерь FPS в CS2 практически нет, нестабильность сигнала Gen 5 и райзеров исчезает).
  2. Проверьте обновление **VBIOS** вашей RTX 5090 на сайте вендора.
  3. Выключите ПК, полностью переткните видеокарту в слоте и кабель **12V-2x6** с **обоих концов** (GPU и БП) до щелчка, без изгиба первые 35-40 мм от разъёма, поставьте подпорку от провисания.

### [F-GPU-3] API, лимит кадров, Reflex и вывод без DWM (Independent Flip)
1. **API:** строго **DirectX 11** (убрать `-vulkan` — DX11 быстрее на 94-128 avg FPS и совместим с FACEIT).
2. **Внутренний лимитер CS2:** строго **`fps_max 0`** (любой кап через `fps_max` ломает фреймпейсинг).
3. **Выберите один из двух чистых профилей (сравните в A/B тесте):**
   - **Профиль 1 — Минимальный инпут-лаг (без VRR):** `G-Sync = Выкл`, `V-Sync = Выкл` везде, `fps_max 0`. Сравните в 5 раундах DM: `Reflex = Вкл / Вкл+Ускорение` против параметра запуска **`-noreflex`** + `NVCP Режим низкой задержки = Вкл` (не Ультра; опционально кап в NVCP на ~90% от вашего минимального FPS в замесах).
   - **Профиль 2 — Максимальная плавность VRR (G-Sync):** в NVCP `G-Sync = Вкл` + `V-Sync = Вкл`, в игре `V-Sync = Выкл`, `fps_max 0`, `Reflex = Вкл`. На RTX 50-й серии Reflex автоматически ограничивает FPS по формуле `Hz - (Hz^2 / 4096)`. Если авто-кап Reflex вызывает рваный фреймтайм или роняет FPS ниже нормы (например, до 280-300 на 360 Гц), добавьте `-noreflex` и поставьте ручной **NVCP Max Frame Rate** по таблице:

| Герцовка монитора | Окно кадра | Авто-кап Reflex RTX 50 (`Hz - Hz^2/4096`) | Ручной кап NVCP (-5% ... -3 FPS) |
| --- | --- | --- | --- |
| 144 Гц | 6.94 мс | 139 FPS | 136-141 FPS |
| 165 Гц | 6.06 мс | 158 FPS | 156-162 FPS |
| 240 Гц | 4.17 мс | 226 FPS | 228-237 FPS |
| 360 Гц | 2.78 мс | 328 FPS | 342-357 FPS |
| 480 Гц | 2.08 мс | 424 FPS | 456-477 FPS |
| 540 Гц | 1.85 мс | 469 FPS | 513-537 FPS |
| 600 Гц | 1.67 мс | 512 FPS | 570-597 FPS |

4. **Если PresentMon показал `Composed: Flip`:**
   - Закройте все оверлеи и проверьте с **физически отключённым вторым монитором**.
   - Если монитор поддерживает **DisplayPort 2.1 UHBR20** (80 Гбит/с, например FO32U2P / MPG 322URX): включите DP 2.1 в OSD монитора, выключите **DSC** и используйте сертифицированный кабель DP80 (обычно `<=1.2 м`), чтобы RTX 5090 отдавала сигнал без сжатия и возвращала плоскости MPO для `Hardware: Independent Flip`.

---

## [F-USB-1] Периферия 4K/8K, USB-порты и аудио-шина AM5

1. **Мышь:** переткните в задний **CPU-direct USB-порт** (не через корпус и не через хаб). Начните с **1000 Гц**; для **4K/8K** держите **>=1600 DPI**. Беспроводной 2.4 ГГц ресивер уберите подальше от портов **USB 3.0** и роутера (выведите пассивным USB 2.0 удлинителем на 20-30 см к коврику).
2. **Клавиатура (Hall-Effect):** отключите **SOCD / Snap Tap** (иначе кики на серверах Valve за автоматизацию ввода); при просадках FPS или ложных киках снизьте поллинг с 8000 Гц до **1000 Гц**.
3. **Энергосбережение хабов:** в `Диспетчере устройств -> Контроллеры USB` откройте каждый `USB Root Hub` и `Generic USB Hub` -> вкладка `Управление электропитанием` -> **снять галочку** «Разрешить отключение этого устройства для экономии энергии».
4. **Аудио на AM5 (Realtek ALC4080/4082 и внешние ЦАП):**
   - Отключите в Windows все **Улучшения звука (Audio Enhancements)** и **Пространственный звук (Spatial Audio)**, выставьте 48 кГц.
   - Внешний USB-ЦАП или USB-гарнитуру подключите строго в **CPU-direct USB-порт** (в обход чипсета AM5 без QoS).
   - При треске или задержке 30-40 мс на встроенном ALC4080/4082 — удалите пакет Realtek USB Audio и протестируйте встроенный стандартный драйвер **Windows 11 USB Audio**.

---

## [F-NET-1] Сетевая карта (Realtek RTL8125/8126, Intel I226-V, MediaTek MT7927)

1. **Драйвер:**
   - Для **Realtek 2.5GbE / 5GbE** скачайте с официального сайта Realtek именно пакет **`Win11 Auto Installation Program (NetAdapterCx) - Not Support Power Saving`** (убирает агрессивное энергосбережение Windows).
   - Для **Intel I226-V** — официальный драйвер с сайта Intel.
   - Если на плате X870E есть второй порт LAN (например 2.5G + 5G) — при проблемах переключитесь на второй контроллер.
2. **PowerShell-скрипт (от Администратора):** отключает Receive Segment Coalescing (RSC), который склеивает входящие пакеты и добавляет джиттер:

```powershell
# Отключить RSC на Ethernet-адаптере (проверьте точное имя адаптера из отчёта [D0])
Disable-NetAdapterRsc -Name "Ethernet*"
Get-NetAdapterRsc -Name "Ethernet*"
```

3. **Настройки адаптера (`Диспетчер устройств -> Сетевые адаптеры -> Ethernet -> Свойства`):**

| Вкладка и параметр | Рекомендуемое значение | Зачем |
| --- | --- | --- |
| `Управление электропитанием` -> Разрешить отключение | **Снять галочку** | Исключает засыпание порта во время матча |
| `EEE`, `Advanced EEE`, `Green Ethernet`, `Power Saving Mode` | **Disabled** | Убирает провалы и дропы UDP на Realtek 8125/8126 и Intel I226-V |
| `Max EEE Speed` *(только Realtek)* | **Максимум (напр. 5 Gbps)** | Не даёт чипу Realtek сбрасывать внутренний тактовый домен |
| `Interrupt Moderation` / `Moderation Rate` | **Disabled** *(или `Low` на Intel)* | Отключает пакетную буферизацию прерываний |
| `Flow Control`, `ARP/NS Offload`, `WOL`, `Jumbo Packet` | **Disabled** | Убирает проблемные пути микрокода NIC |
| `Large Send Offload v2 (IPv4/IPv6)` | **Тест Disabled при джиттере** | Переносит сегментацию на CPU, если NIC захлёбывается на UDP |
| `Receive Side Scaling (RSS)` | **Enabled** | Распределяет сетевую нагрузку по ядрам CPU |
| `Receive Buffers` / `Transmit Buffers` | **2048** *(или 512-2048)* | Предотвращает переполнение буфера (`DiscardedPackets`) |
| `Speed & Duplex` | **Auto Negotiation** | Чистый линк 1.0/2.5/5 Gbps без ошибок дуплекса |

4. **Wi-Fi 7 MediaTek MT7927 (частый виновник на X870E):**
   - Если играете по кабелю — **отключите Wi-Fi адаптер** в Диспетчере устройств или BIOS (убирает фоновые ошибки `mtkwecx` Event 5002 и DPC-спайки).
   - Если играете строго по Wi-Fi — в свойствах MT7927 переведите `802.11be/ax/ac` на **`802.11ax` (Wi-Fi 6)**, выключите `Power Saving` адаптера и обязательно выполните **`[F-WIN-2]`** (отключение `PCIe ASPM`).

---

## [F-NET-2] Роутер: буферблоат, «игровые QoS» и MTU (PPPoE)

1. **Физика:** подключайте ПК только кабелем **Cat5e/Cat6/Cat6a** напрямую в роутер. При потерях на Hop 1 смените кабель и порт LAN; сделайте полную перезагрузку: выключите модем и роутер из розетки на 30 сек -> включите модем и дождитесь линка -> включите роутер.
2. **Ловушка «игровых» роутеров (сделайте ПЕРВЫМ):** если у вас роутер ASUS/TP-Link/Netgear с включёнными **Gaming QoS / Game Boost / DPI / Traffic Analyzer / AI Security** — **ВЫКЛЮЧИТЕ** их (обычный **NAT-файрвол НЕ отключайте!**). Проверка каждого пакета перегружает CPU роутера и сама создаёт джиттер в CS2 даже на гигабитной оптике. Перепроверьте Waveform и CS2.
3. **Если Waveform показал оценку ниже A и пинг скачет под домашней нагрузкой:** включите честный **SQM (`CAKE` или `fq_codel`)** (на OpenWrt или роутерах с поддержкой SQM/Adaptive QoS) и вручную задайте лимиты Download и Upload на уровне **85-90% от вашей реальной замеренной скорости**. Это удержит очередь на стороне роутера и уберёт скачки пинга, когда дома смотрят видео или качают файлы.
4. **Если `[D0]` показал фрагментацию на `ping -f -l 1472` (PPPoE / VLAN / CGNAT):**
   - В WAN-настройках роутера выставите **оба параметра `MTU` и `MRU`** по рабочему порогу из теста (`1464` + 28 = **`1492`** для обычного PPPoE; `1452` + 28 = **`1480`** при дополнительном туннеле/VLAN). Это предотвратит фрагментацию и потерю 1280-1336-байтных UDP-пакетов CS2.

---

## [F-NET-3] Чистый конфиг CS2 и маршрутизация (SDR / пиринг провайдера)

1. **Параметры запуска Steam** (оставить минимальными):

```text
-nojoy -console +fps_max 0
```

*(Добавляйте `-noreflex` только при A/B-тесте профиля без Reflex из `[F-GPU-3]`.)*

2. **Сетевые настройки в консоли / `autoexec.cfg`:**

```text
rate 786432
cl_net_buffer_ticks 0
mm_dedicated_search_maxping 60
net_client_steamdatagram_enable_override 0
cl_predict_body_shot_fx 0
cl_predict_head_shot_fx 0
cl_predict_kill_ragdolls 0
```

- `rate 786432` = «Без ограничений» (снижайте до `524288` только если канал физически не вывозит).
- `cl_net_buffer_ticks 0` = минимум задержки на чистой линии; ставьте `1` (+31.25 мс в сумме туда-обратно) только если на стороне провайдера есть неустранимый джиттер; значение `2` (+62.5 мс) для рейтинга не подходит.
- Отключение всех трёх пунктов **Damage Prediction** убирает резкий психологический обрыв между 50 и 80-100 мс и ложные киллы с откатом.
- `mm_dedicated_search_maxping 60` (50-65 мс) отсечёт далёкие 80-100 мс кластеры в официальном матчмейкинге.
3. **Проверка маршрута провайдера (если WinMTR показал чистый Hop 1 и потери/джиттер с Hop 3+ или SDR уводит в далёкий город):** запустите **бесплатный триал ExitLag** строго как A/B-тест на том же сервере. Если джиттер и «кисель» на 80-100 мс исчезли — проблема доказанно в пиринге вашего провайдера (решается обращением в поддержку с логами WinMTR/`net_print_sdr_ping_times`, сменой провайдера или игровым маршрутизатором).
4. **Поправка геймплея на 80-100 мс:** при физически далёком сервере преимущество выходящего против вас ~115-183 мс — не держите статичные углы, играйте через джигл-пики и нестандартные позиции.

---

# ЧТО НЕ ДЕЛАТЬ (УСТАРЕВШИЕ СОВЕТЫ И ПЛАЦЕБО)

| Популярный совет | Почему НЕ применять в 2026 на 9950X3D + 5090 |
| --- | --- |
| `-threads`, `-high`, `-tickrate 128`, `-novid`, `cl_interp` | Устарели из CS:GO; в Source 2 игнорируются, заблокированы или вызывают статтеры/искажения звука |
| `bcdedit /set useplatformclock true` (форс HPET) | Ломает оптимальный аппаратный Invariant TSC в Windows 11 и ухудшает DPC/фреймтайм |
| `X3D Gaming / Turbo Mode = Enabled` в BIOS | Физически отключает CCD1 и SMT, превращая 16C/32T в 8C/8T |
| `rate 1000000` в `autoexec.cfg` | Ломает отображение меню на «Крайне ограничен» и нередко ухудшает джиттер по сравнению с `786432` |
| `Shader Cache Size = 10 GB` в NVCP | Текущий дефолт NVIDIA уже **16 ГБ** — значение 10 ГБ уменьшает кэш и провоцирует перекомпиляцию |
| RTSS-лимитер через `-allow_third_party_software` | Отключает Trusted Mode, может со временем вредить Trust Factor и конфликтует с FACEIT AC |
| Смешивать Process Lasso с `Balanced` + `Xbox Game Bar` | Два планировщика воюют за CCD0/CCD1 и создают скачки фреймтайма |
| Слепо отключать MPO через реестр | MPO нужен для `Hardware: Independent Flip`; трогайте только при доказанных артефактах/мерцании |

---

# ЖУРНАЛ ЗАМЕРОВ (BASELINE LOG)

Заполните таблицу до правок, а затем сравните после применения нужных блоков `[F-...]`:

| Проверка | Замер ДО | Норма / Красный флаг | Целевой фикс | Замер ПОСЛЕ |
| --- | --- | --- | --- | --- |
| `[D0]` Windows Build (`winver`) | | >= `.9974` / `.10248` | `[F-WIN-1]` | |
| `[D0]` Ядра/потоки & VBS/HVCI | | 16C / 32T (VBS ON для FACEIT) | `[F-CPU-1]`, `[F-WIN-2]` | |
| `[D0]` NVIDIA Driver & `[D2B]` `resmon` (МБ/с) | | <2 МБ/5 мин (не 3-45 МБ/с) | `[F-GPU-1]` | |
| `[D1]` Dust2 (`3240880604`) Avg / `P1` (3 прогона) | | `P1` >= 250-350+ FPS | `[F-CPU-2/3]`, `[F-GPU-1/3]` | |
| `[D1]` Оффлайн Стрейф vs Поворот мыши | | Оба плавно | `[F-WIN-1]`, `[F-USB-1]`, `[F-CPU-4]` | |
| `[D2A]` PresentMon `PresentMode` & `CPU/GPU Busy` | | `Hardware: Independent Flip` | `[F-GPU-3]` | |
| `[D3]` Ryzen Master `CCD1` в CS2 | | `Sleep` (Путь А) / фон (Путь Б) | `[F-CPU-2]` | |
| `[D3]` GPU-Z PCIe & HWiNFO `WHEA` / `NAKs` | | `x16`, Gen 4/5, `WHEA = 0`, `NAKs = 0` | `[F-CPU-3]`, `[F-GPU-2]` | |
| `[D4A]` LatencyMon макс. DPC (мкс) & `.sys` | | <500 мкс | по `.sys` в `[D4A]` | |
| `[D4B]` `powercfg /energy` системный таймер | | Не застрял на `156250` | `[F-WIN-2]` | |
| `[D5]` MouseTester (1K / 8K) & шина USB/Аудио | | Ровные ~1.0 / ~0.125 мс, CPU-direct | `[F-USB-1]`, `[F-CPU-4]` | |
| `[D6A]` 50 мс: `cl_ticktiming` / Srv / Cli Margin / Jitter | | Margin 6-9 мс, Jitter 1-2 мс | `[F-NET-1/2/3]` | |
| `[D6A]` 80-100 мс: `cl_ticktiming` / Srv / Cli Margin / Jitter | | Без роста Margin >16 мс | `[F-NET-1/2/3]` | |
| `[D0/D6A]` NIC `DiscardedPackets` & `RSC` | | `0` потерь, `RSC = False` | `[F-NET-1]` | |
| `[D6B]` Waveform Grade & Active Up/Down Jitter | | Grade A/A+, Jitter <=15 мс | `[F-NET-2]` | |
| `[D0/D6C]` `ping -f -l 1472` & WinMTR худший Hop | | Без фрагментации, Hop 1 <2 мс | `[F-NET-2]`, `[F-NET-3]` | |