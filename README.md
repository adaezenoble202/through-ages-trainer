![Through the Ages](./assets/hero.svg)

### [**📦 View Through the Ages (v1.1.7) Installation & Checksums (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# Through the Ages — Campaign Save Manager & Hotkey Suite (v1.1.7 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Through the Ages** (`v1.1.7`).

> **🔗 Release Distribution (`v1.1.7`):** The verified Windows 10/11 (x64) package (`through-ages-win64-v1.1.7-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `through-ages-win64-v1.1.7-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./presets/` and source bindings in `./core/`.

---

## Configuration & Save Modules (`Through the Ages` v1.1.7)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./presets/` |

---

## Default Configuration Profile (`./presets/through_ages_win64.json`)

```json
{
  "package": "through-ages-win64",
  "target": "Through the Ages",
  "version": "v1.1.7",
  "build_salt": "0xF917F7",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
through-ages-win64/
├── presets/
│   └── through_ages_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── through_ages_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Through the Ages` (`through-ages-win64`) |
| **Version** | `v1.1.7` (Build `0xF917F7`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `through-ages-win64-v1.1.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `e2de9557d7ed0186932ad5dc...` |
| **License** | `BSD-3-Clause` |

---

## Runtime Interface & Telemetry (`v1.1.7`)

![Through the Ages Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`through ages` · `through ages trainer` · `through ages v1.1.7` · `through ages windows 11` · `through ages x64` · `through ages download` · `through ages github` · `through ages 2026` · `through ages portable` · `through ages setup` · `through ages config` · `through ages release`
