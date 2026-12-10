# CS2 Performance and Netcode Engineering Guide (Ryzen 9 9950X3D + RTX 5090 at 3440x1440 360 Hz)

## Diagnostic Classification: Why 50 ms Ping Feels Instant While 80 to 100 ms Feels 300 ms Behind

Your new observation isolates the primary root cause immediately: when matches at 50 ms ping feel crisp and instantaneous on the exact same PC, your local hardware pipeline (Ryzen 9 9950X3D, RTX 5090, DDR5, monitor, and mouse) is fundamentally healthy. A local CPU, shader, DPC, or USB polling defect stalls frames offline and at 20 ms, 50 ms, and 90 ms alike. Experiencing a sudden perceptual cliff between 50 ms and 80 to 100 ms places your primary issue squarely in Category 5 (Network Routing, Sub-Tick Lag Compensation, and Hit-Feedback Desync), amplified by four specific Source 2 engine mechanisms:

1. Automatic Damage Prediction Cutoff Above ~75 to 80 ms Ping
   * Since Valve's [November 2024 Damage Prediction update](https://steamcommunity.com/app/730/discussions/0/6306822807244244778/), CS2 enables Predict Kill Ragdolls by default under Settings > Game > Damage Prediction, playing lethal ragdoll drop animations locally on the next rendered frame (~2 to 3 ms) without waiting for server confirmation.
   * Valve explicitly disables Damage Prediction automatically when client ping enters the high-ping bracket (~75 to 100 ms) to prevent false-positive kill animations ([Arrive CS2 Telemetry Guide](https://arrive.gg/blog/how-to-fix-lag-in-counter-strike-2/)).
   * Result: At 50 ms ping, lethal shots give near-zero-millisecond visual confirmation. At 80 to 100 ms ping, Damage Prediction silently turns off and your client suddenly waits for the full round-trip network time (80 to 100 ms) + server 64-tick simulation quantization (up to 15.625 ms) + client snapshot interpolation and jitter buffer (15.6 to 46.8 ms) before playing hit blood, headshot dinks, and death ragdolls. At 600 RPM on an AK-47 or M4A1-S (100 ms per bullet), a 160 to 210 ms visual confirmation delay means you fire two extra bullets before seeing the first bullet kill the target, creating the exact sensation of being 250 to 300 ms behind.
2. Two-Way Lag Compensation and Defender Disadvantage Math (~200 to 260 ms Real Desync)
   * In CS2's [sub-tick architecture](https://gear-rank.com/guides/cs2-subtick-network-buffer-telemetry-guide), movement and camera updates are predicted locally on each player's machine, while the server rewinds hitboxes up to `sv_maxunlag` (200 ms) using exact sub-tick click timestamps ([DC Speedtest Sub-Tick Analysis](https://dcspeedtest.com/blog/cs2-subtick-vs-128-tick-latency)).
   * When you hold an angle or counter-strafe behind cover at 90 ms ping against an opponent at 40 to 50 ms ping, total state divergence equals:
     $$\text{Total Desync} = \text{Your One-Way Latency } (45\text{ ms}) + \text{Enemy RTT/Peek Lead } (50\text{ ms}) + \text{Server Clock Correction } (30\text{ ms}) + \text{64-Tick Quantization and Interp Buffer } (31\text{ to }62\text{ ms}) + \text{Return Death Packet } (45\text{ ms}) \approx 201\text{ to }232+\text{ ms}$$
   * Add even 15 to 30 ms of route jitter on a long-haul 90 ms link, and the real-world gap between ducking behind a wall on your 360 Hz display and dying on your screen reaches 250 to 300 ms.
3. Tagging Backtrack (Velocity Rubberbanding) and `sv_maxunlag` Clipping
   * When an opponent tags your body while you are moving at 85 to 100 ms ping, the server applies the velocity penalty retroactively at the timestamp of their shot and snaps your client position backward out of cover, throwing off counter-strafe muscle memory.
   * Simultaneously, if 95 ms base ping combines with command-queue buffering and a 30 ms ISP jitter spike, total rewind approaches CS2's 200 ms `sv_maxunlag` ceiling, degrading hit registration on fast-crossing targets.
4. Long-Haul Steam Datagram Relay (SDR) Transit Jitter and Dynamic Buffer Expansion
   * Matches at 80 to 100 ms traverse distant ISP peering exchanges into farther [Steam Datagram Relay (SDR)](https://community.skin.club/en/articles/how-to-fix-net-jitter-cs2) clusters, where packet arrival variance (jitter) is typically much higher than on your 50 ms regional relay.
   * Even with `cl_net_buffer_ticks 0`, Source 2 automatically expands internal snapshot buffering when arrival jitter rises; if `cl_net_buffer_ticks` is set to `1` (+15.625 ms) or `2` (+31.25 ms), that delay applies to both incoming enemy snapshots and your outgoing user commands ([Gear-Rank Sub-Tick Guide](https://gear-rank.com/guides/cs2-subtick-network-buffer-telemetry-guide)).

### Full 8-Category Classification Reference (Verify Secondary Local Bottlenecks)

While Category 5 explains your 50 ms vs 80 to 100 ms disparity, high-refresh 9950X3D + RTX 5090 systems frequently harbor secondary local frametime or display issues that compound network delay. Use this matrix to classify any remaining local symptoms:

| Category | Symptom Pattern | Confirming Telemetry Signature | Primary Hardware/Software Suspects |
|---|---|---|---|
| 1. Low Average FPS | Sustained `<350 FPS` even offline with bots | GPU PCIe link `<x16 5.0`, CPU `<4.0 GHz`, or CPU at 95 C | Bad cooler mount/pump, PCIe riser stuck at Gen1/Gen2, RAM at JEDEC 4800, monitor plugged into motherboard iGPU |
| 2. Poor 1% / 0.1% Lows | `500+` avg FPS, but `1% low <220 FPS` and 15 to 40 ms spikes | CapFrameX Frame Time spikes while GPU Busy stays `<2.0 ms`; 0% net loss | 9950X3D CCD1 unparked (cross-CCD thread hops), overlays (NVIDIA App/Discord), or driver DPC stalls |
| 3. First-Action Stutter | Hitching only on Round 1 or first smoke/molly/flash | Spikes vanish on Run 2 and Run 3 of the same benchmark map | Post-driver/patch shader compilation, corrupted `DXCache` / Steam `shadercache\730`, or `-vulkan` cold cache |
| 4. Input Latency ("Floaty") | Aim feels swampy offline and at 50 ms despite flat FPS | FrameView PC Latency `>8 to 10 ms` at 360 Hz | Borderless Windowed compositor delay, hitting V-Sync ceiling without Reflex cap, or CPU-bound Reflex mismatch |
| 5. Network / Sub-Tick Lag | Crisp at 50 ms; 250 to 300 ms delayed feel at 80 to 100 ms | Flat CapFrameX frametimes; CS2 HUD shows 80 to 100 ms ping, Jitter `>5 ms`, or Missed Ticks `>0%` | Matchmaking ping cap too high (`mm_dedicated_search_maxping`), suboptimal SDR relay route, bufferbloat, Damage Prediction cutoff |
| 6. Display / VRR / Multi-Monitor | Tearing, dark-area brightness pulsing, black flashes | Monitor OSD Hz fluctuates or 2nd monitor video triggers chop | Wrong active Hz (60/120/240 instead of 360), OLED VRR gamma flicker, RTX 5090 MPO/G-Sync dual-monitor bug |
| 7. Mouse / USB Overload | Stutters only during fast 180-degree mouse swipes | Console `+turnleft` is smooth; rapid mouse circles tank `0.1%` lows | 4000 Hz or 8000 Hz USB polling saturating CPU Core 0, shared chipset hub, resident Synapse/G Hub/iCUE |
| 8. Thermal / Power / OC Instability | Random multi-second freezes, audio pops, crashes | HWiNFO `WHEA` errors `>0` (Event ID 18/19) or `12V-2x6 <11.7V` | Unstable `FCLK >2067 MHz`, aggressive negative Curve Optimizer, DDR5 `>52 C` with high `tREFI`, loose 12V-2x6 cable |

## 1. Quick Triage: Top 5 Most Likely Causes on Your System (Confirm Each in Under 5 Minutes)

1. Distant Server Routing + SDR Jitter + CS2 Damage Prediction Cutoff (Confirmed Primary Cause of Your 80 to 100 ms Lag)
   * Why: `mm_dedicated_search_maxping` defaults to `150 ms`, allowing matchmaking to drop you onto 80 to 100 ms clusters where Damage Prediction shuts off, jitter rises, and two-way lag compensation exceeds 200 ms ([Arrive CS2 Guide](https://arrive.gg/blog/how-to-fix-lag-in-counter-strike-2/)).
   * Confirm in under 5 minutes: Open CS2 console (`~`), run `net_print_sdr_ping_times` before queuing to see your exact ping to every Valve relay cluster ([Xplay CS2 Telemetry Guide](https://xplay.gg/blog/cs2-lag-packet-loss-hit-reg-practical-fixes/)), set `mm_dedicated_search_maxping 55` (or 5 to 10 ms above your 50 ms cluster), and during any match run `status` + enable Settings > Game > Telemetry > Detailed Network Quality + Jitter Graph (`cl_hud_telemetry_net_quality_graph_show 2`). Compare Jitter (ms) and Server Receive Margin (`cl_hud_telemetry_serverrecvmargin_graph_show 2`) at 50 ms vs 85 ms.
2. Broken 9950X3D Core Parking / Cross-CCD Thread Migration (Top Local Frametime Suspect)
   * Why: Only CCD0 (Cores 0 to 7 / Threads 0 to 15) has the 96 MB 3D V-Cache; CCD1 (Cores 8 to 15 / Threads 16 to 31) has 32 MB L3 ([IDC 9950X3D Review](https://www.idc.com/resource-center/blog/review-of-the-amd-ryzen-9-9950x3d/)). If Windows runs High Performance, if BIOS `CPPC Dynamic Preferred Cores` is misconfigured, or if Xbox Game Bar fails to detect `cs2.exe` ([VideoCardz 9950X3D Chipset Report](https://videocardz.com/newz/amd-confirms-chipset-driver-updates-and-new-features-for-ryzen-9-9950x3d-9900x3d)), CS2 threads hop across Infinity Fabric (~60 to 80 ns penalty), tanking 1% lows.
   * Confirm in under 5 minutes: Set Windows Power Plan to Balanced, launch CS2, press `Win+G` > Settings > General > confirm Remember this is a game is checked ([w0a Ryzen X3D Guide](https://support.w0a.app/en/ryzen-x3d-game-bar-and-core-parking)). Open Resource Monitor or Task Manager (Logical Processors view) on a second monitor: while CS2 is focused, Threads 16 to 31 must display Parked.
3. Multi-Monitor / MPO / G-Sync / OLED VRR Conflict on RTX 5090
   * Why: Hardware-accelerated Discord/YouTube/OBS on a lower-Hz second display alongside a 360 Hz primary display triggers DWM/MPO stalls and G-Sync binding bugs documented across several RTX 50-series driver branches ([NVIDIA GeForce 621.47 Feedback](https://www.nvidia.com/en-us/geforce/forums/game-ready-drivers/13/593486/-/)), while OLED VRR flickers in dark scenes whenever frametimes move.
   * Confirm in under 5 minutes: Unplug the second monitor from the RTX 5090, set CS2 to Fullscreen Exclusive at 360 Hz, disable G-Sync in NVIDIA Control Panel, and play 2 rounds.
4. 4000 Hz / 8000 Hz Mouse Polling or Overlay Hook Starving CS2's Main Thread
   * Why: Source 2 depends heavily on one main simulation/render-submission thread ([Steam High-End CS2 Stutter Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3619980354)). 4000 to 8000 Hz mouse polling generates up to 8,000 USB interrupts/sec on Core 0, while NVIDIA App Overlay/Filters, Discord Overlay, and RGB suites hook frame presentation.
   * Confirm in under 5 minutes: Switch mouse polling to 1000 Hz ([FragForge Input Lag Guide](https://fragforge.app/blog/reduce-input-lag-cs2)), exit G Hub/Synapse/iCUE, and disable NVIDIA App Overlay + Discord Overlay.
5. Stale Shader Cache (`DXCache` / Steam `730`) or Silent FCLK / Curve Optimizer Errors (`WHEA`)
   * Why: Driver or CS2 updates leave invalidated shader caches that stall on grenade effects ([Steam CS2 Shader Discussion](https://steamcommunity.com/app/730/discussions/0/594029764725123366/)), while unstable `FCLK` or negative Curve Optimizer triggers silent hardware error recovery (`WHEA-Logger` Event ID 18/19) ([WebPCDesigns DDR5 Guide](https://webpcdesigns.com/blog/ddr5-overclocking-guide)).
   * Confirm in under 5 minutes: Run Workshop map `3240880604` three times consecutively (if Run 3 is smooth, it was shader compilation), and verify HWiNFO64 Windows Hardware Errors = `0`.

## 2. Phase 1: Baseline and Diagnostics (Measure Before Touching Anything)

### 2.1 Repeatable Benchmark Methodology (Area 1)
Never evaluate tweaks by "feel" in random Deathmatch lobbies where player count and network routes change every minute. Use two repeatable benchmarks and change only ONE variable per test:
* Synthetic Hardware A/B Test: Subscribe to Steam Workshop map CS2 FPS Benchmark Dust2 (ID `3240880604`) ([9Erza CS2 Benchmarking Tool](https://github.com/9Erza/CS2-consistent-benchmarking-tool)). Launch CS2, open console, run `map_workshop 3240880604`. Let 2 full warm-up runs complete so all shaders compile, then record 3 consecutive 100-second runs in [CapFrameX](https://github.com/Ark0N/-CS2-Benchmark-Automation) (hotkey `F5` right as the spawn countdown clears) and aggregate the 3 runs. Ignore the text average printed in CS2's console at the end of the run, which has high run-to-run variance ([Blur Busters CS2 Benchmark Thread](https://forums.blurbusters.com/viewtopic.php?t=14899)).
* Real Smoke/Molly/Sub-Tick Stress Test: Save a 5v5 Premier or FACEIT `.dem` file featuring heavy Ancient B-site or Inferno Banana utility (multiple smokes + Molotovs + flashes) into `...\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\`, run `playdemo <name>`, and capture the exact same 90-second tick window in CapFrameX.

### 2.2 Required Diagnostic Tools and How to Read CPU-Bound vs GPU-Bound
* CapFrameX / Intel PresentMon 2.x: Captures ETW frame events safely without DLL injection and without `-allow_third_party_software` (update CapFrameX to its current PawnIO/PresentMon 2.x build if Windows Defender flags legacy WinRing0 sensor drivers) ([Ark0N Benchmark Automation](https://github.com/Ark0N/-CS2-Benchmark-Automation)).
* Reading CPU-Bound vs GPU-Bound at 3440x1440 in CS2: Compare Frame Time (ms) against GPU Busy (ms):
  * On an RTX 5090 at 3440x1440 (~4.95M pixels), GPU Busy typically sits around 1.1 to 1.9 ms, whereas Source 2's main CPU thread takes 1.6 to 2.8 ms (spiking to 3.5 to 5.0 ms in heavy multi-smoke combat).
  * If GPU utilization is below ~92 to 95% and GPU Busy is substantially shorter than Frame Time (e.g., 2.5 ms Frame Time vs 1.4 ms GPU Busy), you are CPU/engine-bound.
  * If GPU utilization reaches 96 to 99% and GPU Busy nearly equals Frame Time, you are GPU-bound (typically occurs on RTX 5090 only with 8x MSAA + overlapping close-range smokes and Molotovs).
* Which Metrics Actually Matter for Competitive CS2: Prioritize 1% Low (`P1`), 0.1% Low (`P0.1`), frametime standard deviation / count of frames `>8 ms`, and NVIDIA FrameView PC Latency (`PCL` in ms) rather than average FPS.
* LatencyMon: Run for 5 minutes idle and 5 minutes with Discord/browser open (close FACEIT AC first so kernel anti-cheat does not block LatencyMon's driver). Any ISR or DPC routine exceeding `500 us` (`0.5 ms`)—and especially `>1000 us` (`1.0 ms`) from `nvlddmkm.sys`, `HDAudBus.sys`, NIC drivers, or `Wdf01000.sys`—warrants targeted isolation ([KomuraSoft Windows Real-Time Guide](https://comcomponent.com/en/blog/2026/03/09/000-windows-soft-realtime-practical-guide-natural/)).
* HWiNFO64 + Windows Event Viewer: Log one benchmark pass in Sensors-Only mode to capture CCD0 vs CCD1 effective clocks, `Tctl/Tdie`, `PPT/TDC/EDC`, `CPU VDDCR_SOC (VSOC)`, DIMM SPD Hub temperatures, RTX 5090 GPU/Memory Junction temperatures, `16-pin HVPWR` voltage, and total `WHEA` errors. Filter Event Viewer > Windows Logs > System by `WHEA-Logger` to confirm zero Event ID 18 (CPU core/CO) or Event ID 19 (Infinity Fabric/FCLK) warnings ([WebPCDesigns DDR5 Guide](https://webpcdesigns.com/blog/ddr5-overclocking-guide)).

## 3. Phase 2: High-Impact Fixes in Priority Order

### Step 3.1: Lock In Network Routing, SDR Relays, and Sub-Tick Settings for Your 50 ms vs 80 to 100 ms Issue (Areas 8, 9)

* Change 3.1A: Hard-Cap Matchmaking Ping and Audit Steam Datagram Relay (SDR) Paths
  * What it does: Restricts official Valve matchmaking (`mm_dedicated_search_maxping`) to your 50 ms regional cluster instead of letting CS2's default 150 ms limit spill you onto 80 to 100 ms datacenters where Damage Prediction turns off and lag compensation exceeds 200 ms ([Arrive CS2 Guide](https://arrive.gg/blog/how-to-fix-lag-in-counter-strike-2/)). On FACEIT, use server location preferences / captain vetoes to eliminate 80+ ms locations before map veto. If your normal 50 ms server suddenly reads 85 to 100 ms on certain nights, run `status` and `net_print_sdr_ping_times` in console to see which 3-letter SDR relay code (`fra`, `vie`, `sto`, `waw`, `dxb`, etc.) Steam selected ([DC Speedtest Packet Loss Guide](https://dcspeedtest.com/blog/how-to-fix-packet-loss-in-cs2)); run `WinMTR` against the relay IP shown in console to identify whether your ISP is detouring UDP traffic through a distant peering exchange ([Skin.Club Net Jitter Guide](https://community.skin.club/en/articles/how-to-fix-net-jitter-cs2)). Only if your ISP route to your 50 ms city is broken should you test a dedicated direct-route WireGuard gaming tunnel terminated in that exact server city (keep generic consumer VPNs off, as they add hops and jitter).
  * Expected impact: High (directly eliminates 80 to 100 ms matchmaking placement and bad ISP BGP detours).
  * Risk: None (slightly longer queue times at off-peak hours if `mm_dedicated_search_maxping` is set tightly, e.g., `55` or `60`).
  * How to verify: `status` in console consistently connects via your lowest-ping SDR relay at ~45 to 55 ms with `<3 ms` peak jitter.
  * How to revert: Raise `mm_dedicated_search_maxping` back to `70` or `80` in Settings > Game.

* Change 3.1B: Tune Sub-Tick Packet Buffering (`cl_net_buffer_ticks`) and Damage Prediction Consistency
  * What it does: Sets `rate 786432` (Unrestricted bandwidth) and configures Settings > Game > Buffering to smooth over packet loss / jitter (`cl_net_buffer_ticks`):
    * Set `cl_net_buffer_ticks 0` (None) whenever Packet Loss is `0.0%` and Jitter is `<3 to 5 ms`—each tick of buffering adds a full `15.625 ms` delay to both incoming snapshots and outgoing movement/peek commands, worsening behind-wall deaths ([Gear-Rank Sub-Tick Guide](https://gear-rank.com/guides/cs2-subtick-network-buffer-telemetry-guide)).
    * Switch temporarily to `cl_net_buffer_ticks 1` (`1 packet`, +15.625 ms) ONLY during matches where unavoidable ISP jitter causes visible Missed Ticks (`>0.3%`) and micro-teleporting enemy models ([Skin.Club Jitter Guide](https://community.skin.club/en/articles/how-to-fix-net-jitter-cs2)).
    * Configure Settings > Game > Damage Prediction (`Predict Body Shot FX = Off`, `Predict Head Shot FX = Off`, and test `Predict Kill Ragdolls = Off` vs `On`): over 60% of surveyed CS2 pros disable all three Damage Prediction toggles ([BLAST.tv Damage Prediction Analysis](https://blast.tv/cs/news/damage-prediction-in-cs2)) specifically so hit feedback timing stays uniform across low-ping and higher-ping servers instead of abruptly breaking spray/target-transfer muscle memory when crossing CS2's high-ping auto-shutoff threshold. *(Gameplay note when stuck on an 80 to 95 ms FACEIT server: never hold static angles—jiggle-peek or swing proactively so peeker's advantage works with your latency rather than stacking against you.)*
  * Expected impact: High for hit-feedback consistency and minimizing unnecessary snapshot delay.
  * Risk: None (official in-game settings).
  * How to verify: CS2 Detailed Network Telemetry shows `0.0%` missed ticks without extra artificial buffer delay; spray transfers no longer stop 1 bullet early or feel inconsistently delayed across servers.
  * How to revert: Toggle Predict Kill Ragdolls back On or change Buffering in Settings > Game.

* Change 3.1C: Eliminate Local Ethernet NIC Drops and Router Bufferbloat (Area 9)
  * What it does: Connects via wired Cat6 Ethernet (never Wi-Fi), installs the latest standalone vendor driver for your motherboard's Intel I225-V/I226-V or Realtek RTL8125/8126 2.5GbE/5GbE controller, and disables `Energy Efficient Ethernet (EEE)`, `Green Ethernet`, and `Power Saving Mode` in Device Manager > Network Adapter > Advanced (leave `Interrupt Moderation = Enabled` so packet bursts during 10-player utility executes do not flood CPU Core 0). Run the Waveform Bufferbloat Test: if latency under load rises `>+10 to 15 ms`, enable router SQM (`CAKE` or `fq_codel`) at ~90% of line bandwidth and pause Steam/OneDrive/Windows background transfers ([DC Speedtest Packet Loss Guide](https://dcspeedtest.com/blog/how-to-fix-packet-loss-in-cs2)).
  * Expected impact: High if local bufferbloat or 2.5GbE EEE micro-drops were spiking 80 ms base ping to 140+ ms during utility executes.
  * Risk: None.
  * How to verify: Waveform Bufferbloat grade reaches A or A+; `ping -n 100 <router_gateway_ip>` shows `<1 ms` variance and `0%` loss ([Xplay CS2 Guide](https://xplay.gg/blog/cs2-lag-packet-loss-hit-reg-practical-fixes/)).
  * How to revert: Reset NIC adapter properties to defaults and disable router QoS/SQM.

### Step 3.2: 9950X3D Dual-CCD Thread Steering and Core Parking (Area 2)

* Change 3.2A: Verify Complete AMD 3D V-Cache Steering Stack in Windows 11
  * What it does: Ensures CS2 runs exclusively on CCD0 (Cores 0 to 7 / Threads 0 to 15 with 96 MB 2nd-Gen under-die 3D V-Cache) while parking CCD1 (Threads 16 to 31) to eliminate cross-CCD Infinity Fabric latency ([AMD CCD Optimizer Guide](https://www.computerheaven.net/blog/ccd-optimizer-ryzen-2026/)):
    1. Install the latest AMD AM5 Chipset Driver (`8.08.12.551` or newer as of late 2026; check `amd.com` for current release), which provides `AMD 3D V-Cache Performance Optimizer` (`amd3dvcacheSvc`) and `AMD Provisioning Packages Service` (handles dynamic core parking and detects CPU swaps across boots) ([VideoCardz 9950X3D Report](https://videocardz.com/newz/amd-confirms-chipset-driver-updates-and-new-features-for-ryzen-9-9950x3d-9900x3d)).
    2. If Windows was carried over from an Intel CPU or a single-CCD Ryzen without a clean OS install, uninstall old chipset drivers, reboot, run `powercfg -restoredefaultschemes` in Admin Command Prompt, and fresh-install the AMD Chipset Driver ([r/ryzen 9950X3D Core Parking Fix](https://www.reddit.com/r/ryzen/comments/1jynbos/how_i_fixed_core_parking_on_my_9950x3d_and_taichi/)).
    3. Set Windows Power Plan to `Balanced` (High/Ultimate Performance disables core parking by pinning minimum unparked cores to 100%; leave internal Processor Power Management min/max defaults untouched) ([w0a Ryzen X3D Guide](https://support.w0a.app/en/ryzen-x3d-game-bar-and-core-parking)).
    4. Set Windows `Game Mode = On`, update `Xbox` / `Game Bar` / `Gaming Services` in Microsoft Store, turn `Settings > Gaming > Captures > Record what happened = Off`, then inside CS2 press `Win+G` > Settings > General > check `Remember this is a game` (mandatory fallback because ~1/3 of games in Win11 24H2+ miss automatic Game Bar whitelist detection) ([VideoCardz 9950X3D Report](https://videocardz.com/newz/amd-confirms-chipset-driver-updates-and-new-features-for-ryzen-9-9950x3d-9900x3d)).
  * Expected impact: High (+15% to +35% on `1%` and `0.1%` lows if CCD1 was unparked).
  * Risk: None (native AMD/Microsoft mechanism; zero anti-cheat conflict).
  * How to verify: `services.msc` shows both AMD 3D V-Cache and Provisioning services Running; Resource Monitor / Task Manager shows Logical Processors 16 to 31 as `Parked` while CS2 is focused.
  * How to revert: Uncheck Remember this is a game in `Win+G`.

* Change 3.2B: BIOS CPPC Configuration and Stock Baseline Discipline
  * What it does: In BIOS (`Advanced > AMD CBS > SMU / NBIO Common Options`), set `CPPC = Enabled`, `CPPC Preferred Cores = Enabled`, and `CPPC Dynamic Preferred Cores = Driver` (never leave on `Auto`, which failed to engage dynamic parking on several X870E/B650 BIOS builds) ([r/ASRock 9950X3D CCD Thread](https://www.reddit.com/r/ASRock/comments/1jhxzfk/9950x3d_using_the_wrong_ccd/)).
    * `Driver` vs `Cache` vs `Frequency`: `Driver` dynamically prefers CCD0 in games and CCD1 in productivity ([r/AMDHelp CPPC Options](https://www.reddit.com/r/AMDHelp/comments/1nrt25b/are_you_looking_for_your_cppc_preferred_cores/)). On a pure gaming desktop, `Cache` permanently prioritizes CCD0 in firmware even if Game Bar glitches, though light background apps will also favor CCD0. Leave vendor `X3D Gaming Mode` / `X3D Turbo Mode` Disabled except as a 5-minute diagnostic test, because it disables all of CCD1 and disables SMT (turning your 16C/32T chip into 8C/8T).
    * Leave `-threads` out of CS2 launch options once core parking works ([FPSHeaven CS2 Launch Options](https://fpsheaven.com/blogs/news/best-cs2-launch-options)), and set PBO / Curve Optimizer to Auto/Stock during Phase 2 baseline testing.
  * Expected impact: High if BIOS `Auto` blocked CCD0 preference.
  * Risk: None.
  * How to verify: HWiNFO64 shows CCD0 cores taking all CS2 load at `5.2 to 5.5+ GHz` while CCD1 rests near `0 MHz` effective clock.
  * How to revert: Restore saved BIOS profile.

### Step 3.3: Clean RTX 5090 Driver State and Shader Cache Rebuild (Areas 5, 6, 8)

* What it does:
  1. Verify your NVIDIA Game Ready Driver version against current NVIDIA GeForce Driver Feedback threads: early 2025 RTX 50-series `570.xx to 572.xx` drivers suffered DSC/PCIe 5.0 black screens (addressed in `572.60+` and early card vBIOS updates) ([Tom's Hardware RTX 50 Black Screen Fix](https://www.tomshardware.com/pc-components/gpus/new-nvidia-geforce-driver-addresses-rtx-50-series-gpu-black-screen-issues)), while in late-2026 `616.xx to 621.xx` releases, `616.56` caused desktop flicker (fixed in `616.92` / `617.42`) and `621.47` introduced multi-monitor G-Sync window-binding quirks ([NVIDIA 621.47 Forum Thread](https://www.nvidia.com/en-us/geforce/forums/game-ready-drivers/13/593486/-/)).
  2. Clean Install Sequence: Download DDU, a known-stable WHQL NVIDIA driver, and your AMD Chipset Driver; disconnect Ethernet, boot Safe Mode, run DDU (Clean and restart), install the NVIDIA driver, immediately disable NVIDIA App Overlay and Game Filters/Photo Mode (a known source of 5 to 15% frametime loss), verify AMD Chipset Driver, reconnect Ethernet, and reboot ([Hypertune CS2 Guide](https://hypertune.gg/games/cs2)).
  3. Rebuild Shader Caches Once: Close Steam, temporarily set NVCP `Shader Cache Size = Disabled` (Apply), empty `%LOCALAPPDATA%\NVIDIA\DXCache`, `%LOCALAPPDATA%\NVIDIA\GLCache`, and `...\Steam\steamapps\shadercache\730\`, set NVCP `Shader Cache Size = Unlimited`, reboot, verify CS2 files in Steam, and run 2 warm-up benchmark passes ([Steam CS2 Shader Rebuild](https://steamcommunity.com/app/730/discussions/0/594029764725123366/)).
* Expected impact: High for Round-1 / first-utility stutters; Medium for steady-state 0.1% lows.
* Risk: Low (normal 2-minute shader compilation during first warm-up run).
* How to verify: Back-to-back runs 2 and 3 of `map_workshop 3240880604` produce tight, repeatable `0.1%` lows with zero grenade hitches.
* How to revert: Clean-install previous driver version.

### Step 3.4: BIOS Firmware, AM5 DDR5 1:1 Setup, and FACEIT Security Compliance (Areas 3, 4, 5, 11)

* Change 3.4A: AGESA Update, PCIe 5.0 Verification, Global C-States, and FACEIT Requirements
  * What it does:
    * Updates motherboard BIOS to current stable `AGESA 1.3.x` (verify board-specific feedback first) ([WebPCDesigns DDR5 Guide](https://webpcdesigns.com/blog/ddr5-overclocking-guide)).
    * Verifies RTX 5090 runs at `PCIe x16 5.0 @ x16 5.0` under GPU-Z's `?` render load test (if using a PCIe 4.0 vertical riser cable, manually lock primary `PCIEX16` to `Gen4` in BIOS to stop Gen5 CRC link-retraining stutters and black screens) and confirms native `12V-2x6` cable sits completely flush with `>=11.80V` under load in HWiNFO64.
    * Keeps `Global C-States = Enabled` (required for parking/boost) and `Above 4G Decoding + Re-Size BAR = Enabled` in BIOS while leaving CS2's NVIDIA driver ReBAR profile at `Default (Off)` ([papastrumpf CS2 NVIDIA Profile](https://github.com/papastrumpf/cs2-config/blob/main/docs/nvidia-profile.md)). Disable unused onboard iGPU only if no monitor/encoder uses it.
    * Preserves 2026 FACEIT Anti-Cheat Compliance: Do NOT disable `fTPM 2.0`, `UEFI Secure Boot`, `SVM`, `IOMMU (AMD-Vi)`, or `VBS` if you play FACEIT—FACEIT now enforces Windows 11, TPM 2.0, Secure Boot, and IOMMU + VBS across nearly all accounts (plus HVCI / Memory Integrity on flagged/high-Elo accounts) ([FACEIT Security Rollout](https://www.faceit.com/en/news/faceit-rollout-of-tpm-secure-boot-iommu-and-vbs), [HYPERPC FACEIT 2026 Guide](https://hyperpc.ae/company/blog/faceit-iommu-vbs-requirements)). Zen 5's hardware GMET keeps VBS/HVCI cost on 9950X3D down to ~1 to 3%; check status in `msinfo32`.
  * Expected impact: Medium to High (prevents riser stalls, AGESA bugs, and FACEIT launch blocks).
  * Risk: Low (save BIOS profile to USB before flashing).
  * How to verify: GPU-Z shows `x16 5.0` (or clean `4.0` on riser); FACEIT AC launches with zero security warnings.
  * How to revert: Reflash prior BIOS via USB BIOS Flashback or restore saved profile.

* Change 3.4B: AM5 DDR5 Sweet-Spot Configuration (Area 3)
  * What it does: Installs 2 DIMMs only in slots `A2` and `B2` (4 DIMMs severely degrade AM5 signal integrity), enables EXPO at `DDR5-6000` or `DDR5-6200 CL28 to CL30`, explicitly locks `UCLK DIV1 MODE = UCLK=MEMCLK` (`1:1`), sets `FCLK = 2000 MHz` (for 6000) or `2067 MHz` (for 6200), and clamps `VSOC` manually to `1.20V to 1.25V` (`<=1.30V` max) ([WebPCDesigns DDR5 Guide](https://webpcdesigns.com/blog/ddr5-overclocking-guide), [ASUS ROG AM5 DDR5 Guide](https://rog-forum.asus.com/t5/7-performance-tuning/ddr5-on-am5-for-gaming/td-p/1141566)). DDR5-8000 in `2:1` mode halves `UCLK` to `2000 MHz`, adding controller latency that rarely beats 6000 to 6200 `1:1` once CCD0's 96 MB 3D V-Cache absorbs most L3 misses.
  * Expected impact: High if RAM was stuck at JEDEC 4800 or `Auto` silently dropped `UCLK` to `2:1`.
  * Risk: Low at EXPO 6000 `1:1`.
  * How to verify: ZenTimings / HWiNFO64 shows `MCLK = UCLK = 3000/3100 MHz`, `FCLK = 2000/2067 MHz`, `VSOC <= 1.25V`, and `0` WHEA errors.
  * How to revert: Load JEDEC defaults in BIOS.

### Step 3.5: Display Link, Frame Cap/Sync Strategy, and CS2 Video Settings at 3440x1440 360 Hz (Areas 6, 7, 8, 12)

* Change 3.5A: DisplayPort 2.1 Bandwidth, DSC, OLED Care, and Second Monitor Isolation
  * What it does:
    * `3440x1440 @ 360 Hz` 10-bit RGB requires ~56 to 60 Gbps. On 2026 `DP 2.1a UHBR20` (80 Gbps) 34-inch QD-OLED monitors such as [ASUS ROG Swift PG34WCDN](https://rog.asus.com/us/monitors/32-to-34-inches/rog-swift-oled-pg34wcdn/), [MSI MEG X 34"](https://us-store.msi.com/MEG-X), and [AOC Agon Pro AGP346UCSD](https://www.club386.com/aoc-agon-pro-agp346ucsd-review/), pairing your RTX 5090 with a VESA-certified `DP80` cable runs uncompressed with DSC Off ([DisplayNinja DP 2.1 Guide](https://www.displayninja.com/what-is-displayport-2-1/)). On `DP 2.1 UHBR13.5` (54 Gbps) panels such as [MSI MPG 341CQR QD-OLED X36](https://www.reddit.com/r/ultrawidemasterrace/comments/1s6bocb/review_msi_mpg_341cqr_qdoled_x36_after_a_month_of/) or on DP 1.4 / HDMI 2.1, DSC engages for 10-bit 360 Hz. DSC adds `<0.5 us` latency (imperceptible), and RTX 5090 Blackwell supports DSR/DLDSR even with DSC active; match Windows Desktop resolution, 360 Hz refresh rate, and 8-bit SDR color to CS2 so Fullscreen Exclusive Alt-Tabbing is instant.
    * Confirm `360 Hz` active in Windows Advanced Display, NVCP, and CS2 Video settings. On OLED, disable G-Sync/VRR if dark tunnels flicker; on IPS, use the monitor's tuned Fast overdrive (one step below Extreme) ([FragForge Input Lag Guide](https://fragforge.app/blog/reduce-input-lag-cs2)). Disable Discord Hardware Acceleration or unplug Monitor 2 if mixed-refresh video playback causes hitches on Monitor 1 ([GoneTech RTX 5090 Discord Fix](https://www.gonetech.net/blog/discord-4k-144hz-black-screen-rtx-5090-5080/)).
  * Expected impact: High if stuck below 360 Hz or suffering multi-monitor/OLED VRR flicker.
  * Risk: None.
  * How to verify: Monitor hardware OSD confirms `360 Hz` and instant Alt-Tab.
  * How to revert: Re-enable G-Sync/HDR or reconnect Monitor 2.

* Change 3.5B: Frame Sync Strategy + CS2 Video Profile (`DX11`, `Reflex` vs `-noreflex`, Visibility vs Smoke Lows)
  * What it does:
    * Pick ONE Sync Strategy:
      1. Strategy A (Minimum Latency & Zero OLED VRR Flicker — Recommended Competitive Default): NVCP G-Sync `Off`, NVCP V-Sync `Force Off`, CS2 V-Sync `Disabled`, Fullscreen Exclusive, `fps_max 0`, and A/B test in-game `NVIDIA Reflex = Enabled` (never `+ Boost` if `Prefer Maximum Performance` is set on the `cs2.exe` NVCP profile) against `-noreflex` + NVCP `Max Frame Rate = 480` + `Low Latency Mode = On` in CapFrameX ([SmoothWizard CS2 Reflex Guide](https://smoothwizard.com/tutorials/cs2-nvidia-reflex-latency/), [GRIND CS2 Optimizer](https://fgrind.com/optimizer/)).
      2. Strategy B (Zero-Tear VRR Smoothness): NVCP G-Sync `On (Fullscreen Only)`, NVCP V-Sync `On`, CS2 V-Sync `Disabled`, CS2 `NVIDIA Reflex = Enabled` (auto-caps at $\text{Hz} - (\text{Hz}^2 / 4096) \approx 327\text{ to }328\text{ FPS}$ at 360 Hz so frames never hit V-Sync backpressure) ([Hypertune CS2 Pro Settings](https://hypertune.gg/games/cs2)).
    * Render API & Aspect Ratio: Keep `DirectX 11` default (cleaner frametimes and lower latency on NVIDIA than `-vulkan`) ([Turbosmurfs CS2 Launch Options](https://turbosmurfs.gg/article/cs2-launch-options)). Native `21:9` (`3440x1440`) grants ~121-degree horizontal peripheral FOV (pull HUD inward with `safezonex 0.85`; note LAN tournaments standardize on 16:9), whereas `16:9` black bars (`2560x1440`) or `4:3` stretched within a 16:9 viewport matches tournament muscle memory.
    * Competitive CS2 Advanced Video Settings: `Boost Player Contrast = Enabled`, `MSAA = 2x or 4x` (`CMAA2` for absolute max smoke FPS; avoid `8x`), `Global Shadow Quality = High` + `Dynamic Shadows = All` (mandatory to see indoor/outdoor enemy shadows early), `Model/Texture = Medium`, `Texture Filtering = Anisotropic 4x`, `Shader Detail = Low`, `Particle Detail = Low` (protects smoke/molly lows), `Ambient Occlusion = Medium` (corner contact shadows) or `Disabled`, `HDR = Quality` (prevents dark smoke banding), `FidelityFX Super Resolution = Disabled` (and never enable driver Smooth Motion / Frame Generation).
  * Expected impact: High on smoke/molly 1% lows, enemy visibility, and click-to-photon latency.
  * Risk: None.
  * How to verify: CapFrameX + FrameView confirm `PCL < 5.5 ms` (Strategy A) and `GPU Busy < 2.2 ms` during multi-smoke executes.
  * How to revert: Restore CS2 profile in NVCP and delete `...\Steam\userdata\<ID>\730\local\cfg\cs2_video.txt`.

## 4. Phase 3: Medium and Low-Impact Fine-Tuning (Windows 11, Input, Audio, and Storage)

* Step 4.1: Windows 11 Build, HAGS, Fullscreen Optimizations, Audio DPC, and NVMe Hygiene (Area 5)
  * What it does:
    * Confirms Windows 11 24H2 (`26100.xxxx`) or 25H2 (`26200.xxxx`) via `winver` so AMD Zen 5 branch-prediction optimizations are active ([Pureinfotech AMD Win11 Guide](https://pureinfotech.com/boost-gaming-performance-amd-windows-11/)).
    * Leaves `Optimizations for Windowed Games = On` and leaves `Disable fullscreen optimizations` UNCHECKED on `cs2.exe` (modern DX11 flip-model has zero overhead and preserves Game Bar X3D detection) ([GRIND CS2 Optimizer](https://fgrind.com/optimizer/)). Keep `HAGS = On` as baseline and test `Off` only if CapFrameX shows scheduler spikes.
    * Disables unused `NVIDIA High Definition Audio` endpoints in Device Manager (if using a USB DAC/headset) to remove GPU HDMI/DP audio interrupt spikes, adds the CS2 Steam folder to Windows Defender Exclusions, and maintains `>20%` free space + active TRIM (`fsutil behavior query DisableDeleteNotify` = `0`) on your NVMe SSD. Windows visual/transparency effects have negligible impact in Fullscreen Exclusive.
  * Expected impact: Low to Medium (High if `NVIDIA HD Audio` or Defender real-time scanning caused periodic hitches).
  * Risk: Low.
  * How to verify: LatencyMon stays `<400 us` across 5 minutes.
  * How to revert: Re-enable audio device in Device Manager; remove Defender folder exclusion.

* Step 4.2: Mouse Polling Rate, USB Port Routing, and Peripheral Software Cleanup (Area 10)
  * What it does: Drops mouse (and Hall-Effect keyboard) polling rate to `1000 Hz` or `2000 Hz`—because CS2 samples view angles once per rendered frame (~2.0 ms at 500 FPS), `4000/8000 Hz` saves `<0.5 ms` while multiplying USB IRQ load 4x to 8x on CPU Core 0 and degrading CS2 `0.1%` lows during fast flicks ([FragForge Input Lag Guide](https://fragforge.app/blog/reduce-input-lag-cs2), [Steam High-End CS2 Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3619980354)). Plug dongles into rear CPU-connected motherboard USB ports (away from 2.4 GHz Wi-Fi), disable USB Selective Suspend, save profiles to onboard mouse/keyboard memory, close Synapse/G Hub/iCUE/Armoury Crate completely, and verify Windows Pointer Speed `6/11` with `Enhance pointer precision = Off`.
  * Expected impact: High if using 4000/8000 Hz polling with resident RGB apps; Low if already at 1000 Hz onboard.
  * Risk: None.
  * How to verify: Rapid figure-8 mouse swipes during CapFrameX capture cause zero `0.1%` low collapse.
  * How to revert: Restore higher polling rate in hardware configurator.

## 5. Phase 4: Advanced and Optional Tuning (With Mandatory Stability Protocols)

1. Deterministic CCD Steering via Process Lasso `CPU Sets` (Area 2)
   * What it does: If background streaming (`OBS`) or heavy multi-app usage interferes with Game Bar parking, set BIOS `CPPC Dynamic Preferred Cores = Frequency` and Windows `Game Mode = Off`, then configure Process Lasso `CPU Sets` (NEVER hard `CPU Affinity`, which FACEIT AC blocks or starves engine worker threads) so `cs2.exe` uses Threads `0 to 15` (CCD0) while `obs64.exe`, `Discord.exe`, and browsers use Threads `16 to 31` (CCD1) ([r/hardware 9950X3D Process Lasso Test](https://www.reddit.com/r/hardware/comments/1jgyu9k/9950x3d_benchmarked_with_process_lasso_vs_game/)).
   * Expected impact: Medium under heavy multitasking/streaming; Risk: Low when strictly using `CPU Sets`; Revert: Clear `CPU Sets` rules, set BIOS `Driver` + `Game Mode = On`.
2. Secondary DDR5 Timings + Memory Context Restore (Area 3)
   * What it does: On Hynix A-die/M-die `1:1` 6000 to 6200 kits, tightening `tRFC` (~160 ns = `480` at 6000), `tRRDS/tRRDL/tFAW` (`8/8/32`), and `tREFI` (`50000` ONLY if DIMM SPD Hub temp stays `<50 C` under RTX 5090 exhaust!) yields +3 to 6% in CS2 lows ([WebPCDesigns DDR5 Guide](https://webpcdesigns.com/blog/ddr5-overclocking-guide), [r/overclocking AM5 Guide](https://www.reddit.com/r/overclocking/comments/1kdhqbm/foolproof_ddr5_overclocking_guide_for_am5_focus/)). Keep `Memory Context Restore (MCR)` and `Power Down Enable` BOTH Disabled while tuning; once validated, enable BOTH together for fast ~12s boots without mismatched MCR BSODs ([LaptopJudge MCR Guide](https://laptopjudge.com/memory-context-restore-fix-slow-am5-boot-times/)).
   * Mandatory Stability Test: 3 to 6 cycles of `TestMem5 (anta777 absolut)` or `Karhu (>10,000%)` + 1 to 2 hours of `y-cruncher VT3` + 20-minute GPU heat-soak check with `0` errors and `0` `WHEA Event ID 19` logs. Revert: Load EXPO-only profile.
3. Conservative Per-Core Curve Optimizer on CCD0 (Area 2)
   * What it does: `PBO Scalar = 1x`, conservative `-10` to `-15` negative CO on CCD0 cores only (+2 to 4% clocks).
   * Mandatory Stability Test: Overnight `CoreCycler` (SSE + AVX2) and 1-hour `OCCT Core Cycling` with `0` `WHEA Event ID 18` warnings (unstable negative CO causes random mid-round transition freezes). Revert: Set PBO to `Auto/Disabled`.

## 6. Recommended Final Configuration Summary

### 6.1 BIOS, Windows 11, and NVIDIA Profile Settings
| Layer | Setting | Target Value | Technical Reason |
|---|---|---|---|
| BIOS | AGESA / BIOS | Latest stable `AGESA 1.3.x` | Zen 5 scheduling, EXPO 1.2, and CPPC fixes |
| BIOS | CPPC & Preferred Cores | `Enabled` + `Dynamic = Driver` (or `Cache`) | Steers `cs2.exe` to CCD0 3D V-Cache reliably |
| BIOS | X3D Gaming/Turbo Mode | `Disabled` | Avoids crippling 9950X3D to 8C/8T |
| BIOS | Global C-States | `Enabled` | Required for CCD1 parking and max single-core boost |
| BIOS | RAM / UCLK / FCLK / VSOC | `EXPO 6000-6200`, `UCLK=MEMCLK` (1:1), `FCLK 2000-2067`, `VSOC 1.20-1.25V` | Minimum IMC latency without `2:1` penalty or SoC overvolt |
| BIOS | MCR & Power Down | Both `Disabled` tuning -> Both `Enabled` stable | Fast POST without training corruption |
| BIOS | fTPM 2.0 / Secure Boot / IOMMU | `Enabled` | Mandatory for 2026 FACEIT Anti-Cheat |
| Win 11 | Power Plan & Game Mode | `Balanced` + `Game Mode = On` | Enables dynamic CCD1 core parking |
| Win 11 | Game Bar (`Win+G`) | Installed, Capture `Off`, `Remember this is a game = Checked` | Guarantees AMD 3D V-Cache service detects `cs2.exe` |
| Win 11 | `cs2.exe` Fullscreen Opt. | `Unchecked (Default)` | Native DX11 Independent Flip + preserves Game Bar hook |
| NVIDIA | App Overlay & Game Filters | `Off` | Eliminates overlay hook FPS/frametime drops |
| NVIDIA | Power Mgmt / Shader Cache | `Prefer Max Performance` (`cs2.exe` only) / `Unlimited` | Steady boost clocks in lulls; prevents shader eviction |
| NVIDIA | Sync Strategy (360 Hz) | Strategy A: G-Sync & V-Sync `Off` \| Strategy B: G-Sync `Fullscreen` + V-Sync `On` | Strategy A = min lag & no OLED flicker; B = tear-free ~327 FPS |

### 6.2 CS2 Video Settings, Launch Options, and `autoexec.cfg`
* Steam Launch Options: `+exec autoexec.cfg` *(append `-noreflex` only if faster in your CapFrameX A/B run; never use `-allow_third_party_software`)*
* CS2 Video (`3440x1440 @ 360 Hz`, `DX11`, `Fullscreen`): `Wait for Vertical Sync = Disabled`, `NVIDIA Reflex = Enabled` (test vs `-noreflex`), `Boost Player Contrast = Enabled`, `MSAA = 2x or 4x`, `Global Shadow Quality = High`, `Dynamic Shadows = All`, `Model/Texture = Medium`, `Texture Filtering = Anisotropic 4x`, `Shader Detail = Low`, `Particle Detail = Low`, `Ambient Occlusion = Medium`, `HDR = Quality`, `FSR = Disabled`.
* File path `...\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\autoexec.cfg`:

```cfg
fps_max "0"
fps_max_ui "120"
rate "786432"
cl_net_buffer_ticks "0"
mm_dedicated_search_maxping "55"
safezonex "0.85"
cl_hud_telemetry_frametime_show "2"
cl_hud_telemetry_ping_show "2"
cl_hud_telemetry_net_misdelivery_show "2"
cl_hud_telemetry_net_quality_graph_show "2"
cl_hud_telemetry_serverrecvmargin_graph_show "1"
host_writeconfig
```

## 7. Myths, Outdated CS:GO Tweaks, and Harmful Advice to Ignore (Area 13)

* High Performance / Ultimate Performance Power Plan: Prevents CCD1 from parking on 9950X3D, causing cross-CCD Infinity Fabric stutters ([w0a Ryzen X3D Guide](https://support.w0a.app/en/ryzen-x3d-game-bar-and-core-parking)).
* Removing Xbox Game Bar / `Microsoft.GamingServices`: Breaks Game Bar game detection required by `AMD 3D V-Cache Performance Optimizer` in `Driver` mode ([VideoCardz 9950X3D Report](https://videocardz.com/newz/amd-confirms-chipset-driver-updates-and-new-features-for-ryzen-9-9950x3d-9900x3d)).
* Disabling fTPM, Secure Boot, IOMMU, or VBS for "FPS": Immediately blocks FACEIT Anti-Cheat from launching in 2026 ([FACEIT Security FAQ](https://support.faceit.com/hc/en-us/articles/23117181142556-Windows-Security-Requirements-FAQ)).
* Disabling HPET in BIOS / `bcdedit useplatformclock` Tweaks: Windows 11 already uses invariant TSC natively; forcing platform clock parameters adds timer overhead or drift, while disabling Device Manager HPET only alters LatencyMon reporting ([RepairBadTweaks Documentation](https://github.com/zoicware/RepairBadTweaks/blob/main/README.md)).
* Background Timer Resolution Apps (`ISLC` / `TimerResolution.exe`): Windows 11 scopes `timeBeginPeriod()` per-process (`15.625 ms` system default unless kernel registry `GlobalTimerResolutionRequests = 1` is added), and CS2 already manages high-resolution waitable timers while focused ([William's Blog Win11 Timer Analysis](https://williamsmale.com/blog/tech/windows-11-lying-to-games/), [valleyofdoom PC-Tuning Research](https://github.com/valleyofdoom/PC-Tuning/blob/main/docs/research.md)).
* Magic `Win32PrioritySeparation` Values & Registry/Debloat Scripts: Win11 24H2 revised quantum tables (`0x02` default already boosts foreground windows 3:1), and debloat packs frequently break `MMCSS`, Store/Gaming Services, or NIC QoS.
* `-high` and `-allow_third_party_software` Launch Flags: `-high` starves audio/USB threads; `-allow_third_party_software` disables Trusted Mode and lowers Valve Trust Factor.
* Dead CS:GO Flags and Netcode Cvars: `-novid`, `-nojoy`, `-tickrate 128`, `-d3d9ex`, `cl_forcepreload`, `cl_interp`, `cl_interp_ratio`, `cl_updaterate`, `cl_cmdrate`, and `net_graph 1` are non-functional or locked in CS2 ([Tradeit CS2 Interp Guide](https://tradeit.gg/blog/cs2-interp-settings/), [FPSHeaven Launch Options](https://fpsheaven.com/blogs/news/best-cs2-launch-options)).
* Disabling Shader Cache or Lowering Shadows to Low: Turning Shader Cache Off guarantees constant compilation hitches; setting Shadows to Low / Sun Only forfeits crucial enemy shadow intel for negligible gain on an RTX 5090.

## 8. Verification Checklist

* [ ] Console `status` + `net_print_sdr_ping_times` confirm matchmaking locks onto your ~50 ms regional SDR relay (`mm_dedicated_search_maxping 55`) with `<3 ms` jitter and `0.0%` missed ticks.
* [ ] Waveform Bufferbloat test scores Grade A/A+ over wired Ethernet with NIC EEE disabled.
* [ ] Resource Monitor / Task Manager shows Logical Processors `16 to 31 = Parked` while CS2 has foreground focus, and CCD0 boosts to `5.2 to 5.5+ GHz`.
* [ ] ZenTimings / HWiNFO64 confirm `MCLK = UCLK` (`1:1`), `VSOC <= 1.25V`, DIMM SPD Hub `<50 C`, RTX 5090 `PCIe x16 5.0` (`>=11.80V` on `12V-2x6`), and `0` `WHEA` errors.
* [ ] Monitor hardware OSD reads `360 Hz` with zero 3-second Alt-Tab blackouts and zero OLED VRR flicker.
* [ ] LatencyMon 5-minute run reports max DPC/ISR `<400 to 500 us`.
* [ ] Aggregated 3-run CapFrameX Dust2 + Smoke Demo shows improved `1% Low (P1)`, `0.1% Low (P0.1)`, and FrameView `PCL < 5.5 ms` compared to Phase 1 baseline.

## 9. Missing Telemetry Intake List (Paste to Complete Your Custom Audit)

To pinpoint your exact routing hop and verify zero secondary hardware bottlenecks, reply with:
1. Output of `net_print_sdr_ping_times` and `status` (copy the SDR relay lines, excluding your SteamID/IP if preferred) from both a 50 ms match and an 80 to 100 ms match, plus whether this occurs in Valve Premier, FACEIT, or both.
2. CS2 Detailed Telemetry numbers at 80 to 100 ms: `Ping`, `Peak Jitter (ms)`, `Upstream/Downstream Missed Ticks (%)`, and your current `Settings > Game > Damage Prediction` and `Buffering` settings.
3. Exact Motherboard + BIOS/AGESA (`msinfo32`), RAM kit + ZenTimings (`MCLK`, `UCLK`, `FCLK`, `VSOC`), Monitor exact model + cable (`DP 2.1 UHBR20` vs `UHBR13.5` / `HDMI 2.1`) + Second Monitor Hz, PSU model, Mouse polling rate, Windows build (`winver`), NVIDIA driver version, and AMD Chipset driver version.
4. CapFrameX 3-run aggregated summary on `map_workshop 3240880604` (`Avg`, `P1`, `P0.1`, `Avg GPU Busy` vs `Avg Frame Time`), whether Threads 16 to 31 show `Parked` during CS2, HWiNFO64 `WHEA` error count, and LatencyMon highest DPC/ISR driver (`us`).

## Sources

* [Gear-Rank: CS2 Sub-Tick Network Buffer & Telemetry Guide (2026)](https://gear-rank.com/guides/cs2-subtick-network-buffer-telemetry-guide)
* [Arrive: Fix CS2 Lag, Packet Loss & Damage Prediction Cutoff](https://arrive.gg/blog/how-to-fix-lag-in-counter-strike-2/)
* [Skin.Club: How to Fix Net Jitter & SDR Relay Routing in CS2 (2026)](https://community.skin.club/en/articles/how-to-fix-net-jitter-cs2)
* [Xplay: CS2 Lag, Packet Loss, `net_print_sdr_ping_times` & Hit-Reg Fixes](https://xplay.gg/blog/cs2-lag-packet-loss-hit-reg-practical-fixes/)
* [BLAST.tv: CS2 Damage Prediction Analysis & Pro Configs](https://blast.tv/cs/news/damage-prediction-in-cs2)
* [w0a: Ryzen X3D Settings (9950X3D BIOS, Game Bar & Core Parking)](https://support.w0a.app/en/ryzen-x3d-game-bar-and-core-parking)
* [ComputerHeaven: AMD CCD Optimizer & Chipset Driver 8.08.12.551 Guide (2026)](https://www.computerheaven.net/blog/ccd-optimizer-ryzen-2026/)
* [WebPCDesigns: AM5 DDR5 Overclocking, AGESA 1.3.x & Timings Guide (2026)](https://webpcdesigns.com/blog/ddr5-overclocking-guide)
* [FACEIT Official: TPM 2.0, Secure Boot, IOMMU & VBS Rollout](https://www.faceit.com/en/news/faceit-rollout-of-tpm-secure-boot-iommu-and-vbs)
* [Hypertune: CS2 Pro Settings, 360 Hz Reflex Cap & Shader Cache](https://hypertune.gg/games/cs2)
* [papastrumpf: CS2 NVIDIA Driver Profile Reference](https://github.com/papastrumpf/cs2-config/blob/main/docs/nvidia-profile.md)
* [Ark0N: CS2 CapFrameX Benchmark Automation (`map_workshop 3240880604`)](https://github.com/Ark0N/-CS2-Benchmark-Automation)
* [William's Blog: Windows 11 Per-Process Timer Resolution & `GlobalTimerResolutionRequests`](https://williamsmale.com/blog/tech/windows-11-lying-to-games/)
