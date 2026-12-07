# Changelog

Changes since the first public release (1.5.10).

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
