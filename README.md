# Workshop mods

## Downloads

| Download | What to do with it |
| --- | --- |
| [**Coaches Window Tint 0.7.8** (.scs)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/Coach_Window_Tint.scs) | Put the file directly in your ETS2 mod folder. |
| [**HUD Layout Editor** (.zip)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/HUD_Layout_Editor.zip) | Extract the ZIP and follow `START-HERE.txt` to set up the editor. |

## Coaches Window Tint 0.7.8

1. Put the downloaded `Coach_Window_Tint.scs` directly in your ETS2 user mod folder, usually `Documents/Euro Truck Simulator 2/mod`. Leave the `.scs` file packed.
2. Disable the Steam Workshop copy of Coaches Window Tint in Mod Manager and enable the downloaded copy. Use one copy at a time.
3. Load your coach. The sound fix applies when the standard interior loads, regardless of which tint is fitted.

Requires ETS2 1.62, the Coaches DLC, and a standard MAN Lion's Coach, Scania Touring, or Volvo 9700 DD interior.

### Workshop Uploader and coach sounds

Version 0.7.8 restores the factory passenger ambience and exterior door opening and closing sounds. It uses the original `sound.sui` include for all 30 stock sound bindings. The exterior door fix was verified in-game.

The SCS Workshop Uploader rejects three factory sound bindings even with the original include: `bus_passengers`, `entrance_doors_open_ext`, and `entrance_doors_close_ext`. That is why this version is available as a direct download. See the [SCS Forum bug report](https://forum.scssoft.com/viewtopic.php?p=2174431).

## HUD Layout Editor

Extract the ZIP above, then run the setup script with your ETS2 or ATS 1.62 install folder:

```sh
python embed_stock.py "<game install folder>"
```

Open the generated `HUD-Layout-Editor.local.html` in your browser. Move the HUD elements you want and click **Save mod** to choose where to save `Custom_HUD_Layout.scs`. Browsers without a save dialog download the file instead. Setup uses the game’s HUD files once. Saving only writes the mod package. Keep the generated HTML for personal use.
