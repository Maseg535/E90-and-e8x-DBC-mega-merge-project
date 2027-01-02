# BMW E90 / E8x / E9x K-CAN DBC — Mega Merge

A merged and extended DBC file for BMW E90, E8x, and E9x platforms covering the K-CAN bus.

Built by combining the best available community DBC sources and extending them with empirically
captured signal definitions from real vehicle and HIL (Hardware-in-the-Loop) bench testing.

---

## File

| File | Description |
|---|---|
| `bmw_e9x_e8x1_merged.dbc` | Merged DBC — all sources combined with our own additions |

---

## Update of 2027-01-02, fifth part: refuelling and trip computer

Source: a log of the first start after filling up, E90 LCI.

- **Changed scale**: `FuelSensorLeft` and `FuelSensorRight` in `0x349` are raw readings without a unit. The former factor to litres was wrong, it gave 62 L for each half of the tank. For litres take `0x330`.
- **`0x2B8`** from the head unit resets the trip computer, one frame seen.
- **`0x330`**: how refuelling looks in it is described in the comment.

## Update of 2027-01-02, fourth part: units that many cars do not have

Now 431 messages, 1172 signals. Source: firmware of the parking unit, camera with guide lines (TRSVC), tyre pressure (RDC), high beam assistant (FLA), radar cruise control (ACC, LDM), seats with memory, passive access (PGS), alarm (DWA), trailer, damper control, active steering, transfer case and soft top. **These units are not in our car. Places, widths and lengths come from the code; the meaning is often unknown, then the name ends in the start bit.**

- **Checksum of the parking messages** `0x3AF`, `0x377` and of the camera messages `0x379`, `0x37A` worked out: CRC-8 with a start value for each message, see the comments. For `0x3AF` it fits 7 of 7 frames recorded on other cars.
- **Checksum of `0x0A8`, `0x0A9`, `0x0AA`, `0x19E`, `0x1A0`, `0x1E1`** described and checked on about a million of our frames. `Counter_1E1_Lo` is a checksum, the name has not changed.
- **10 new messages**: `0x11F`, `0x1F0`, `0x1F1`, `0x22E`, `0x333`, `0x379`, `0x37A`, `0x39F`, `0x3C2`, `0x3C3`.
- **First fields**: high beam assistant `0x292`, passive access `0x258`, alarm `0x2B4`, `0x2B6`, damper current `0x322` and program `0x326`, transfer case `0x0BC`, `0x376`, seat memory `0x1F2`, `0x1F3`, `0x20B`, `0x20C`, `0x34B`, `0x34D`, `0x3C0`, `0x3C1`, `0x236`, and more fields in `0x22A`, `0x232`, `0x24A`, `0x27E`, `0x2E4`.
- **Lengths corrected**: `0x0AD`, `0x0B9`, `0x0D5`, `0x153`, `0x258`, `0x28C`, `0x28D`, `0x292`, `0x2B4`, `0x2B6`.
- **Senders corrected**: `0x365` and `0x36D` are the distances from the parking unit, `0x3D7` is the alarm unit, `0x326` the damper control. `0x193`, `0x22A`, `0x232` and `0x326` can have two senders, depending on the equipment.

## Update of 2027-01-02, third part: junction box, roof unit, DSC

Now 421 messages, 1048 signals. Source: firmware of the junction box (JBBF81 and JBBFR3 of the LCI), roof unit FZD, DSC, climate control and footwell module. Lengths from the firmware agree with our logs for 126 of 127 messages.

- **Correction of the second part**: `0x22A` and `0x232` are sent by the junction box (`Gate1`), not by the seat modules.
- **Rear windows `0x3B7`, `0x3B9`**: F4, F5, F6 mean the same as F0, F1, F2. If your code waits for F0 only, it misses a closed window. Compare only the two lowest bits. The extra bit repeats `WindowMode` of `0x26E`.
- **Window switches in the rear doors**: `RearDrvWindow` in `0x0FC`, `RearPasWindow` in `0x0FD`, same numbers as in `0x0FA`.
- **First fields from the code of the units**: fog light buttons `0x224`, `0x22C`, seat heating buttons `0x1E7`, `0x1E8`, park distance button `0x317`, convertible top `0x305`, `0x307`, rear blind `0x26D`, vehicle tilt `0x306`, water pump and water valve `0x2CF`, `0x3B5`, sunroof switch `0x1F8`, faults of the fuel sensors `0x349`. Most of these were never seen moving in a log.
- **11 lengths corrected**: `0x0E1`, `0x0FC`, `0x0FD`, `0x1A3`, `0x1F8`, `0x1FC`, `0x206`, `0x310`, `0x326`, `0x32D`, `0x3B5`.
- **Way through the junction box**: the comments of 81 messages say whether it passes them from K-CAN to PT-CAN or back.
- **Cycle times** (`GenMsgCycleTime`) for 66 messages, measured on the K-CAN of an E90 LCI. On PT-CAN the same message can be faster.
- **Receivers** added to about 280 more signals.

