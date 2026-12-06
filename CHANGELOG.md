# Changelog

Changes since the first public release (1.5.10).

## 1.5.13

- **Natural Voice (experimental)** (new box in the plugin window, off by default): filters the decoded voice (cuts rumble below 120 Hz and the harsh buzz above 3.4 kHz, adds a little warmth around 600 Hz) to make the synthetic AMBE+2 voice a bit smoother. Two filter sets to choose from (Sel. I and Sel. II, settings in the tooltips). How natural the voice can get is still limited by the codec.

## 1.5.12

- **Check for Updates** (new box in the plugin window, off by default): once a day the plugin asks GitHub for the newest release and, if there is one, shows "(vX available)" next to the version number, which links to the download page. Nothing is downloaded or installed, and no request is sent while the box is unticked.

## 1.5.11

- **Select Tabs on Signal** (new box in the plugin window, on by default): when a call or message is received, the **DMR Calls** and **DMR Signal** tabs are selected in SDR#, if the windows are open. A repeater with no call (only sync and Short LC rows) does not trigger it. 5 seconds after the last event or voice, the tabs that were selected before come back, unless you selected another tab meanwhile. If both windows are docked in the same tab group, only DMR Calls is selected. The keyboard focus does not change.
- The version number in the plugin window is now a link to the GitHub page of the plugin.
