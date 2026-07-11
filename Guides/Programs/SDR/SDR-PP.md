# SDR++
## Deb Package
https://github.com/AlexandreRouma/SDRPlusPlus/releases/tag/nightly

## Compile
```bash
sudo nala install libfftw3-dev libglfw3-dev libvolk-dev libzstd-dev libairspyhf-dev libiio-dev libad9361-dev librtaudio-dev libhackrf-dev
sudo nala install libairspy-dev
git clone https://github.com/AlexandreRouma/SDRPlusPlus.git ~/SDRPlusPlus
cd ~/SDRPlusPlus/
mkdir build
cd build
cmake ..
make -j<N>
sudo make install
```