# Workshop mods

## Downloads

| Download | Steam Workshop | What to do with it |
| --- | --- | --- |
| [**NaviGate - Windshield GPS 0.12.3** (.scs)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/Windshield_GPS_ETS2_1.62.scs) | — | Windshield GPS and four phone models, in portrait or landscape. Put the file directly in your ETS2 mod folder. |
| [**Coaches Window Tint 0.7.8** (.scs)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/Coach_Window_Tint.scs) | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3845342356) | Put the file directly in your ETS2 mod folder. |
| [**NaviGate - Coaches Infotainment GPS & Right Mirror 0.5.2** (.scs)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/NaviGate_Infotainment_Mirror.scs) | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3846375259) | Put the file directly in your ETS2 mod folder. |
| [**Coaches Night Ambient Lights 0.28.0** (.scs)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/Coach_Night_Ambient_Lights.scs) | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3845360590) | Put the file directly in your ETS2 mod folder. |
| [**Coaches LED Steering Wheels 1.0.5** (.scs)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/Coach_LED_Steering_Wheels.scs) | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3844278074) | Put the file directly in your ETS2 mod folder. |
| [**Dark GPS 1.6.6** (.scs)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/Dark_GPS_ETS2_1.62.scs) | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3843414168) | Put the file directly in your ETS2 mod folder. |
| [**NaviGate - Coaches GPS Tablet 0.15.2** (.scs)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/MAN_NaviGate_Infotainment.scs) | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3843076175) | Put the file directly in your ETS2 mod folder. |
| [**Smaller F2 Mirrors - ETS2 1.1.1** (.scs)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/Smaller_F2_Mirrors_1.62.scs) | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3840400238) | Put the file directly in your ETS2 mod folder. |
| [**HUD Layout Editor** (.zip)](https://github.com/eSingCZ/mod-downloads/raw/refs/heads/main/HUD_Layout_Editor.zip) | — | Extract the ZIP and follow `START-HERE.txt` to set up the editor. |

Leave `.scs` files packed. In Mod Manager, enable either the direct download or the corresponding Workshop copy, using one copy at a time. Where a Workshop link is listed, the download matches that mod's Workshop package for ETS2 1.62, except for Window Tint, whose sound-restored direct download is described below.

Use either NaviGate GPS Tablet or NaviGate GPS & Right Mirror at a time. Place the GPS & Right Mirror variant above Smaller F2 Mirrors and press F2 once to activate its tablet mirror.

## SCS Convoy - optional NaviGate mods

NaviGate GPS Tablet 0.15.2 and GPS & Right Mirror 0.5.2 are marked as optional for SCS Convoy. The host must allow optional mods; dedicated servers use `mods_optioning: true`.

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