## Update of 2027-01-02, second part: data from the firmware of the units

Now 421 messages, 1019 signals. Source: firmware of CIC, cluster, CAS, climate control, footwell module, iDrive controller and seat module.

- **Lengths of 44 messages corrected.** They had the default of 8 bytes because nobody had seen them on the bus. The length now comes from the unit that sends the message. Where a message is also in our logs, firmware and logs agree in 95 of 95 cases.
- **Fields of the messages that the CIC sends** (climate settings, trip computer, time and date, chassis, navigation data and others), about 140 new signals. Place and width come from the gateway table of the CIC. Checked against about 117,000 logged frames: no bit changes outside these fields. The meaning is known only where the message mirrors a known status message; numbers in the other names are start bits.
- **`0x21A` lamps**: `LightsByte0` and `LightsByte1` are split into single lamps (`DippedBeam`, `MainBeam`, `SideLights`, `BrakeLights`, `ReverseLight` and others). Check your code if you use the old names.
- **`0x1B4`**: lamps of the handbrake and the DSC.
- **Senders corrected** for 36 messages, for example `0x1B4` comes from the cluster. What was marked `CCC` and is in the table of the CIC now says `CIC`.
- **Receivers added** to about 325 signals, from the receive tables of the units.
- **11 new messages**, among them `0x3AE`, `0x3CA`, `0x3F0`.

## Update of 2027-01-02

Checked against 55 more logs. Now 410 messages, 839 signals.

- **Window switches `0x0FA`, `0x0FB` were wrong**, so check your code if you use them: each window has a number of 3 bits, 1 open while held, 2 open automatically, 3 close while held, 4 close automatically. The old single-bit signals (`FrontDrvClose` and others) had opening and closing mixed up. They are replaced by `FrontDrvWindow`, `FrontPasWindow`, `RearDrvWindow`, `RearPasWindow`. The bytes to send have not changed.
- **Window state `0x3B6` to `0x3B9`**: the middle value means partly open, not moving. The rear windows use F0, F1, F2 instead of FC, FD, FE.
- **Window commands `0x26E`** now have one signal per window with the same numbers and names as `0x0FA`. They replace `WindowCmdFront` and `WindowCmdRear`.
- **Front windows `0x3B6`, `0x3B8`**: `WindowMotionFlags` is split into `WindowDirection` (stopped, opening, closing) and `WindowStatus` (thermal protection, not normalised and others, from the code of the footwell module).
- **Scale**: `PowerFollowUpTime` in `0x3BE` is now in seconds, 10 s per step.
- **`0x2C0`** is the brightness of the displays, not the rear window heater.
- `0x286` goes to 0 in reverse gear. The voice button in `0x1D6` is checked on the car.
- Probable: daytime running lights in `0x21A`, home lighting time in `0x3DD`, which button is which in `0x1E3`.

## Update of 2027-01-01

- **Ten diagnostic and services messages added** that were in our logs but not in the file: `0x5F3`, `0x601`, `0x662`, `0x663`, `0x667`, `0x673`, `0x678`, `0x692`, `0x6A0`, `0x6F0`. Now 410 messages, 845 signals.
- **Layout corrected in ten diagnostic messages**, so check your code if you use them: `0x612`, `0x63C`, `0x640`, `0x656`, `0x658`, `0x660`, `0x668`, `0x672`, `0x68C`, `0x6F1`. Byte 0 is an address (new signal `TesterAddress` or `TargetAddress`), and all other fields sit one byte later than before.
- **20 messages got their first fields**, worked out from logs and checked against 44 files, 1.98 million frames:
  - confirmed: `0x34C` heading and speed of the navigation, `0x34E` clock of the CIC, `0x335` fuel pump, counters in `0x0C0`, `0x0D7`, `0x1FB`, `0x2F1` (with checksum), segment index in `0x3CC`, `0x3F7`, driver belt in `0x2F1`, ignition state in `0x3BD`, pressure of the air conditioning in `0x2D2`
  - probable: `0x0FB`, `0x1B6`, `0x1E3`, `0x27A`, `0x2CE`, `0x2D0`, `0x2D1`, `0x2D3`, `0x314` and some fields of `0x335`. Their comments start with `PROBABLE`: this is statistics, not a check on the car
- **Renamed**: `0x656` is the roof unit FZD, not JBBF. `0x663` and `0x6A0` are the CIC, `0x692` is VIRTSG92.
- **Lengths**: `0x0FB` is 3 bytes, `0x1E3` and `0x339` are 2 bytes (were 8).
- **Diagnostic comments**: separate request IDs such as `0x6F9` removed. Every request goes to `0x6F1` with the unit address in byte 0, the answer comes on `0x600` + address. `0x63C`, `0x658`, `0x668` and `0x68C` are marked as unconfirmed.
- **Example bytes** (`tools/known_values.json`): 92 entries under wrong IDs removed, 7 put back under the right ones.

## Update of 2026-12-31

