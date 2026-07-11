# Bottles

### Steam and Vortex Modding Instructions:

1. Open flatseal and add External Drive locations to the Bottles section of flatseal E.G Other Files
2. run `flatpak override --user com.usebottles.bottles --filesystem=~/.var/app/com.valvesoftware.Steam/data/Steam`
3. Enable Proton in Bottles. Settings -> General -> Intergrations -> Steam Proton Prefix -> On
4. Open Bottles and click on a game to mod **If game isnt in list launch it in steam first, and reopen bottles.**
5. Click run executable and select the vortex setup exe
6. Once done installing click on `Add shortcuts`
7. Add Vortex * Normally its installed here `/steamapps/compatdata/STEAMID/pfx/drive_c/Program Files/Black Tree Gaming Ltd/Vortex/Vortex.exe`
8. Run Vortex and mod! *Drag and drop zip files into Vortex to install mods*

- Fallout New Vegas
  - **NVSE**
    - Install it using Vortex
    - Go to game dir and rename `nvse_loader.exe` to `FalloutNVLauncher.exe`