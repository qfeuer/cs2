# CS2 Lag Diagnostic Playbook (Ryzen 9 9950X3D + RTX 5090 + Windows 11)

Use this checklist to isolate whether lag is caused by local CPU/GPU/OS stalls, mouse/USB input jitter, or network/netcode delay (especially the 50 ms vs. 80-100 ms cliff).

**Rules before starting:**
- [ ] Do not change BIOS, driver, Windows, or router settings while collecting your baseline.
- [ ] Record your measurements first, then change **one** variable at a time and re-test.
- [ ] Exit background monitoring and RGB apps before testing—especially **MSI Afterburner** (or uncheck GPU `Power` and `Power Percent` in its Monitoring tab, as polling GPU power metrics triggers micro-stutters on Ryzen X3D + NVIDIA rigs even with the overlay off).

---

## Step 1: 2-Minute Platform Sanity Check (Built-In Windows Tools)

- [ ] **Check Windows 11 Build (`Win + R` -> `winver`):**
  - Record exact version and build number.
  - **Red Flag:** Build older than `.9711` (`KB5127648`, Oct 2026) is still exposed to Microsoft's confirmed Windows 11 24H2/25H2/26H2 gaming mouse-stutter bug. Builds `.9974` (`KB5132061`) or `.10248` (`KB5135566`) include cumulative fixes without `KB5127648`'s reported input-freeze regression.
- [ ] **Check Core & Thread Count (`Task Manager` -> `Performance` -> `CPU`):**
  - Confirm **16 Cores / 32 Logical processors**.
  - **Red Flag:** Seeing 8 Cores / 8 Logical processors means BIOS `X3D Gaming Mode` or `CCD1 Core Control` has physically disabled half your 9950X3D.
- [ ] **Check Security Stack (`Win + R` -> `msinfo32`):**
  - Record `BIOS Mode` (UEFI), `Secure Boot State`, `Kernel DMA Protection`, and `Virtualization-based security`.
  - **Note:** FACEIT mandates Windows 11 + TPM 2.0 + Secure Boot + IOMMU + VBS/HVCI as of October 14, 2026. Do not disable these if you queue FACEIT.
- [ ] **Verify Active Refresh Rate:**
  - Confirm your monitor's true max refresh rate in both `Windows Settings -> System -> Display -> Advanced display` and `CS2 Settings -> Video` (driver updates or resolution changes can reset displays to 60 Hz).

---

## Step 2: Isolate Local Rendering vs. Mouse Input vs. Network (CS2 Telemetry)

**Tools:** CS2 Developer Console + Offline Practice with Bots + Steam Workshop map *CS2 FPS Benchmark Dust2* (ID: `3240880604`).

- [ ] Enable Developer Console (`Settings -> Game -> Enable Developer Console`) and paste:

```text
cl_hud_telemetry_frametime_show 2
cl_hud_telemetry_ping_show 2
cl_hud_telemetry_net_misdelivery_show 2
cl_hud_telemetry_net_detailed 2
cl_hud_telemetry_net_quality_graph_show 2
cl_hud_telemetry_serverrecvmargin_graph_show 2
cl_hud_telemetry_net_misdelivery_poor 0.5
```

- [ ] **Run Offline Benchmark:** Run Workshop map `3240880604` **3 times** and record `Average` FPS and `P1` (1% low) from the console.
- [ ] **Run Strafe-vs.-Pan Test (Offline Practice with Bots):**
  1. Hold the mouse completely still and strafe side to side with `A` / `D`. Watch visuals and frametime.
  2. Stop strafing and make steady horizontal mouse sweeps. Watch visuals and frametime.

**How to read the result:**
- **Smooth strafing + choppy mouse panning at high FPS** -> Local rendering is fine; culprit is **Windows 11 input stack, mouse polling, USB controller, or Zen 5 LCLK gating** (prioritize Steps 5 & 6).
- **Frametime spikes (>10-15 ms) or low `P1` (<200 FPS) offline while strafing** -> **Local CPU, GPU, driver, or OS stall** (prioritize Steps 3-5).
- **Completely smooth offline, laggy only online** -> **Network / NIC / Router / Netcode issue** (prioritize Step 7).

