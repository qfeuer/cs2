# CS2 Optimization Guide: Ryzen 9 9950X3D + RTX 5090 at 3440x1440 360 Hz

This guide assumes Windows, BIOS and the NVIDIA driver are already set up correctly. Work through the steps in order and change only one thing per test, so you know what actually helped.

Order: Baseline → CPU check → NVIDIA profile → CS2 video → Config → Everything else on your PC → Network and high ping → Re-test.

## Step 1. Measure where you start (10 minutes)

1. In CS2, go to Settings &gt; Game &gt; Telemetry and set these to Always:
   
   * Show frame time and FPS
   * Show ping
   * Show network problems (ticks missed due to loss / jitter)
   * Use the detailed network quality display
   * Show network jitter / misdelivery graph
2. How to read it: the left FPS number is your slowest recent frame. If it jumps, the problem is your PC. If the network line or the jitter graph jumps, it's your connection.
3. Pick one test you can repeat exactly: the same deathmatch, or the same demo round with lots of smokes and mollies. Ignore the first 2 minutes, because shaders are still being built.
4. Write down your average FPS, your worst frame time, your ping, missed ticks and peak jitter. If you have it, also record the 1% and 0.1% lows with CapFrameX.

## Step 2. Check that CS2 runs on the cache cores (2 minutes)

Even when Windows is set up correctly, this is the most common cause of stutter on a 9950X3D. Only one of its two 8-core chiplets has the extra 3D V-Cache, and games should run there.

1. With CS2 open in a match, press Win+R, type `resmon`, and open the CPU tab.
2. CPU 0–15 should be doing the work and CPU 16–31 should show "Parked".
3. If they aren't parked, press Win+G in game, open Settings &gt; General, and tick "Remember this is a game". Then restart CS2.

## Step 3. NVIDIA Control Panel

Display settings:

* Resolution: 3440x1440 at 360 Hz. Use 10 bpc if it's offered at 360 Hz, otherwise 8 bpc is fine.
* Set up G-SYNC: Enable for full screen mode.
* Adjust desktop size and position: No scaling, performed on the GPU.

3D settings, in the cs2.exe program profile:


| Setting                     | Value                                                           |
| --------------------------- | --------------------------------------------------------------- |
| Monitor Technology          | G-SYNC                                                          |
| Vertical sync               | On. It's only active together with G-Sync; turn it off in game. |
| Low Latency Mode            | Off. Reflex in CS2 overrides it.                                |
| Max Frame Rate              | Off. Reflex sets the cap.                                       |
| Power management mode       | Prefer maximum performance                                      |
| Shader Cache Size           | Driver default or Unlimited (never Off)                         |
| Texture filtering – Quality | High performance                                                |
| Preferred refresh rate      | Highest available                                               |
| Threaded optimization       | Auto                                                            |


With G-Sync, V-Sync and Reflex on at 360 Hz, CS2 automatically caps you at about 324–330 FPS. Valve recommends this combination: it's the smoothest option and has the lowest latency.

## Step 4. CS2 video settings (3440x1440, 360 Hz, RTX 5090)


| Setting                     | Recommendation                                                          | Why                                    |
| --------------------------- | ----------------------------------------------------------------------- | -------------------------------------- |
| Display Mode                | Fullscreen (if you still get hitches, compare with Fullscreen Windowed) | Avoids the Windows desktop compositor  |
| Resolution / Refresh        | 3440x1440 / 360 Hz. Check it, because CS2 sometimes picks a lower rate. | Easy to miss                           |
| Boost Player Contrast       | Enabled                                                                 | Makes players easier to see            |
| Wait for Vertical Sync      | Disabled (V-Sync is already on in the NVIDIA Control Panel)             | Avoids applying V-Sync twice           |
| NVIDIA Reflex               | Enabled. Try Enabled + Boost and keep whichever feels better.           | Lower input lag                        |
| MSAA                        | 4x or CMAA2                                                             | Costs your GPU almost nothing          |
| Global Shadow Quality       | High                                                                    | Player shadows give away positions     |
| Dynamic Shadows             | All                                                                     | Same reason                            |
| Model / Texture Detail      | Medium–High                                                             | Easy for your GPU                      |
| Texture Filtering           | Anisotropic 4x–16x                                                      | Practically free                       |
| Shader Detail               | Low                                                                     | Cleaner image, fewer frame-time spikes |
| Particle Detail             | Low                                                                     | Lighter smoke and molly effects        |
| Ambient Occlusion           | Disabled                                                                | No competitive value                   |
| High Dynamic Range          | Performance                                                             | Fewer frame-time spikes                |
| FidelityFX Super Resolution | Disabled                                                                | Blurs the image, and you don't need it |


