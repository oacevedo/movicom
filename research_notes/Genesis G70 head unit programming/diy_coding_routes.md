# DIY routes for programming / variant-coding a used head unit — 2019 US Genesis G70, non-nav 8" Display Audio (96160-G9140VCA)

> RESEARCH-QUALITY WARNING (read first). In this session the page-fetch tool could not reach ANY of the source sites (genesisowners.com, hyundai-forums.com, stingerforum.org, diag.net, static.nhtsa.gov, oviradio.cz, apeautotools.com, hgenesisdh.com, hyundaitechinfo.com all failed DNS — outside the session's network allowlist). Everything below therefore comes from web-search result summaries/snippets of those pages, NOT from reading the full pages. Quotes are as the search engine surfaced them. Thread details (who posted, dates, exact context) are UNVERIFIED unless stated. The report writer should treat every item as "search-snippet level" evidence and should not upgrade it to "verified by reading the source".
>
> Overall result: I found NO documented case of anyone variant-coding (by any DIY route) or EEPROM/eMMC-cloning a 2019-2021 G70 non-nav Display Audio receiver, and NO first-hand owner report of a like-for-like used non-nav receiver swap in a G70 (success or failure).

## Is variant coding even required for a like-for-like non-nav unit? (people who actually swapped)

### Takeaway
No first-hand G70 (or Stinger) non-nav like-for-like swap report was found, so this is UNVERIFIED for the G70. The only owner reports found are from other Hyundai models (i30) and they point both ways; the "must be VIN-coded at a dealer" claims come almost entirely from one parts retailer's generic articles.

### Cited Findings
- Hyundai i30 owner (Australian forum): replacement head unit 96550-S0100 "So far works as a dream. No codes needed. Just plugged the cables and it started."; a reply says people swap pre-facelift head units for facelift units without any coding. Different model/unit family from the G70. — [Whirlpool forum archive](https://forums.whirlpool.net.au/archive/3vw470x0)
- Counter-example, i30 N forum: an owner was told a same-number unit "had component protection on that unit and it will not work plug & play", and a reply said the N / non-N variant "can't be changed in engineering coding menu". — [n-cars.net thread](https://n-cars.net/forums/threads/i30n-head-unit-vs-regular-i30-head-unit.14559/)
- Parts-retailer guide for the 2019-2023 G70 audio system: "if you replace the head unit with an identical part number from the same model year, it should be plug-and-play"; the same retailer's guides also say a replacement head unit or amplifier "may require programming by a dealership", that base and Lexicon components are not interchangeable, and that the part number must match. Commercial source, generic template text, internally inconsistent. — [go-parts G70 audio guide](https://www.go-parts.com/garage/audio-system-genesis-g70-2019-2023)
- Same retailer, 2024 G70 screen guide and GV70 guide: replacement must be tied to the VIN via "variant coding", doable only with dealer GDS; "a used unit cannot be simply swapped". These cover newer ccIC/ccNC-era units (2022+ GV70, 2024 G70), not the 2019 non-nav unit. — [go-parts GV70 guide](https://www.go-parts.com/garage/radio-control-unit-genesis-gv70-2022-2023); [go-parts 2024 G70 guide](https://www.go-parts.com/garage/info-gps-tv-screen-genesis-g70-2024)
- Official Hyundai evidence that head-unit variant coding exists as a post-replacement step (older cars): a Hyundai service bulletin for 2013-2014 Genesis Sedan/Equus "provides the procedure to perform variant coding for the rear view camera after replacing the radio head unit" (items: camera variant, amp variant, radio region code); symptom if skipped: rear camera intermittently does not come on in reverse; the scan tool may not auto-detect the VIN so it may need manual entry. — [NHTSA-hosted SB-10060624-2273](https://static.nhtsa.gov/odi/tsbs/2014/SB-10060624-2273.pdf)
- Hyundai service manuals (Genesis DH, Equus) describe AVN variant coding as entering the installed options into the new head unit after replacement; "If you input the wrong variant, the AVN head unit will not work correctly"; the documented method is GDS-based. — [Genesis DH manual mirror](https://www.hgenesisdh.com/avn_audio_video_navigation_head_unit_repair_procedures-853.html); [Equus manual mirror](https://www.heqmanual.com/avn_audio_video_navigation_head_unit_repair_procedures-1173.html)
- Kia Stinger forum (same platform as G70): base-GT to GT1/GT2 head unit/screen swaps are reported as working ("just remove the base gt stuff, swap in the gt1/gt2 stuff" / "everything worked"); the snippets do not say whether any coding was done. These are upgrade swaps, not like-for-like. — [stingerforum.org thread](https://stingerforum.org/threads/anyone-upgraded-their-infotainment-to-10.25749/)

### Inferences
- A donor from a car with the same options (non-nav, same amp type, same camera) would already hold the correct variant values, so a like-for-like swap plausibly needs no coding. This is an inference from how variant coding is described (options written into the unit), not a documented G70 result.
- The documented failure mode when variant is wrong on older Hyundai units is feature-level (camera/amp/region), not a total lockout — which is why a free-returns purchase is a reasonable test. No evidence of a VIN lock that disables the 2019 non-nav unit was found; no evidence of its absence either.

### Gaps
- No first-hand G70 2019-2021 non-nav receiver swap report found. genesisowners.com could not be fetched; it has to be allowed in the session's network settings (or searched manually) to close this gap.
- Whether the G70 service manual lists "variant coding" in the non-nav audio head unit replacement procedure: not found.

## a. Engineering / dealer / service menu on the head unit itself

### Takeaway
Hidden Engineering and Dealer modes exist across Hyundai/Kia/Genesis head units and newer units expose a "Variant coding" menu inside Dealer mode, but entry sequences and passwords vary by unit generation and firmware, and I found no confirmed case of it being entered — let alone used for variant coding — on a 2019-2021 G70 non-nav Display Audio unit. Treat as UNVERIFIED for this car; it also requires a unit that boots (so it only applies to the donor, not the logo-stuck original).

### Cited Findings
- Genesis owners forum: a poster states that no one had posted access to engineering mode on a G70 ("Older Genesis models yes, but not so far on G70"); a later post offers a how-to for G70 (not confirmed working in snippets). — [genesisowners "Head unit - Developer mode"](https://genesisowners.com/genesis-forum/threads/head-unit-developer-mode.38474/); [genesisowners "Engineering mode password"](https://genesisowners.com/genesis-forum/threads/engineering-mode-password.33053/)
- Passwords reported for G70 units on that forum: 2900; and a year-based scheme "2020: 2900, 2021: 2801, 2022: 2702". Another poster reported 2400, 2900 and 2998 all failed on a 2021 G70 Sport. — [genesisowners "Engineering mode password"](https://genesisowners.com/genesis-forum/threads/engineering-mode-password.33053/); [genesisowners "New password for engineering mode!"](https://genesisowners.com/genesis-forum/threads/new-password-for-engineering-mode.30999/)
- A more recent genesisowners post lists 2400 for 2025/2026 Dealer Mode via Setup > General > SW Info/Update plus a volume-button sequence — for the newer ccNC head unit, not the 2019 unit. — [genesisowners thread](https://genesisowners.com/genesis-forum/threads/engineering-mode-password.33053/)
- Official Kia documents (NHTSA-posted "Pitstop" communications) confirm Dealer Mode password 2400 for log collection on AVN 5.0 and Display Audio 2.0 units; the DA2V procedure notes "Radio must be in FM mode. Enter password '2400'". These cover logging, not variant coding, and not Genesis. — [MC-10189269-0001](https://static.nhtsa.gov/odi/tsbs/2021/MC-10189269-0001.pdf); [MC-10235104-0001](https://static.nhtsa.gov/odi/tsbs/2023/MC-10235104-0001.pdf)
- XDA: on newer Hyundai/Kia cars the "Variant coding" menu was moved from Engineering mode into Dealer mode, default password "2400". A hyundai-forums post gives a path to the Variant Coding menu with code 1200 for that screen. — [XDA thread p.109](https://xdaforums.com/t/hack-navigation-multimedia-systems-kia-hyundai-and-install-third-party-applications.3892333/page-109); [hyundai-forums "Engineering Settings"](https://www.hyundai-forums.com/threads/engineering-settings.688657/)
- Entry methods reported (vary by unit): tap corners of the SW Info/Update screen ("6 times on the left corner and then 1 time on the right, repeat twice"); or from Setup > General > System Info > Version Info set volume 7 / press tune knob / volume 3 / press / volume 1 / press (listed by Oviradio for the Display Audio D2V unit). — [Oviradio guide](https://www.oviradio.cz/hyundai-kia-radio-engineering-mode-en/); [stingerforum "Access to engineering mode" p.6](https://stingerforum.org/threads/access-to-engineering-mode.12372/page-6)
- Kia Stinger (G70 platform sibling) reports: Settings > About, tap "map" text 4 times then the map version; or "10 taps on the screen, then 1 tap at the bottom"; passcodes reported 2998, 2400, 0428, 1111, or the clock time; a US owner reported a different sequence from the Australian one; later firmware had "less options & no Android menu". The only concrete change cited is disabling the battery-discharge warning. These appear to be navigation-unit reports. — [stingerforum "Access to engineering mode"](https://stingerforum.org/threads/access-to-engineering-mode.12372/page-5)
- Codes change with software: after an April 2022 update 2400 no longer worked for one owner; later Gen2V Display Audio builds used 8-digit codes (e.g. Jan-2023 Eng Mode 26031236, CPU Variant code 23060663); one EV6 owner's 2400 worked for dealer mode but not the variant-coding prompt. — [kiaevforums EV6 thread](https://www.kiaevforums.com/threads/ev6-engineering-mode.425/page-2); [hyundai-forums Tucson 8-digit code](https://www.hyundai-forums.com/threads/tucson-engineering-menu-8-digit-code.698330/)
- Limits of on-unit coding: a Genesis owner looking at cluster/head-unit variant coding found "it doesn't look like multiple variants were included" for their head unit; an i30 N owner was told the N/non-N variant cannot be changed in the engineering coding menu. — [genesisowners cluster variant thread](https://genesisowners.com/genesis-forum/threads/any-us-owners-that-know-their-cluster-variant-code.41423/); [n-cars.net](https://n-cars.net/forums/threads/i30n-head-unit-vs-regular-i30-head-unit.14559/)
- Risk: changing dealer-mode settings reset a Stinger owner's head unit to factory defaults. — [stingerforum 2018 Stinger thread](https://stingerforum.org/threads/2018-stinger-vehicle-diagnostics-unsuccessful-please-try-again.25710/)

### Inferences
- Cost of this route is $0, so it is worth attempting on the donor unit once installed (try the genesisowners G70 how-to; candidate codes 2900 / 2400 / 0428 / clock time), but success is not documented for this exact unit.
- The passwords in the task brief (2702, 2603) match the year/date-based schemes reported (2702 = "2022" per the genesisowners scheme; 2603xxxx prefix in 8-digit Gen2V codes) — i.e. they belong to later firmware/units, not necessarily a 2019 unit.

### Gaps
- Exact entry sequence and password for the 2019 G70 non-nav Display Audio: not confirmed. Which head-unit generation name applies to 96160-G9140VCA: not found.
- Whether that unit's hidden menu contains variant items (amp/camera/region) at all: no evidence.

## b. Consumer / prosumer scan tools (Autel, Launch X431, ThinkDiag, TOPDON)

### Takeaway
I found no documented proof (function list, screenshot, or user report) that any Autel, Launch, Thinkcar or TOPDON tool performs variant coding on the Audio/AVN/head-unit module of a Genesis G70 — or of any Hyundai/Kia. What evidence exists is about other modules and is mixed-to-negative, so buying one of these tools specifically for this job is a gamble.

### Cited Findings
- Autel release notes list "Write VIN" and "Auto Variant Coding" among Hyundai special functions for specific models/versions; no head-unit/AVN mention found. — [Autel release note PDF](https://www.autel.com/u/cms/www/202209/21015325nas2.pdf)
- Failure report: Autel MaxiSys Ultra could not complete ESC (ABS) variant coding on a US Hyundai Kona; poster contacted Autel support and concluded GDS was needed. Module is ESC, not audio. — [hyundai-forums Kona ESC thread](https://www.hyundai-forums.com/threads/hyundai-kona-usa-esc-variant-coding-error.713795/); related [mhhauto thread](https://mhhauto.com/Thread-Hyundai-KONA-2019-variant-coding-error)
- Technician forum: one user reported Hyundai variant coding success with a TOPDON tool, but only on a NEW module; used modules may need the original unit's data. Another post notes Hyundai/Kia VIN writing is "only for a NEW PCM". Not head-unit specific. — [diag.net "Hyundai variant coding"](https://diag.net/discussion/ss9tvivbdlfizc7pynagzixe5n); [diag.net "VIN Writing"](https://diag.net/msg/m3mwijbun1kqrgcpeiu6mvczph)
- Launch: update notes claim added "Coding" and special functions for Hyundai/Kia 2024-2025 model years; a distributor page lists variant coding as "Supported for Benz vehicles" while Hyundai/Kia appear only under component matching. Nothing names head unit/AVN. — [x431shop update note](https://www.x431shop.eu/info/launch-x431-diagnostic-software-upgrade-2025-01-03-hyundai-kia-chrysler.html); [toptoolonline PAD VII page](https://toptoolonline.com/products/launch-x431-pad-vii-intelligent-diagnotice-scan-tool)
- ThinkDiag: reseller FAQ covers injector/key coding on Hyundai/Kia only; nothing on head unit. — [obdii365 blog](http://blog.obdii365.com/2021/02/25/how-to-enable-thinkdiag-4-0-with-full-brands/)
- Prices found (marketplace/affiliate listings, not MSRP): Autel MaxiCOM MK808S about $419 (eBay); Autel MS906 Pro about $859-$1,059; Autel MS906 MAX about $1,399-$1,569; Launch X431 PRO3 V+ Elite about $1,249; Launch X431 Pro3S+ V5 about $985. — [eBay MK808S listing](https://www.ebay.com/itm/127591661398); [obdprice comparison](https://www.obdprice.com/blogs/buying-guides/autel-ms906-pro-vs-launch-x431-pro3s-v5); [obdadvisor comparison](https://obdadvisor.com/autel-mk906s-pro2-ts-vs-launch-x431-pro3-v-plus-elite/)

### Inferences
- The absence of any head-unit coding report across forums, plus failures on better-supported modules (ESC), suggests aftermarket coverage of the audio module's variant coding on this car is unlikely; but absence of evidence is not proof.

### Gaps
- Could not open Autel/Launch/Topdon/Thinkcar function-coverage lookups for "Genesis G70 2019 > Audio/AVN > Variant coding". UNVERIFIED either way.
- No prices found for TOPDON ArtiDiag/Phoenix, ThinkDiag/ThinkTool, or plain Launch X431 V+.

## c. OEM software: GDS / GDS-Mobile / KDS and J2534 for independents and owners

### Takeaway
Hyundai does sell legitimate J2534 software to independents via hyundaitechinfo.com: a diagnostic tool (subscription, 2018+ US vehicles) and separate reprogramming (per-download). Whether the J2534 diagnostic tool includes head-unit variant coding, and whether the Hyundai tool covers Genesis-branded cars, is UNVERIFIED. Full dealer GDS kits cost thousands and are not a sensible one-off purchase.

### Cited Findings
- Hyundai's own PDF: the J2534 Diagnostic Tool needs a paid subscription plus a SAE J2534-1/2 pass-thru VCI; it is for 2018 MY and newer Hyundai/Kia vehicles sold in the US; approved devices are Drew Technologies/Opus IVS CarDAQ Plus 3, Bosch MTS 6531, DG Technologies d-briDGe PRO; non-approved devices not recommended; no HMA technical support for the devices; immobilizer/smart-key functions need PIN codes requested via Hyundai Tech Info. — [hyundaitechinfo J2534_Diagnostics.pdf](https://hyundaitechinfo.com/external/files/j2534_diagnostics_and_reprogramming/J2534_Diagnostics.pdf?v=20251022)
- Reprogramming is a separate product with its own approved device list (CarDAQ-M named). — [hyundaitechinfo J2534_Reprogramming.pdf](https://www.hyundaitechinfo.com/external/files/j2534_diagnostics_and_reprogramming/J2534_Reprogramming.pdf)
- Prices as reported by third-party sites (not confirmed on Hyundai's own price page): J2534 diagnostic software $60 / 1 week, $270 / 1 month, $1,680 / 1 year; J2534 ECU reflash $75 per download (2004+ vehicles); service information $60 / month, $600 / year (one source says $900 / year for independent repair facilities). — [oemdtc Hyundai J2534 page](https://oemdtc.com/hyundai-j2534-reprogramming/); [APE Auto Tools OEM guide](https://apeautotools.com/pages/oem-software-guide-asian-manufacturers); [Scribd copy of HyundaiTechInfo subscriptions](https://www.scribd.com/document/792830612/HyundaiTechInfo-Service-Information-Subscriptions)
- Dealer-level GDS hardware: obtained through GIT America or resellers such as CAS OEM Tools; Hyundai (GDS), Kia (KDS) and Genesis are now separate tools, and a Genesis VCI2 "cannot be shared with GDS/KDS"; a combined Hyundai+Kia package with one-year subscriptions was estimated at about $10k (anecdotal). — [diag.net "Next oem tool purchase (Hyundai/Kia)"](https://diag.net/msg/mpp7oj016udrbdz5flu6gyv3z3)
- Reseller prices: Genesis GDS Mobile complete kit with VCI II $5,982; Genesis GDS Mobile one-year license $1,680 (renewable yearly); Genesis GDS Compact kit (VCI3 + Android tablet) $4,800; Hyundai GDS Mobile complete kit $4,203 (subscription separate). APE Auto Tools puts factory GDS tablets at roughly $8,000. — [diagnoex Genesis GDSM complete kit](https://diagnoex.com/products/genesis-gdsm-complete-kit); [diagnoex Genesis GDSM license](https://diagnoex.com/products/genesis-gdsm-license); [AE Solutions Genesis GDS Compact kit](https://aesolutions.us/products/genesis-gds-compact-kit-w-android-tab); [diagnoex Hyundai GDS Mobile kit](https://diagnoex.com/products/hyundai-gds-mobile-complete-kit)
- Used Hyundai VCI II interfaces appear on eBay/PicClick from about $180 to $1,000 (hardware only; a software license is still required). — [eBay search](https://www.ebay.com/shop/hyundai-gds-vci?_nkw=hyundai+gds+vci); [PicClick listing](https://picclick.com/Hyundai-GDS-VCI2-113093719459.html)
- Remote-programming alternative: a service lists Hyundai GDS/J2534 reflash at $195 per module including the $75 file fee (reflash, not stated to include head-unit variant coding). — [Auto Module Lab](https://www.automodulelab.com/services/remote-module-programming/)

### Inferences
- Cheapest legitimate OEM-software attempt would be about $60 (one-week J2534 diagnostic subscription) plus an approved J2534 device (price not researched; these are typically well above the subscription cost) — only worthwhile if the tool is confirmed to cover Genesis and audio variant coding, which it is not.

### Gaps
- Does Hyundai's J2534 diagnostic tool include "Variant Coding" for the audio/AVN module? Not found.
- Does it cover Genesis-brand vehicles (2019 G70), or is there a separate Genesis J2534 offering / genesistechinfo.com? Not found.
- Official current price list on hyundaitechinfo.com, NASTF details, and GIT America direct pricing: not retrieved.
- Third-party sellers advertise "Hyundai Kia J2534 Diagnostic Software" bundles claimed to work with Autel/OpenPort devices (e.g. gtaauto.com); legitimacy unclear and contradicts Hyundai's approved-device list — not recommended as evidence.

## d. Clone / copy approach (EEPROM / flash / eMMC from old unit to donor)

### Takeaway
No documented case was found of cloning configuration between Hyundai/Kia/Genesis Display Audio or AVN units, and the storage layout of the 96160-G9140VCA (chip types, where variant data lives) could not be established. This route is entirely UNVERIFIED and carries real brick risk; it is the least defensible DIY option.

### Cited Findings
- Hyundai/Kia head units of related generations use a Telechips SoC (TCC897x) with eMMC storage; a patched lk.rom bootloader can enter FWDN mode that allows reading/writing the full eMMC; flashing a mismatched lk.rom risks a full brick. Refers to navigation (Gen5-family) units, not confirmed for the G70 non-nav unit. — [XDA thread p.33](https://xdaforums.com/t/hack-navigation-multimedia-systems-kia-hyundai-and-install-third-party-applications.3892333/page-33); [XDA Gen5W root thread](https://xdaforums.com/t/gen5w-for-hkmc-root-access.4402715/page-2)
- Gen5W firmware packages contain AES-128-CBC encrypted images (enc_boot.img, enc_system.ext4, enc_recovery.img, enc_lk.rom); lk.rom is written to the eMMC boot area; there is a USB recovery mechanism for encrypted firmware entered with button combinations. — [cantcs/HKG_Gen5W_ReverseEngineer](https://github.com/cantcs/HKG_Gen5W_ReverseEngineer); [rgerganov/gen5fw](https://github.com/rgerganov/gen5fw); [xakcop write-up](https://xakcop.com/post/hyundai-hack-2/)
- Serial number and MAC address are stored such that an FWDN flash can overwrite them (i.e. unit-identity data lives in flash on those units). — [XDA Gen5W root thread](https://xdaforums.com/t/gen5w-for-hkmc-root-access.4402715/page-2)
- CH341A general facts: reads/writes SPI flash and (per tooling and forum reports) 24Cxx I2C and 93/95-series EEPROMs; in-circuit clip connections are unreliable ("works 5 times out of 10"); common boards drive 5 V on data lines and can destroy 3.3 V chips. — [stefanct/ch341eepromtool](https://github.com/stefanct/ch341eepromtool); [mhhauto CH341A thread](https://mhhauto.com/Thread-CH341A-Programmer-eeprom-reading?pid=2989664); [Wikipedia CH341A](https://en.wikipedia.org/wiki/CH341A)
- Logo-stuck Hyundai/Kia units: forum threads exist (i30 N, Seltos, Palisade after OTA) with long-button-hold suggestions and no confirmed software fix in the snippets; one case was resolved by a dealer software update, another was referred to the supplier (board-level). — [n-cars.net thread](https://n-cars.net/forums/threads/stuck-on-hyundai-logo-after-update.4071/); [seltosforum thread](https://www.seltosforum.com/threads/infotainment-frozen-on-kia-logo.851/); [hmg_nemesis issue #117](https://github.com/xwtk/hmg_nemesis/issues/117)

### Inferences
- If the old unit's main storage (likely eMMC, by analogy with sibling units) is what failed and caused the boot hang, a full dump from it may be unreadable or corrupt, and copying it would transplant the fault — so cloning is doubly unattractive here. This is reasoning, not a documented finding.
- A CH341A (a few dollars) only helps if variant data sits in a small serial EEPROM; nothing found confirms that for this unit.

### Gaps
- Chip inventory of 96160-G9140VCA (SoC, eMMC vs NOR, presence of 24Cxx/25xxx/93Cxx EEPROM) and location of variant/VIN data: not found. No teardown located.
- No repair-shop write-up, mhhauto/digital-kaos/4pda post, or video found showing variant/config transfer between two Hyundai-group head units.
