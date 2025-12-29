# About

[AutoBleem](https://autobleem.github.io/) is a tool to make your PlayStation Classic more usefull. It is relatively safe way to add games , change look and feel, change advanced configuration of your mini console.
# AutoBleem installation

1. Download the ZIP file from the release page [HERE](https://github.com/screemerpl/cbleemsync/releases) - you can select one of the packages

    autobleem-0.7.x-full - contains all covers for any region
    autobleem-0.7.x-ntscU/palE/ntscJ - contains only covers for selected region
    autobleem-0.7.x-clean - no cover databases (have to be installed manually)
    autobleem-0.7.x-RetroBoot - a version based on full package but also including RetroBoot preinstalled (Only this version can use full RetroArch integration)

2. Extract the contents to the root of your FAT32(recommended) or ext4 formatted USB flash drive
3. Name your flash drive SONY. This is a requirement.
4. If you decided to use clean installer - download Cover Repository databases (three separate files for NTSC-U, PAL and NTSC-J)
5. Copy Cover Repository databases into /{Your USB}/Autobleem/bin/db not needed if you downloaded full or region packages
6. You may want to install additional themes … find them on reddit/autobleem.tk and copy to themes folder (follow folder structure)
# How to add Mods to AutoBleem

# How to do Automatic Games Scaning in AutoBleem

To allow AutoBleem to scan your games they need to be inserted into Game folder. Just take your game folder and drop it there. As soon there is .bin file inside this folder AutoBleem will try to generate all other needed files for you on console boot. So structure can be as follows:

Games/
     Resident Evil 2 Leon/
           Resident Evil.bin
     Silent Hill/
            Silent Hill.cue
            Silent Hill.bin
     Revolt/
             Revolt.PBP

This version can also create those folders for you if you drop them directly to Game folder, but it is based on an assumption that game image files are correct (especially CUE files) and some games may not be added this way.

There are databases attached to this file with all covers and metadata. Also AutoBleem will create folders to store your save data and configuration.

# How to add Themes to AutoBleem

# Credits and links

This software uses some parts of code based on open licences:

[BleemSync](https://github.com/pathartl/BleemSync) - some parts of bash scripts were reused from early BleemSync code. The credits go to ModMyClassic team (DoctorDalek/pathartl, compscom, Swingflip, cyanic and others).

[SQLite](https://www.sqlite.org/index.html) (sqlite.c / sqlite.h) Public domain - no license

UNECM - Copyright (C) 2002 Neill Corlett (GPLv2) (unecm.c)

RetroBoot distribution of Retroarch - genderbent, cores by KMDFManic - All components of the distribution are licenced as described here: http://docs.libretro.com/development/licenses/