On 21:9 vs 4:3 stretched: native 21:9 gives you a wider field of view. Stretched is personal preference, and some tournaments restrict it.

## Step 5. Launch options and autoexec

Launch options (Steam &gt; CS2 &gt; Properties). Keep these minimal:

```
-novid +exec autoexec
```

* Don't use `-high` or `-threads`. Neither is a proven fix, and both can cause stutter.
* Never use `-allow_third_party_software`, because it lowers your trust factor.
* Add `-vulkan` only if you've tested it against DX11 and Vulkan is better for you.

autoexec.cfg. Put it in `...\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\`:

```
// --- performance ---
fps_max 0                      // Reflex+G-Sync caps automatically; or e.g. 330 if not using the G-Sync method
fps_max_ui 120                 // limit menu FPS
m_rawinput 1

// --- network ---
rate 786432                    // max bandwidth
cl_net_buffer_ticks 0          // no extra buffering; raise to 1 only if telemetry shows loss/jitter (see Step 7)
mm_dedicated_search_maxping 60 // set just above your ping to the nearest datacenter (see Step 7)

// --- telemetry (2 = always) ---
cl_hud_telemetry_frametime_show 2
cl_hud_telemetry_ping_show 2
cl_hud_telemetry_net_misdelivery_show 2
cl_hud_telemetry_net_quality_graph_show 2

