# Firmware/software updating and recovery options — 2019 Genesis G70 non-nav Display Audio (96160-G9140VCA) stuck on logo

> RESEARCH-METHOD CAVEAT (read first): In this session direct page fetches were blocked at the network level for `update.genesis.com`, `static.nhtsa.gov` and `genesisowners.com` (hosts not on the session's network allowlist). Everything below therefore comes from web-search result extracts of those pages, NOT from reading the full pages/PDFs. Quoted strings are the extracts the search tool returned. Anything marked "VERIFIED (search extract)" was seen in an extract of the cited page; it has not been read in full context. Version numbers, dates and exact file names should be re-checked on the live pages before acting. Items marked UNVERIFIED have no adequate source.

## 1. Does the non-nav Display Audio take software updates, where is the file, and how is it started?

### Takeaway
Yes: Genesis publishes a USB-based "Display Audio Gen1 Software Update" on update.genesis.com whose vehicle table includes "G70 2019-20", and it is separate from the SD-card navigation/map update. But the update is launched from inside the booted UI (Setup > General > SW Info/Update), so the official procedure cannot be run on a unit that never gets past the logo.

### Cited Findings
- VERIFIED (search extract): Genesis hosts a "Display Audio Gen1 Software Update" notice and an "Update Guide for Display Audio Gen1"; the guide's vehicle table includes "G70 2019-20". — [Update Guide for Display Audio Gen1](https://update.genesis.com/US/EN/updateNoticePopup2/991); [Display Audio Gen1 Software Update notice](https://update.genesis.com/US/EN/updateNoticeView/991); [same notice, alt URL](https://update.genesis.com/US/EN/updateNoticeView/z5llZR)
- VERIFIED (search extract): Genesis also publishes a "Display Audio User Guide (Non-Navigation)" (extract reports it as dated 09-30-2025). Steps: extract the downloaded zip, copy the extracted `DAUDIO` folder to the top level of a USB drive, plug into the vehicle USB port, then All Menus > Setup > General > SW Info/Update > Update > Yes. Takes 10-15 minutes; "Please leave your vehicle running and DO NOT remove the USB device until the update is complete." — [Display Audio User Guide (Non-Navigation)](https://update.genesis.com/US/EN/updateGuide/f5fKbk)
- CONFLICT on USB format: one extract of the non-nav guide says "Supports file systems formatted in FAT16 / FAT32 / NTFS / exFAT"; another extract of the same guide says 8GB or 16GB exFAT recommended; the Gen1 notice says to use a FAT32-formatted USB drive; a dealer page lists "DAUDIO folder, 8/16GB exFAT USB". — [Non-nav guide](https://update.genesis.com/US/EN/updateGuide/f5fKbk); [Gen1 notice](https://update.genesis.com/US/EN/updateNoticeView/z5llZR); [Elgin Genesis map update guide](https://www.elgingenesis.com/genesis-navigation-map-update-guide.htm)
- CONFLICT on unzip: one extract says copy files to a USB (min 4GB) and do not unzip first; another says extract the zip and copy the DAUDIO folder. Follow whatever the live page for the specific download says. — [Non-nav guide](https://update.genesis.com/US/EN/updateGuide/f5fKbk)
- VERIFIED (search extract): Gen1 notice warnings: a renamed/altered file "will not update correctly"; after installation "it is not possible to revert to the previous software version"; do not switch ignition off or eject the USB during the update. — [Gen1 notice](https://update.genesis.com/US/EN/updateNoticeView/z5llZR)
- VERIFIED (search extract): Genesis has a "Latest software information by vehicle type (Infotainment)" page listing files/versions. — [Software version page](https://update.genesis.com/US/EN/updateNoticeView/YCwmp8); [alt](https://update.genesis.com/US/EN/updateNoticeView/software-version)
- VERIFIED (search extract): The map/navigation update for 2019-2020 G70 is a separate SD-card product; the update site FAQ says a map update will not add navigation to an audio system. — [G70 & G80 Multimedia and Navigation Update](https://owners.genesis.com/us/en/resources/technology-and-navigation/G70-&-G80-Multimedia-and-Navigation-Update.html); [update.genesis.com guide](https://update.genesis.com/US/EN/updateGuide)
- Owner report (forum): "Display Audio Update is for the G70s that did not came with factory navigation, these don't come with SD card slots so the update is done via USB." Same thread: a poster with a nav car had `IK.USA.SOP.V123.210329` and noted the DAUDIO file "says it'll update you to V115.200807"; the OP found the online version looked older than what was installed, and at one point could not get the unit to recognize the files; a 2020 G70 owner without an SD slot reported the unit just "cycles through WAV files on the USB from the update but never updates". — [genesisowners: Display Audio Software Update?](https://genesisowners.com/genesis-forum/threads/display-audio-software-update.33874/)
- Owner report (forum): a 2019 G70 owner found the Navigation Updater installer demanded an SD card although the car only had USB; support told them to order the update offline. Confirms the PC "Navigation Updater" path is the nav/SD route, not the non-nav route. — [genesisowners: Why is it next to impossible...G70(2019)](https://genesisowners.com/genesis-forum/threads/why-is-it-next-to-impossible-to-try-and-install-an-update-to-the-g70-2019.51280/)
- Sister-brand equivalents exist with the same structure (Gen1 and Gen2V guides): — [Hyundai Display Audio Gen1 guide](https://update.hyundai.com/US/EN/updateNoticePopup2/983); [Hyundai Display Audio Software Update notice](https://update.hyundai.com/US/EN/updateNoticeView/GYhcn4); [Kia Display Audio notice](https://update.kia.com/US/EN/updateNoticeView/988)

### Inferences
- The correct download for this car is the "Display Audio Gen1" package on update.genesis.com (USB), not the Navigation Updater/SD map package.
- Because the trigger is a menu item in the running UI, the documented update requires a unit that boots to the home screen. It is useful for the used replacement unit, not (by the documented route) for the dead one.
- The G70 Display Audio package may be old (forum mentions V115.200807, i.e. Aug 2020) and may be the same as or older than what is installed; an "update" may do nothing.

### Gaps
- Exact current file name, size, version and release date of the G70 2019-20 Display Audio Gen1 package: could not be read (site blocked in this session). UNVERIFIED.
- Whether the "DAUDIO" package really applies to the US 8-inch non-nav G70 unit 96160-G9140 specifically (vs. being listed generically): UNVERIFIED beyond the "G70 2019-20" table row. One 2020 owner report says the unit did not accept it.
- Which exact USB format/unzip instruction is current: sources conflict; re-read the live page.

## 2. Can an update/recovery be forced from USB when the unit will not boot past the logo?

### Takeaway
No documented owner-accessible forced-update or recovery mode was found for the Genesis/Hyundai/Kia Display Audio Gen1 unit. The only things found are forum lore for other head-unit families (Android-based AVN/navigation units, hacked units, aftermarket Android units). Treat all key-combo/keyboard recovery methods as UNVERIFIED for this unit.

### Cited Findings
- Forum lore (Hyundai/Kia AVN hacking thread, not Display Audio Gen1): plugging in a USB keyboard and repeatedly pressing ALT+PRINT SCREEN+E "may" trigger a forced firmware update; the poster was unsure, and the thread warns that Android recovery key combos can set a recovery flag that is hard to clear. — [XDA: HACK Navigation/Multimedia systems KIA/HYUNDAI, p.16](https://xdaforums.com/t/hack-navigation-multimedia-systems-kia-hyundai-and-install-third-party-applications.3892333/page-16)
- Hyundai N forum (navigation head units, EU): reset pin hold; holding the unit's power button 10+ seconds; a custom recovery package on USB with SD card removed; newer firmware may reject unsigned recovery images; note that dealers "have the means to unlock the head unit if it locks due to an error in the firmware". — [n-cars: Headunit stuck on Hyundai Logo](https://n-cars.net/forums/threads/headunit-stuck-on-hyundai-logo.14127/); [n-cars: Stuck on Hyundai Logo after update](https://n-cars.net/forums/threads/stuck-on-hyundai-logo-after-update.4071/)
- Logo-stuck cases after installing unofficial firmware mods on newer Hyundai units (different generation; shows that a corrupted software image produces exactly a logo hang). — [hmg_nemesis issue #117](https://github.com/xwtk/hmg_nemesis/issues/117); [issue #146](https://github.com/xwtk/hmg_nemesis/issues/146)
- Generic aftermarket Android head-unit recovery guides exist but are not about OEM Mobis/LG units. — [Dasaita](https://www.dasaita.com/community/forum/topic/209453/stuck-on-boot-logo-a-step-by-step-recovery-guide); [FixMyDash](https://www.fixmydash.com/boot-logo/)
- Official Kia bulletins state that the logo and black screens appearing repeatedly/for extended periods is normal DURING an update (relevant only if an update was in progress). — [Kia SA569 extract via NHTSA](https://static.nhtsa.gov/odi/tsbs/2024/MC-10253811-0001.pdf)

### Inferences
- A zero-cost, low-risk experiment is to insert the prepared DAUDIO USB before switching ignition on and see whether the stuck unit picks it up at boot. There is NO source saying this works on this unit; expectation should be low. UNVERIFIED.

### Gaps
- No source found describing a bootloader/recovery entry for the G70 non-nav Display Audio (button combo, USB auto-update at boot, or dealer GDS reflash of a non-booting unit). I found no reliable sources on this.

## 3. Could a firmware update alone fix a stuck-logo unit? Owner reports and what fixed them

### Takeaway
No report was found of a USB update reviving a permanently logo-stuck G70 Display Audio unit. Reported outcomes are: intermittent cases recover after sitting/reset; persistent cases end in head-unit replacement (new, refurbished, or used).

### Cited Findings
- G70 thread: screen stuck on logo usually not fixed by a quick off/on, but restarting after a 10-15 minute wait often restored it (intermittent case). — [genesisowners post](https://genesisowners.com/genesis-forum/goto/post?id=176648)
- Forum tip from a self-identified Genesis dealer owner: disconnect the 12V battery about 5 minutes, and check for a pending software update. Unofficial. — [genesisowners post](https://genesisowners.com/genesis-forum/goto/post?id=175194)
- Older Genesis (pre-G70 sedan) logo-freeze thread: advice was "you need a new head unit"; replacements may be rebuilt units; one owner's refurbished replacement froze again; one owner replaced it and said that solved it "for the most part". — [genesisowners: Nav, screen, freeze, on logo Genesis](https://genesisowners.com/genesis-forum/threads/nav-screen-freeze-on-logo-genesis.10683/)
- "Radio stopped working and screen only displays logo" thread (about 7 years old; posters mention Equus, likely not G70): one fix was pulling and reinserting "the large yellow fuse" in the driver-side fuse box, after which "everything came back to life"; pinhole reset only temporary for others; one owner fitted a used head unit for $188 plus about $130 installation and it worked. — [genesisowners thread](https://genesisowners.com/genesis-forum/threads/radio-stopped-working-and-screen-only-displays-logo.27945/)
- Kia Seltos owner frozen on Kia logo needed a new head unit. — [seltosforum](https://www.seltosforum.com/threads/infotainment-frozen-on-kia-logo.851/)
- G70 3.3T thread: intermittent audio loss; dealer blamed HD Radio; advice to get off HD stations. — [genesisowners: G70 head unit/radio issues](https://genesisowners.com/genesis-forum/threads/g70-head-unit-radio-issues.27088/)
- JustAnswer (paid Q&A, lower reliability): suggests battery disconnect/reconnect, then inspection of internal memory or replacement of the multimedia module. — [JustAnswer](https://www.justanswer.com/hyundai/jq7gz-infotainment-screen-stuck-genesis-logo-wont.html)

### Inferences
- With pinhole reset and a full battery replacement (which is itself a long power-off) both already done, the remaining owner-level steps have low odds; the pattern in owner reports points to unit replacement.
- The used-unit route has precedent in the Genesis forum (older model), but that report says nothing about coding on a G70.

### Gaps
- No G70-specific report of a permanent (not intermittent) logo hang with a documented cure other than replacement. No Kia Stinger Display Audio logo-hang thread was retrieved.

## 4. Hard reset procedures beyond the pinhole; fuses

### Takeaway
Per a Genesis TSB, the pinhole IS the G70's head-unit reset; the MAP+SETUP hard-key combo used on other Genesis models does not work on the G70. Nothing documented goes further than pinhole, power removal (battery or fuse). No HOME+SETUP or volume-knob-hold reset for this unit was found.

### Cited Findings
- VERIFIED (search extract): Genesis TSB 25-01-024G (and revision 25-01-024G-1, applicable 2019-2025MY G70 (IK)) reset procedure: ignition ON, press and hold MAP and SETUP hard keys, release after the screen goes black; with the note "G70 will require the pinhole (D) to be pressed for the reset. The map and setup hard keys will not reset the AVN for G70." (The TSB itself is about Connected Services connectivity, not logo hang.) — [NHTSA MC-11015937](https://static.nhtsa.gov/odi/tsbs/2025/MC-11015937-0001.pdf); [MC-11018581 / dot.report](https://dot.report/bulletins/11018581); [oemdtc](https://oemdtc.com/tsb/?number=11017110); [earlier bulletin MC-11009024](https://static.nhtsa.gov/odi/tsbs/2024/MC-11009024-0001.pdf)
- Dealer blog: hard reset is for a screen stuck on a logo; MAP+SETUP 10 s on newer models; pinhole 5-10 s where fitted. — [Genesis of Milwaukee](https://www.genesismilwaukee.com/how-do-i-reset-my-genesis-touchscreen/)
- Battery-disconnect durations in circulation: about 5 minutes (forum, dealer-owner) and 10-15 minutes (parts-retailer guide). Neither is from an owner's manual. — [genesisowners post](https://genesisowners.com/genesis-forum/goto/post?id=175194); [go-parts G70 display guide](https://www.go-parts.com/garage/infotainment-display-genesis-g70-2019-2023)
- Fuses (from 2021-2023 and 2026 G70 fuse charts, NOT a 2019 chart): interior/instrument-panel fuse panel has MULTI MEDIA 1 (20A), MULTI MEDIA 2 (15A, audio / A/V & navigation head unit), MULTI MEDIA 3 (10A, surround view monitor etc.), MEMORY 1 (10A, A/C control, cluster on some versions). — [fuse-box.info G70 2021-2023](https://fuse-box.info/genesis/genesis-g70-2021-2023-fuses-and-relays); [autogenius](https://www.autogenius.info/genesis-g70-2021-2023-fuse-box-diagram-us-version/); [autouserguide 2026](https://www.autouserguide.com/genesis/2026-genesis-g70-fuses-and-fuse-box-user-guide/)
- Consumer Reports' Genesis reboot instructions cover older systems, not the G70. — [Consumer Reports](https://www.consumerreports.org/cars/automotive-technology/how-to-reboot-your-cars-infotainment-system-a1056723043)

### Inferences
- Pulling the MULTI MEDIA fuse(s) for several minutes is the targeted equivalent of a battery disconnect. Since the battery was just swapped (unit fully de-powered) and it still hangs, a fuse pull is unlikely to change anything, but it is free.
- The user's non-nav unit has no MAP key; the TSB says the key combo does not work on G70 anyway.

### Gaps
- 2019 US G70 owner's-manual fuse table (exact fuse names/positions for 2019) not retrieved. UNVERIFIED that 2019 labels match 2021+.
- "Memory fuse switch"/shipping-mode switch on the G70: no source found.
- HOME+SETUP, volume/power-knob hold as a reset on the non-nav unit: no source found. UNVERIFIED.

## 5. TSBs / recalls on stuck logo, blank screen, reboot

### Takeaway
No Genesis TSB was found that addresses a G70 Display Audio permanently stuck on the logo. The bulletins found concern other symptoms or other models; remedies in them are software updates, with replacement outside their scope.

### Cited Findings
- Genesis TSB 25-01-024G / 25-01-024G-1: Connected Services service campaign, includes the AVN reset procedure above; covers 2019-2025MY G70. — [MC-11015937](https://static.nhtsa.gov/odi/tsbs/2025/MC-11015937-0001.pdf); [dot.report](https://dot.report/bulletins/11018581)
- NHTSA recall 26V-019 (Genesis 031G), TSB 26-01-008G: cluster/AVN intermittent reboot/blank screen from HD Radio memory logic; remedy is a software update; affected models listed are G80, G80 Electrified, GV60, GV70, GV70 Electrified, GV80 — the G70 is not in the list. — [KBB](https://www.kbb.com/car-news/hyundai-recalls-83000-genesis-vehicles-over-blank-displays); [NHTSA RCLRPT-26V019](https://static.nhtsa.gov/odi/rcl/2026/RCLRPT-26V019-3487.pdf)
- 2026 Genesis bulletin on G70 (IK) with AVN5W head unit, 2024-26MY — navigation issue, different head unit. — [MC-11027056](https://static.nhtsa.gov/odi/tsbs/2026/MC-11027056-0001.pdf)
- Kia SA366: UVO 3.0 (D-Audio) logic-improvement software update for black screens on 2018 Stinger (CK) built 3 May - 5 June 2018. Closest platform-sibling bulletin; black screen, not logo hang; requires reaching System Info in Setup. — [MC-10159241](https://static.nhtsa.gov/odi/tsbs/2019/MC-10159241-0001.pdf); [carcomplaints TSB ELE162](https://carcomplaints.com/Kia/Stinger/2018/tsbs/tsb-tsbele162-r1.shtml)
- Kia TSB ELE347: loose coaxial connector behind display (different models). — [oemdtc](https://oemdtc.com/tsb/11005368/)

### Inferences
- There is no campaign to cite at a dealer for free repair of this failure on a 2019 G70; out of warranty it would be a customer-pay head-unit replacement.

### Gaps
- TSB PDFs could not be opened (static.nhtsa.gov blocked); numbers/titles above are from search extracts. A targeted search of NHTSA's TSB list for 2019 G70 "audio/AVN" was not possible in-session.

## 6. After installing a used replacement unit: update or not?

### Takeaway
Optional, and only once the used unit boots and everything is confirmed working. The official notice says a Display Audio update cannot be reverted, and owner reports suggest the published G70 package may be no newer than what is installed.

### Cited Findings
- Cannot revert after installation; do not interrupt power or remove USB during update. — [Gen1 notice](https://update.genesis.com/US/EN/updateNoticeView/z5llZR)
- Owner reports of online version being older than installed, and of a non-nav 2020 unit not accepting the package. — [genesisowners thread](https://genesisowners.com/genesis-forum/threads/display-audio-software-update.33874/)
- Parts-retailer guides (secondary, generic, possibly auto-generated; low confidence) state replacement head units usually need dealer programming to the vehicle and that updates can be done at home by USB. — [go-parts G70 audio guide](https://www.go-parts.com/garage/audio-system-genesis-g70-2019-2023); [go-parts Sportage guide](https://www.go-parts.com/garage/audio-control-module-kia-sportage-2018-2022)

### Inferences
- Sensible order: install used unit, verify all functions inside the eBay return window, note the installed version (Setup > General > SW Info), compare with the site's version, and update only if the site's is newer and there is a reason to. Updating before the return window closes adds bricking risk to a returnable part.

### Gaps
- Whether Genesis dealers update Display Audio by USB or by GDS, and typical charge: no source found. UNVERIFIED.
- Documented bricking cases from the official DAUDIO update on a G70: none found.

## 7. Common root causes of logo hang

### Takeaway
No repair-shop teardown specific to this Mobis/LG Display Audio unit was found. Generic sources attribute logo hangs to software/storage corruption or internal hardware fault; that is consistent with, but does not prove, flash/eMMC failure here.

### Cited Findings
- Parts-retailer guide: logo/black-screen reboot loops attributed to "software corruption or an internal hardware fault". — [go-parts Hyundai audio guide](https://www.go-parts.com/garage/audio-system-hyundai-santa-cruz-hyundai-tucson-2022-2026)
- Generic head-unit guides: check for memory-chip failure or file corruption when stuck on boot logo (aftermarket Android units). — [FixMyDash](https://www.fixmydash.com/boot-logo/)
- Corrupted/failed firmware installs produce a logo hang on Hyundai units (modded newer units). — [hmg_nemesis #117](https://github.com/xwtk/hmg_nemesis/issues/117)

### Inferences
- A unit that shows the logo has working power, backlight, LCD and at least the first boot stage; the hang is in loading the main software image. Storage corruption/wear is the leading hypothesis. SPECULATION, not sourced for this unit.

### Gaps
- Chip type, eMMC failure rate, or bench-repair write-ups for 96160-G9140: I found no reliable sources.

## 8. LCD/touch panel replacement (LA080WV9 / 96525-G9000) needs no programming?

### Takeaway
Not confirmed by any source retrieved in this session. The coordinator's "confirmed by a DIY video" claim could not be corroborated here; forum and guide sources mostly describe whole-unit replacement.

### Cited Findings
- G70 delamination is widely reported on 2019-2020 cars; dealers replaced units under warranty (one job about 1.5 hours); posters say dealers replace "the whole head unit, not just the LCD screen inside". — [genesisowners: 2019 G70 Infotainment Screen Delamination](https://genesisowners.com/genesis-forum/threads/2019-g70-infotainment-screen-delamination.40758/); [genesisowners: Help for touch screen repair](https://genesisowners.com/genesis-forum/threads/help-for-touch-screen-repair-or-replacement-due-to-delamination.47010/latest)
- Forum disagreement on peeling the film: some say the outer layer peels with adhesive cleanup, others say it is an internal layer. — [same thread, p.2](https://genesisowners.com/genesis-forum/threads/2019-g70-infotainment-screen-delamination.40758/page-2)
- A parts-site guide for a DIFFERENT model (GV80) says the display panel "does not appear to require special programming" and is "likely" plug-and-play — hedged, wrong model. — [go-parts GV80 display](https://www.go-parts.com/garage/infotainment-display-genesis-gv80-2021-2024)
- A G70 parts-site guide conversely says a replacement display "may require programming by a Genesis dealer" (this appears to refer to the display/head-unit assembly, not a bare LCD). — [go-parts G70 display guide](https://www.go-parts.com/garage/infotainment-display-genesis-g70-2019-2023)

### Inferences
- A bare LCD/digitizer panel has no vehicle-specific memory, so needing no coding is technically plausible; but this is an inference, not a sourced fact for LA080WV9 in the G70.

### Gaps
- No source found naming LA080WV9 or 96525-G9000 with the G70, and no DIY video located. UNVERIFIED in this session.
- Important practical point not answered by sources: bubbling is on the LCD/touch assembly. If the plan replaces both receiver and LCD, check whether the 8-inch screen is part of the 96160 receiver assembly or a separate monitor on this car; not determined here.
