# DMR Decoder for SDR#

A DMR (ETSI TS 102 361) decoder plugin for SDR#. It works with any SDR# source (Airspy, RTL-SDR, SDRplay, SpyServer, IQ recordings) because it decodes the channel SDR# has already tuned and filtered, not the device itself.

Romanian version: [README.ro.md](README.ro.md).

Binary release only: the source code is not published.

This is an independent third-party plugin for SDR#. It is not made, certified or endorsed by Airspy.

## Screenshots

The plugin's own windows, drawn by the plugin itself with sample data (no live signal; the station names are fictitious). In SDR# they follow the SDR# theme.

![The plugin window](docs/images/panel.png)

![The DMR Calls list with control rows](docs/images/events.png)

![The DMR Signal window](docs/images/signal.png)

## Features

- **4FSK demodulation:** FM discriminator, root-raised-cosine filter (roll-off 0.2) and sync on the BS, MS and Direct Mode TS1/TS2 sync words. Signal polarity is detected automatically.
- **Both time slots (TS1/TS2):**
  - on repeaters the slot number is read from the CACH (verified on one repeater recording, see below);
  - in Direct Mode it comes from the sync word;
  - mobile (MS) transmissions carry no slot number and are shown as "Slot A/B".
- **Calls:**
  - read from the Voice LC header, the embedded LC (late entry) and the terminator;
  - source and target IDs, group or private call, Color Code;
  - encryption detected from the PI header and the privacy bit; the PI header's algorithm ID (shown with its usual name: ARC4, DES, AES-128, AES-256) and key ID (**unverified**: no test signal with a PI header);
  - scrambled voice without any PI header or privacy flag ("basic privacy"): a whole superframe of voice bursts (5 in a row) whose EMB is valid but whose AMBE frames all fail their check is kept as encrypted voice (a weak signal, with fades, does not count), the call goes on with its IDs and is marked "Encrypted", and nothing is played (measured on a real radio with its encryption on);
  - voice LCs with the Motorola feature set (FID 0x10) are read like the standard ones (sent by the same radio).
  - symbol signal-to-noise ratio of each call (dB), shown at the call end and written to the call log.
- **AMBE+2 voice through mbelib:**
  - audio of the selected slot (Auto/TS1/TS2), with AGC, through the SDR# RAW audio path, or in NFM mode when **Voice in NFM** is ticked;
  - encrypted calls are never played;
  - a voice burst missing inside a call is filled by repeating the last valid voice frame, so the audio keeps its timing (measured: one radio transmits nothing in one voice burst every 1.08 s, with or without DCDM and at any power, 60 ms each time); **Voice Frames** in **DMR Signal** shows how many frames were repeated.
- **Talker Alias** (7-bit, ISO-8859, UTF-8 and UTF-16 formats) from the embedded LC, shown once it is complete (verified with one radio, see below), and **GPS** (**unverified**: no test signal was available).
- **Packet data:**
  - data header plus rate 1/2, rate 3/4 (trellis) and rate 1 blocks, checked with CRC-9 and CRC-32 (rate 1 checked against ETSI TS 102 361-1 only, **unverified** on air);
  - Unified Single Block Data (USBD): an LIP location report (service type 0) is shown as a Position with the position error, speed, direction of travel and the hashed source address of the radio (field layout from ETSI TS 102 361-4 table 6.79, coordinate scaling from ETSI TS 100 392-18-1; not shown when the radio reports the position error as not known), any other content as its service type and 10 bytes in hex (**unverified** on air);
  - IPv4/UDP payloads: text messages (port 4007, verified) and LRRP positions (port 4001, **unverified**).
- **Control messages:**
  - Short LC from the CACH of repeaters, listed when it changes: Null, Activity Update (activity of each slot and the 8-bit hash of its address), other opcodes in hex (Null and Activity Update with group voice and idle verified on air, a repeater sending Null on both slots while there is no call);
  - Preamble CSBK (target, source, group or private, blocks to follow; verified on air for private and group text messages);
  - other CSBKs and MBC headers with their bytes in hex, listed when they change. Standard CSBKs are named: CT_CSBK (Channel Timing, sent by a radio with DCDM on after each transmission, seen on air), UU_V_Req, UU_Ans_Rsp, NACK_Rsp, BS_Dwn_Act and the Tier III C_ALOHA, C_AHOY, C_ACKD, C_BCAST, P_CLEAR, P_PROTECT, C_MOVE and others (opcodes checked against ETSI TS 102 361-4 annex B.1, **unverified** on air). Other opcodes are shown as opcode and feature set, with the manufacturer name when the feature set is in the registered list (Motorola, Hytera, Tait, JVCKenwood, Vertex Standard, Kirisun and others; only Motorola was seen on air, the other names are **unverified**). Embedded LCs with a manufacturer feature set that is not decoded are listed the same way (opcode, FID, name, bytes), when they change.
