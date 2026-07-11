# Radiosonde Auto RX
## Compile
```bash
sudo nala update
sudo nala upgrade
sudo nala install python3 python3-venv sox git build-essential libtool cmake usbutils libusb-1.0-0-dev rng-tools libsamplerate-dev libatlas3-base libgfortran5 libopenblas-dev
sudo nala install rtl-sdr
sudo wget -O /etc/udev/rules.d/20-rtlsdr.rules https://raw.githubusercontent.com/osmocom/rtl-sdr/master/rtl-sdr.rules
echo "Paste This into the next file"
echo "blacklist dvb_usb_rtl28xxu
blacklist rtl2832
blacklist rtl2830
blacklist dvb_usb_rtl2832u
blacklist dvb_usb_v2
blacklist dvb_core"
sleep 5
sudo nano /etc/modprobe.d/rtlsdr-blacklist.conf
git clone https://github.com/projecthorus/radiosonde_auto_rx.git ~/radiosonde_auto_rx
cd ~/radiosonde_auto_rx/auto_rx
./build.sh
cp station.cfg.example station.cfg
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
- To run **Radiosonde Auto RX**
    ```bash
    cd ~/radiosonde_auto_rx/auto_rx/
    python3 -m venv venv
    source venv/bin/activate
    python3 auto_rx.py
    ```