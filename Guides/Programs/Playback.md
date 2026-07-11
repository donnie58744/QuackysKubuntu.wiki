# Playback
1. Download Playback app image https://www.epilogue.co/downloads
2. Run these
```bash 
sudo usermod -a -G dialout $USER
sudo usermod -a -G plugdev $USER 
```
3. Reboot/Logout Playback will now have acess to USB devices
4. Run these commands
```bash
sudo touch /etc/udev/rules.d/99-epilogue.rules
sudo nano /etc/udev/rules.d/99-epilogue.rules
```
5. Add this to udev rules
```bash
# Operator Core
SUBSYSTEM=="usb", ATTR{idVendor}=="16d0", ATTR{idProduct}=="123B", MODE="0666"

# Operator Sync
SUBSYSTEM=="usb", ATTR{idVendor}=="16d0", ATTR{idProduct}=="123C", MODE="0666"

# GB Operator (release)
SUBSYSTEM=="usb", ATTR{idVendor}=="16d0", ATTR{idProduct}=="123D", MODE="0666"

# SN Operator
SUBSYSTEM=="usb", ATTR{idVendor}=="16d0", ATTR{idProduct}=="123E", MODE="0666"

# Legacy or internal prototypes
SUBSYSTEM=="usb", ATTR{idVendor}=="1d50", ATTR{idProduct}=="6018", MODE="0666"
SUBSYSTEM=="usb", ATTR{idVendor}=="1209", ATTR{idProduct}=="db42", MODE="0666"
```
6. Save the file[ctrl+x] and restart
