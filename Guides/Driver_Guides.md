# Drivers

## Nvidia Drivers

- Follow [this](https://ubuntu.com/server/docs/nvidia-drivers-installation) to update **NVIDIA drivers**
    - Fix cant write to xorg file `sudo chmod u+x /usr/share/screen-resolution-extra/nvidia-polkit`
    - To enable all nvidia x server settings run `sudo nvidia-xconfig --cool-bits=value` value=28 for Fermi GPUs and up
    - If Gsync is not an option in Nvidia-X-Server-Settings make sure your selected GPU driver is an open one ex. `nvidia-driver-xxx-open` **Wayland has adaptive sync built into its System Settings use that if no Gsync**