---

## Step 3: Profile GPU Pipeline, Flip Mode & Active NVIDIA Driver Bugs

### 3A. Intel PresentMon (ETW Capture) or CapFrameX
*(PresentMon uses Windows ETW without DLL injection, so you do not need `-allow_third_party_software` or to disable Trusted Mode.)*

- [ ] Close **all** on-screen overlays (Discord, NVIDIA Overlay, Steam popups, PresentMon HUD)—an active overlay on a DSC monitor can itself force Windows out of Independent Flip.
- [ ] Use hotkey CSV capture to record **60 seconds** of active gameplay.
- [ ] **Metrics to inspect in the CSV:**
  - `FrameTime` / `msBetweenPresents`: Flag spikes above **10-15 ms**.
  - `CPU Busy` vs. `GPU Busy`: If `CPU Busy` spikes (e.g., 30-75 ms) while `GPU Busy` stays low (2-7 ms), the stall is CPU/OS/driver-bound, not GPU load.
  - `PresentMode`:
    - **Healthy:** `Hardware: Independent Flip` or `Hardware Composed: Independent Flip`.
    - **Red Flag:** `Composed: Flip` means DWM is compositing CS2, adding ~1-2 frames of buffering delay and pacing variance (often triggered by DSC disabling MPO planes or an active overlay).
  - `DisplayLatency`: Record baseline submission-to-scanout latency.

### 3B. Windows Resource Monitor (`Win + R` -> `resmon`)
*(Do not use Task Manager `I/O write bytes`, which mixes internal IPC pipe traffic with real SSD writes.)*

- [ ] Open the **Disk** tab -> expand **Disk Activity** -> sort by **Write (B/sec)** while idle and right after Alt-Tabbing out of CS2.
- [ ] **Metric & Red Flag:** Check `NVDisplay.Container.exe`. Continuous writes of **3-45 MB/s** targeting `C:\ProgramData\NVIDIA Corporation\nvtopps\nct\nvlog.nvlgstg` (normal on driver `621.01` is <2 MB over 5 idle minutes) confirm the active NVIDIA `621.14`-`621.47` `_nvtopps.dll` log-rewrite bug that causes gaming hitches.

---

## Step 4: Audit 9950X3D Core Parking, Memory Fabric & RTX 5090 PCIe Health

### 4A. AMD Ryzen Master (Dual-CCD Core Parking)
- [ ] Open Ryzen Master and launch CS2.
- [ ] **Metric & Red Flag:** If using AMD automatic core parking (`Balanced` power plan + Game Mode ON + Xbox Game Bar + `AMD 3D V-Cache Performance Optimizer` service running in `services.msc`), **CCD1 cores must show `Sleep`** while CS2 is focused. Active CS2 threads split across both CCD0 and CCD1 confirm cross-CCD latency.

### 4B. HWiNFO64 (Sensors-Only, 1000 ms Logging) + GPU-Z + ZenTimings
- [ ] Log sensors during a test match or Dust2 benchmark run and inspect:
  - **CCD0 Clocks & Effective Clocks:** Must boost cleanly above 5 GHz with no thermal throttling; Effective Clocks trailing Reported Clocks indicate Curve Optimizer clock-stretching.
  - **Memory Ratios (`UCLK`, `MCLK`, `FCLK`):** Confirm DDR5-6000 runs 1:1 (`UCLK = MCLK`), not dropped to 2:1 or unstable 6400 1:1.
  - **Windows Hardware Errors (`WHEA`):** Must stay strictly **0**. Any >0 flags unstable FCLK, RAM, or CPU voltage.
  - **GPU PCIe Width & Speed (check under load in GPU-Z):** Must read **`x16`** (`x8` means an X870E shared M.2 slot is bifurcating GPU lanes) and **`PCIe 5.0` (32 GT/s)** or **`PCIe 4.0` (16 GT/s)**—never stuck at **`Gen 3` (8 GT/s)** after reboot.
  - **GPU PCIe Error Counters (HWiNFO64):**
    - `Recovery Count` alone climbing slowly = normal idle link-speed switching.
    - **Red Flag:** Climbing `NAKs Received`, `Bad TLP`, `Replay`, `CRC`, or PCIe Lane Errors during gameplay = PCIe 5.0 signal-integrity or card/riser seating fault.
  - **GPU Utilization % & Core Clock:** Flag aggressive downclocking between rounds or momentary drops to 0% load during hitches.

