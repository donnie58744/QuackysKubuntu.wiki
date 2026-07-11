# zRAM and Swap

## zRAM

zRAM is a Linux kernel module that allows the creation of Swap devices on memory. But the catch is that it does not just create them there; it also compresses them so that the system can store more data in memory, which allows accessing this data much faster than a traditional swap on SSD or HDD devices.

- Check if zRAM is already enabled

  `cat /proc/swaps`

- Turn Off Swap File
  - `sudo nano /etc/fstab`
    - Comment out `/swapfile   none   swap   sw   0    0`
  - `sudo swapoff -a`
- Enable zRAM
  - `sudo apt install zram-config`
  - `systemctl enable zram-config`
  - `systemctl start zram-config`
  - `sudo reboot`

### Customizing zram-config (Optional)

#### Modify ZRAM
*(such as the ZRAM size or compression algorithm), you can edit the initialization script.*

- Open `usr/bin/init-zram-swapping` in your preferred text editor.
- Use code with caution.Look for the echo commands and mem= rules. By default, it sizes the ZRAM as `totalmem / 2`.
- Save the file and reboot your system to apply the modifications.

## Swap

Swap file is like the page file for windows, if your ram gets full itll use storage as ram

```bash
cd ~
sudo swapoff /swap/swapfile
sudo rm /swap/swapfile
sudo mkdir -p /swap
sudo truncate -s 0 /swap/swapfile
sudo chattr +C /swap/swapfile
sudo fallocate -l 6G /swap/swapfile
sudo chmod 600 /swap/swapfile
sudo mkswap /swap/swapfile
sudo swapon /swap/swapfile
```

- Edit `/etc/fstab` and change the swap line to `/swap/swapfile  none swap sw 0 0`

  ```bash
  sudo nano /etc/fstab
  ```

- Check Swappiness

  ```bash
  cat /proc/sys/vm/swappiness
  ```

- Set Swappiness to 10 *I wouldnt set it lower as it makes the OS very schizo*

  - Create and edit a file `/etc/sysctl.d/10-swappiness.conf` add `vm.swappiness=10`

    ```bash
    sudo nano /etc/sysctl.d/10-swappiness.conf
    sudo sysctl --system
    ```

- The swap file will then only be used when my RAM usage is around **80** or **90** percent.

### Clear memory swap

`sudo swapoff -a; sudo swapon -a` **Make sure you have enough memory to swap into physical!!**