# Troubleshooting and FAQ

A collection of the most common issues, gotchas and questions that come up while setting up and running **InkHub**. If your problem isn't listed here, please [open an issue](https://github.com/FrancescoDefulgentiis/inkHub/issues) — bug reports and questions both help make this page better.

---

## Installation

### `ModuleNotFoundError: No module named 'waveshare_epd'`

The Waveshare driver is not vendored in this repository — you have to install it separately. Re‑run step 3 of the [Installation Guide](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Installation-Guide):

```bash
curl -L https://github.com/waveshareteam/e-Paper/archive/refs/heads/master.tar.gz \
  | tar -xz --strip-components=4 "e-Paper-master/RaspberryPi_JetsonNano/python/lib/waveshare_epd"
```

Afterwards you should see a `waveshare_epd/` folder in the repo root, sitting next to `run.py`.

### `pip install -r requirements.txt` fails on `spidev`, `gpiozero`, or `lgpio`

Those packages are Raspberry Pi GPIO libraries and only build cleanly on a Pi (or another SBC with the right headers). If you're setting up on a desktop for development, you can safely comment them out — just remember that the panel drivers won't actually run outside the Pi.

### The virtualenv "isn't found" after reboot

Every fresh terminal needs the venv activated again:

```bash
cd inkHub
source .venv/bin/activate
```

If you run InkHub as a systemd service, point `ExecStart` at the venv's Python directly (see the sample unit in the Installation Guide) — that way you don't need to activate anything.

---

## First run

### Nothing happens / the panel stays blank

Work through this checklist:

1. **SPI enabled?** `ls /dev/spidev*` should list `/dev/spidev0.0` and `/dev/spidev0.1`. If not, enable it with `sudo raspi-config` and reboot.
2. **HAT seated properly?** Power the Pi off before reseating the HAT — a bent pin is a common cause of "no display".
3. **Correct `panel_driver`?** Open `src/config.json` and make sure `panel_driver` matches the model of your panel. Valid values are the file names (without `.py`) inside the `waveshare_epd/` folder that step 3 installed.
4. **Run with verbose logs:** set `"log_level": "DEBUG"` in `src/config.json`, or press `D` in the launcher to toggle diagnostics on. The extra output usually points straight at the problem.

### `RuntimeError: No modules discovered in src/modules/`

InkHub refuses to start if it can't find at least one module. Check that:

- The `src/modules/` folder exists.
- It contains at least one subfolder with an `__init__.py`.
- That `__init__.py` defines a class decorated with `@register_module("some-name")`.

The bundled `dashboard` module is a working example — if you removed it and haven't added your own, put it back or drop in a module from [inkhub-modules](https://github.com/FrancescoDefulgentiis/inkhub-modules).

### `FileNotFoundError: Config file not found: src/config.json`

You're running the command from a folder other than the repo root, or you moved the config. Either `cd` to the repo root before running `python run.py`, or pass the config explicitly:

```bash
python run.py --config /full/path/to/config.json
```

### `ValueError: Invalid JSON in src/config.json`

A stray comma or missing quote broke the JSON. Copy the config through a JSON linter (or just paste it into any editor with JSON syntax highlighting) and fix the flagged spot.

---

## The dashboard module

### Weather says "unknown" or "—"

Open `src/modules/dashboard/config.json` and set `town` (and optionally `country`) to real values — the shipped defaults are placeholders (`YOUR_TOWN`, `YOUR_COUNTRY`) that the geocoder can't resolve. A working internet connection is also required for the initial fetch.

### The quote never changes

That's on purpose. The quote is refreshed **at most once per calendar day** and cached to disk, so restarting InkHub or switching away and back doesn't spam the ZenQuotes API. It will change on its own after midnight local time.

### The clock is in the wrong timezone

The clock uses the Pi's system timezone. Fix it once and every module benefits:

```bash
sudo timedatectl set-timezone Europe/Rome     # or your zone
```

