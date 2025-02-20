# CDMage

[CDMage](https://www.romhacking.net/utilities/1435/) is a useful program to use if (for some reason) you don't want to use CHD files but want single bin/cue files for your disc based games. The program has more usages such as extracting files from a game.

Simply Load Cue > File > Save As > (Don't change track modes) OK.

# CHDMan

CHD is a compressed file format. It can be used for various emulators and is quite useful to save on space. You can use CHDMan to convert your bin/cue, bin/gdi, or iso files to chd.

[CHDMan Download](https://github.com/Jetup13/Retroid-Pocket-2-Plus-Wiki/blob/main/Extra/chdman.zip)

Simply place your bin/cue, gdi, or iso files into the same folder as CHDMan and run this command or use the bat file included:

> <p>CUE/GDI/ISO to CHD (Standard)</p>
    for /r %%i in (*.cue, *.gdi, *.iso) do chdman createcd -i "%%i" -o "%%~ni.chd"

If for some reason you're getting a performance hit using chd try this instead:

> <p>CUE/GDI/ISO to CHD (disabled LZMA)</p>
    for /r %%i in (*.cue, *.gdi, *.iso) do chdman createcd -i "%%i" -o "%%~ni.chd" -c cdzl,cdfl

# namDHC

[namDHC](https://github.com/umageddon/namDHC) is a chdman frontend. Great for those that want a user interface to convert their disc games to chd format.

# PNGoo

[PNGoo](https://pngquant.org/PNGoo.0.1.1.zip) is a lossy PNG compressor program. It can be used to compress or png files down with losing much quality. This is extremely useful when cutting down file sizes of cover art.

# Caesium Image Compressor

[Caesium](https://saerasoft.com/caesium/#downloads) let's you compress lots of your pictures in bulk by up to 90% without visible quality loss.

# Skraper UI

<table role="table">
<thead>
<tr>
<th align="left">Name</th>
<th align="center">Required</th>
<th align="left">Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><a href="http://skraper.net/" rel="nofollow">Skraper UI Download</a></td>
<td align="center">🟢</td>
<td align="left"></td>
</tr>
<tr>
<td align="left"><a href="https://www.screenscraper.fr/" rel="nofollow">Screen Scraper Acccount</a></td>
<td align="center">🔴</td>
<td align="left">Not required but useful for faster scraping</td>
</tr>
</tbody>
</table>

## ScraperUI Tutorial

<table role="table">
<thead>
<tr>
<th align="left">Step</th>
<th align="center">Image</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">#1 Login into your account or select I don't have an account &gt; Next</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/1skraper.png" alt=""></td>
</tr>
<tr>
<td align="left">#2 Select Generic Emulation &gt; Next</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/2skraper.png" alt=""></td>
</tr>
<tr>
<td align="left">#3 Click the folder icon and locate your <code>roms\</code> folder on your usb adapter &gt; Next</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/3skraper.png" alt=""></td>
</tr>
<tr>
<td align="left">#4 Click Next on the media setup wizard</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/4skraper.png" alt=""></td>
</tr>
<tr>
<td align="left">#5 Click the <code>Media</code> tab &gt; Press the minus bottom to remove one of the medias &gt; Switch the remaining media type to <code>Image</code> and <code>Box2D</code> &gt; Make sure <code>Link from node none</code> is set to on in the Gamelist link section</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/5skraper.png" alt=""></td>
</tr>
<tr>
<td align="left">#6 Click the <code>Game List</code> tab and click the arrow in the gamelist type field till its on emulationstation gamelist.xml</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/6skraper.png" alt=""></td>
</tr>
<tr>
<td align="left">#7 (Not recommended) If you want faster scraping you can have it set to match by filename only.</td>
<td align="center"><img src="https://github.com/Jetup13/PlayStation-Classic-Wiki/raw/main/Images/7skraper.png" alt=""></td>
</tr>
</tbody>
</table>

# Hasoon2000’s PSC Toolkit (Recovery Tools)

[PSCToolkit](https://mega.nz/folder/BRFHGQgC#rpQdDBfKZpvgmsnENsm-vQ) is a recovery tool to help those who have somehow corrupted their PSC Mini or those that want to revert back to the stock firmware, there is now an easier way to do it by minimizing the tech jargon or learning to use Google’s FASTBOOT system.

Now, 1st and foremost, the PSCToolkit folder MUST be placed in the root of C:\ Drive. If it is not, this program will not work. You will need a copy of your LBOOT.EPB and/or LRECOVERY.EPB for this to work. If you don't have a copy, you can probably find one online or borrow your friend's files. I was able to restore someone's PSC with my files and re-mod it again with no issues.

Hypothetically speaking, you can flash other kernels (Like Autobleem, etc) using this process. However, I never tested it nor have I inspected the inner kernel files, so do this at your own risk. To that note, everything is at your own risk. There's a chance of bricking your system if not done right, power loss, etc and I'm not responsible for anything that happens! 