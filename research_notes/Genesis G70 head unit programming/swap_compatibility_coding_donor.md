# Used 96160-G9140VCA receiver swap in a 2019 US Genesis G70 (non-nav Display Audio): compatibility, VIN lock, variant coding, TSBs, donor matching

**Method caveat (read first).** In this session page fetching was blocked for every host tried (static.nhtsa.gov, hyundaipartsdeal.com, go-parts.com), so no TSB PDF, catalog page or forum thread was read in full. Everything below comes from web-search result summaries/snippets of the linked pages (about 20 searches). Treat TSB numbers, labor times and quoted phrases as "as reported by the search snippet of that URL", and re-open the PDFs before relying on exact wording. The mapping of a TSB number to a specific NHTSA PDF URL is marked where it is not certain.

**Headline.** I found NO owner report of an actual used-head-unit swap in a 2019-2021 G70 (neither success nor failure), and NO Genesis TSB that covers variant coding of the G70 (IK) Display Audio unit. What exists is (a) parts-catalog data, (b) Genesis/Kia TSBs for other models showing variant coding after head unit replacement is done in GDS and mainly affects camera behaviour, (c) owner swap reports on the older Hyundai Genesis sedan (DH)/G80, and (d) generic parts-retailer blog articles asserting "VIN programming" without citing a source.

---

## 1. Does a used 96160-G9140VCA work plug-and-play? What works immediately and what does not?

### Takeaway
UNVERIFIED for the G70: no documented owner swap was found. Evidence from sibling models suggests a same-part-number unit usually boots and plays, with the camera/guideline and amp configuration being the items that depend on variant coding; the only sources saying a G70 unit "needs VIN programming" are unsourced parts-retailer articles.

