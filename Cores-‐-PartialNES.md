PartialNES is the original core built for Anode when it first released. Over time, it has been updated upon with improvements to accuracy and features.

It is marked for removal in 2.0.0
## Difference to Nessie
PartialNES works in a completely different way to Nessie. Apart from being less optimised, it's also built in a single c# file that's nearly 4500 lines long, making it difficult to work on.

## Update history
<table>

<tr>
<th>Update</th>
<th>Changes</th>
</tr>

<tr>
<td>2026.1-0.1b-xs</td>
<td>
<ul>
<li>Fixed some bugs with CPU official opcodes</li>
<li>Added more unofficial opcodes</li>
<li>Fixed the PPU's BG not rendering</li>
</ul>
</td>
</tr>

<tr>
<td>2026.1-1.1b-xs</td>
<td>
<ul>
<li>Updated the unofficial store instructions as there was no check for boundary cross</li>
<li>Updated 1 missing unofficial load instruction</li>
</ul>
</td>
</tr>

<tr>
<td>2026.1-2.1b-xs</td>
<td>
<ul>
<li>The core now handles frame advancing 1 frame at a time</li>
<li>Simplified reset code</li>
</ul>
</td>
</tr>

<tr>
<td>2026.1-4.2b-xs</td>
<td>
<ul>
<li>New PPU code for accuracy, but old code is still default</li>
<li>Partial implementation of palette read buffer on PPU</li>
<li>Partial implementation of OAM, including OAM DMA</li>
</ul>
</td>
</tr>

<tr>
<td>2026.1-6.2b-xs</td>
<td>
<ul>
<li>Sprites are now implemented</li>
<li>PPUSTATUS and OAM read/writes updated due to the sprites</li>
<li>Old PPU deprecated</li>
</ul>
</td>
</tr>

<tr>
<td>2026.1-s</td>
<td>
<ul>
<li>Improved the set pixel method to be better optimised</li>
</ul>
</td>
</tr>

<tr>
<td>2026.2-s</td>
<td>
<ul>
<li>Improved open bus accuracy</li>
<li>Fixed an issue where PPUCTRL does not affect the PPU t register</li>
<li>OAM DMA now actually transfers the final byte</li>
<li>Slight optimisations</li>
<li>Code cleanup</li>
</ul>
</td>
</tr>

<tr>
<td>2026.2.2</td>
<td>
<ul>
<li>Improvements to PAL support</li>
<li>Added the ability to force 60Hz on PAL</li>
<li>The Nintendo Header is now used if a game has it</li
</ul>
</td>
</tr>

<tr>
<td>2026.2.3</td>
<td>
<ul>
<li>PPU IO Bus now decays after $2FF cycles</li>
<li>The PPU (incorrectly) clears status flags when PPUSTATUS is read</li>
</ul>
</td>
</tr>

<tr>
<td>2026.3-0.0b</td>
<td>
<ul>
<li>Frame counter patched and added</li>
<li>Updated APU write registers</li>
<li>Length and linear counters decrease</li>
<li>Started implementation of greyscale mode for reads</li>
<li>Improved iNES support</li>
<li>Warnings and errors added so incompatible games don't crash</li>
<li>All iNES versions are now added</li>
<li>Auto-detection added for iNES and regions</li>
<li>Improved code comments</li>
<li>Data bus now has an internal and external version</li>
<li>Fixed bugs with certain registers</li>
<li>Fixed the address bus update timing for branch instructions</li>
<li>Fixed incorrect reads from address $2007 when the v register is $3F00</li>
<li>Added the palette RAM buffer quirk correctly</li>
<li>Address $2007 now only returns 6 bits, with the upper 2 being open bus</li>
<li>Removed an incorrect patch where the reading PPPUSTATUS cleared all status flags</li>
</ul>
</td>
</tr>

<tr>
<td>2026.3-1.0b</td>
<td>
<ul>
<li>Started work on DMC</li>
<li>APU Frame counter values are now hardcoded as the correct values rather than being calculated at reset</li>
<li>Loading order changed to prevent crashes with mapped carts</li>
<li>Removed high mapper nybble from archaic iNES</li>
<li>Fixed an issue where indexing a colour above $3F would cause a crash</li>
<li>Greyscale is now also implemented in the rendering code</li>
<li>Broken NROM carts no longer crash the emulator</li>
<li>Test output swapped from error to info</li>
</ul>
</td>
</tr>

<tr>
<td>2026.3-2.0b</td>
<td>
<ul>
<li>Improved accuracy when reading from address $2004</li>
<li>Frame Counter IRQ implemented</li>
<li>DMC IRQ Implemented</li>
<li>Frame counter timing is now more accurately implemented</li>
<li>Writing to certain registers now resets the frame counter with a delay</li>
<li>NMI and IRQ now use polling, and polling issues with BRK and branch have been implemented</li>
<li>BRK now works like NMI for IRQs, so the PC is now in the correct position</li>
<li>Code has more comments</li>
<li>Optimised the code</li>
<li>Invalid carts no longer crash the emulator</li>
<li>NES&lt;EOF&gt; is now checked on NES carts</li>
<li>Fixed a crash when moving the window across screens and below the taskbar</li>
<li>Frame counter now uses the length table</li>
<li>Sprite 0 hit now checks for the next line rather than the current line</li>
</ul>
</td>
</tr>
</table>