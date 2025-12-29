# Project Eris Installation

<table role="table">
<thead>
<tr>
<th align="left">Requirements</th>
<th align="left">Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">PlayStation Classic Console</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">5v 2a Power Supply</td>
<td align="left">Make sure its not a quick/fast charger</td>
</tr>
<tr>
<td align="left">USB Flash Drive or Micro/SD Adapter</td>
<td align="left">Not all usb adapters work due to the front port low power limit</td>
</tr>
<tr>
<td align="left">(Optional) External Powered USB Hub</td>
<td align="left">To bypass front port power limit for install</td>
</tr>
<tr>
<td align="left">(Optional) OTG Cable</td>
<td align="left">To bypass front port power limit <em>after</em> install</td>
</tr>
<tr>
<td align="left">Project Eris</td>
<td align="left"><a href="https://modmyclassic.com/wp-content/uploads/2025/08/Project_Eris-v1.0.0-fb9d576.zip" rel="nofollow">Download</a></td>
</tr>
<tr>
<td align="left">MiniTool Partition Wizard</td>
<td align="left"><a href="https://www.partitionwizard.com/free-partition-manager.html" rel="nofollow">Download</a></td>
</tr>
</tbody>
</table>

<ol>
<li>
<p>Insert USB/MicroSD adapter into your computer</p>
</li>
<li>
<p>Open MiniTool Partition Wizard</p>
</li>
<li>
<p>Locate the USB/MicroSD adapter &gt; Right Click the USB/MicroSD adapter &gt; Delete All Partitions</p>
</li>
<li>
<p>Right Click the empty partition &gt; Select Create &gt; Name the Partition Label <code>SONY</code> all caps &gt; Change File System to FAT32 &gt; Click ok and then Apply</p>
</li>
<li>
<p>Extract Project Eris zip contents to the newly formatted USB/MicroSD adapter</p>
</li>
<li>
<p>Plug the USB/MicroSD adapter into the PlayStation Classic console &gt; Turn on console &gt; Let it install Project Eris</p>
</li>
<li>
<p>After install make sure your PlayStation Classic console is off and eject the USB/MicroSD adapter &gt; Insert the USB/MicroSD adapter &gt; Copy/backup the files/folders from the USB/MicroSD adapter onto your computer (these will be needed in step 9)</p>
</li>
<li>
<p>Open MiniTool Partition Wizard and follow steps 3~4 again but choose NTFS or exFat for the File System</p>
</li>
<li>
<p>Copy back the file/folders from step 7 onto the USB/MicroSD adapter</p>
</li>
<li>
<p>Insert USB/MicroSD adapter into the PlayStation Classic console, power on, enjoy!</p>
</li>
<li>
<p>It's highly recommended to plug your Project Eris USB/MicroSD adapter into an OTG cable after install to prevent USB corruption and power related issues</p>
</li>
</ol>

<table role="table">
<thead>
<tr>
<th align="left">Step</th>
<th align="center">Image</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">Step 3</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/install1.png" alt=""></td>
</tr>
<tr>
<td align="left">Step 4</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/install2.png" alt=""></td>
</tr>
<tr>
<td align="left">Step 8</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/install8.png" alt=""></td>
</tr>
</tbody>
</table>

<ul>
<li><strong>Use an OTG cable or external USB powered hub to prevent damaging your PlayStation Classic and/or USB/MicroSD adapter</strong></li>
<li>OTG cables can't be used until after Project Eris installs</li>
<li>Not every USB Flashdrive or Micro SD Adapter works. This is due to the front ports only providing around 100mA. If the USB or Micro SD doesn't work try with another. Micro SD Adapter seem to require less among the two.</li>
</ul>

# Project Eris Boot Menu

### Settings

<ul>
<li>Press <code>L1</code> in the Boot Menu to enter Project Eris Settings menu</li>
</ul>

<table role="table">
<thead>
<tr>
<th align="left">Options</th>
<th align="left">Information</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">Enable Logging</td>
<td align="left">Enables log files in <code>logs\</code>
</td>
</tr>
<tr>
<td align="left">Clear Logs on Boot</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Force System Redump</td>
<td align="left">Forces backup process</td>
</tr>
<tr>
<td align="left">Link Internal &amp; USB Games</td>
<td align="left">Shows both Internal &amp; External Games in the Stock UI</td>
</tr>
<tr>
<td align="left">Display Games in Alphabetical Order</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Launch Games in RA from Stock UI</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Generate RA Playlist for Internal Games</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Generate RA Playlist for USB Games</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Network Support</td>
<td align="left">Enables WiFi</td>
</tr>
<tr>
<td align="left">Bluetooth Support</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Display RA Loading Screen</td>
<td align="left">Launching Stock UI w/RA shows a loading screen</td>
</tr>
<tr>
<td align="left">Display Project Eris Splay Screen</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Interrupt Sony Boot Animation</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Disable Health Warning</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Display App Launchers in Carousel</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Selected Theme</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Custom Theme Music</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Load Random Theme</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Boot Menu Music</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">Enable Write Access to GAADATA</td>
<td align="left"></td>
</tr>
</tbody>
</table>

### Network Manager

<ul>
<li>Must enable <code>Network Support</code> in the <code>Settings</code> menu</li>
<li>
<code>Cannot connect to wpa supplicant</code> error: Create a <code>ssid.cfg</code> file with the first line with your WiFi's <code>ssid</code>. Second line as the <code>password</code>. Place file in <code>project_eris\etc\project_eris\CFG\</code>
</li>
<li>Confirm WiFi is working by opening <code>RetroArch</code> &gt; <code>Information</code> &gt; <code>Network Information</code>
</li>
</ul>

