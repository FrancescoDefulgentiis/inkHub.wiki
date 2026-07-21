# Installation Guide

This guide walks you through everything you need to get **InkHub** running on your Raspberry Pi, from flashing the OS to seeing your first module light up the e‑ink panel.

> If you just want the copy‑and‑paste version, skip to [Quick start](#quick-start). The rest of the page is context for when something goes sideways.

---

## 1. What you need

### Hardware

- A **Raspberry Pi** with SPI available (Pi Zero 2 W, Pi 3, Pi 4 and Pi 5 all work).
- A **Waveshare e‑Paper HAT** (any panel supported by the official `waveshare_epd` Python driver — for example `epd7in5`, `epd4in2`, `epd2in13_V3`, etc.).
- A microSD card (8 GB or more) with Raspberry Pi OS (Bookworm or newer recommended).
- Power supply, keyboard/SSH access, and an internet connection for the first setup.

### Software

- **Python 3.10+** (Bookworm ships with 3.11, which is perfect).
- `git`, `curl` and `tar` — pre‑installed on Raspberry Pi OS.
- SPI enabled on the Pi (see [Enabling SPI](#enabling-spi-on-the-raspberry-pi)).

---

## 2. Enabling SPI on the Raspberry Pi

The Waveshare HAT talks to the Pi over SPI, which is off by default.

```bash
sudo raspi-config
```

Navigate to **Interface Options → SPI → Enable**, then reboot:

```bash
sudo reboot
```

You can verify SPI is on with:

```bash
ls /dev/spidev*
# expected: /dev/spidev0.0  /dev/spidev0.1
```

---

## 3. Quick start

Once SPI is on and you're logged into the Pi:

```bash
git clone https://github.com/FrancescoDefulgentiis/inkHub.git
cd inkHub
sudo apt install liblgpio-dev

# 1. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Install the Waveshare e-paper driver
#    This drops a `waveshare_epd/` folder in the repo root — InkHub imports it from there.
curl -L https://github.com/waveshareteam/e-Paper/archive/refs/heads/master.tar.gz \
  | tar -xz --strip-components=4 "e-Paper-master/RaspberryPi_JetsonNano/python/lib/waveshare_epd"

# 4. Adjust src/config.json to match your panel and preferences
nano src/config.json

# 5. Run it
python run.py
```

If everything is wired up correctly, the panel clears, then the **dashboard** module (clock + weather + quote of the day) renders within a few seconds.

---

## 4. Configuration

InkHub uses **two layers** of configuration:

1. **Global** — `src/config.json` — panel driver and logging.
2. **Per module** — `src/modules/<name>/config.json` — module‑specific settings live next to the module code and travel with it when you copy the folder around.

### Global config (`src/config.json`)

```json
{
  "panel_driver": "epd7in5",
  "log_level": "INFO"
}
```

| Key            | Description                                                                                          |
| -------------- | ---------------------------------------------------------------------------------------------------- |
| `panel_driver` | Python module name inside `waveshare_epd` for your panel (e.g. `epd7in5`, `epd4in2`, `epd2in13_V3`). |
| `log_level`    | Standard Python logging level (`DEBUG`, `INFO`, `WARNING`, `ERROR`).                                 |

To find the right `panel_driver` for your HAT, look at the file names inside the `waveshare_epd/` folder that step 3 dropped in the repo root, and pick the one that matches your panel's model number.

### Module config

Every module folder ships its own `config.json`. For example, `src/modules/dashboard/config.json`:

```json
{
  "time_format": "%H:%M",
  "date_format": "%A, %d %B %Y",
  "town": "YOUR_TOWN",
  "country": "YOUR_COUNTRY",
  "temperature_unit": "celsius",
  "wind_speed_unit": "kmh",
  "quote_url": "https://zenquotes.io/api/today",
  "quote_cache_path": ".cache/dashboard_quote.json"
}
```

Set `town` and `country` at minimum so the weather block shows something meaningful. All other keys have sensible defaults.

---

## 5. Running InkHub

From the repo root, with the virtualenv active:

```bash
python run.py
```

By default this launches the **interactive terminal launcher**, which lets you switch modules on the fly with the number keys.

| Key   | Action                                                                     |
| ----- | -------------------------------------------------------------------------- |
| `1–9` | Switch to the module bound to that slot (auto‑populated from discovery).   |
| `0`   | Send the "action button" event to the currently running module.            |
| `C`   | Print a configuration summary.                                             |
| `D`   | Toggle verbose diagnostics (verbose logs + a diagnostics snapshot).        |
| `H`   | Show the launcher's built‑in help.                                         |
| `Q` / `Esc` | Stop InkHub cleanly.                                                 |

### Headless mode

If you're running InkHub as a service (or over SSH without a TTY) and don't want the menu:

```bash
python run.py --no-menu
```

You can also point the launcher at a custom config file:

```bash
python run.py --config /etc/inkhub/config.json
```

---

## 6. Next steps

- Explore the [inkhub-modules](https://github.com/FrancescoDefulgentiis/inkhub-modules) repository for ready‑made modules you can drop into `src/modules/`.
- Learn how to build your own screen in [How to Add Your Custom Modes](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Adding-Custom-Modes).
- If something isn't working, head over to [Troubleshooting and FAQ](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Troubleshooting-and-FAQ).
