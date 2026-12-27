# Changelog

Changes since the first public release (1.5.10).

## 1.5.21

- **DMR Calls:** new **Autoscroll** box at the top right, on by default: the list follows the newest event. Untick it to read older ones; the rows shown then stay in place.

## 1.5.20

- **Interrupted voice:** when a repeater sends the voice in pieces, with idle bursts between them, every voice burst it sends is now played (a third of them was dropped). The parts the repeater does not send cannot be recovered.
- **Encryption:** the filler some repeaters send when the voice stops arriving is no longer taken for scrambled voice, so the call is not marked Encrypted.

## 1.5.19

- **DMR Calls:** the text of the two time slots is smaller and on three rows: the call, the place, then the alias and the Color Code.
- **Weak signals:** a short fade no longer cuts the rest of the voice superframe (up to 0.3 s), splits the call or moves it to the other time slot; frames with a few bit errors are decoded instead of being replaced.
- **Encryption:** a clear call is no longer marked Encrypted (and muted) after an encrypted one, or when the repeater sends Reverse Channel signalling. A wrong scrambled voice mark is removed as soon as clear voice is received.
- **Color Code:** when another transmitter with a different Color Code takes over the channel, its voice is heard after 3 bursts.
- **Direct mode:** two radios in the two time slots are each decoded with their own frequency error and deviation.
- **Position:** a radio that reports "position not known" is no longer listed with a position.

## 1.5.18

- **Panel:** Natural Voice (with Sel. I and Sel. II) is right below Auto Filter Audio.
- **Natural Voice:** the word "experimental" is removed from the name of the box.
- **Natural Voice:** Sel. I and Sel. II are round buttons, like the mode buttons of SDR#.
- **DMR Calls:** with long station names the horizontal scroll bar now reaches the Details column, which keeps a minimum width instead of being squeezed to nothing.
- **DMR Calls:** the corner between the two scroll bars is no longer a white square on a dark theme.
- **Waterfall box:** a long station line is wrapped on two or three rows: the place (from the first parenthesis) on the second row, the alias on the same row if it fits, else on a third.
- **Station names:** the last name and the place (city, state, country) are shown next to each DMR ID, for example `YO3ABC Mihai Serban (Cluj-Napoca, Cluj, Romania)`; parts that are empty in the RadioID file are left out. The same text is written to the call log.

## 1.5.17

- **Call log:** the default file is now doc\dmr_calls.csv (it was doc\calls.csv). A new file is started; the old one stays as it is and nothing is copied from it. A path of your own is not changed.
- **Settings:** the plugin's settings in SDRSharp.config are now named plugin.ms74ro.dmr.* (they were plugin.dmr.*). Existing settings are taken over at the first start; the old entries stay in the file, so an older version of the plugin still finds the settings it had before the update.

## 1.5.16

- **Scrambled voice detection:** a weak signal with fades is no longer taken for scrambled (encrypted) voice. A call is marked Encrypted only after a whole superframe (5 voice bursts in a row) whose AMBE frames all fail their check; any valid frame starts the count again.
- **Waterfall overlay:** the call box stays visible for 5 seconds after the signal stops, unless another transmission comes in that time.
- **Waterfall overlay:** the call box has a thin white border.

## 1.5.15

- **Panel:** Select Tabs on Signal is on the same line as Show Calls on Waterfall.
- **USBD location reports:** a Unified Single Block Data block carrying an LIP location report (service type 0) is shown as a Position in the list, with the position error, speed, direction of travel and the hashed source address of the radio; it is not shown when the radio reports its position error as not known (no valid fix). Other USBD content is still listed in hex.
- **Checked against the standards:** the CSBK opcodes, the rate 1 data block layout and the CRC masks of rate 1 and USBD were confirmed against ETSI TS 102 361-4 and ETSI TS 102 361-1; the LIP field layout and coordinate scaling against ETSI TS 100 392-18-1. None of it was checked on air.

## 1.5.14

- **Color Code** and **Ignore CC** (new boxes under Ignore Talkgroups): only calls on the listed color codes (0 to 15) are heard, or calls on the listed color codes are never heard (Ignore CC wins). Ignored calls are still listed. The square **CC** button next to each box opens a table of the 16 color codes (4 per row) with the tabs Listen and Ignore: the Color Code button opens Listen, the Ignore CC button opens Ignore.
- **CSBK opcodes corrected:** P_CLEAR is 0x2E (it was named at 0x2F, which is P_PROTECT); C_MOVE (0x39), P_MAINT, C_UDTHD, C_UDTHU, C_ACKVIT, C_RAND, C_DGNAHD and C_DGNAHU are named too; 0x38 is BS_Dwn_Act or, on a Tier III system, TD_GRANT_MI.
- **Rate 1 data blocks** are decoded and assembled like rate 1/2 and 3/4 ones, and **Unified Single Block Data** (USBD) is listed with its service type and bytes. Both were taken from DSD-FME and not checked on air.

## 1.5.13

- **Natural Voice (experimental)** (new box in the plugin window, off by default): filters the decoded voice (cuts rumble below 120 Hz and the harsh buzz above 3.4 kHz, adds a little warmth around 600 Hz) to make the synthetic AMBE+2 voice a bit smoother. Two filter sets to choose from (Sel. I and Sel. II, settings in the tooltips). How natural the voice can get is still limited by the codec.

## 1.5.12

- **Check for Updates** (new box in the plugin window, off by default): once a day the plugin asks GitHub for the newest release and, if there is one, shows "(vX available)" next to the version number, which links to the download page. Nothing is downloaded or installed, and no request is sent while the box is unticked.

## 1.5.11

- **Select Tabs on Signal** (new box in the plugin window, on by default): when a call or message is received, the **DMR Calls** and **DMR Signal** tabs are selected in SDR#, if the windows are open. A repeater with no call (only sync and Short LC rows) does not trigger it. 5 seconds after the last event or voice, the tabs that were selected before come back, unless you selected another tab meanwhile. If both windows are docked in the same tab group, only DMR Calls is selected. The keyboard focus does not change.
- The version number in the plugin window is now a link to the GitHub page of the plugin.