---

## Modules and the launcher

### My new module doesn't appear in the launcher

Discovery only runs at startup, so make sure you restarted InkHub after adding the folder. Then check:

- The folder lives under `src/modules/`, not somewhere else.
- Its `__init__.py` contains `@register_module("your-name")` on a class that subclasses `Module`.
- Import errors show up in the logs — set `log_level` to `DEBUG` (or press `D`) and look for a traceback while discovering modules.

### The number keys do nothing when I press them

The interactive launcher only runs when both stdin and stdout are attached to a TTY. If you started InkHub from a systemd service, over an SSH pipe, or with `--no-menu`, the menu is intentionally disabled. Run `python run.py` from an interactive shell to get it back.

### How do I switch modules without the terminal menu?

Right now the terminal launcher is the only built‑in switcher. If you have physical GPIO buttons wired up, you can call `app.press_button(index)` from your own script; support for that as a first‑class feature is on the roadmap.

---

## Displays and rendering

### The image looks garbled or "wrong size"

That almost always means `panel_driver` doesn't match the physical panel. Try another driver name from `waveshare_epd/` — the width/height reported at startup (visible with `log_level: "DEBUG"`) should match your panel's advertised resolution.

### Refreshes are painfully slow

Full refreshes on e‑ink are inherently a few seconds long — that's the technology, not InkHub. To avoid unnecessary refreshes:

- Return a larger value from `next_update_delay()` in custom modules.
- Don't hammer `next_update_delay() = 0` in a loop.
- Consider a panel model that supports partial refresh if your project needs sub‑second updates.

### Can I use partial refresh?

Not through the built‑in `Display` wrapper, which does a full refresh via `self._epd.display(...)`. A partial‑refresh API is planned; in the meantime you can subclass `Display` and call the panel driver's partial‑refresh method directly.

---

## Running as a service

### `journalctl` shows the service restarting forever

The most common causes are:

- The `WorkingDirectory` in the unit file doesn't point at the repo root, so `src/config.json` isn't found.
- `ExecStart` doesn't use the venv's Python, so `waveshare_epd` or other deps aren't importable.
- SPI is not enabled on this boot (e.g. after re‑imaging the SD card).

Run the exact `ExecStart` command by hand from a shell — the real error will surface immediately.

### How do I read the logs?

```bash
journalctl -u inkhub.service -f     # follow live
journalctl -u inkhub.service -n 200 # last 200 lines
```

To crank up verbosity, set `"log_level": "DEBUG"` in `src/config.json` and restart the service.

---

## Development

### Can I develop InkHub on my laptop (no Pi)?

Yes, for everything except the actual panel driver:

- Comment out `spidev`, `gpiozero` and `lgpio` in `requirements.txt` if they refuse to install.
- You can run your `render()` methods in isolation and save the result with `image.save("preview.png")` to iterate on layout without a panel.
- The `waveshare_epd` folder isn't needed until you try to boot the full app on real hardware.

### Where does per‑module configuration live?

Next to each module's `__init__.py`, in a file called `config.json`. The root `src/config.json` intentionally only holds global settings (`panel_driver`, `log_level`). See [How to Add Your Custom Modes](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Adding-Custom-Modes) for details.

### How do I contribute a module back?

Publish it to [inkhub-modules](https://github.com/FrancescoDefulgentiis/inkhub-modules) via a pull request. Include a short README that describes what the module does and which config keys it accepts — that's what makes other users comfortable dropping it into their setup.

---

## Still stuck?

- Re‑read the relevant section of the [Installation Guide](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Installation-Guide).
- Turn on diagnostics (`D` in the launcher, or `"log_level": "DEBUG"` in the config) and look at the full traceback.
- [Open an issue](https://github.com/FrancescoDefulgentiis/inkHub/issues) with your Pi model, panel model, `src/config.json`, and the log output — the more context, the faster it can be triaged.
