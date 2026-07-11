# Linux Gamemode
```bash
sudo nala install meson libsystemd-dev pkg-config ninja-build git libdbus-1-dev libinih-dev build-essential systemd-dev
sudo git clone https://github.com/FeralInteractive/gamemode.git ~/gamemode/
cd ~/gamemode/
git checkout 1.8.2
./bootstrap.sh
gamemoded -t # Run this to verify it actually works
```
- If you get the error `PermissionError: [Errno 13] Permission denied: '/home/donovan/gamemode/builddir'` then make sure the gamemode directory is writable ex `sudo chmod 777 ~/gamemode/`
  
- If gamemode cant set CPU governor then follow this
  
    - 1:
        - Goto Settings -> Power Management -> Other Settings -> Switch Power Profile -> Performance
        - Reboot
    
    - 2:
        - Check which governor modes your CPU supports `cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors`
        - See current mode selected `cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor`
        - Change governor for all cores `echo "performance" | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor`

- Set games on Steam to use gamemode
    ```bash
    gamemoderun %command%
    ```