host_writeconfig
```

Some command names change between CS2 updates. If one doesn't work, check it in the console with `find <name>`. Old CS:GO network commands like `cl_interp`, `cl_interp_ratio` and `cl_updaterate` don't do what old guides claim in CS2, so you can drop them.

If you don't use G-Sync and prefer to run uncapped with tearing: set `fps_max` 10–20 FPS below what you can hold in busy fights. Don't use the highest number you see in an empty map.

## Step 6. Everything else on your PC

1. Mouse: test at 1000 Hz first. 4K/8K polling costs CPU on Windows. If 1000 Hz is smoother, keep it, or try 2000 Hz.
2. Plug the mouse and keyboard into the rear motherboard USB ports, not a hub or front panel.
3. Peripheral software: save your settings to the mouse's onboard memory, then close G Hub, Synapse, iCUE, Armoury Crate and other RGB apps.
4. Overlays: turn off the NVIDIA App overlay and Instant Replay. Also turn off the Discord overlay, and the Steam overlay too if you don't use it.
5. Second monitor: play one match with it unplugged or with nothing playing on it. Video on a screen with a different refresh rate is a common cause of micro-stutter.
6. Background: pause Steam downloads, OneDrive, Windows Update, browser video and Wallpaper Engine.
7. Voice hitch: if you hitch the first time you push-to-talk, turn on "Streamlined Push to Talk".

## Step 7. Network and high ping: "50 ping feels instant, 80–100 ping feels about 300 ms behind"

### Why it happens

Going from 50 to 80–100 ms should only add about 30–50 ms. If it feels far worse than that, several things are stacking up:

1. Damage Prediction turns itself off at high ping. With prediction on, CS2 plays hit sounds, blood and kill ragdolls as soon as you shoot. At high or unstable ping, CS2 switches it off, so you wait for the full round trip to the server before you see the hit. This is the main reason shots go from feeling instant to feeling late, rather than getting gradually worse.
2. Interpolation and buffering. Your view of other players is always slightly behind the server. Every packet of "Buffering to smooth over packet loss / jitter" adds about 16 ms on top of that (at 64 tick).
3. Jitter and missed ticks. A connection that swings between, say, 70 and 130 ms feels worse than a steady 100. Late packets get dropped, and the game corrects positions after the fact.
4. A distant datacenter or a bad route. A server that's 80–100 ms away is usually in another region, and the route there often has more jitter than your nearest server. Your ISP's route to Valve's network may not be the shortest.
5. Peeker's advantage grows with ping. The higher your ping, the longer you stay visible to the other player after you've already stepped back, so you die behind walls more.

Rough budget for seeing a hit at 90 ms ping without prediction: 90 ms round trip, plus about 30 ms of interpolation, plus about 16 ms per buffering packet, plus a few ms of frame and display time. That's 140 ms or more on a clean connection. With jitter spikes or missed ticks on top, it can feel like 200–300 ms.

### What to do, in order

1. Prefer the closest servers. Go to Settings &gt; Game &gt; Max Acceptable Matchmaking Ping (console: `mm_dedicated_search_maxping`). The slider lists your ping to nearby datacenters. Set it just above your ping to the nearest one or two, for example 55–65 if your best is 50. Queues can get longer. If no server is under the limit, CS2 still places you on the nearest one.
2. Check Damage Prediction. Go to Settings &gt; Game &gt; Damage Prediction.
   
   * Predict Kill Ragdolls: On (the default, and safe).
   * Predict Body Shot / Head Shot Effects: optional. They give instant hit feedback on low, stable ping, but can show fake hits. Test in deathmatch before competitive matches.
   * On high-ping servers it switches off anyway. That's one more reason to stay on close servers.
3. Set Buffering back to None if your connection is clean. Settings &gt; Game &gt; "Buffering to smooth over packet loss / jitter" (console: `cl_net_buffer_ticks 0`). Use 1 only if telemetry shows missed ticks or jitter that line up with your hitches. Use 2 only as a last resort.
4. Read the telemetry on a high-ping match. Look at missed ticks for upload (up arrow) and download (down arrow), raw loss and peak jitter.
   
   * Steady ping with 0% missed ticks: it's just distance. Steps 1–2 are your fix.
   * Up arrow climbing: your upload is congested (cloud backup, stream, another device uploading).
   * Down arrow climbing or a spiky jitter graph: Wi-Fi, your router, or your ISP.
5. Use wired Ethernet straight to the router. Not Wi-Fi, a mesh or extender, or powerline if you can avoid them.
6. Test for bufferbloat. Run the free Waveform bufferbloat test. If you get a B or worse, turn on SQM/QoS (smart queue management) on your router, or cap the router's bandwidth at about 90% of your line speed.
7. Stop everything else using the connection. Pause Steam downloads during play, cloud sync, Windows Update and Delivery Optimization, streams on other devices, and any VPN.
8. Check the network adapter. Update the NIC driver. If LatencyMon flags `ndis.sys` or `tcpip.sys`, turn off Energy Efficient Ethernet and test with interrupt moderation off.
9. Check your local link and the route:
   
   * `ping 192.168.1.1 -n 50` (or `192.168.0.1`), your router. Replies should be steady at about 1 ms. Spikes here mean the problem is inside your home.
   * In a match, open the console and find the "Primary router" line. Run `ping -t <that relay IP>`. Big swings here point to your ISP's route.
10. If you're wired, missed ticks are near 0% and ping is still higher than it should be, the problem is your ISP's route to Valve. Options: contact your ISP, or try a game-routing service that supports Valve's relay network (SDR). Only switch routes between matches, never during one.

### Network targets


| Metric                   | Good                                   | Investigate                                     |
| ------------------------ | -------------------------------------- | ----------------------------------------------- |
| Ping                     | Under 40 ms is ideal; 40–70 ms is fine | 70–100 ms feels late; CS2 flags 100+ ms as poor |
| Missed ticks (up / down) | 0%                                     | Steadily above 0.1–0.5%                         |
| Peak jitter              | Under about 3–5 ms                     | Spikes in the jitter graph                      |
| Ping to your own router  | About 1 ms, steady                     | Any spikes                                      |
| Bufferbloat grade        | A or A+                                | B or worse                                      |


## Step 8. Re-test and keep what works

* Repeat the Step 1 test after each change. Keep a change only if your worst frame time, 1% lows, missed ticks or jitter improve.
* Compare network changes on the same datacenter, not across different ones.
* Expect a few rough minutes after a CS2 update or driver update while shaders rebuild. Don't clear the shader cache to fix it, because that brings the stutter back.

## If it still lags, what the symptom points to


| Symptom                                              | Likely cause                                                 | What to do                                                                |
| ---------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------- |
| Shots feel instant at 50 ping, delayed at 80–100     | Damage Prediction off at high ping, plus distance and jitter | Lower Max Acceptable Matchmaking Ping; Buffering to None; Step 7          |
| Smooth camera, but enemies teleport                  | Packet loss or jitter                                        | Telemetry missed ticks, Ethernet, bufferbloat test, Buffering 1           |
| Dying behind walls                                   | High ping or peeker's advantage                              | Play on closer servers; fix jitter                                        |
| Regular hitch every few seconds                      | A background app or a driver                                 | Run LatencyMon, close peripheral software                                 |
| Spikes only in big fights                            | CPU at its limit                                             | Check Step 2 again, close more background apps                            |
| Jumpy motion even at high FPS                        | Not capped                                                   | Check that V-Sync is on in the NVIDIA Control Panel and that Reflex is on |
| Hitches only in the first minutes or after an update | Shaders being built                                          | Wait it out; don't clear the cache                                        |


## Myths to ignore

* `-high` and `-threads` launch options: neither is a proven fix, and both can cause stutter.
* Turning off core parking or using the High Performance/Ultimate power plan: this undoes AMD's steering on the 9950X3D.
* Removing Xbox Game Bar: CS2 then isn't detected as a game, so it isn't kept on the cache cores.
* Clearing the shader cache to fix stutter: it makes the stutter come back.
* `-allow_third_party_software`: lowers your trust factor.
* Registry tweak packs and timer-resolution tools: mostly placebo on Windows 11, and some are risky.
* Lowest shadows: you lose information about where players are, for no real FPS gain on a 5090.
* `cl_interp 0`, `cl_interp_ratio 1` and other CS:GO network lines: they don't lower your delay in CS2.
* A "faster DNS" lowers ping: DNS only matters when an address is looked up, not during the match.
* Damage Prediction improves hit registration: it only changes when you see and hear the hit. The server still decides what hit.

## Sources

* [Valve's G-Sync + V-Sync + Reflex recommendation explained (GameSense Lab)](https://www.gamesenselab.pro/guides/cs2-stuttering)
* [CS2 stutter fix: find the cause in 5 checks (Oakmont Gaming)](https://gaming.oakmonttechnologies.com/guides/cs2-stutter)
* [CS2 Stuttering Fix 2026 (tradeit.gg)](https://tradeit.gg/blog/cs2-stuttering-fix/)
* [9950X3D core parking and setup (TechFuel HQ)](https://techfuelhq.com/articles/9950x3d-vs-9800x3d-gaming-2026/)
* [AMD core parking explained (Geeklands)](https://geeklands.com/amd-core-parking-explained/)
* [How to fix lag in CS2, even with good ping and FPS (Skin.Club)](https://community.skin.club/en/articles/how-to-fix-lags-cs2)
* [How to fix net jitter in CS2 (Skin.Club)](https://community.skin.club/en/articles/how-to-fix-net-jitter-cs2)
* [CS2 lag and packet loss fixes (Arrive)](https://arrive.gg/blog/how-to-fix-lag-in-counter-strike-2/)
* [CS2 lag, packet loss and hit-reg fixes (xplay.gg)](https://xplay.gg/blog/cs2-lag-packet-loss-hit-reg-practical-fixes/)
* [Damage Prediction in CS2: on or off (Hotspawn)](https://www.hotspawn.com/counter-strike/news/damage-prediction-in-cs2-on-or-off)
* [What Damage Prediction does (pickem-mongolia)](https://pickem-mongolia.com/news/cs2-damage-prediction-on-or-off/)
* [How to lower ping in CS2 (RIP Tweaks)](https://riptweaks.com/how-to-lower-ping-in-cs2/)