- **Opens in strict parsers** (checked with cantools): 400 messages, 746 signals. Before, a missing `;` stopped them.
- **Message lengths** corrected for 99 messages and for all network management frames, from logs of an E90 LCI and from the gateway table of its CIC.
- **Layout from BMW**: the CIC keeps a table of the K-CAN fields it reads. About 230 fields were added from it. Their place and width are known, their scale and use on an E90 are not checked; the message comments say so.
- **Corrected meaning or scale**, so check your code if you use these:
  - `0x330`, `0x366`: range is in whole km (12 bits); `0x330` also has the fuel level. Offset of the temperature in `0x366` is -40
  - `0x362`: average speed and consumption are 12 bits, both in tenths
  - `0x2FC`: door bits are in byte 1, byte 0 is the lock state
  - `0x34A`: longitude comes first, then latitude
  - `0x413`, `0x415`: GPS data of the CIC, not a lamp status
  - `0x338`, `0x172`: number of the Check Control message, not a counter
  - `0x5E2`: services frame of the CIC, not a button of the iDrive controller
  - `0x26E`: window commands
- **New messages**: GPS date and time `0x410`, `0x411`, and others seen in logs or in the CIC table
- Replayed against six logs, 267,232 frames: every length fits

---

## What Was Added

Signal definitions and message comments added beyond the source material:

- **Central locking (0x2A0)** — `LockCmd_B0/B1/B2`: lock, unlock, trunk open command bytes (empirical)
- **Windows (0x3B6–0x3B9)** — `WindowMovement`: per-door open/partly open/closed state
- **Doors and locks (0x2FC)** — lock state, door/boot/bonnet open bits
- **Wiper switch (0x2A6)** — `WiperSpeedMode`, `WiperAutoActive` from SZL stalk
- **Wiper status (0x252)** — `WiperStatus`: parked / going up
- **Climate (0x2D5, 0x2D6, 0x34F)** — rear window heater, AC compressor, AC status
- **Handbrake (0x34F)** — `Handbrake_pushed_down`, `Handbrake_pulled_up`
- **Gear display (0x304)** — `GearDisplay` with named enum values
- **Reverse gear (0x3B0)** — `ReverseGear_3B0`
- **Ambient temperature (0x2CA)** — decode formula confirmed from HIL capture
- **Seatbelt indicator (0x581)** — ACSM byte 3 provisional mapping
- All signal comments include source attribution and decode notes

---

## Sources and Attribution

This DBC is derived from and extends the following sources:

### GitHub Repositories
- **[opendbc-BMW-E8x-E9x](https://github.com/dzid26/opendbc-BMW-E8x-E9x)** by dzid26 — primary base (MIT)
- **[canbus](https://github.com/nberlette/canbus)** by nberlette — additional E90 signals (MIT)
- **[E65_ReverseEngineering](https://github.com/HeinrichG-V12/E65_ReverseEngineering)** by HeinrichG-V12

### Websites and Forums
- **[loopybunny.co.uk/CarPC](https://www.loopybunny.co.uk/CarPC/)** — extensive E90 K-CAN signal reference
  (speed, doors, climate, iDrive, indicators, wiper status, GPS, VIN and more)
- **[bimmerforums.com](https://www.bimmerforums.com/forum/showthread.php?2298830-E90-Can-bus-project-(E60-E65-E87-)&p=29628499#post29628499)** — E90 CAN bus Tool32 reference thread
- **[m5board.com](https://www.m5board.com/posts/7693749/)** — MK60e5_Development_DBC.dbc
- **rusefi.com** — BMW E65 Tool32 K-CAN table (navigation messages)

### Unlinked References
- **MorGuux E90 K-CAN gist** — network management frames and gear selector
- **MSD81 document** — engine control module data

---

## Our other public projects

- [eseries-cic-plugins-project](https://github.com/Maseg535/eseries-cic-plugins-project): Bluetooth, Android Auto, widgets and map styles for the BMW CIC head unit, installed from a USB stick. Beta, with a [project page](https://maseg535.github.io/eseries-cic-plugins-project/)
- [S3-based-ethernet-adapter-for-Harman-mmis](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis): USB network adapter for the CIC on an ESP32-S3, with Wi-Fi and a console over Bluetooth LE. Firmware files, experimental
- [c64x-emu](https://github.com/Maseg535/c64x-emu): simulator of the Texas Instruments C64x signal processor in C, with a model of the DM642
- [pico2w-btstack-spp-notes](https://github.com/Maseg535/pico2w-btstack-spp-notes): practical notes on Bluetooth Classic SPP with the Raspberry Pi Pico 2 W

---

## License

MIT — see [LICENSE](LICENSE).

Derivative work based on [opendbc-BMW-E8x-E9x](https://github.com/dzid26/opendbc-BMW-E8x-E9x) (MIT, Copyright (c) 2020, Comma.ai, Inc.), with signals from [canbus](https://github.com/nberlette/canbus) (MIT, Copyright (c) 2022 Nicholas Berlette).
Original copyright remains with respective authors.
