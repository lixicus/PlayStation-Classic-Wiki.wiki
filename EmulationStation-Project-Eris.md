# Mame

<ol>
<li>
<p>Create a folder called <code> Mame </code> in the roms folder.</p>
</li>
<li>
<p>Use a MAME 2003-Plus or MAME 0.78 romset. Libretro info <a href="https://docs.libretro.com/guides/arcade-getting-started/#step-2-use-the-correct-version-romsets-for-that-emulator" rel="nofollow">here</a>.</p>
</li>
</ol>

# Dreamcast / Genesis

<ol>
<li>
<p>Switch out the Dreamcast and Genesis cores with <a href="https://raw.githubusercontent.com/Jetup13/PlayStation-Classic-Wiki/main/Files/km_flycast_xtreme_libretro.zip" rel="nofollow">kmfd's Flycast core</a> &amp; an <a href="https://raw.githubusercontent.com/Jetup13/PlayStation-Classic-Wiki/main/Cores/cores/genesis_plus_gx_libretro.so" rel="nofollow">updated build of Genesis Plus GX</a> cores to fix launching issues.</p>
</li>
<li>
<p>Rename the Flycast core to <code> flycast_libretro.so </code> or edit the <code> es_systems.cfg </code> to reflect the change.</p>
</li>
</ol>

# Atari 800

<ol>
<li>
<p>Make sure to add your atari800 bios before launching the core.</p>
</li>
<li>
<p>If you launched the core beforehand then simply delete the file <code> atari800.cfg </code> in <code> \project_eris\opt\retroarch\config\retroarch\ </code>.</p>
</li>
</ol>

# Atari 2600

<ol>
<li>
<p>Open <code> \project_eris\opt\emulationstation\.emulationstation\es_systems.cfg </code> with a notepad editor.</p>
</li>
<li>
<p><code> CTRL + F </code> <code> a2600 </code></p>
</li>
<li>
<p>Switch <code> &lt;command&gt;es_launch_ra stella_libretro.so %ROM%&lt;/command&gt; </code> to <code> &lt;command&gt;es_launch_ra stella2014_libretro.so %ROM%&lt;/command&gt; </code></p>
</li>
<li>
<p>Save file</p>
</li>
</ol>

# N64

<ol>
<li>
<p>Open <code> \project_eris\opt\emulationstation\.emulationstation\es_systems.cfg </code> with a notepad editor.</p>
</li>
<li>
<p><code> CTRL+F </code> <code> n64 </code></p>
</li>
<li>
<p>Switch <code> &lt;command&gt;es_launch_ra parallel_n64_libretro.so %ROM%&lt;/command&gt; </code> to one of these choices:</p>
</li>
</ol>

<table role="table">
<thead>
<tr>
<th align="left"><a href="https://raw.githubusercontent.com/Jetup13/PlayStation-Classic-Wiki/main/Files/km_glupen64_libretro.zip" rel="nofollow">Glupen64 core</a></th>
<th align="left">Mupen64plus Next</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>&lt;command&gt;es_launch_ra km_glupen64_libretro.so %ROM%&lt;/command&gt;</code></td>
<td align="left"><code>&lt;command&gt;es_launch_ra mupen64plus_next_libretro.so %ROM%&lt;/command&gt;</code></td>
</tr>
</tbody>
</table>
<ol start="4">
<li>Save file</li>
</ol>

# PPSSPP / Drastic

<ol>
<li>
<p>Download <a href="https://raw.githubusercontent.com/Jetup13/PlayStation-Classic-Wiki/main/Files/ES_Additions.zip" rel="nofollow">ES Additions from ShreyaRayne</a></p>
</li>
<li>
<p>Download <a href="https://classicmodscloud.com/project_eris/mods/1.0.0/ppsspp_1.9.3_SONYPSC-2a76633.mod" rel="nofollow">PPSSPP</a> and <a href="https://classicmodscloud.com/project_eris/mods/1.0.0/drastic_2.5.0.4_SONYPSC-8217665.mod" rel="nofollow">Drastic</a> standalone and place it in the mods folder of your Poject Eris adapter</p>
</li>
<li>
<p>Copy and overwrite the <code>project_eris</code> folder/files from the ES_Additions.7z over to your Project Eris adapter</p>
</li>
</ol>