- **Tabs:** when a call or message is received (a repeater with no call, sending only Short LC rows, does not count), the DMR Calls and DMR Signal tabs are selected in SDR#, if the windows are open; 5 seconds after the last event or voice the previously selected tabs come back, unless you selected another tab meanwhile. Can be switched off with **Select Tabs on Signal**.
- **Waterfall overlay:** the current call of each slot in a box beside the VFO, at the top of the waterfall.
- **Station names:** callsign, first name, last name and place (city, state, country) next to each DMR ID, from a RadioID `user.csv` file.
- **CSV call log:** start, duration, slot, Color Code, type, source, target, alias, encryption (with the PI header's algorithm and key), voice frames, BER, frequency, the station names of the source and (for private calls) the target, and the symbol SNR.
- **Signal diagnostics:**
  - frequency error (Hz), deviation of the +3 symbol (Hz) and sync correlation;
  - percentage of bits corrected by FEC;
  - histogram of the symbol levels (the 4FSK "eye").
- **Tier III trunking (unverified: no Tier III system was available for testing):**
  - follows voice grants (PV/TV/BTV_GRANT) and retunes the VFO to the voice channel;
  - returns to the control channel after 2 s without voice;
  - uses an LPCN→MHz channel table and an optional talkgroup filter.

> **Unverified features.** GPS / LRRP and Tier III trunking are implemented from the specification and reference code but could not be tested on a real signal. They may not work, or may work only partly. Recordings of these signals are welcome.

Not implemented:

- **Capacity+:** the protocol is proprietary to Motorola, and neither its specification nor a recording was available to check it against.
- **MBC continuation blocks:** only the MBC header is listed.

## Verification status

- **Not yet checked on air:**
  - Talker Alias from other radios and the other character formats (only one radio was tested);
  - GPS and LRRP;
  - the PI header's algorithm and key IDs (no encrypted test signal);
  - Short LC opcodes other than Null and Activity Update, activity codes other than idle and group voice, and MBC headers;
  - Tier III grants and following;
  - the additional CSBK names (C_ACKU, P_ACKD, P_ACKU, PD_GRANT_MI), the Short LC Control/Payload Channel System Parameters names (not decoded further: their field layout was not confirmed), and the Feature Set ID (manufacturer) names other than Motorola (from the ok-dmrlib list).

## Installation

1. Close SDR#.
2. Copy the folder `ms74ro.DMR` of the archive into the `Plugins` folder of your SDR# installation. SDR# loads every `*.dll` in `Plugins` and its subfolders. The folder holds the plugin (`SDRSharp.DMR.dll`), `mbelib.dll` and the README files.
3. Start SDR#. The plugin is in the **Plugins** sub-menu of SDR#, listed as `FFT : DMR Decoder`.

`mbelib.dll` is the AMBE+2 voice codec (https://github.com/szechyjs/mbelib, ISC licence, copyright notice in `mbelib-LICENSE.txt`). Without it the plugin decodes everything except the audio. See the legal notice at the end about patents.
## How to use

### Listening to a DMR channel (Airspy, RTL-SDR, ...)

1. Start SDR#, select your device as the source and press **Play**.
2. Tune the VFO to the centre of the DMR channel. A DMR signal is 12.5 kHz wide; on the waterfall it looks like a dense, square block.
3. Set the mode to **RAW** and the **filter bandwidth** to **12500 Hz**. To stay in **NFM** instead, tick **Voice in NFM** (see Settings).
4. Open **Plugins → FFT : DMR Decoder** and tick **Enabled**.
5. Use the two icon buttons in the plugin window to open the **DMR Calls** and **DMR Signal** panels.
6. Check the status beside **Enabled** (one short line; hold the mouse over it for the full explanation). Advice, when there is some, appears on a second line below it:
   - **Select RAW mode:** the mode is not RAW yet (in NFM: tick **Voice in NFM**, or switch to RAW);
   - **(NFM)** after the status: voice plays in NFM (RAW is recommended);
   - second line **NFM: untick Filter Audio**: SDR#'s Filter Audio makes the voice muffled in NFM;
   - **Filter too narrow:** the channel rate is below 12,000 S/s, set the filter to 12,500 Hz;
   - **No sync:** no DMR signal is found. Check the tuning, the gain and the frequency error;
   - **Synchronised:** decoding works;
   - second line **no voice: mbelib.dll missing**: add `mbelib.dll` next to the plugin;
   - second line **call log failed**: the call log file cannot be written (see the tooltip).
7. In **DMR Signal**, if the **Frequency Error** stays above about ±1 kHz, correct your device's PPM setting in SDR#. RTL-SDR dongles without a TCXO often need this.

### Playing an IQ recording

1. Select **Baseband File Player** (IQ file) as the source and open the `.wav` recording.
2. Press **Play**, then follow steps 2 to 6 above.

### Recording a signal for analysis

In SDR#, open the **Recording** plugin, select **Baseband** and record for 1 to 2 minutes while there is traffic on the channel.

### Settings

| Setting | What it does |
|---|---|
| **Enabled** | Starts or stops the decoder. The status is shown on the right. |
| **Audio Slot** | Which slot is heard. **Auto** plays the first call that starts and stays on it until it ends. **TS1/TS2** play only that slot, which is useful on repeaters with calls on both slots at once. |
| **Audio Talkgroups** | Only group calls to these talkgroups are heard, for example `100, 200`. Empty = every call is heard. Private calls and calls to other talkgroups are still listed in **DMR Calls** and the call log, without sound. Separate from **Follow Talkgroups**. |
| **Ignore Talkgroups** | Group calls to these talkgroups are never heard, for example `100, 200`. Empty = nothing is ignored. Works together with **Audio Talkgroups** (an ignored talkgroup stays silent even if it is also listed there). Ignored calls are still listed in **DMR Calls** and the call log. The sound of a call starts once its talkgroup is known. |
| **Color Code** / **Ignore CC** | Color codes (0 to 15) whose calls are heard / never heard, for example `1, 5`. Empty **Color Code** = every color code is heard; **Ignore CC** wins over **Color Code**. Ignored calls are still listed in **DMR Calls** and the call log. The square **CC** button next to each box opens a table of the 16 color codes with the tabs **Listen** and **Ignore** (the button of Color Code opens Listen, the one of Ignore CC opens Ignore; a code ticked in one tab is unticked in the other). OK writes the ticked codes into the two boxes. |
| **Voice in NFM** | Off by default. When ticked, the decoded voice also replaces the audio in **NFM** mode, so the mode need not be changed. The audio is replaced only while DMR voice is being decoded (and 0.5 s after); the rest of the time the normal NFM audio is heard, so analog stations stay audible. Decoding (calls, IDs, messages) works in NFM in both cases; only the voice needs RAW or this option. RAW stays the recommended mode: in NFM, SDR#'s **Filter Audio** (de-emphasis) still acts on the voice and makes it muffled, so untick it. |
| **Auto Filter Audio (NFM)** | Off by default; available when **Voice in NFM** is ticked. Unticks the host's **Filter Audio** automatically while DMR voice is playing (its de-emphasis makes the voice muffled), and ticks it back once the transmission ends. With this on, the "untick Filter Audio" advice on the second line is not shown. |
| **Mute DMR Idle in NFM** | Off by default; available when **Voice in NFM** is ticked. In NFM, while a DMR signal is received without voice (a repeater sending idle bursts, data), the audio is silent instead of the buzz of the digital signal. The NFM audio returns about 0.7 s after the DMR signal stops, so an analog station on the same frequency is not heard while the DMR signal is present. RAW is always silent between calls. |
| **Call Log (CSV)** | Writes one line per finished call to the file in the box beside the tick, by default `doc\dmr_calls.csv`. A relative path is relative to SDR#'s working folder: the folder SDR# was started from, where its `SDRSharp.config` is (with profiles, the profile folder, for example `Instances\Profile1\doc\dmr_calls.csv`), so the default log moves with the profile folder. Type a full path to keep it elsewhere. Up to 1.5.16 the default was `doc\calls.csv`: that file is left as it is and a new `doc\dmr_calls.csv` is started. The tick and the path take effect the next time **Enabled** is ticked. |
| **Show Calls on Waterfall** | On by default. Shows the current call of each slot (talkgroup, source and its station name) in a box beside the VFO, at the top of the waterfall; the box stays 5 seconds after the signal stops, unless another transmission comes in. |
| **Stations File** | On by default; untick to show IDs only. Station names from the RadioID user database `user.csv` (from https://radioid.net/static/user.csv, about 17 MB), by default `doc\user.csv`, relative in the same way as the call log. The callsign, first name, last name and place (city, state, country) are shown next to each DMR ID in **DMR Calls** and written to the call log. The file is loaded when **Enabled** is ticked and when the path changes; the line below shows how many stations were loaded, or why none were. To load an updated file at the same path, untick and tick **Enabled**. A call log started before version 1.3.0 has a header without the two station columns: start a new log file to get it. A small download icon appears to the right of the path once a day, when a newer file than the one last downloaded this way is found on the server; click it to download and replace the file in place (the old one is deleted first). It stays hidden the rest of the time, and while a check or download is running it is shown disabled instead of hidden, so a click is never lost. |
| **Select Tabs on Signal** | On by default. When a call or message is received (a repeater with no call, sending only Short LC rows, does not count), the **DMR Calls** and **DMR Signal** tabs are selected in SDR# (if the windows are open); 5 seconds after the last event or voice the tabs that were selected before come back, unless you selected another tab meanwhile. |
| **Hide Short LC "Null"** | Off by default. A repeater with no call still sends a Short LC "Null" row now and then (how often depends on the repeater, some send one about once a minute); tick this to leave those rows out of the list below (every other Short LC and Control row is unaffected). |
| **Follow Tier III Voice Grants** | On a Tier III control channel, moves the VFO to the voice channel of each granted call, then back after 2 s without voice. |
| **Control Channel (Hz)** | The frequency the follower returns to. If it is 0 when the decoder is enabled, it is filled with the current frequency. |
| **Channels (LPCN=MHz)** | Channel table for the grants, for example `1=451.125, 2=451.150`. Without it the grants are listed as "frequency unknown" and the VFO is not moved. |
| **Follow Talkgroups** | Tier III only: follow only grants to these talkgroups, for example `100, 200`. Empty = follow every voice grant. It does not filter the audio. |
| **Natural Voice** | Off by default. Filters the decoded voice: cuts rumble below 120 Hz and the harsh buzz above 3.4 kHz and adds a little warmth around 600 Hz, which makes the synthetic AMBE+2 voice a bit smoother. Two filter sets to choose from, **Sel. I** (default: high-pass 120 Hz, +2 dB at 600 Hz, low-pass 3.4 kHz) and **Sel. II** (warmer and softer: high-pass 150 Hz, +3 dB at 450 Hz, -2 dB at 2.8 kHz, low-pass 3.2 kHz); the settings are in the tooltips. The codec itself (2,450 bit/s) limits how natural the voice can get. |
| **Check for Updates** | Off by default. Once a day, while **Enabled** is ticked, the plugin asks GitHub (github.com/ms74ro) for the newest release and, if there is a newer one, shows "(vX available)" next to the version number, which then links to the download page. Nothing is downloaded or installed. The check sends a web request from your computer, which is why it is off by default. |

### Panels

- **DMR Calls:**
  - one line per slot, showing the current call (group or private, target, source, talker alias, encryption) and the Color Code;
  - a list of events: calls, call ends with their duration, talker aliases, positions, text messages, data packets and grants. **Autoscroll** (top right, on by default): the list follows the newest event; untick it to read older ones.
- **DMR Signal:**
  - **Frequency Error:** the offset of the signal from the VFO;
  - **Deviation:** the level of the +3 symbol, nominally 1,944 Hz;
  - **Sync Correlation:** how closely the sync words match, where 100 % is a perfect match;
  - **Corrected Bits (FEC):** the share of bits corrected by the error-correcting codes;
  - **Age:** how old the values shown are;
  - **Symbol Levels:** a histogram that shows 4 separate, narrow peaks at −3, −1, +1 and +3 on a good signal.

### Tier III trunking

1. Tune to the system's control channel. **DMR Calls** shows **Control** and lists the grants as they arrive.
2. Read the LPCN numbers from the grants and fill the **Channels** table with their frequencies.
3. Tick **Follow Tier III Voice Grants**. Optionally enter **Follow Talkgroups**.
4. The VFO moves to each granted call, then returns to the **Control Channel** after 2 s without voice.

## Legal notice

Decoding AMBE+2 voice with mbelib may be restricted by patents or by law in some countries, and listening to radio communications may also be regulated. This plugin is provided "as is", without warranty of any kind. You use it at your own risk and are responsible for following the laws that apply where you live. The author is not responsible for how it is used, including any illegal use, or for any damage or loss that results from using it.
