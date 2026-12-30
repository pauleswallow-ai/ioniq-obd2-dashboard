# IONIQ EV // Read-Only OBD2 Cluster

A high-contrast, single-file Progressive Web App (PWA) instrument cluster built specifically for the **Hyundai Ioniq Electric 38 kWh (2019–2022)** using **Chrome for Android** and **Web Bluetooth**.

Designed to run straight from GitHub Pages with zero app-store installs, zero paid subscriptions, and a strict **read-only CAN safety filter**—plus a built-in interactive **Mock Mode** so anyone can preview the dashboard in a browser without a car or dongle.

> **Live Demo:** [**pauleswallow-ai.github.io/ioniq-obd2-dashboard**](https://pauleswallow-ai.github.io/ioniq-obd2-dashboard/) *(opens in interactive Mock Mode by default)*

---

## Screenshots

<table>
  <tr>
    <td align="center" width="68%">
      <img src="screenshots/landscape.jpg" alt="IONIQ EV OBD2 Cluster — Landscape View" width="100%" />
      <br /><sub><b>Landscape HUD (Dash Mount)</b></sub>
    </td>
    <td align="center" width="32%">
      <img src="screenshots/portrait.jpg" alt="IONIQ EV OBD2 Cluster — Portrait View" width="100%" />
      <br /><sub><b>Portrait View</b></sub>
    </td>
  </tr>
</table>

---

## Key Features

### Live EV Telemetry (`7E4` BMS)
* **Battery & Power:** Display SoC %, BMS SoC %, State of Health (SOH %), HV Pack Voltage, Pack Current, Live Power (kW), and live BMS Available Charge/Discharge limits (`220105`).
* **Cell & Pack Health:** Max/Min individual cell voltage with specific cell numbers (`#1`–`#88`), Cell Voltage Deviation, 12V Auxiliary voltage, and lifetime Cumulative Energy Charged / Discharged (`CEC` / `CED`).
* **Battery Thermal Readiness:** Pack Min/Max temperature plotted on a scale-accurate `0–45°C` fast-charge readiness bar (`Cold-Gated`, `Cool`, `Optimal`, `Warm`, `Hot`).

### Driver-Focused HUD (Portrait & Landscape)
* **Motor RPM Tachometer / Power Bar:** Left vertical segmented bar reads live Drive Motor RPM directly from `220101` (with cyan/amber/redline shift zones, peak-hold LED, pulsing purple `REV`, and green `IDLE`). Tap the bar anytime to swap to a centre-split Power/Regen kW bar.
* **GPS Speedometer + Signal Watchdog:** Uses high-accuracy phone GPS by default (eliminating dashboard speedo over-read), with an honest `GPS SIGNAL LOST` watchdog if signal drops in tunnels. Includes a smooth 60fps live Power/Regen backdrop wave behind the speed digits.
* **Real-World Remaining Range:** Calculates live SOH-adjusted remaining miles (`38.3 kWh × SOH × Display SOC`), automatically switching from your adjustable baseline efficiency to your live rolling `Trip Avg` after 0.5 miles of GPS driving.
* **Real Live & Trip Efficiency (`mi/kWh`):** Combines live `7E4` pack power with GPS distance to compute both smoothed **Live Instant** and cumulative **Trip Average** efficiency, plus real **Trip Regen Harvest (`kWh`)** (using live `0 RPM` checks to exclude parked charging from regen).
* **38 kWh DC Charge Curve (`Curve`):** Displays the temperature-adjusted predicted 38 kWh rapid charge curve and estimated time to 80%, automatically plotting your **Actual Live Charge kW** on top whenever stationary (`0 RPM`) and DC charging at `8.0 kW` or above.
* **Honest Readouts Only:** Never displays simulated or fallback numbers as if they came from the car—unpolled metrics stay at `—`, connection status stays at `Waiting...` until the first valid CAN frame arrives, and mock data is wiped automatically when entering Live Mode.

### ABRP Live Telemetry & Companion Launchers
* **Two-Way ABRP Sync:** Streams live `soc`, `power`, `batt_temp`, `soh`, `voltage`, `current`, `is_charging`, `is_dcfc`, `is_parked`, and GPS `lat/lon/speed` to **A Better Routeplanner** (`tlm/send`) strictly during Live BLE sessions (never auto-sends mock data).
* **Next Charge Goal Overlay:** Reads back your active ABRP next-stop target (`get_next_charge`) and plots it as a purple dashed target line on the `Curve` graph.
* **One-Tap Launchers:** Quick buttons to open **ABRP** or search **EV rapid chargers in Waze**.
* **Setup Guide:** See [**`abrp_setup_guide.md`**](./abrp_setup_guide.md) for step-by-step instructions on generating your free ABRP User Token and Telemetry API Key.

### Read-Only DTC Scanner (`Modes 03 / 07 / 0A`)
* Scans **Stored (`03`)**, **Pending (`07`)**, and **Permanent (`0A`)** diagnostic trouble codes across either **All ECUs (`7DF`)** or **BMS Only (`7E4`)**.
* Always restores `7E4` headers and ISO-TP flow control before resuming live polling.
* Includes a Hyundai/Kia EV & SAE J1979 code lookup dictionary (including `P0C17` MCU archived flag note), honest `NOT READ` / `0 OK` / `NO REPLY` states, and a one-tap **Copy Report** button.

### Built-In Reliability & Developer Tools
* **Serialized BLE Command Queue & Drop Recovery:** Prevents overlapping OBD2 requests, handles sudden disconnects cleanly, and automatically retries dropped connections every 8 seconds.
* **Strict ISO-TP Multi-Frame Parser:** Validates frame sequence order and full payload length, skips ISO-TP `7F xx 78` ("Response Pending") and stray leftover frames, and checks echoed PID bytes before decoding.
* **CAN Debug Terminal & Self-Test Suite:** Open `Settings` to inspect raw `TX/RX` CAN traffic, copy logs, run the 10-case automated `7EC` + DTC + Range + ABRP self-test, or preview Portrait (`390x740`) and Landscape (`844x390`) layouts side-by-side on desktop (`Views`).

---

## Strict Read-Only Safety Architecture

Every AT and OBD2 command passes through a hard-coded **`SafetyFilter`** before it is allowed to transmit over Bluetooth:

* **Allowed OBD2 / UDS Services:** `01`, `21`, `22` (read-only live data) and `03`, `07`, `0A` (read-only DTCs).
* **Allowed AT Commands:** Whitelisted ELM327 setup, header, and flow-control commands only (`ATZ`, `ATE0`, `ATL0`, `ATS0`, `ATH1`, `ATSP6`, `ATCAF1`, `ATSH...`, `ATFCSH...`, `ATFCSD...`, `ATFCSM...`).
* **Permanently Blocked Services:** `04` (Clear DTCs), `14` (UDS Clear DTCs), `2E` (Write Data), `2F` (IO Control / Actuators), and `31` (Routine Control).

The app **cannot** clear fault codes, alter ECU settings, or trigger vehicle actuators.

---

## Requirements & Compatibility

| Component | Supported Setup |
| :--- | :--- |
| **Vehicle** | Hyundai Ioniq Electric **38.3 kWh** (2019–2022, 88-cell pack). *Note: The earlier 28 kWh Ioniq uses a 96-cell pack and different PID offsets and has not been tested with this profile.* |
| **OBD2 Adapter** | **Vgate iCar Pro BLE 4.0** (or compatible ELM327 v2.3 BLE adapter exposing GATT Service `0x18F0`, Notify `0x2AF0`, Write `0x2AF1`). |
| **Browser / OS** | **Google Chrome on Android** (Web Bluetooth enabled). *iOS Safari does not currently support Web Bluetooth.* |
| **Hosting** | Served over **HTTPS** via GitHub Pages (required for Web Bluetooth and GPS permissions). |

---

## Quick Start

1. **Try Without a Car (Mock Mode):**
   Open [**pauleswallow-ai.github.io/ioniq-obd2-dashboard**](https://pauleswallow-ai.github.io/ioniq-obd2-dashboard/) in any modern browser. Use the scenario dropdown (`City`, `Motorway`, `Regen`, `Rapid Chg`, `Winter 4°C`) to explore the cluster, charge curve plot, and simulated DTC views.
2. **Install as a Fullscreen App on Android:**
   Open the link in **Chrome for Android**, tap the Chrome menu (`⋮`), and choose **Add to Home screen** / **Install app**.
3. **Connect in the Car:**
   * Plug the Vgate iCar Pro BLE adapter into the OBD2 port and put the Ioniq into **READY** mode (or charging).
   * Tap **Connect BLE** in the top bar and select your adapter (e.g., `IOS-Vlink` / `V-LINK`).
   * Tap **GPS: OFF** to enable live GPS speed and real `mi/kWh` efficiency tracking.
4. **Optional — Hands-Free Startup Auto-Reconnect:**
   Chrome normally requires a tap to reconnect after closing the browser. To allow automatic reconnect on startup, open `chrome://flags/#enable-web-bluetooth-new-permissions-backend` in Chrome on Android, set it to **Enabled**, and relaunch Chrome.
5. **Optional — ABRP Live Telemetry:**
   Follow [**`abrp_setup_guide.md`**](./abrp_setup_guide.md) to paste your free ABRP User Token and Telemetry API Key into **Range & ABRP**.

---

## Quick Tap Shortcuts

* **Tap the Left Bar (`RPM` / `PWR`)** — Toggle between the Motor RPM tachometer and the Power/Regen kW bar.
* **Tap the Big MPH Digits** — Cycle through the 4 HUD accent colour themes (`Emerald`, `Cyan`, `Blue`, `Sport Red`).
* **Tap the Range Pill** — Open Real-World Range breakdown & ABRP Live Telemetry settings.
* **Tap the Efficiency Bar** — Switch between `LIVE` instantaneous and `TRIP AVG` (`mi/kWh`).
* **Tap the Bottom-Right `DTC` Card** — Open the Read-Only DTC Scanner.
* **Tap `Curve`** — View the live Actual vs. Predicted 38 kWh DC Charge Curve.

---

## PID Profile Reference (`7E4` BMS)

All 19 live parameters are decoded from just **two** sequential read-only UDS requests (`220101` and `220105`), keeping polling fast (~0.7–1.5 seconds per full cycle) and lightweight on the CAN bus:

| Parameter | PID | Equation | Units |
| :--- | :--- | :--- | :--- |
| State of Charge (BMS) | `220101` | `e/2` | `%` |
| State of Charge (Display) | `220105` | `af/2` | `%` |
| State of Health (SOH) | `220105` | `((z<8)+aa)/10` | `%` |
| Battery DC Voltage | `220101` | `((m<8)+n)/10` | `V` |
| Battery Current | `220101` | `((Signed(K)*256)+L)/10` | `A` |
| Available Charge Power (Max Regen) | `220105` | `((q<8)+r)/100` | `kW` |
| Available Discharge Power (Max Power) | `220105` | `((s<8)+t)/100` | `kW` |
| Drive Motor Speed | `220101` | `(Signed(bb)*256)+bc` | `RPM` |
| Battery Max Temperature | `220101` | `Signed(o)` | `°C` |
| Battery Min Temperature | `220101` | `Signed(p)` | `°C` |
| Battery Heater 1 Temperature | `220105` | `Signed(X)` | `°C` |
| Maximum Cell Voltage & Cell No. | `220101` | `x/50` / `y` | `V` / `#` |
| Minimum Cell Voltage & Cell No. | `220101` | `z/50` / `aa` | `V` / `#` |
| Cell Voltage Deviation | `220105` | `u/50` | `V` |
| Auxiliary 12V Battery Voltage | `220101` | `ad*0.1` | `V` |
| Cumulative Energy Charged (CEC) | `220101` | `((am<24)+(an<16)+(ao<8)+ap)/10` | `kWh` |
| Cumulative Energy Discharged (CED) | `220101` | `((aq<24)+(ar<16)+(as<8)+at)/10` | `kWh` |

---

## Known Limitations & Roadmap

* **Chrome Foreground Requirement:** Chrome on Android pauses Web Bluetooth if the browser is minimised or the phone is locked. Screen Wake Lock is enabled automatically while connected to keep the display active.
* **Offline Styling:** The single-file `index.html` currently loads Tailwind CSS and Google Fonts via CDN. Make sure your `sw.js` service worker caches these assets (or bundle the CSS locally) if you plan to launch the app in underground car parks with no mobile signal.
* **Potential Future Ideas:**
  * Nearby UK CCS rapid charger lookup via Open Charge Map with one-tap Waze navigation handoff.
  * Dark-mode OpenStreetMap / Mapbox companion route view.
  * Long-term battery SOH & efficiency history logging.

---

## Disclaimer & Safety Notice

This is an independent, non-commercial hobby project and is **not** affiliated with Hyundai Motor Company. Use at your own risk. Always secure your phone in a proper dash mount, keep your eyes on the road, and never configure settings, run DTC scans, or interact with the app while driving.