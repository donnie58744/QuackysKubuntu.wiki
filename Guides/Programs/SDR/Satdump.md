# SatDump
## Compile
```bash
# Install dependencies on Debian-based systems:
sudo nala install git build-essential cmake g++ pkgconf libfftw3-dev libpng-dev libtiff-dev libjemalloc-dev   # Core dependencies
sudo nala install libvolk-dev libcurl4-openssl-dev                                                           # If this package is not found, use libvolk-dev or libvolk1-dev
sudo nala install libnng-dev                                                                                  # If this package is not found, follow build instructions below for NNG
sudo nala install librtlsdr-dev libhackrf-dev libairspy-dev libairspyhf-dev                                   # All libraries required for live processing (optional)
sudo nala install libglfw3-dev zenity                                                                         # Only if you want to build the GUI Version (optional)
sudo nala install libzstd-dev                                                                                 # Only if you want to build with ZIQ Recording compression
# (optional)
sudo nala install libomp-dev                                                                                  # Shouldn't be required in general, but in case you have errors with OMP
sudo nala install ocl-icd-opencl-dev                                                                          # Optional, but recommended as it drastically increases speed of some operations. Installs OpenCL.
sudo nala install intel-opencl-icd                                                                            # Optional, enables OpenCL for Intel Integrated Graphics

# If libnng-dev is not available, you will have to build it from source
git clone https://github.com/nanomsg/nng.git
cd nng
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON -DCMAKE_INSTALL_PREFIX=/usr ..
make -j4
sudo make install
cd ../..
rm -rf nng

# Finally, SatDump
git clone https://github.com/altillimity/satdump.git
cd satdump
mkdir build && cd build
# If you do not want to build the GUI Version, add -DBUILD_GUI=OFF to the command
# If you want to disable some SDRs, you can add -DPLUGIN_HACKRF_SDR_SUPPORT=OFF or similar
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr ..
make -j`nproc`

# To run without installing
ln -s ../pipelines .        # Symlink pipelines so it can run
ln -s ../resources .        # Symlink resources so it can run
ln -s ../satdump_cfg.json . # Symlink settings so it can run

# To install system-wide
sudo make install
```

- To run **SatDump**
    ```bash
    ./satdump-ui
    ```