### 4C. Silent FCLK Error-Correction Check *(Only if running tuned RAM or FCLK >2000 MHz)*
- [ ] Boot into **Windows Safe Mode** (`msconfig -> Boot -> Safe boot`) and run **Linpack Extreme**.
  - **Target:** <=1.0-1.5 GFLOPs spread across runs.
  - **Red Flag:** Spread **>2 GFLOPs** indicates silent Infinity Fabric retries causing stutter without crashing.
- [ ] Reboot to normal Windows and validate combined CPU+Fabric+GPU load with **y-cruncher VT3** (70+ iterations) + **FurMark** while confirming **0 WHEA errors** in HWiNFO64.

### 4D. Windows Event Viewer (`Win + R` -> `eventvwr.msc`)
- [ ] Inspect `Windows Logs -> System` and `Application` for:
  - `nvlddmkm` Event ID **14** or **153** / `VIDEO_TDR_FAILURE`: GPU driver crash, PCIe 5.0 instability, or loose 12V-2x6 sense pins.
  - `Watchdog 0x1b8` / `WATCHDOG4401` (LiveKernelReports): PCIe ASPM or BIOS/VBIOS firmware conflict.
  - `perflib\WmiApRpl`: Corrupted performance counters (known culprit for MSI Center 1% low drops on 9950X3D + 5090).
  - `mtkwecx` Event ID **5002** / `WLAN-AutoConfig` Event ID **10002**: MediaTek MT7927 Wi-Fi 7 adapter resetting in the background.

---

## Step 5: Kernel DPC/ISR Latency & Windows Timer Diagnostics

### 5A. LatencyMon (Run as Administrator)
- [ ] Click Start, move the mouse in circles, and run CS2 for **5-10 minutes** (up to 30 minutes for rare hitches).
- [ ] Check the **Main** and **Drivers** tabs (sorted by **Highest execution time**):
  - **Red Flag Threshold:** Highest ISR/DPC execution time or interrupt-to-process latency **>500-1000 microseconds** (1 ms+), or high **Hard pagefaults**.
  - **Map the top offending `.sys` driver:**
    - `nvlddmkm.sys` / `dxgkrnl.sys` -> NVIDIA driver DPC (note RTX 50-series open issue `[5168553]`), Auto Shader Compilation, or PCIe Gen 5.
    - `ndis.sys` / `tcpip.sys` -> Realtek/Intel LAN driver, MediaTek Wi-Fi 7, or NDIS gaming-QoS filter drivers (GameFirst, MSI LAN Manager, cFosSpeed).
    - `usbxhci.sys` -> USB controller contention, 4K/8K mouse IRQs, or chipset-routed USB audio.
    - `Wdf01000.sys` -> Kernel Driver Framework wrapper masking a third-party driver underneath.
    - `ACPI.sys` / `storport.sys` -> Motherboard sensor/BIOS polling or NVMe storage stalls.

### 5B. Windows Performance Recorder / Analyzer *(Only if `Wdf01000.sys` or `ntoskrnl.exe` hides the driver)*
- [ ] Run in an elevated Command Prompt while reproducing the stutter for 20-30 seconds, then open `C:\dpc_trace.etl` in **Windows Performance Analyzer (WPA)** to inspect exact module DPC/ISR stacks:

