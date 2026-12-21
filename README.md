<div align="center">

# Eccles EDiag Pro

**Electrical diagnostics for any car, in your pocket.**
Manufacturer wiring diagrams and procedures for thousands of vehicles, fuse box pictures, an ELM327 OBD scanner and maker-specific live data, in one Android app.

*Diagnose · Repair · Drive Better*

</div>

---

> **About this repository.** This repository holds the project documentation and credits for Eccles EDiag Pro. The application source code is kept separately.

## Contents

1. [What it is](#what-it-is)
2. [Features](#features)
3. [Requirements](#requirements)
4. [Installing](#installing)
5. [How to use the app](#how-to-use-the-app)
6. [The scanner (ELM327)](#the-scanner-elm327)
7. [Maker data from OBDb](#maker-data-from-obdb)
8. [Updates and notices](#updates-and-notices)
9. [Ads](#ads)
10. [Privacy and network use](#privacy-and-network-use)
11. [Known limits](#known-limits)
12. [Credits](#credits)
13. [License](#license)

---

## What it is

Eccles EDiag Pro helps mechanics and auto-electricians find electrical faults. You choose a car by make, model and year, pick a system (charging, starting, lights, wipers, engine control and so on) and the app shows the manufacturer's own wiring diagrams, connector and pin information, component locations and test procedures. With an ELM327 adapter it also reads trouble codes and live data.

It is the **online edition** of Eccles EDiag. Manuals are read live from the LEMON Manuals server instead of being stored on the phone, so it covers every vehicle LEMON provides. A separate **offline edition** (with six cars stored inside and fuse/relay highlighting per system) exists for use without internet.

## Features

- **Every make, model and year** that LEMON Manuals provides, loaded live. Nothing to download first.
- **Wiring diagrams** for each system, with full-screen zoom and pan.
- **Procedures, connector views, pinouts and locations** from the manual, opened page by page and saved on the phone for next time.
- **Fuse box pictures** from StartMyCar, with every fuse and relay named (browse only in this edition).
- **ELM327 scanner**: read and clear trouble codes, freeze frame, live data, vehicle information.
- **Maker-specific live data** for hundreds of vehicles from OBDb (signal names and descriptions preserved).
- **CAN sniffer / frame player** and **UDS/KWP module tools** for advanced work.
- **Auto search**: type or scan a VIN and jump to the matching car.
- **List or grid** vehicle views, with maker logos and car pictures.
- **Guide** button on Home explaining the app and crediting everyone.
- **Update and service notices** shown inside the app when needed.

## Requirements

- Android 8.0 (API 26) or newer.
- Internet for manuals, fuse pictures and the first load of the make list.
- For the scanner: an **ELM327 Bluetooth (classic)** adapter, paired in Android settings. Bluetooth Low Energy adapters are **not** supported.

## Installing

1. Install the app from Google Play, or install the APK the owner gives you (allow "install from this source" when Android asks).
2. Open it. A splash screen shows while the full list of makes loads. If the server is slow, wait: a progress card at the bottom shows what is loading.
3. If the app says **Update required**, press the button shown to get the latest version. Required updates are announced this way.

## How to use the app

### 1. Choose the car
On **Home**:
- Use the four tabs **Make → Model → Year → Systems**, tapping a tile each time. Tiles can be shown as a **list or a grid** (toggle at the top of the tab).
- Or use the **Select vehicle** card: pick make, model and year in the drop-down boxes and press **Show systems**.
- Or press **Auto search** and enter the **VIN**; the app decodes it and opens the matching car if the server has it.

Picking a make loads that make's models and years from the server. A progress card shows while it loads.

### 2. Pick a system
The **Systems** tab lists the electrical systems the manual has diagrams for. The first time you open a car, the app downloads the list of the car's manual pages (one larger page, then it is saved). This can take a while on a slow connection.

### 3. Read a system
Each system has tabs:

| Tab | What it shows |
|---|---|
| **What to check** | A general test order (confirm the fault, check fuses, power, ground, connectors, components) filled in with the system's own parts and the manual procedures. |
| **Wiring** | The wiring diagram(s) for the system. Tap one to open it full screen. |
| **Fuses & relays** | In this online edition: a note to trace the fuses on the diagram (see [Known limits](#known-limits)). |
| **Pinouts** | Connector end views and terminal tables from the manual, where the manual has them. |
| **Location** | Component and connector location pictures, where the manual has them. |

### 4. Diagrams
- Tap a diagram to open it full screen.
- **Pinch** to zoom, **drag** to move, **Fit** to fit the screen, **−/＋** to step the zoom, **✕** to close.
- If a picture says it is broken on the LEMON server, that is a known problem with some manuals (especially some CHARM-sourced ones). The app cannot repair it; it skips that picture and shows the rest of the page.

### 5. Fuses and relays
The online edition cannot list or highlight the fuses of a particular system, because the manuals' diagrams are pictures. Trace the fuse numbers printed on the wiring diagram. On the system list screen, **Browse fuse boxes (StartMyCar)** shows the car's fuse box pictures with every fuse and relay named, so you can look up the numbers you read on the diagram.

- If the car is not found, a small form lets you correct the make, model and year **the way StartMyCar spells them in its web address** (for example `rx-300` and `2000`, or a year/trim like `2008/body-sedan`) and press **Try this**. The app remembers what worked.
- Always confirm against the fuse cover on the car; positions can differ by trim and market.
- Fuse box pictures and data are © StartMyCar and are shown with a "Source: StartMyCar" credit.

The offline edition links fuses to each system and highlights them; that feature is only available there.

### 6. Saved pages
Everything you open is saved on the phone so it opens faster next time. On the Year list, press and hold a car to clear its saved pages.

### 7. The Guide
The **ⓘ Guide** button at the top right of Home explains what the app does, how to use it, and credits everyone.

## The scanner (ELM327)

Open **Diagnose ECUs** from Home.

1. **Pair** the adapter in Android Bluetooth settings first (PIN is often `1234` or `0000`).
2. Back in the app, connect to it. A **Demo adapter** is available to try the screens without a car.
3. Press **Diagnose ECUs** to scan for modules. Choose a module to see what the app can do with it.

Tiles you will see:

- **Read codes**: stored, pending and permanent trouble codes, with freeze-frame data.
- **Clear codes**: turns off the check-engine lamp and erases freeze-frame data. It also resets readiness monitors. The app asks first.
- **Live data**: gauges for standard OBD-II values.
- **Vehicle info**: adapter, protocol, battery voltage and vehicle identification.
- Per-module pages with **maker data** (see below), **Read codes / Read ID / Clear** for modules addressed directly (UDS/KWP).
- **Advanced: CAN sniffer and frame player**: listen to CAN traffic and replay frames. An ELM327 listens in slices, so some frames between slices are missed and times are approximate. Use only on your own vehicle and never while driving.

> Clearing codes and any write or replay function change the car's state. Use them only if you understand the effect.

## Maker data from OBDb

Standard OBD-II exposes a small set of values. Many cars hold much more in their own modules (gearbox, battery, hybrid system, body and more) behind manufacturer-specific requests. **OBDb** is an open community project that documents those requests and how to decode them, one repository per vehicle (https://github.com/OBDb).

What this app includes:
- Data converted from **933 OBDb repositories**: 706 usable signal sets after skipping empty repositories. Every signal's **ID, name, description, group and decoding format** is preserved, plus ECU names, year ranges and generation names.
- Removed because the app does not use them: notices, signal groups, suggested display metrics and unused timing fields. The converted files total about 62 MB uncompressed, about 7.5 MB inside the app package.

How it is used:
1. Select a car on Home (make, model, year).
2. Open **Diagnose ECUs**. Modules the maker data knows are listed for that car with readable names.
3. Open a module > **Live data from this module**. Pick the signals you want and watch them.
4. The app matches your car to the data by make and model ignoring punctuation and capitals (`F-150` = `F 150`, `VW` = `Volkswagen`). If a model has no data of its own, the make-wide set is used when one exists.

Notes and limits:
- Requests that use the older K-line protocol are not reachable through an ELM327 over CAN and are skipped.
- Some definitions are marked unverified by OBDb; the app shows that flag.
- The decoding has not been checked against a real car by the author of this edition. Treat values as helpful, not authoritative.

OBDb data is licensed **CC BY-SA 4.0**. The converted files in the app remain under that license (attribution and share-alike). Questions about the data: support@clutch.engineering.

## Updates and notices

The app checks online for update and service information when it opens. If a newer version exists you may see an **Update** card. If an old version can no longer be used, it shows **Update required** with a button to get the new version. Occasionally a short notice (with an optional link) appears at the top of Home; some notices can be dismissed.

## Ads

Google AdMob: a **banner** always at the bottom of the screen and an **interstitial** shown when the user goes back from a Diagnose screen (at most one every 20 seconds). Do not tap your own live ads while testing; use AdMob test devices.

## Privacy and network use

- The app contacts the **LEMON Manuals** server (manual pages and pictures), **StartMyCar** (fuse box pages and pictures), this project's online repository (update and notice information), and **Google AdMob** (ads).
- Pages and pictures are cached on the phone. The app does not ask for an account.
- AdMob may use the advertising ID of the device as described in Google's policies. Publish a privacy policy that says so before releasing on Google Play.
- Network access from the app is restricted to the hosts above.

## Known limits

- **Online edition cannot link fuses to systems.** Trace fuses on the diagram. Fuse and relay listing, locating and highlighting per system exist only in the offline edition (six cars).
- **Not every car has every page.** Manuals differ by make and year; some older cars have little or nothing.
- **Some pictures are broken on the server** (known CHARM source problem). The app skips them.
- **LEMON's server can be slow** and can answer errors under load. The app asks for three pictures at a time and retries.
- **Component lists** for diagrams are thinner online than in the offline edition because the diagrams are pictures.
- **Scanner:** classic Bluetooth ELM327 only (no BLE); K-line OBDb requests are skipped; real-adapter behaviour varies by adapter quality (cheap clones are unreliable).
- **StartMyCar lookup** depends on its model spelling; use the correction form when a car is not found.
- Fuse positions and diagrams can differ by market and trim. Confirm on the car.
- The diagnostic information is provided as is. The author is not responsible for repairs, damage or injury. Work on electrical systems can be dangerous: disconnect the battery and follow the manual's safety notes.

## Credits

Created by **Nwobodo Ecclesiastes Chidera (Igwe Starking)**.

- **LEMON Manuals** (https://lemon-manuals.la): manuals, wiring diagrams and procedures, used with their permission.
- **StartMyCar** (https://www.startmycar.com): fuse box pictures and fuse/relay data, used with their written permission and with credit; their material remains theirs.
- **OBDb** (https://github.com/OBDb): manufacturer-specific signal definitions, CC BY-SA 4.0.
- **Google AdMob**: advertising.

Full details: **[CREDITS.md](CREDITS.md)**. All manuals, pictures, logos and data belong to their owners.

## License

Released under the **MIT License** (see [LICENSE](LICENSE)), Copyright (c) 2026 Nwobodo Ecclesiastes Chidera.

Third-party material keeps its own terms and is **not** covered by the MIT License: LEMON Manuals content, StartMyCar content, and the OBDb-derived data (CC BY-SA 4.0). See [CREDITS.md](CREDITS.md).