> Example:

    MicrowaveToasterSSID
    MicrowavedBananasPassword

# Project Eris Desktop App

<ul>
<li><a href="https://modmyclassic.com/?download=1&amp;kccpid=5532&amp;kcccount=https://classicmodscloud.com/project_eris/ProjectErisDesktopUI1.0.0.zip" rel="nofollow">Download</a></li>
</ul>

<table role="table">
<thead>
<tr>
<th align="left">Step</th>
<th align="center">Image</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">Click new game</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/addgame1.png" alt=""></td>
</tr>
<tr>
<td align="left">Drag and drop your PS1 .bin/.cue/.iso/.img/.chd/.pbp rom into the filelist box</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/addgame2.png" alt=""></td>
</tr>
<tr>
<td align="left">Click <code>Edit Game &amp; Boxart</code> &gt; Search game &gt; Use the transfer info/cover buttons</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/addgame3.png" alt=""></td>
</tr>
<tr>
<td align="left">Click all <code>Auto Rename</code> buttons &gt; If using .bin/.cue click Edit cue file(s) &gt; Auto</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/addgame4.png" alt=""></td>
</tr>
<tr>
<td align="left">Generate Database &gt; Generate</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/addgame5.png" alt=""></td>
</tr>
</tbody>
</table>

# How to scan roms folder

<table role="table">
<thead>
<tr>
<th align="left">Step</th>
<th align="center">Image</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">Click File &gt; Scan <code>roms</code> folder &gt; RetroArch roms</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/scan1.png" alt=""></td>
</tr>
<tr>
<td align="left">Click accept for each rom</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/scan2.png" alt=""></td>
</tr>
<tr>
<td align="left">Generate Database &gt; Generate</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/scan3.png" alt=""></td>
</tr>
</tbody>
</table>

# How to scan transfer folder

<table role="table">
<thead>
<tr>
<th align="left">Step</th>
<th align="center">Image</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">Place your PS1 .bin/.cue/.iso/.img/.pbp roms into the transfer folder</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/transfer1.png" alt=""></td>
</tr>
<tr>
<td align="left">Click File &gt; Scan <code>transfer</code> folder</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/transfer2.png" alt=""></td>
</tr>
<tr>
<td align="left">Generate Database &gt; Generate</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/addgame5.png" alt=""></td>
</tr>
</tbody>
</table>

<ul>
<li>If you get <code>Unhandled exception...</code> error use Compcoms Experimental build.</li>
<li>
<a href="https://raw.githubusercontent.com/Jetup13/PlayStation-Classic-Wiki/main/Files/projectErisUI_experimental_test.zip" rel="nofollow">Download</a> &gt; Replace exe</li>
</ul>

# How to add PSX games (Transfer Folder)

<ul>
<li>Place your PSX games into the <code>transfer\</code> folder</li>
<li>They must be in <code>.bin/.cue</code>, <code>.pbp</code>, <code>.img</code>, or <code>.iso</code> format</li>
<li>No sub folders</li>
</ul>

# How to add games via FTP

Using a FTP program such as [WinSCP](https://winscp.net/eng/download.php) to SSH in Project Eris.

For starters you need to connect to the local network via Wifi dongle and look into the PSC Wifi settings for it's ip.

Example IP :
> 169.254.215.100

* What are the default Project Eris SSH login details? 

* HOST:169.254.215.100 USERNAME: root PASSWORD: Not Required PORT: 22 

* What are the FTP login details? 

* HOST:169.254.215.100 USERNAME: root PASSWORD: Not Required PORT: 21

* What are the Telnet login details?

* HOST:169.254.215.100 USERNAME: root PASSWORD: Not Required PORT: 23

# How to add Custom Game Covers

To add a custom cover the cover image must share the same filename as the game only with the png extension. If a custom cover is not provided in the transfer folder the tool will look for a cover image matching the game’s serial number in the covers folder : 

    \project_eris\opt\psc_transfer_tools\covers\
 
JPEG images are also supported by the stock UI however the extension must be changed to “.png” to work with the transfer tool. Note: JPEG files cannot be displayed as thumbnails in RetroArch's playlists.

# Project Eris / Autobleem Custom Game Covers

[Custom Game Covers](https://modmyclassic.com/wiki/index.php?title=PlayStation_Classic#Box_Art)

# How to add Custom Themes

Copy the theme files on the USB in the root THEME folder.

    \project_eris\theme\

# Project Eris Themes

[Custom Themes](https://github.com/lixicus/PlayStation-Classic-Wiki/blob/main/Files/psc-theme-hd-v1.0.zip)

# How to make a custom Project Eris Theme

![](https://github.com/lixicus/PlayStation-Classic-Wiki/blob/main/Images/StockUIHelp.png)

# How to add and modify Custom Mods

Install:

Copy the game/software .mod package to your USB in: 

    \project_eris\mods\

Modify: 

Copy all your `required` files to USB flash in: 

    \project_eris\etc\project_eris\SUP\launchers\'example_folder'\

# Mods & Ports

[Mods](https://github.com/lixicus/PlayStation-Classic-Wiki/wiki/Mods)

[Ports](https://gitlab.com/modmyclassic/ports)