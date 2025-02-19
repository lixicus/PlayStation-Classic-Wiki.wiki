# Using a HDD

PSC suports up to 2TB external HDD for storage. The PSC does NOT support all manufacturers' hdds, so use Western Digital drives. Format as MBR/EXFat & connect via OTG with a sufficiently capable power brick. Unfortunately, GPT/NTFS formats are NOT supported by the PSC. If you buy a new drive, you'll need to format it as WD uses the GPT format, stock won't be recognized.

# OTG Cables

<ul>
<li>OTB cables only work after installing kernel</li>
<li>This is a small list of OTG cables that work. This should give you an idea on what to look for in a OTG cable</li>
</ul>

<table role="table">
<thead>
<tr>
<th align="left">Working</th>
<th align="left">Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><a href="https://www.amazon.com/Chromecast-Ethernet-Adapter-Micro-RJ45/dp/B07BDJN76M/" rel="nofollow">Chromecast Ethernet Adapter</a></td>
<td align="left">Includes Ethernet Adapter</td>
</tr>
<tr>
<td align="left"><a href="https://www.amazon.com/SUYAMA-Adapter-All-New-Nintendo-Playstation/dp/B07VVNNQ8Q/" rel="nofollow">HUB OTG 1</a></td>
<td align="left"></td>
</tr>
<tr>
<td align="left"><a href="https://www.amazon.co.uk/SUYAMA-Adapter-All-New-Nintendo-PlayStation/dp/B07Z4RHJ2D" rel="nofollow">HUB OTG 2 UK</a></td>
<td align="left"></td>
</tr>
<tr>
<td align="left"><a href="https://www.amazon.com/gp/product/B00LTHBCNM" rel="nofollow">Octopus 1</a></td>
<td align="left"></td>
</tr>
<tr>
<td align="left"><a href="https://www.amazon.co.uk/SAMTECH-Multi-function-Adapter-Connector-Smartphone-Black/dp/B00TZZM5UY" rel="nofollow">Octopus 2 UK</a></td>
<td align="left"></td>
</tr>
<tr>
<td align="left"><a href="https://www.ebay.com/itm/224981826889" rel="nofollow">Y Adapter 1</a></td>
<td align="left"></td>
</tr>
<tr>
<td align="left"><a href="https://www.amazon.com/gp/product/B07FY9Z9GD" rel="nofollow">Y Adapter 2</a></td>
<td align="left"></td>
</tr>
<tr>
<td align="left"><a href="https://www.amazon.com/gp/product/B00JCZ2FQQ" rel="nofollow">Y Adapter 3</a></td>
<td align="left"></td>
</tr>
</tbody>
</table>

# Wifi

<ul>
<li>Always insert your Wifi adapter into an OTG or externally powered USB hub</li>
<li>Drivers can be placed in <code>project_eris\etc\project_eris\SUP\modules</code>
</li>
<li>Edit and include the name of the module in <code>project_eris\etc\project_eris\CFG\modules_to_load</code> to add your module</li>
<li>Firmware needs to be placed in <code>project_eris\network\lib\firmware</code>
</li>
</ul>

<table role="table">
<thead>
<tr>
<th align="left">Working</th>
<th align="left">Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">MT7601U</td>
<td align="left">Requires <a href="https://drive.google.com/drive/folders/11KGGd-qUwgZXwzrYyuI98rTB_6SqMZqa" rel="nofollow">driver</a> and <a href="http://git.kernel.org/cgit/linux/kernel/git/firmware/linux-firmware.git/plain/mt7601u.bin" rel="nofollow">firmware</a>
</td>
</tr>
<tr>
<td align="left">R8152</td>
<td align="left">Requires <a href="https://drive.google.com/drive/folders/11KGGd-qUwgZXwzrYyuI98rTB_6SqMZqa" rel="nofollow">driver</a>
</td>
</tr>
<tr>
<td align="left">RTL8188EU</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">RTL8188FTV (RTL8188FU chip)</td>
<td align="left">Requires <a href="https://drive.google.com/drive/folders/11KGGd-qUwgZXwzrYyuI98rTB_6SqMZqa" rel="nofollow">driver</a>
</td>
</tr>
<tr>
<td align="left"><a href="https://www.amazon.com/wifi-adapter-usb-pc-network/dp/B008IFXQFU" rel="nofollow">TL-WN725N</a></td>
<td align="left"></td>
</tr>
</tbody>
</table>

