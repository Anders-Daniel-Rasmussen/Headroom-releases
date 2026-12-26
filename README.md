<p align="center"><img src="docs/images/banner.png" alt="Headroom" width="100%"></p>
<p align="center"><b>Find the iRacing graphics settings that give you the smoothest ride on <i>your</i> PC.</b></p>
<p align="center">English · <a href="README.da.md">Dansk</a></p>
<p align="center">
  <img alt="Windows 10 / 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white">
  <img alt="iRacing" src="https://img.shields.io/badge/for-iRacing-D32F2F">
  <img alt="Status: pre-release" src="https://img.shields.io/badge/status-pre--release-F5B942">
</p>

<p align="center"><img src="docs/images/features.png" alt="Highlights" width="100%"></p>

<p align="center"><img src="docs/images/demo.gif" alt="Demo" width="860"><br><sub>Headroom measuring in demo mode: live numbers, plan and where the frame rate dips. (Example data.)</sub></p>

Headroom runs short, repeatable test laps, measures every frame with Intel PresentMon, and tells you which graphics settings cost you the most CPU time, GPU time and smoothness. Then it lets you spend the headroom you have on the things you care about, and nothing more.

It does not guess from a table of "best settings". Every result comes from measurements on your own machine, so it works the same on a strong CPU with a weak GPU as the other way round, on one screen, three screens or in VR.

## Highlights

- **Measures, does not guess.** Frame times from PresentMon, with the run-to-run noise measured so small differences are not mistaken for real ones.
- **Repeatable tests.** Same car, same track, same weather, every time. Run live, or from a replay that Headroom starts for you.
- **Turns settings up as well as down.** Aims for a CPU and GPU load you choose (for example around 90 %), so spare power is spent on better looks instead of being left unused.
- **Your priorities.** *What matters most?* One dot in a triangle (Smoothness, Awareness, Detail) decides what Headroom protects and what it may trade away.
- **Stutters are shown, not hidden.** A lap map shows where on the track the frame rate dips and where stutters happen.
- **What it costs.** A table of what each graphics setting costs in CPU time, GPU time and 1 % lows, built up from all your tests.
- **Learns from your own PC.** History from earlier tests guides the order of the next ones, and Headroom notices when your hardware or drivers change.
- **Live graphs while it measures.** Where your frames land, and how long CPU and GPU take per frame, drawn live against your starting point. The lap map and the graphs share one screen, and you click any of them to make it the big one.
- **Three ways to choose.** After the measurements you pick what to apply as Quick pick (Safe, Balanced or Max smooth), Guided (one yes or no at a time) or the Full list. The graphs follow your choice, and Headroom remembers it.
- **See how far along you are.** While Headroom measures, the page shows the time left in big numbers, which test is running right now, and the seven steps as one bar with a small field for every measurement.
- **Spoken explanations.** A small speaker button beside each heading: press it and a voice explains in a few words what that part does. The numbers above the lap map have them too.
- **Safe by design.** Your settings file is backed up before anything changes, you choose what to apply at the end, and everything can be undone.
- **Screens and VR.** Single screen, triples and OpenXR VR.

## How it works

1. **Set up** – choose how you drive, how many laps each measurement lasts (1, 2 or 3), what matters most to you and how thorough the test should be.
2. **Measure** – Headroom runs the laps and changes one setting at a time.
3. **Choose what to apply** – it recommends a set of changes and shows what each one gives and costs.
4. **What Headroom found** – the measured result, with a colour (green: goal reached, yellow: close, red: below half of your refresh rate). Tick the changes you want and apply them. Your original settings stay backed up.
5. **Check by driving** – drive one lap with your original settings and one with Headroom's, so you can feel the difference. Headroom sees by itself when you are in the car.
6. **Final report** – the finished before and after. Keep Headroom's settings, or go back to your original ones.

<p align="center">
  <img src="docs/images/measuring.png" alt="Measuring: live numbers and a map of where the frame rate dips" width="900"><br>
  <sub>While measuring: live numbers, the plan, and a map of where on the lap the frame rate dips. (Example data.)</sub>
</p>

<p align="center">
  <img src="docs/images/costs.png" alt="What it costs: the cost of each graphics setting" width="900"><br>
  <sub>What it costs: the price of every setting in CPU time, GPU time and 1 % lows. (Example data.)</sub>
</p>

<p align="center">
  <img src="docs/images/history.png" alt="History of earlier tests" width="900"><br>
  <sub>History: every test is kept, and Headroom tells you how much it counts toward new advice. (Example data.)</sub>
</p>

