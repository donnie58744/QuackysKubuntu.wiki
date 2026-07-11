# Bluetooth

## Device not shown?

```bash
sudo nano /etc/bluetooth/main.conf
```
- Change `Controler Mode=` then test all options `dual`,`bredr`,`le`

## Disable Handsfree and Headset profiles

1. ```bash
   # disable Bluetooth’s “switch to headset profile when an input stream appears”
   wpctl settings --save bluetooth.autoswitch-to-headset-profile false
   ```

2. Create a file at `~/.config/wireplumber/policy.lua.d/11-disable-headset.lua` with:

   ```lua
   -- disable “use headset profile” completely
   bluetooth_policy.policy["media-role.use-headset-profile"] = false
   ```

3. Create a file at ```~/.config/wireplumber/wireplumber.conf.d/51-stop-swapping-profiles.conf``` with:

   ```lua
   ## Disable automatic switch to HSP/HFP
   wireplumber.settings = {
     bluetooth.autoswitch-to-headset-profile = false
   }
   
   ## Only enable A2DP roles (remove HFP/HSP entirely)
   monitor.bluez.properties = {
     bluez5.roles = [ a2dp_sink a2dp_source ]
   }
   ```

   - This completely hides HFP/HSP so you’ll only ever see the high-fidelity A2DP options 

4. Restart WirePlumber

   ```bash
   systemctl --user restart wireplumber
   ```