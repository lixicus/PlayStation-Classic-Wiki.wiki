# AutoBleem - USB PlayStation Classic UI Launcher (WIP)

Current version 0.7.1 Ultimate please update your installations [HERE](https://github.com/screemerpl/cbleemsync/releases)
Please read this page before downloading AutoBleem [USB compatibility FAQ](https://github.com/screemerpl/cbleemsync/wiki/USB-compatibility-FAQ)
For installation tutorial look on YouTube videos on channels: Patton Plays, Restalgia, Madlittlepixel and others.

Join our discord server for support: https://discord.gg/AHUS3RM
NOTE: You do not need to uninstall BleemSync 0.4/0.7/1.0/1.0.1 from your console prior to use AutoBleem. Prepare new USB stick with AutoBleem and it will work as expected.
NOTE: If you already installed BleemSync 1.1 firmware in your PSC AutoBleem can be booted from rear USB port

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

# How to add Mods to AutoBleem

# How to add Themes to AutoBleem

# Database files

General usage of database files

The inital release package “Full version” DO contain Cover Repository databases. And this is probably everything you need to start your build. In case you want to make the installation small, doenload “Clean version” and then copy the databases to your USB dongle as on previous releases.

Database is split into three separate files by region. If you do not for example plan to play JAP region games, you can install just US or PAL. The reason for that split is the file size. Original cover repository in 226x226 PNG was about 1GB in size. I managed to use a lot of optimisations and finally shrink this into much smaller size, but it still is bit big for a small USB dongle.

The files are available on release page. Look for latest release for most updated databases.

REMEBER COPY DATABASE FILES TO /Autobleem/bin/db folder on USB, not any other place
Custom DB Updates

We also created a tool to dump and reload all png files in one shot. The tool is available here [DOWNLOAD](https://github.com/autobleem/abcoverpacker)

There is also a tool to edit cover databases available here [DOWNLOAD](https://github.com/autobleem/abCoverEdit)

# Credits and links

This software uses some parts of code based on open licences:

[BleemSync](https://github.com/pathartl/BleemSync) - some parts of bash scripts were reused from early BleemSync code. The credits go to ModMyClassic team (DoctorDalek/pathartl, compscom, Swingflip, cyanic and others).

[SQLite](https://www.sqlite.org/index.html) (sqlite.c / sqlite.h) Public domain - no license

UNECM - Copyright (C) 2002 Neill Corlett (GPLv2) (unecm.c)

RetroBoot distribution of Retroarch - genderbent, cores by KMDFManic - All components of the distribution are licenced as described here: http://docs.libretro.com/development/licenses/

# Frequently Asked Questions - FAQ

My Console Crashes / Does not load AutoBleem / I can not play games / AutoBleem goes to black screen

Get to our Discord for support.
Can I extend this project ?

Of course … it is fully open source using GPL3.0, also if you know any C++, SQL, Java or even how to make youtube videos talk to us on our Discord and join our team.
I can not see my game

AutoBleem does scan the game folder during boot and using smart algorithm it is trying to generate all files needed to run the game, but sometimes it fails. In this case AutoBleem WILL NOT ADD THE GAME to the MENU, so if you do not see your game … something is broken in it. The same rule is valid for other emulator cores in EvoUI
Known Issues/Limitations

    Encrypted PBP files are not loaded by PCSX … you can only use files created using Popstation/PSX2PSP software
    Some games may not be properly discovered or have missing covers
    To enable usage of shared Memory cards you need to run a game at least once before switching cards
