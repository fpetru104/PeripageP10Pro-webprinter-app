# PeriPage P10 Pro – Web Label Studio

🌐 [English](README.md) | **Čeština**

Webová aplikace pro návrh a přímý tisk vlastních štítků na termální tiskárně **PeriPage P10 Pro** přímo z prohlížeče přes **Web Bluetooth API** – bez nutnosti používat oficiální mobilní aplikaci, instalovat ovladače nebo spouštět backend.

**Živá aplikace (bez instalace):**  
👉 **[Spustit PeriPage P10 Pro – Web Label Studio](https://fpetru104.github.io/PeripageP10Pro-webprinter-app/)**  
*(Otevři v **Google Chrome** nebo **Microsoft Edge** na Windows, macOS, Linuxu nebo Androidu. V hlavičce aplikace je okamžitý přepínač jazyka **EN / CZ**.)*

## Funkce
- **Přímé Web Bluetooth připojení** (Google Chrome / Microsoft Edge na Windows, macOS, Linuxu i Androidu)
- **Editor textu:** víceřádkový text, 16 písem (systémová + Google Fonts s českou diakritikou), zarovnání, tučné písmo, inverze barev
- **7 447 Material Design Ikon (`@mdi/font` / `mdi:*`):** kompletní sada ikon používaná v Home Assistantovi, vyhledávání podle názvu i štítků, možnost vložit více ikon za sebou, volitelný **kruhový rámeček kolem ikon**
- **QR kódy:** vestavěný generátor QR kódů
- **Automatická délka štítku:** šířka se sama přizpůsobí ikonám, textu i QR kódu, případně lze vybrat pevné předvolby (`12 mm` / `15 mm`, `203 dpi`)
- **Úspora papíru (sériový tisk):** tisk více kopií za sebou v jednom pruhu s tenkou čárkou pro odstřižení a nastavitelný posun za integrovanou řezačku
- **Kvalita hran:** 2× supersampling s nastavitelným prahem černé nebo Atkinson dithering

## Jak aplikaci spustit

### Možnost 1: Online přes GitHub Pages (doporučeno)
Otevři **[https://fpetru104.github.io/PeripageP10Pro-webprinter-app/](https://fpetru104.github.io/PeripageP10Pro-webprinter-app/)** v Chrome nebo Edge, zapni tiskárnu PeriPage P10 Pro a klikni na **Connect Printer** (nebo přepni nahoře na **CZ**). Nic nestahuješ ani neinstaluješ.

### Možnost 2: Lokálně přes Node.js
Web Bluetooth vyžaduje `https://` nebo `http://localhost`.

```bash
node server.js
```
Poté otevři `http://localhost:3000` v Chrome nebo Edge.

## Poznámky k protokolu (PeriPage P10 Pro)
- **BLE název zařízení:** `PPG_P10Pro_*_BLE`
- **Primární GATT služba:** `0000ff00-0000-1000-8000-00805f9b34fb` (zápis `0000ff02-...`, notifikace `0000ff01-...`), odpovídá také na `000018f0-...` (`2af1` / `2af0`) a ISSC UART `49535343-...`
- **Sekvence příkazů pro tisk:**
  1. Sytost: `10 FF 10 00 <density>` (`0`–`2`)
  2. Aktivace tisku: `10 FF F1 02`
  3. Rastrová bitmapa: `1D 76 30 00 <xL> <xH> <yL> <yH> <data>` (`120 px` šířka hlavy pro 15 mm pásku / `96 px` pro 12 mm při 203 dpi, pakety po `48 B` každých `25 ms`)
  4. Konec tisku: `10 FF F1 45`

## Licence
MIT