# Fix for Cannot connect to wpa supplicant

Create a ssid.cfg file

First line SSID Second line password.

Example:

    MicrowaveToasterSSID
    MicrowavedBananasPassword

Save file in <code>project_eris\etc\project_eris\CFG\ </code>

Confirm if WiFi is working by loading RetroArch and checking Network Information

# USB Drive Fix

Using [MiniTool Partition Wizard 11](https://www.partitionwizard.com/download/v11/pw11-free.exe).

Deleted the partition and re-created it. This also allows you to format the drive to the format of your liking. Like FAT32 because or if you have BleemSync 1.0 then you can try exFAT or NTFS.

Steps:

Open MiniTool Partition Wizard 11.

Find and select your drive in the window.

Right-click and select "Delete".

Right-click again and select "Create".

Select the file system: choose your file system first(blanks out the name of the drive if you do this after naming it), name the drive "SONY" and choose 32KB for cluster size, press OK.

On the main window: Select "Apply" at the top left corner, press OK and wait for it finish successfully.

After that add all of the BleemSync/Project Eris/Autobleem files.

# Bluetooth Tutorial

Prep Work

You must make sure that you boot into Project Eris and enable the Bluetooth option in the boot menu settings screen.

Ensure you connect your Bluetooth adapter AND your Project ERIS Drive to your consoles front ports.

If you have a Wifi Adapter, you can ignore the above step and plug your Bluetooth adapter into your OTG/USB HUB along with your Wifi, ensure your Wifi is configured, and copy the IP address on the Project ERIS wireless menu.

You need to make sure you have PuTTY or another program that can launch it, like WinSCP.

Instructions

Connect your Console to your PC with a USB to micro USB cable capable of data transfer, such as the one that came with the console. Open your SSH software like PuTTY, and connect to your console using the settings listed on the main Project ERIS page.

If you use OTG and Wifi, you can leave your set up as it is, and substitute the IP address for the one you noted from the Wireless menu from your console earlier. You should see the Project ERIS logo in PuTTY when connected to the console.

# Joystick pairing without using the psc system terminal

To customize the joystick pairing just add in a pair/unpair routine to Eris's network init bash script, this works if you where also having issues with your bluetooth controller having to be re-paired every go around.

You'll have to find the MAC of your controller and replace the one in the example with your own, copy/paste that block at the end of project_eris\etc\project_eris\FUNC\0060_network.funcs, and then add a call to your new function at the end of init_networking()

Like :

For wired adapters

    udhcpc -R -n -p "/var/run/udhcpc.eth0.pid" -i eth0 &
For wireless adapters

    udhcpc -R -x hostname:"${HOSTNAME}" -t 10 -n -p "/var/run/udhcpc.wlan0.pid" -i wlan0 &
    }


Becomes : 

For wired adapters

    udhcpc -R -n -p "/var/run/udhcpc.eth0.pid" -i eth0 &
For wireless adapters

    udhcpc -R -x hostname:"${HOSTNAME}" -t 10 -n -p "/var/run/udhcpc.wlan0.pid" -i wlan0 &
    unpair_pair_controller
    }

# 8bitdo Wireless Dongle Mod

DON'T update the firmware on the USB adapter. If you have, just use the tool 8bitdo tool to downgrade it to the oldest firmware. You can use either the brown adapter or the grey one.

Press O + Start to turn on the controller (MacOS mode)

Enable pairing on the USB Adapter

Once paired, hold Select + Right for 3 seconds until the adapter flashes

# How to enable vibrations on PS4 controller with 8bitdo

Enter RetroArch and hold select and up for 3 seconds.
Youll be in xinput mode so your controller will work like an standard xbox pad with rumble.

# PSC Schematic

![Playstation_Classic_Schematic_by_bakueikozo](https://github.com/user-attachments/assets/a36304f1-e593-4717-871c-5ff5d8df172f)