### Cited Findings
- VERIFIED (catalog): 96160-G9140-VCA is catalogued as "Audio Assy" for 2019-2021 Genesis G70 — [HyundaiPartsDeal](https://www.hyundaipartsdeal.com/genuine/hyundai-audio-assy~96160-g9140-vca.html). Used units with this number are listed pulled from 2019, 2020 and 2021 G70s — [Schram Auto 2019](https://schramauto.com/parts/GENESIS/G70/B23763/2019/RADIO_AUDIO/911726), [JS Truckmart 2020](https://jstruckmart.com/parts/GENESIS/G70/N0325099/2020/RADIO_AUDIO/1004327115), [Morris Rose 2021](https://www.morrisrose.com/parts/GENESIS/G70/Y3127/2021/RADIO_AUDIO/1218394).
- Parts-retailer article (generic, no sources cited, low reliability): a replacement G70 head unit or amplifier "may need to be programmed or configured by a Genesis dealership or a specialized independent shop to function correctly with your vehicle's specific VIN and options" — [go-parts G70 audio guide](https://www.go-parts.com/garage/audio-system-genesis-g70-2019-2023). A sister article (2023 G70 audio control module, a different-generation part) says a used module can give "no audio output, even if the screen works" — [go-parts](https://www.go-parts.com/garage/audio-control-module-genesis-g70-2023).
- Sibling-model owner reports (Hyundai Genesis sedan DH 2015-2016, NOT G70): after a head unit swap one owner got dual guideline sets on the backup camera and lost top view; another member with the same problem said it was "a programming issue, and it was fixed" — [genesisowners thread 18576](https://genesisowners.com/genesis-forum/threads/radio-swapped-now-dual-lines-on-camera-and-no-top-view.18576/).
- Same DH swap thread family: CarPlay reported to work "without anything other than the head unit being swapped"; a 2018 head unit was made to work in a 2015 car by entering dealer mode and unchecking "Parking Assist 0/1" so the camera setting became rear-camera-only — [genesisowners thread 27684](https://genesisowners.com/genesis-forum/threads/2017-2018-radio-swap-in-2016-ultimate.27684/page-8), [post 643396](https://genesisowners.com/genesis-forum/threads/2017-2018-radio-swap-in-2016-ultimate.27684/post-643396).
- Genesis TSB for G80 (DH) standard navigation: "a black/blank screen or black and white image may be displayed from the rear view camera after the navigation unit is replaced without performing this variant coding procedure" — TSB 17-BE-002-G, reported from [NHTSA 2017 PDFs](https://static.nhtsa.gov/odi/tsbs/2017/MC-10125178-9999.pdf) (exact PDF-to-number mapping not confirmed).
- G70 architecture (forum member statement): the touchscreen is only the display; the "brain" is the deck/receiver below — [genesisowners tag/camera results](https://genesisowners.com/genesis-forum/tags/camera/) and [Screen issue thread](https://genesisowners.com/genesis-forum/threads/screen-issue.46145/).

### Inferences
- If the donor is the identical part number from an identically equipped car (non-nav, automatic, same audio system, rear camera only), its stored configuration already matches, so the most likely outcome is that radio/Bluetooth/CarPlay/SWC work at once. This is inference from how variant coding works on sibling models, not a documented G70 result.
- The functions most at risk if configuration differs are backup camera image/guidelines and audio output routing (amp vs no amp), based on the DH/G80/K900 documents.
- Phone pairings, presets and settings from the donor car will be present and should be wiped with a factory reset (inference).

### Gaps
- No G70 (IK) owner report of a used receiver swap found on genesisowners.com, Reddit, or Stinger forums. Per-function results (climate display, clock, vehicle settings, SWC) are UNVERIFIED.
- Could not read forum threads in full; Reddit was not surfaced by search at all.

---

## 2. Is there a VIN lock / anti-theft lock on this unit?

### Takeaway
No evidence of a VIN or anti-theft lock on Hyundai/Genesis/Kia head units of this era was found; absence of a lock is NOT positively confirmed for the G70 either. Claims of "VIN programming" come only from unsourced retailer blogs.

### Cited Findings
- No TSB found mentions a security/anti-theft unlock step for head unit replacement; the documented post-replacement step is variant coding (feature configuration), e.g. Kia K900: variant coding "must be done immediately after the head unit is replaced, or certain vehicle functions, such as the surround view monitor and back up camera systems, will not operate correctly" — [Kia SB, NHTSA SB-10060103-2280](https://static.nhtsa.gov/odi/tsbs/2014/SB-10060103-2280.pdf).
- DH Genesis owners swapped head units between model years and cars with the units functioning (issues were camera lines/amp connectors, not a lockout) — [genesisowners 27684](https://genesisowners.com/genesis-forum/threads/2017-2018-radio-swap-in-2016-ultimate.27684/page-8), [genesisowners 18576](https://genesisowners.com/genesis-forum/threads/radio-swapped-now-dual-lines-on-camera-and-no-top-view.18576/).
- Older Hyundai radios (roughly 12-year-old thread, Australia) used a 4-digit code tied to the unit serial number, with "no database linking the head units to the vehicle VIN" — [Whirlpool forum](https://forums.whirlpool.net.au/archive/2365128). Not applicable evidence for a 2019 unit, included for context only.
- Retailer blog claims "programming the replacement unit to your vehicle's VIN" — [go-parts](https://www.go-parts.com/garage/audio-system-genesis-g70-2019-2023); for GV70 "a used radio control unit cannot be simply swapped" — [go-parts GV70](https://www.go-parts.com/garage/radio-control-unit-genesis-gv70-2022-2023). No source cited; GV70 is a newer ccIC platform.

### Inferences
- The pattern across Hyundai/Kia documents is configuration coding, not component-protection (unlike VW/BMW). A lockout on the non-nav G70 unit is therefore unlikely, but this is inference.
- Genesis Connected Services (telematics) on nav cars is tied to VIN enrollment; the non-nav Display Audio unit's relationship to telematics is UNVERIFIED.

### Gaps
- No primary source (service manual text) for the G70 audio unit replacement procedure was accessible.
- No G70 owner report confirming or refuting a lock.

---

## 3. What is "variant coding" for the head unit, which parameters, and where is it done?

### Takeaway
Variant coding tells the head unit which options the car has; in Genesis/Kia TSBs it is done with GDS (S/W Management > Audio Video Navigation > Variant Coding) and the documented consequences of skipping it are camera faults. On some Hyundai/Kia units the same options are reachable in the unit's dealer/engineering mode, but newer firmware reportedly removed that menu. The parameter list for the G70 non-nav unit is UNVERIFIED.

### Cited Findings
- GDS path reported for G80 (DH) standard nav: S/W Management > "Audio Video Navigation (Standard)" > Variant Coding — TSB 17-BE-002-G via [NHTSA 2017](https://static.nhtsa.gov/odi/tsbs/2017/MC-10125178-9999.pdf).
- Parameters affected per TSBs: rear view camera / surround view monitor operation — [Kia K900 SB](https://static.nhtsa.gov/odi/tsbs/2014/SB-10060103-2280.pdf); companion [SB-10060121-2280](https://static.nhtsa.gov/odi/tsbs/2014/SB-10060121-2280.pdf).
- Amp option: a genesisowners poster states GDS "can only code the head unit to the specific amp options that were available for that particular year's headunit and amp combo" — [genesisowners post 639124](https://genesisowners.com/genesis-forum/threads/2017-2018-radio-swap-in-2016-ultimate.27684/post-639124).
- Dealer mode on DH units: System Info, hold the centre circle; lets you toggle parking-assist/camera options ("Dealer mode (engineering mode lite)") — [genesisowners post 643396](https://genesisowners.com/genesis-forum/threads/2017-2018-radio-swap-in-2016-ultimate.27684/post-643396).
- "With newer hyundai/kia cars the 'Variant coding' menu is no longer a part of Engineering mode" and engineering-mode PINs change with firmware — [hyundai-forums Engineering Settings](https://www.hyundai-forums.com/threads/engineering-settings.688657/page-2), [Tucson 8-digit code thread](https://www.hyundai-forums.com/threads/tucson-engineering-menu-8-digit-code.698330/), [oviradio.cz guide](https://www.oviradio.cz/hyundai-kia-radio-engineering-mode-en/).
- Risk: a user who changed the variant setting by mistake got a blank display — [hyundai-forums Engineering Settings](https://www.hyundai-forums.com/threads/engineering-settings.688657/).
- XDA: for newer firmware "no one has found a way to get into engineering mode" — [XDA thread](https://forum.xda-developers.com/t/hack-navigation-multimedia-systems-kia-hyundai-and-install-third-party-applications.3892333/post-86358891).
- General Hyundai variant coding background (collision industry) — [I-CAR RTS](https://rts.i-car.com/collision-repair-news/calibration-research-tips-hyundai-variant-coding.html).

### Inferences
- For a non-nav G70 the plausible coded items are camera type and amp presence; region/language/steering side are fixed by the part number rather than coding (inference, UNVERIFIED).

### Gaps
- Whether GDS lists a Variant Coding function for the G70 IK "Audio"/Display Audio unit at all: UNVERIFIED.
- Engineering/dealer-mode entry sequence for the G70 non-nav unit: not found.

---

## 4. TSBs: head unit replacement / variant coding / G70 delamination / boot failure

### Takeaway
No TSB was found for G70 screen delamination, for a G70 Display Audio stuck on the logo, or for G70 head unit variant coding. Related bulletins exist for other models and for G70 AVN reset.

### Cited Findings
- 25-01-024G and revision 25-01-024G-1 (May 2025): Genesis Connected Services interruption, fix = AVN reset; covers 2019-2025MY G70 (IK); "G70 will require the pinhole (D) to be pressed for the reset. The map and setup hard keys will not reset the AVN for G70." — [original, MC-11015937-0001](https://static.nhtsa.gov/odi/tsbs/2025/MC-11015937-0001.pdf), [revision, MC-11018581-0001](https://static.nhtsa.gov/odi/tsbs/2025/MC-11018581-0001.pdf).
- 24-01-081G (Oct 2024), GV80: AVN head unit stuck at disclaimer / blank screen, replace head unit, refers to shop manual removal/installation/variant coding, warranty time 1.2 M/H — [MC-11009024-0001](https://static.nhtsa.gov/odi/tsbs/2024/MC-11009024-0001.pdf). Not a G70 bulletin.
- 17-BE-002-G: 2017-2018 G80 (DH) standard navigation variant coding after unit replacement; 17-BE-004-G: same for premium navigation — [NHTSA 2017 PDFs](https://static.nhtsa.gov/odi/tsbs/2017/MC-10125178-9999.pdf), [MC-10127003-9999](https://static.nhtsa.gov/odi/tsbs/2017/MC-10127003-9999.pdf) (which PDF is which: not confirmed).
- 21-BE-013HG: variant coding bulletin for Genesis sedan (DH) navigation — [vehicleflaws.com](https://vehicleflaws.com/tsb/21-be-013hg-electrical-system) (third-party index, full text not seen).
- Kia K900 (2014) head unit variant coding, adds 0.2 M/H to head unit R&R — [SB-10060103-2280](https://static.nhtsa.gov/odi/tsbs/2014/SB-10060103-2280.pdf).
- 24-01-006G: AVN software update OTA stuck (model coverage not seen) — [MC-11002757-0001](https://static.nhtsa.gov/odi/tsbs/2024/MC-11002757-0001.pdf) (mapping uncertain).
- Campaign L23G: 2024-26MY G70 with AVN5W head unit, map/navigation issue; not applicable to 2019 — [NHTSA 2026 PDFs](https://static.nhtsa.gov/odi/tsbs/2026/MC-11027056-0001.pdf) (mapping uncertain).
- Delamination: owners report 2019 G70 screens replaced under warranty (incl. Fall 2024); no bulletin cited — [genesisowners post 545246](https://genesisowners.com/genesis-forum/goto/post?id=545246), [post 545033](https://genesisowners.com/genesis-forum/goto/post?id=545033), [TrueDelta 2019 G70](https://www.truedelta.com/2019-Genesis-G70/problem-histories-1462).
- Owner reports of display stuck on the Genesis logo until engine off — [genesisowners post 175194](https://genesisowners.com/genesis-forum/goto/post?id=175194), [post 176648](https://genesisowners.com/genesis-forum/goto/post?id=176648) (vehicle/model not confirmed from snippet).

### Inferences
- Labor benchmark for a shop quote: coding alone was 0.2 M/H on the K900; full head unit replace incl. coding 1.2 M/H on GV80. Reasonable proxy, not a G70 figure.

### Gaps
- A G70-specific delamination or boot-hang TSB may exist on genesistechinfo.com but none surfaced in NHTSA-indexed search results.

---

## 5. Donor matching: audio system, trim, years, part number variants, suffix, verification

### Takeaway
Match the full part number exactly. Catalog data shows 96160-G9140VCA = automatic-transmission cars and 96160-G9640VCA = manual-transmission cars (both 2019-2021); navigation cars use a different family (96560-G9500VCA); 2022+ facelift uses different numbers and a different system. Whether G9140 covers base audio, Lexicon, or both is CONFLICTING/UNVERIFIED.

### Cited Findings
- 96160-G9140-VCA: "Receiver & controls, auto trans", 2019-2021 G70; one catalog's fitment text lists 8AT 2WD/4WD with "Bluetooth, audio display, voice recognition, external amp" — [hyundaioempartsdirect](https://www.hyundaioempartsdirect.com/oem-parts/hyundai-audio-assembly-96160g9640vca?c=az0x), [quirkparts](https://www.quirkparts.com/oem-parts/hyundai-receiver-96160g9640vca), [catalog list](https://www.hyundaipartsdeal.com/parts-list/2019-hyundai-genesis_g70/electrical/audio.html). The "external amp" attribute is from a search summary and may be a generic option string; UNVERIFIED.
- 96160-G9640-VCA: "Receiver & controls, manual trans" (6MT 2WD), 2019-2021 — [oempartsonline](https://hyundai.oempartsonline.com/oem-parts/hyundai-receiver-96160g9640vca), [HyundaiPartsDeal](https://www.hyundaipartsdeal.com/genuine/hyundai-audio-assy~96160-g9640-vca.html).
- 96160-G9140-VCA reported as discontinued (new) on one reseller page — [HyundaiPartsDeal](https://www.hyundaipartsdeal.com/genuine/hyundai-audio-assy~96160-g9140-vca.html). No supersession number found.
- Navigation unit: 96560-G9500-VCA "Head Unit Assy-AVN", sold used as 2019-2021 G70 navigation receiver — [HyundaiPartsDeal](https://www.hyundaipartsdeal.com/genuine/hyundai-head-unit-assy-avn~96560-g9500-vca.html), [eBay](https://www.ebay.com/itm/176786706544).
- Facelift: 96560-G9MD0-VCA receiver listed for 2021/2022-2023 G70 — [group1autoparts](https://www.group1autoparts.com/oem-parts/hyundai-receiver-96560g9md0vca). A forum member says a 2022 G70 touchscreen would need its matching head unit because the software differs — [genesisowners radio tag](https://genesisowners.com/genesis-forum/tags/radio/).
- Lexicon external amp is a separate part, 96370-G9200 — [eBay](https://www.ebay.com/itm/156293829102).
- Retailer blog: base vs 15-speaker Lexicon parts "NOT interchangeable", rear connectors differ, "MUST match the OEM part number exactly" — [go-parts](https://www.go-parts.com/garage/audio-system-genesis-g70-2019-2023) (unsourced).
- eBay listing for the exact part (title wrongly says "Navg") — [eBay 187020225349](https://www.ebay.com/itm/187020225349); aftermarket reseller page — [originalcaraudio HY326U](https://originalcaraudio.com/products/2019-2021-hyundai-genesis-g70-oem-radio-receiver-am-fm-multi-media-car-play-bluetooth) (content not read).

### Inferences
- The manual-vs-automatic split probably reflects the different centre-console/controller layout; it means the donor must be an automatic car (G9140), not a 6MT (G9640).
- "VCA" is most likely the Hyundai/Kia trim-colour suffix (all G70 units found share it), so it is not a functional variant. UNVERIFIED: no source decoded it.
- Buyer check: the label photo must read 96160-G9140VCA exactly; reject G9640 and any 96560-xxxx (nav/facelift). Ask the seller for the donor VIN to confirm year 2019-2021, automatic, non-nav, and audio system.

### Gaps
- Whether a separate receiver part number exists for non-nav + Lexicon, and other 96160-G9xxx variants (G9150, G9160, G9200...): none surfaced; the catalog page could not be opened.
- The user's own unit label should be read to confirm it is G9140VCA; that is the only certain match rule.

---

## Access note for the coordinator
static.nhtsa.gov, www.hyundaipartsdeal.com and www.go-parts.com have to be allowed in the session's network settings for the TSB PDFs and catalog pages to be read in full; forum hosts were not attempted after those failures.
