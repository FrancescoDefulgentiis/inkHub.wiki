# How to Add Your Custom Modes

InkHub is designed to be **drag‑and‑drop extensible**. A "mode" (or *module*) is nothing more than a folder inside `src/modules/` that knows how to draw a Pillow image the size of the panel. Drop the folder in, restart InkHub, and it appears automatically on one of the launcher's switch buttons.

This page walks you through building your own module from scratch.

---

## 1. How modules are discovered

At startup, InkHub imports every subpackage of `src/modules/`. Any class decorated with `@register_module("name")` is added to the registry and becomes:

- selectable from the interactive launcher (buttons 1‑9),
- available to the app as the initial module,
- ready to be published to the [inkhub-modules](https://github.com/FrancescoDefulgentiis/inkhub-modules) collection.

Because discovery is 100% folder‑based, **you never edit any registry or wiring file**. Copy a folder in, and it just appears.

---

## 2. Module anatomy

A minimal module has this layout:

```
src/modules/
└── my_mode/
    ├── __init__.py     # your Module subclass, decorated with @register_module
    └── config.json     # your module's settings (may be an empty {})
```

That's it. If your module grows, feel free to split it across sibling files (`_helpers.py`, `_layout.py`, …) — only `__init__.py` needs to expose the registered class.

---

## 3. The `Module` contract

Every module subclasses `src.module.Module`. The base class handles the boring parts (background render thread, image queue, action button plumbing) so you can focus on drawing.

Here's the surface you need to know about:

| Member                       | Purpose                                                                                            |
| ---------------------------- | -------------------------------------------------------------------------------------------------- |
| `self.config`                | The `dict` loaded from your module's `config.json`.                                                |
| `self.width`, `self.height`  | Panel size in pixels — use them to lay out your image.                                             |
| `self.new_image(color=255)`  | Convenience: create a blank 1‑bit Pillow image the size of the panel.                              |
| `render() -> Image.Image`    | **Required.** Return the next image to display.                                                    |
| `next_update_delay()`        | Optional. Return seconds until the next automatic redraw, or `None` for "wait for an event".      |
| `on_action_button()`         | Optional. Called when the user presses the action button (key `0` in the terminal launcher).       |
| `start()` / `stop()`         | Optional lifecycle hooks. Override them (calling `super()`) if you need to spin up background I/O. |

The render loop is: `render()` → push image → wait `next_update_delay()` seconds (or wait for a wake event) → repeat.

---

## 4. Your first module

Let's build a module called `hello` that draws "Hello, InkHub!" once and never refreshes.

### 4.1 Create the folder

```bash
mkdir -p src/modules/hello
```

### 4.2 Add `config.json`

Even if you have no options yet, keep the file — it's the convention every module follows.

```json
{
  "greeting": "Hello, InkHub!"
}
```

### 4.3 Add `__init__.py`

```python
from __future__ import annotations

from PIL import ImageDraw, ImageFont

from ...module import Module
from ...registry import register_module


@register_module("hello")
class HelloModule(Module):
    """Render a single greeting and stop."""

    def __init__(self, config, size):
        super().__init__(config, size)
        self._greeting: str = str(self.config.get("greeting", "Hello!"))

    def render(self):
        image = self.new_image()          # blank white 1-bit image
        draw = ImageDraw.Draw(image)
        font = ImageFont.load_default()

        text = self._greeting
        text_w, text_h = draw.textbbox((0, 0), text, font=font)[2:]
        draw.text(
            ((self.width - text_w) // 2, (self.height - text_h) // 2),
            text,
            font=font,
            fill=0,
        )
        return image

    def next_update_delay(self):
        # None = "don't redraw until the action button (or a switch) wakes me".
        return None
```

### 4.4 Try it

Restart InkHub. The launcher menu now shows `hello` on one of the switch buttons — press its number to make the greeting appear on the panel.

That's the whole story: **one folder, one class, one `render()` method.**

---

## 5. Refresh strategies

E‑ink refreshes are slow and cause wear, so pick the update cadence that fits your data.

### On demand only

```python
def next_update_delay(self):
    return None
```

The render thread sleeps until something calls `on_action_button()` or the user switches to your module.

### On a timer

```python
def next_update_delay(self):
    return 60.0   # redraw once a minute
```

### Aligned to the next minute (clock‑style)

```python
from datetime import datetime

def next_update_delay(self):
    now = datetime.now()
    return 60 - now.second - now.microsecond / 1_000_000
```

---

## 6. Handling the action button

The interactive launcher has a dedicated "action button" (key `0`). Override `on_action_button` to react to it:

```python
def on_action_button(self):
    self._page = (self._page + 1) % 3   # flip pages, toggle a mode, whatever
    super().on_action_button()          # wakes the render thread
```

Always call `super().on_action_button()` (or set `self._render_wake`) so the panel refreshes right away.

---

## 7. Reading configuration

Your `config.json` is loaded automatically and handed to your constructor as a `Mapping`. Treat it like any other dict:

```python
def __init__(self, config, size):
    super().__init__(config, size)
    self._town = str(config.get("town", "London"))
    self._interval = float(config.get("interval_seconds", 300))
```

Give every key a sensible default — that way a missing or partial `config.json` never crashes your module. If the file is missing, empty, or invalid JSON, InkHub logs a warning and hands you `{}`.

---

## 8. Drawing tips

- The panel is **1‑bit** (`"1"` mode). Use `fill=0` for black pixels and `fill=255` for white.
- Use `self.new_image()` — it already matches the panel size and colour depth.
- Load fonts with `PIL.ImageFont.truetype(path, size)`; ship the `.ttf` inside your module folder if you want to be self‑contained.
- Reference the built‑in `dashboard` module (`src/modules/dashboard/`) for a fuller example that combines text layout, icons and cached network data.

---

## 9. Sharing your module

Once your module works, please consider contributing it back!

1. Move your folder into a fork of [inkhub-modules](https://github.com/FrancescoDefulgentiis/inkhub-modules).
2. Add a short `README.md` inside the folder explaining what it does and which config keys it accepts.
3. Open a pull request — new modules are always welcome.

Anyone who wants to use it just copies the folder into their own `src/modules/` and restarts InkHub. No wiring, no registry edits, no fuss.

Happy coding! If you get stuck, the [Troubleshooting and FAQ](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Troubleshooting-and-FAQ) page covers the most common issues.
