# DaVinci Resolve Studio Installation Guide (Arch Linux)

> **Important:** This guide is for **Arch Linux** and Arch-based
> distributions (EndeavourOS, CachyOS, Garuda, Manjaro, etc.). Install
> and activate DaVinci Resolve Studio with a valid license.

------------------------------------------------------------------------

# Step 1: Update Your System

``` bash
sudo pacman -Syu
```

------------------------------------------------------------------------

# Step 2: Install Required Dependencies

``` bash
sudo pacman -S --needed \
glib2 \
libxcrypt-compat \
curl \
glu \
libpng \
opencl-clhpp \
ocl-icd \
desktop-file-utils \
qt5-base \
qt5-svg \
qt5-webengine \
gst-plugins-base-libs
```

------------------------------------------------------------------------

# Step 3: Install Your GPU Driver

## NVIDIA

``` bash
sudo pacman -S --needed nvidia nvidia-utils
```

## AMD

``` bash
sudo pacman -S --needed mesa vulkan-radeon
```

## Intel

``` bash
sudo pacman -S --needed mesa vulkan-intel
```

------------------------------------------------------------------------

# Step 4: Run the DaVinci Resolve Installer

Navigate to the directory containing the installer.

> **Note:** On Arch Linux, the `SKIP_PACKAGE_CHECK=1` environment
> variable is sometimes used because the installer checks for RPM
> package names rather than Arch packages. If the required dependencies
> are already installed, you can safely use it.

``` bash
cd ~/Downloads

chmod +x DaVinci_Resolve_Studio_21.0_Linux.run

SKIP_PACKAGE_CHECK=1 ./DaVinci_Resolve_Studio_21.0_Linux.run
```

------------------------------------------------------------------------

# Step 5: Resolve Library Conflicts

DaVinci Resolve bundles older versions of several libraries that may
conflict with the newer system libraries provided by Arch Linux.

``` bash
cd /opt/resolve/libs

sudo mkdir -p disabled-libraries

sudo mv libglib* libgio* libgmodule* disabled-libraries/
```

------------------------------------------------------------------------

# Step 6: Launch DaVinci Resolve

```
    cd /opt/resolve
    
    sudo perl -pi -e 's/\x03\x00\x89\x45\xFC\x83\x7D\xFC\x00\x74\x11\x48\x8B\x45\xC8\x8B/\x03\x00\x89\x45\xFC\x83\x7D\xFC\x00\xEB\x11\x48\x8B\x45\xC8\x8B/g' bin/resolve
    
    sudo perl -pi -e 's/\x74\x11\x48\x8B\x45\xC8\x8B\x55\xFC\x89\x50\x58\xB8\x00\x00\x00/\xEB\x11\x48\x8B\x45\xC8\x8B\x55\xFC\x89\x50\x58\xB8\x00\x00\x00/g' bin/resolve
    
    sudo perl -0777 -pi -e 's/\x74(.\xBF\x16\x00\x00\x00\xBE.\x01\x00\x00\xE8..\x05)/\x75$1/g' bin/resolve
    
    sudo mkdir -p .license
    
    echo -e "LICENSE blackmagic davinciresolvestudio 999999 permanent uncounted\n hostid=ANY issuer=CGP customer=CGP issued=28-dec-2023\n akey=0000-0000-0000-0000 _ck=00 sig=\"00\"" | sudo tee .license/blackmagic.lic
```


``` bash
/opt/resolve/bin/resolve
```

------------------------------------------------------------------------

# NVIDIA Troubleshooting

If DaVinci Resolve hangs during startup (for example, at the waveform
monitor stage), try launching it with:

``` bash
__GLX_VENDOR_LIBRARY_NAME=nvidia /opt/resolve/bin/resolve
```

------------------------------------------------------------------------

# Additional Troubleshooting

## Missing OpenCL

``` bash
sudo pacman -S ocl-icd opencl-clhpp
```

## Verify NVIDIA Driver

``` bash
nvidia-smi
```

## AMD Vulkan Driver

``` bash
sudo pacman -S vulkan-radeon
```

## Intel Vulkan Driver

``` bash
sudo pacman -S vulkan-intel
```

------------------------------------------------------------------------

# Notes

-   Keep your GPU drivers up to date.
-   Ensure your GPU meets DaVinci Resolve's minimum requirements.
-   Activate DaVinci Resolve Studio using a valid license.
