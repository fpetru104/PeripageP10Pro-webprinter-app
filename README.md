# PeriPage P10 Pro – Web Label Studio

🌐 **English** | [Čeština](README.cs.md)

A browser-based label designer and direct thermal printer app for **PeriPage P10 Pro** using the **Web Bluetooth API** — no official mobile app, drivers, or backend required.

**Live App (no installation required):**  
👉 **[Launch PeriPage P10 Pro – Web Label Studio](https://fpetru104.github.io/PeripageP10Pro-webprinter-app/)**  
*(Open in **Google Chrome** or **Microsoft Edge** on Windows, macOS, Linux, or Android. Includes an instant **EN / CZ** language switcher in the header.)*

## Features
- **Direct Web Bluetooth connection** (Google Chrome / Microsoft Edge on Windows, macOS, and Android)
- **Text editor:** multi-line text, 16 fonts (system fonts + Google Fonts), alignment, bold, color inversion
- **7,447 Material Design Icons (`@mdi/font` / `mdi:*`):** full icon pack used in Home Assistant, searchable by name/tag, multiple icons side-by-side, optional **circular border around icons**
- **QR codes:** built-in QR code generator
- **Auto-sizing label length:** automatically fits the width to your icons, text, and QR code, or use fixed presets (`12 mm` / `15 mm`, `203 dpi`)
- **Paper-saving batch mode:** print multiple copies in a single strip with thin cut marks and configurable post-print cutter feed
- **Edge quality:** 2× supersampling with adjustable black threshold or Atkinson dithering

## How to Run

### Option 1: Online via GitHub Pages (Recommended)
Open **[https://fpetru104.github.io/PeripageP10Pro-webprinter-app/](https://fpetru104.github.io/PeripageP10Pro-webprinter-app/)** in Chrome or Edge, turn on your PeriPage P10 Pro, and click **Connect Printer**. No downloads or setup needed.

### Option 2: Locally via Node.js
Web Bluetooth requires `https://` or `http://localhost`.

```bash
node server.js
```
Then open `http://localhost:3000` in Chrome or Edge.

## Protocol Notes (PeriPage P10 Pro)
- **BLE device name:** `PPG_P10Pro_*_BLE`
- **Primary GATT service:** `0000ff00-0000-1000-8000-00805f9b34fb` (write `0000ff02-...`, notify `0000ff01-...`), also responds on `000018f0-...` (`2af1` / `2af0`) and ISSC UART `49535343-...`
- **Print sequence:**
  1. Density: `10 FF 10 00 <density>` (`0`–`2`)
  2. Enable print: `10 FF F1 02`
  3. Raster bitmap: `1D 76 30 00 <xL> <xH> <yL> <yH> <data>` (`120 px` head width for 15 mm tape / `96 px` for 12 mm at 203 dpi, `48 B` chunks every `25 ms`)
  4. End print: `10 FF F1 45`

## License
MIT