```cmd
wpr -start GeneralProfile -filemode
```

```cmd
wpr -stop C:\dpc_trace.etl
```

### 5C. Windows 11 Timer Resolution Audit (`powercfg /energy`)
- [ ] Launch CS2, open an elevated Command Prompt, run the 60-second trace below, and open the generated `energy-report.html`:

```cmd
powercfg /energy
```

- [ ] **Metric & Red Flag:** Compare CS2's **Requested Period** (e.g., `5000` or `10000` in 100 ns units = 0.5-1.0 ms) against the system's **Current Timer Resolution**. If the system remains stuck at `156250` (15.6 ms), Windows 11 per-process timer scoping is leaving the global hardware timer at 15.6 ms (flagging `GlobalTimerResolutionRequests = 1` as a valid A/B test).

---

## Step 6: Mouse Polling Consistency & AM5 USB / Audio Topology

### 6A. MouseTester Desktop App (v1.4 or v1.6)
*(Do not use browser-based polling checkers—browsers throttle/coalesce events via `requestAnimationFrame`.)*

- [ ] Set mouse DPI to **>=1600 DPI** to satisfy sensor saturation (`Packets/sec = IPS * DPI`; 8000 Hz needs 5 IPS at 1600 DPI vs. 10 IPS at 800 DPI).
- [ ] Test at **1000 Hz** first as your clean baseline, then repeat at 4000/8000 Hz if used. Perform smooth swipes and circles for 5-10 seconds and plot **Interval vs. Time** and **Frequency vs. Time**.
- [ ] **Healthy vs. Red Flag:**
  - **1000 Hz:** Tightly clustered around **1.0 ms**.
  - **8000 Hz:** Tightly clustered around **0.125 ms** (average within ~5%, 7600-8000 Hz).
  - **Red Flag:** Clusters above **0.2 ms** at 8K or sudden drops to 125-500 Hz confirm USB IRQ contention, USB Selective Suspend, 2.4 GHz interference from USB 3.0 ports, or Zen 5 LCLK downclocking.

