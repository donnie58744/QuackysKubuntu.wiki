# Blu-ray Playback

## Method 1: VLC + MakeMKV

1. Install VLC with flatpak

```bash
flatpak install flathub org.videolan.VLC
```

- Install MakeMKV and blu-ray menu plugins, optionally FDK-AAC Encoding Plugin for VLC

```bash
flatpak install flathub org.videolan.VLC.Plugin.makemkv
flatpak install flathub org.videolan.VLC.Plugin.bdj
flatpak install flathub org.videolan.VLC.Plugin.fdkaac
```

2. Install MakeMKV with flatpak

```bash
flatpak install flathub com.makemkv.MakeMKV
```

- Make sure to register MakeMKV with a product key

3. Then open Flatseal to give access VLC and MAKEMKV to java executable

```bash
/usr/bin/java
```

## Method 2: Decryption Keys (AACS & BD+)

### Libraries

```bash
sudo apt install libbluray-bdj
sudo apt install libbluray3
sudo apt install libaacs0
sudo apt install libbdplus0
```

### Files

[VM Files](https://mega.nz/#!MFlTDYiT!I-laau3lrg9OgcAL-1DPk-c9ytxbOCKUj73NBhI8Cr0)

---

[Cached BD+ Tables 2019](https://mega.nz/#!Jd1xEQbJ!DRhG9eWLNnrmA5dcwHugnKxmVUpIsT9X-HKuuGjU7n8)

[Cached BD+ Tables Updated 2020](https://mega.nz/file/ZZdA3QCJ#FaL2ohltwFCtX91UMngB_dUtqht8JZ3-nRgnTAJD8jk)

[Cached BD+ Tables Updated 2021](https://mega.nz/file/pc0VTaYY#Tl1XMSex_Y9iCKmvYEKddr7GQQVQbMDEHJbw0uXumj0)

[Cached BD+ Tables Updated 2022](https://mega.nz/file/gVsRQQ7Y#JOJwO5woXdz2X73rrvHHBTYCdLposz7aiSVkEX4vChM)

[Cached BD+ Tables Updated 2023](https://mega.nz/file/AR8DDaib#GgSUMnNGBlVXdJT0BEkNkGm5f4NfodBaQ8SSgFFM4ZA)

---

[KEYDB.cfg](http://fvonline-db.bplaced.net/)

### Steps

1. Install libraries
2. Download files, including all the BD+ Cached Table links
3. Put the BD+ **VM Files** in the `~/.config/bdplus/vm0` directory
4. Put the **Cached BD+ Tables** *(~1.6GB)* in the `~/.config/bdplus/convtab` directory
5. Put FindVUK's **KEYDB.cfg** in the `~/.config/aacs` directory
6. Edit **KEYDB.cfg** and add/replace the device keys **(DK)**, processing keys **(PK)** and host certificates **(HC)** at the top with the ones from [this post](https://forum.doom9.org/showthread.php?p=1990091#post1990091) (valid up to MKBv81). Older keys can be found in [this thread](https://forum.doom9.org/showthread.php?p=1883655)

*[Credit](https://forum.doom9.org/showthread.php?t=176924)*
