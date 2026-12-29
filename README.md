# FL Studio Channel Rack Bulk Clone

Clone/duplicate 1 or multiple selected (green) channels in FL Studio's Channel Rack with **`Ctrl + D`** or **`Ctrl + C` → `Ctrl + V`** — with **zero external dependencies**.


## Demo

![Channel Rack Bulk Clone Demo](demo.gif)

[Watch Full HD Video (MP4)](demo.mp4)

## Features

- **`Ctrl + D` (Bulk Clone):** Duplicate all selected (green) channels at once (triggers `Alt + C`).
- **`Ctrl + C` → `Ctrl + V` (Copy/Paste Plugin):** Copy/clone selected channel(s) with `Ctrl + C` then `Ctrl + V` (configurable in `config.json`).
- **Zero External Dependencies:** Pure PowerShell + Win32 keyboard hook (works out of the box on Windows 10/11).
- **Channel Rack Focused Only:** Only active when FL Studio's Channel Rack is focused — Piano Roll, Playlist, Mixer, and text/rename inputs are unaffected.
- **System Tray Icon:** Pause/Resume, edit `config.json`, reload config, or exit in one click.

## Usage

1. Clone or download this repository:
   ```powershell
   git clone https://github.com/yusufcifcisound/fl-channel-rack-bulk-clone.git
   cd fl-channel-rack-bulk-clone
   ```
2. Double-click **`start.vbs`** (runs silently in the background with a System Tray icon).
3. In FL Studio's Channel Rack, select 1 or more channels (green selector lights) and press **`Ctrl + D`** (or **`Ctrl + C` → `Ctrl + V`**).

### Optional: Run Automatically with Windows
```powershell
.\install-startup.ps1
```
To remove from Windows Startup:
```powershell
.\uninstall-startup.ps1
```

## Configuration (`config.json`)

```json
{
  "clone_hotkey": "Ctrl+D",
  "ctrl_cv_clone": true,
  "start_paused": false
}
```

## License

MIT — see [LICENSE](LICENSE).