### 6B. AM5 USB & Audio Bus Mapping (`devmgmt.msc` + AIDA64 / Motherboard Manual)
- [ ] Open `Device Manager` -> `View` -> `Devices by connection` (cross-check with AIDA64 or your X870E motherboard block diagram).
- [ ] Trace your **mouse**, **keyboard**, and **external USB DAC/headset** up the PCIe tree.
- [ ] **Red Flag:** High-polling mice or USB audio sitting behind the **AM5 chipset (FCH)** rather than **CPU-direct rear USB controllers** (AM5's chipset-to-CPU PCIe link lacks Intel DMI hardware QoS, causing bus contention and DPC stalls under NVMe/Wi-Fi load—also affecting onboard chipset-wired Realtek ALC4080/ALC4082 audio).

---

## Step 7: Pinpoint the 50 ms vs. 80-100 ms CS2 Network Cliff

### 7A. CS2 Console Network Forensics (Compare a ~50 ms Match vs. an 80-100 ms Match)
- [ ] Play one ~50 ms match and one 80-100 ms match (10v10 Casual loads the network hardest). Right after feeling delayed kills or tagging warps, press `Shift+Tab` to note your **Steam Datagram Relay (SDR)** code, then open console and run:

```text
cl_ticktiming print
net_connections_stats
net_print_sdr_ping_times
```

*(Optional: run `cl_ticktiming 320` to print a periodic summary every 320 ticks.)*

- [ ] **Metrics to compare side by side:**
  - `FirstInput -> NetSend`: Healthy ~9-15 ms. Higher = local CPU/FPS command-send delay.
  - `Server recv margin` (upstream queue) & `Client recv margin` (downstream queue): Healthy ~6-9 ms. **Red Flag: 16-30+ ms** means CS2's automatic command pacing inflated a standing queue to hide jitter/loss. *(Note: `cl_ticktiming` omits the base 1-tick 15.625 ms render interpolation delay from its printed total; each manual `cl_net_buffer_ticks` step adds 31.25 ms total across up+down.)*
  - `Server sim`: Healthy ~1.5-8 ms. Spikes = overloaded game server.
  - `Jitter, 1-sec max (ms)` (`P50` / `P95`): Healthy 1-2 ms. **Red Flag: 15-20+ ms** (red graph ceiling).
  - `Tick messages: Missed` (`dropped`, `late`, `non-network`) & HUD Arrows:
    - Rising **Up arrow**: Home upload saturation, Wi-Fi retries, or local NIC TX stalls.
    - Rising **Down arrow**: ISP downstream peering congestion or SDR relay path issues.
  - `net_print_sdr_ping_times` + `Shift+Tab`: Verify you are not being detoured through a distant relay city.

### 7B. NIC Ring-Buffer Packet Discard Check (PowerShell as Administrator)
- [ ] Run immediately after an online match:

```powershell
Get-NetAdapterStatistics -Name "Ethernet*" | Select-Object Name, ReceivedDiscardedPackets, OutboundDiscardedPackets
```

- [ ] **Red Flag:** Any non-zero or rising discard counts confirm your Realtek RTL8125/8126 or Intel NIC is silently dropping CS2 UDP bursts locally.

### 7C. Local Router vs. ISP Hop Isolation (`ping`, WinMTR / PingPlotter, `pathping`)
- [ ] Run `ipconfig` to find your Default Gateway, then run both pings side by side during gameplay:

```cmd
ipconfig
ping -t <Default_Gateway_IP>
ping -t 1.1.1.1
```

- [ ] For hop-by-hop tracking at a fast interval, run **WinMTR** or **PingPlotter** (or test a community server diagnostic IP with):

```cmd
tracert /d <SERVER_IP>
pathping /n <SERVER_IP>
```

- [ ] **Diagnosis:**
  - Spikes (>1-2 ms on wired Ethernet) or loss at **Hop 1 (Default Gateway)** -> Local NIC, Ethernet cable, or consumer gaming-router QoS/DPI bottleneck.
  - Clean Hop 1 + jitter/loss starting at **Hop 2-3+ and persisting to the final destination** -> ISP line congestion or peering fault. *(Ignore packet loss appearing on a single intermediate hop that drops back to 0% on subsequent hops—that is normal ICMP rate-limiting.)*

### 7D. Waveform Bufferbloat Test (Wired Ethernet)
- [ ] Run once with other household devices disconnected, and once during normal household usage.
- [ ] **Metrics & Red Flag:** Target **Grade A or A+**. Active Upload/Download jitter **>15 ms** or large latency spikes under load confirm router/modem bufferbloat. A clean A/A+ grade paired with persistent in-game loss points upstream to your ISP.

### 7E. Path MTU / UDP Fragmentation Check *(Critical for PPPoE / VLAN / CGNAT)*
*(~89% of CS2 server packets sit around 1280-1336 bytes.)*

- [ ] Run in Command Prompt:

```cmd
ping -f -l 1472 1.1.1.1
```

- [ ] If Windows returns `Packet needs to be fragmented`, step down until packets pass cleanly so you can match your router WAN MTU/MRU:

```cmd
ping -f -l 1464 1.1.1.1
ping -f -l 1452 1.1.1.1
```

*(Payload + 28 bytes IP/ICMP headers = MTU: `1472` -> 1500 MTU, `1464` -> 1492 PPPoE MTU, `1452` -> 1480 tunnel MTU.)*

---

## Master Diagnostic Summary Matrix

| Step | Tool | Key Metric(s) to Collect | Red Flag Threshold | Confirmed Root Cause |
| --- | --- | --- | --- | --- |
| 1 | `winver`, Task Manager, `msinfo32` | OS build, Core/Thread count, VBS/HVCI, Hz | Build < `.9711`, 8C/8T shown, or 60 Hz | Unpatched Win11 mouse bug, BIOS X3D Mode active, or display reset |
| 2 | CS2 Telemetry HUD + Dust2 (`3240880604`) | Offline frametime, `P1` (1% low), strafe vs. pan | Spikes >10-15 ms offline, or choppy pan + smooth strafe | Isolates PC rendering vs. mouse input vs. online network |
| 3 | Intel PresentMon (CSV) + `resmon` | `CPU Busy`, `GPU Busy`, `PresentMode`, Disk Write MB/s | `Composed: Flip`, high `CPU Busy` + low `GPU Busy`, or `NVDisplay.Container.exe` 3-45 MB/s | DWM compositing (DSC/overlay), CPU stall, or NVIDIA `621.14`-`621.47` write bug |
| 4 | Ryzen Master, HWiNFO64, GPU-Z, Event Viewer | CCD1 Sleep state, `WHEA`, PCIe width/gen, `NAKs`/`Bad TLP`, `nvlddmkm` | CCD1 awake in-game, WHEA >0, PCIe x8 or Gen 3, rising `NAKs`/`Bad TLP` | Broken core parking, unstable RAM/FCLK/CO, X870E M.2 lane sharing, or Gen 5 link fault |
| 5 | LatencyMon, WPR/WPA, `powercfg /energy` | Highest ISR/DPC (us), `.sys` driver, system timer | DPC >500-1000 us, high hard pagefaults, timer stuck at `156250` | Misbehaving GPU/NIC/USB/Wi-Fi driver or Win11 per-process timer scoping |
| 6 | MouseTester (v1.4/v1.6) + `devmgmt.msc` | Interval vs. Time (ms), Freq vs. Time, USB tree | Clusters >0.2 ms at 8K, drops to 125-500 Hz, mouse/DAC on chipset bus | USB IRQ contention, 2.4 GHz interference, LCLK gating, or AM5 chipset bus bottleneck |
| 7 | `cl_ticktiming print`, PowerShell NIC stats, WinMTR, Waveform, `ping -f` | `Server/Client recv margin`, 1-sec jitter, NIC discards, Hop 1 vs. Hop 3+, Bufferbloat | Recv margins >16-30 ms, jitter >15-20 ms, discards >0, grade <A, or fragmented `1472` | Standing queue inflation, NIC buffer drops, router bufferbloat/QoS, PPPoE MTU, or ISP peering |

---

## Baseline Results Log (Fill In As You Test)

| Diagnostic Item | Recorded Value | Status (Pass / Red Flag) |
| --- | --- | --- |
| Windows 11 Version & Build (`winver`) | | |
| CPU Cores / Logical Processors & VBS/HVCI | | |
| NVIDIA Driver Version & `resmon` Write Rate | | |
| Dust2 (`3240880604`) Avg FPS / `P1` 1% Low (3-run avg) | | |
| Offline Strafe vs. Mouse Pan Feel | | |
| PresentMon `PresentMode` & `CPU Busy` / `GPU Busy` | | |
| Ryzen Master CCD1 State In-Game (`Sleep` vs. Active) | | |
| GPU-Z PCIe Link (`x16` / Gen) & HWiNFO `WHEA` / `NAKs` | | |
| LatencyMon Highest DPC (us) & Top `.sys` Driver | | |
| `powercfg /energy` System Timer Resolution | | |
| MouseTester 1000 Hz vs. 4K/8K Stability & USB Bus | | |
| 50 ms Match: `cl_ticktiming` Total / Srv Margin / Cli Margin / Jitter | | |
| 80-100 ms Match: `cl_ticktiming` Total / Srv Margin / Cli Margin / Jitter | | |
| NIC `ReceivedDiscarded` / `OutboundDiscarded` Packets | | |
| Waveform Bufferbloat Grade & Active Up/Down Jitter | | |
| `ping -f -l 1472` Result & WinMTR Worst Hop | | |