## Requirements

- Windows 10 or 11 (64-bit)
- iRacing, run at least once on the PC
- [Intel PresentMon](https://github.com/GameTechDev/PresentMon/releases) (the newest installer ending in `.msi`)
- Microsoft WebView2 (included in Windows 11 and most Windows 10; Headroom offers to fetch it if it is missing)

## Install

1. Install Intel PresentMon.
2. Download `Setup.exe` from the newest entry under [Releases](../../releases/latest).
3. Run it, choose a folder and shortcuts, and press *Install*. It installs for your user only and needs no administrator rights.

> **Windows warnings.** Headroom is new and not yet code-signed, so Windows SmartScreen may show a blue "Windows protected your PC" screen. Choose *More info*, then *Run anyway*. If Windows Security blocks the file, check the file's SHA-256 sum against the one in the release notes.

## First run

Headroom opens in its own window and walks you through *Check your machine*. Everything there should turn green before you start.

If **Permission to measure** is red, press *Grant access*, answer *Yes*, then sign out of Windows and in again. Windows only lets administrators and members of *Performance Log Users* read frame times, and PresentMon cannot measure without it. The button adds your user to that group and changes nothing else; uninstalling removes it again.

**What this permission is, and is not.** *Performance Log Users* is a standard Windows group made for programs that measure performance. Being a member lets your user read frame-time data on this PC, nothing more. It does not make you an administrator, does not give access to your files, passwords, camera, microphone or the internet, and does not change iRacing, Windows or your antivirus. It applies to your user on this one PC and takes effect after you sign out and in again.

Press *Run test measurement*. Headroom opens a small test window and measures it, so you know the whole chain works before you spend time on a real test.

## Running a test

- Pick what matters most in the triangle, the length of each measurement (1, 2 or 3 laps) and how thorough the test should be.
- Choose how to measure: drive every test yourself, start the replay yourself, or let Headroom start the replay (automatic).
- Use the same car, track, weather and start position every time.
- When the voice says it is finished, leave the session. Headroom restores your settings and shows the results.
- For each recommended change, keep it or step it back. Headroom then measures the combination.
- *Thorough* is the maximum: every setting in your iRacing file that Headroom knows, and up to 60 minutes of fine-tuning.
- Every step in the menu has a speaker button that explains it in a short spoken clip (the clips are fetched on first use).
- Headroom needs a recent Intel PresentMon (version 2 or newer). If yours is too old, Headroom stops the test, tells you, and lets you resume it after you update PresentMon.

After a test, the result folder (`Documents\Headroom\sessions`) holds an HTML report with graphs and a file called `FOR-CLAUDE.md`. Drag that file into a conversation with Claude, or another assistant, if you want help reading the numbers.

## Your settings are safe

- A copy of your settings file is made before anything changes. You can name the copies, choose the folder and put one back.
- Only the lines the test is about are changed. The rest of the file is untouched.
- If you close Headroom in the middle of a test, your file is put back the next time it starts.
- *Apply* makes one more copy first, and *Undo* puts it back.

## Privacy

Headroom works on your PC. It sends nothing anywhere unless you turn on the optional phone notification (off by default), which sends only the result of a test: no hardware and no file names. There is no account, no licence key and no tracking in this version.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| "Headroom could not start its engine" | Install again. If it still happens, check Windows Security → Protection history for a blocked file and tell us the name of the threat. |
| PresentMon not found | Install PresentMon from the link above and press *Check again*. |
| "Permission to measure" is red | Press *Grant access*, then sign out and in again. |
| No frame data | Make sure iRacing is running in the same Windows session and press *Run test measurement* to check the chain. |

Press **Save problem report** in the left menu to collect the logs into one zip file you can send.

## Uninstall

*Settings → Apps → Installed apps → Headroom → Uninstall*, or *Uninstall Headroom* in the Start menu. This also removes the measuring permission.

## Updates

Headroom checks for new versions itself and updates from *Settings → Updates*. Every release is listed here with a short *What's new* text and a SHA-256 sum.

## Not affiliated

Headroom is an independent tool. iRacing is a trademark of iRacing.com Motorsport Simulations, and Intel and PresentMon belong to Intel. Neither company has anything to do with this project. Headroom changes only your own graphics settings files. It does not simulate mouse clicks inside the simulator. It controls iRacing's menu by button name, and in VR it can press one key you choose for *Recenter VR View*.

## Licence

Free for personal use. Copyright © Anders Daniel Rasmussen, all rights reserved: you may not redistribute, resell or modify Headroom without permission. A paid edition may be added later.
