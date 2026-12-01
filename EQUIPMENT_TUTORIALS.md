---
layout: default
title: Equipment Tutorials
nav_order: 6
permalink: /equipment-tutorials
---
# 🧪 Equipment Tutorials
{: .no_toc }

Simple, safety-first guides for undergraduate researchers and teaching assistants working in **Thomas Hall 1512 / 1503**.

> Before using any instrument independently, complete lab safety training and check in with your TA or instructor.

<style>
  .video-embed { max-width: 48rem; aspect-ratio: 16 / 9; margin: 1rem 0; }
  .video-embed iframe { display: block; width: 100%; height: 100%; border: 0; }
  .audio-hero { display: flex; flex-wrap: wrap; gap: 1rem 1.5rem; align-items: center; justify-content: space-between;
    margin: 1.5rem 0; padding: 1.25rem 1.5rem; border-radius: 12px; color: #fff;
    background: linear-gradient(135deg, #CC0000 0%, #990000 100%); }
  .main-content .audio-hero h2 { margin: 0 0 .35rem; color: #fff !important; font-size: 1.35rem; font-weight: 700; }
  .main-content .audio-hero p { margin: 0; color: #fff !important; max-width: 34rem; }
  .audio-hero .hero-btns { display: flex; flex-wrap: wrap; gap: .5rem; }
  .audio-hero a.hero-btn { display: inline-block; padding: .55rem 1rem; border-radius: 999px; font-weight: 700;
    text-decoration: none; background: #fff; color: #990000; }
  .audio-hero a.hero-btn.ghost { background: transparent; color: #fff; border: 2px solid #fff; }
  .guide-box { margin: 1rem 0 1.25rem; padding: 1rem 1.25rem; border: 1px solid #e3dfda; border-left: 6px solid #CC0000;
    border-radius: 10px; background: #faf9f7; max-width: 48rem; }
  .guide-box .guide-label { margin: 0 0 .5rem; font-weight: 700; }
  .guide-box .guide-time { margin-left: .35rem; padding: .1rem .55rem; border-radius: 999px; background: #1b1b1b;
    color: #fff; font-size: .8rem; }
  .guide-box audio { width: 100%; }
  .guide-box .guide-links { display: flex; flex-wrap: wrap; gap: .5rem; margin: .75rem 0 0; }
  .guide-box .btn-primary { background: #CC0000; color: #fff; }
  .warn-box { margin: 1rem 0; padding: .25rem 1.25rem .5rem; border: 2px solid #f2b8b8; border-radius: 10px;
    background: #fff3f3; max-width: 48rem; }
  .main-content .warn-box h4 { color: #990000 !important; font-weight: 700; }
  .main-content h3 { font-size: 1.45rem !important; font-weight: 700; margin-top: 2rem; padding-left: .75rem; border-left: 5px solid #CC0000; }
  .main-content h4 { color: #1b1b1b; font-weight: 700; }
  .source-note { font-size: .85rem; color: #555; }
</style>

<div class="audio-hero">
  <div>
    <h2>🎧 Audio guides and printable placards</h2>
    <p>Six shared instruments have a manufacturer-verified 3-minute audio walkthrough and a laminated benchtop placard. Scan the QR code on the placard, or open the guide below.</p>
  </div>
  <div class="hero-btns">
    <a class="hero-btn" href="{{ '/assets/audio-guides/' | relative_url }}">Open audio guides</a>
    <a class="hero-btn ghost" href="{{ '/assets/audio-guides/placards/ThomasHall_Lab_Instrument_Placards_All.pdf' | relative_url }}">All placards (PDF)</a>
  </div>
</div>

## Find an Instrument

| Instrument | Category | Audio guide | Placard |
|:--|:--|:--|:--|
| [Implen NP80 NanoPhotometer](#implen-np80-nano-spectrophotometer) | Molecular measurement | [🎧 Listen (2:59)]({{ '/assets/audio-guides/' | relative_url }}#implen-np80) | [📄 PDF]({{ '/assets/audio-guides/' | relative_url }}placards/Implen_NP80_DNA_Quant_Placard.pdf) |
| [Invitrogen Qubit 4 Fluorometer](#invitrogen-fluorometer-qubit-40) | Molecular measurement | [🎧 Listen (3:06)]({{ '/assets/audio-guides/' | relative_url }}#qubit4) | [📄 PDF]({{ '/assets/audio-guides/' | relative_url }}placards/Qubit4_1X_dsDNA_HS_Placard.pdf) |
| [Quantabio Q qPCR](#quantabio-q-qpcr-instrument) | qPCR | [🎧 Listen (2:55)]({{ '/assets/audio-guides/' | relative_url }}#quantabio-q) | [📄 PDF]({{ '/assets/audio-guides/' | relative_url }}placards/Quantabio_Q_qPCR_gDNA_Placard.pdf) |
| [Cerillo Alto](#cerillo-bio-alto-plate-reader) | Plate reader | — | — |
| [BioTek Synergy HT](#biotek-synergy-ht-plate-reader) | Plate reader | [🎧 Listen (3:10)]({{ '/assets/audio-guides/' | relative_url }}#synergy-ht) | [📄 PDF]({{ '/assets/audio-guides/' | relative_url }}placards/BioTek_SynergyHT_Biolog_A590_Placard.pdf) |
| [BioTek LogPhase 600](#logphase-600-plate-reader) | Plate reader | [🎧 Listen (3:00)]({{ '/assets/audio-guides/' | relative_url }}#logphase600) | [📄 PDF]({{ '/assets/audio-guides/' | relative_url }}placards/LogPhase600_GrowthCurves_Placard.pdf) |
| [Eppendorf SpinPro 6 R](#eppendorf-spinpro-6-r-centrifuge) | Sample preparation | [🎧 Listen (3:02)]({{ '/assets/audio-guides/' | relative_url }}#spinpro-6r) | [📄 PDF]({{ '/assets/audio-guides/' | relative_url }}placards/Eppendorf_SpinPro6R_Cultures_Placard.pdf) |
| [USA Scientific Digital Disruptor Genie](#usa-scientific-digital-disruptor-genie) | Sample preparation | — | — |
| [KREO Universal Plate Pourer](#kreo-universal-plate-pourer) | Media preparation | — | — |

Also see [General Good Habits](#general-good-habits-for-all-equipment). Manufacturer videos are supplementary. Always follow the lab instructions and ask your TA or instructor before operating an instrument.

---

## Molecular Measurement

### Implen NP80 Nano Spectrophotometer

*Microvolume UV-Vis Spectrophotometer — DNA Quantification* &nbsp;·&nbsp; *Manufacturer reference:* [NanoPhotometer® NP80 (Implen)](https://implen.com/products/nanophotometer/np80-microvolume-cuvette-spectrophotometer/)

<div class="guide-box">
  <p class="guide-label">🎧 3-minute audio guide <span class="guide-time">2:59</span></p>
  <audio controls preload="none" aria-label="Audio guide for Implen NanoPhotometer NP80" src="{{ '/assets/audio-guides/' | relative_url }}audio/implen_np80_dna_quant.mp3"></audio>
  <p class="guide-links">
    <a class="btn btn-primary" href="{{ '/assets/audio-guides/' | relative_url }}placards/Implen_NP80_DNA_Quant_Placard.pdf">View printable placard (PDF)</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}#implen-np80">Open benchtop audio page</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}audio/implen_np80_dna_quant.mp3" download>Download MP3</a>
  </p>
</div>

| At a glance | Detail |
|:--|:--|
| Sample Volume | 0.3–2 µL (1–2 µL standard) |
| dsDNA Range | 1–16,500 ng/µL (no dilution) |
| Purity Targets | A260/280 ≈ 1.8 • A260/230 ≈ 2.0–2.2 |
| Routine Calibration | NEVER required (True Path™) |

#### Manufacturer video

<div class="video-embed">
  <iframe
    src="https://www.youtube-nocookie.com/embed/oFrfJf7fRX8"
    title="Implen NanoPhotometer NP80 and spectrophotometer family overview"
    loading="lazy"
    referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen></iframe>
</div>

<p><a href="https://www.youtube.com/watch?v=oFrfJf7fRX8">Watch the Implen NanoPhotometer video on YouTube</a>.</p>

#### Before you start

- <strong>Power On & Boot:</strong> Run on AC power or internal rechargeable battery. Press power button and wait <strong>30–45 s</strong> for self-test (gentle mechanical sounds are normal; zero lamp warm-up).
- <strong>Select dsDNA Mode:</strong> On touchscreen (or connected PC/tablet), tap <strong>Nucleic Acids</strong> and confirm <strong>dsDNA</strong> is selected.
- <strong>Pre-Clean Optics:</strong> Lift the sample arm and wipe both the illuminated <strong>sample window</strong> and the <strong>lid mirror</strong> with a dry, lint-free lab wipe (Kimwipe®).

#### Step-by-step operation

1. <strong>Load Blank (1–2 µL):</strong> Pipette 1–2 µL of the <strong>exact elution buffer</strong> your DNA is dissolved in (e.g., TE or nuclease-free water) onto the center of the sample window without touching glass.
1. <strong>Compress & Blank:</strong> Smoothly lower the arm—Implen's <strong>Sample Compression Technology™</strong> flattens the drop to a fixed, evaporation-free pathlength. Tap <em>Blank</em>.
1. <strong>Wipe Both Surfaces:</strong> Lift arm and wipe both the sample window and lid mirror cleanly with a fresh lint-free wipe.
1. <strong>Measure DNA (1–2 µL):</strong> Pipette 1–2 µL of gently mixed DNA sample (no bubbles), lower the arm, and tap <em>Sample</em>.
1. <strong>Evaluate Quality:</strong> Check <strong>ng/µL</strong>, <strong>A260/A280</strong> (~1.8 pure dsDNA; <1.8 protein/phenol; >2.0 RNA), <strong>A260/A230</strong> (2.0–2.2; lower = salts/organics), and <em>Sample Control</em> alerts.
1. <strong>Clean & Export:</strong> Wipe both window and mirror between every sample; export data via USB or Wi-Fi.

#### Cleaning and shutdown

- Clean both the sample window and lid mirror with a lint-free lab wipe after your final sample.
- For sticky buffers or proteins, dampen a lint-free wipe with <strong>water, 70% ethanol, or isopropanol</strong>, then wipe dry with a clean lint-free tissue.
- <strong>Lower the sample arm</strong> when finished to shield the window from dust, then shut down cleanly via touchscreen menu.

#### Routine maintenance

- <strong>Completely maintenance-free:</strong> Sealed <em>True Path Technology™</em> uses fixed optical anchors with no moving fibers—never requires recalibration or pedestal reconditioning.
- Optional QC verification: verify absorbance accuracy anytime using certified <strong>Implen Standard Solutions</strong>.

<div class="warn-box" markdown="1">

#### ⚠️ Critical warnings

- <strong>DO NOT</strong> use coarse paper towels, abrasive cleaners, or strong acids (e.g., HF) on the sample window or mirror.
- <strong>DO NOT</strong> leave the sample arm propped open when idle or blank with the wrong buffer.

</div>

<p class="source-note">Source: Implen NanoPhotometer® N120/NP80/N60/N50/C40 User Manual (Version 4.2.1). This section matches the laminated benchtop placard.</p>

---

### Invitrogen Fluorometer (Qubit 4.0)

*1X dsDNA High Sensitivity (HS) Assay — DNA Quantification* &nbsp;·&nbsp; *Manufacturer reference:* [Invitrogen™ Qubit™ 4 Fluorometer (Thermo Fisher)](https://www.thermofisher.com/order/catalog/product/Q33226)

<div class="guide-box">
  <p class="guide-label">🎧 3-minute audio guide <span class="guide-time">3:06</span></p>
  <audio controls preload="none" aria-label="Audio guide for Invitrogen Qubit 4 Fluorometer" src="{{ '/assets/audio-guides/' | relative_url }}audio/qubit4_1x_dsdna_hs.mp3"></audio>
  <p class="guide-links">
    <a class="btn btn-primary" href="{{ '/assets/audio-guides/' | relative_url }}placards/Qubit4_1X_dsDNA_HS_Placard.pdf">View printable placard (PDF)</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}#qubit4">Open benchtop audio page</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}audio/qubit4_1x_dsdna_hs.mp3" download>Download MP3</a>
  </p>
</div>

| At a glance | Detail |
|:--|:--|
| Core / Extended Range | 0.2–100 ng (0.1–120 ng ext.) |
| Sample Input | 1–20 µL (200 µL total) |
| Required Tubes | Thin-wall clear 0.5 mL (Q32856) |
| Routine Calibration | Fresh kit standards each run |

#### Manufacturer video

<div class="video-embed">
  <iframe
    src="https://www.youtube-nocookie.com/embed/gtSLkbaLlMU"
    title="Thermo Fisher Qubit 4 fluorometer DNA, RNA, and protein quantitation"
    loading="lazy"
    referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen></iframe>
</div>

<p><a href="https://www.youtube.com/watch?v=gtSLkbaLlMU">Watch the Qubit 4 fluorometer video on YouTube</a>.</p>

#### Before you start

- <strong>No Power Switch:</strong> Plug in the supplied power adapter—boots automatically in <35 s. Tap screen to wake from 10-min sleep mode.
- <strong>Room-Temp Equilibration:</strong> Store 1X dsDNA HS kit at 2–8 °C (dark), but equilibrate the pre-mixed 1X Working Solution & Standards #1/#2 to <strong>room temperature</strong> before use.
- <strong>Label Lids Only:</strong> Use thin-wall clear 0.5 mL Qubit tubes (2 standards + samples). Label <strong>lids only</strong>—never the sides.

#### Step-by-step operation

1. <strong>Prepare Standards (200 µL):</strong> Add <strong>190 µL</strong> 1X Working Solution + <strong>10 µL</strong> Standard #1 (0 ng/µL) or Standard #2 (10 ng/µL).
1. <strong>Prepare Samples (200 µL):</strong> Add <strong>180–199 µL</strong> 1X Working Solution + <strong>1–20 µL</strong> DNA (e.g., 198 µL + 2 µL sample).
1. <strong>Mix & Incubate:</strong> Vortex <strong>2–3 sec</strong> without bubbles; incubate <strong>2 min at room temperature</strong> out of direct sunlight.
1. <strong>Calibrate:</strong> On screen tap <em>dsDNA → 1X dsDNA High Sensitivity → Read standards</em>. Insert Std #1, close lid, read (~3 s), remove immediately; repeat for Std #2.
1. <strong>Measure Samples:</strong> Tap <em>Run samples</em>, set exact sample volume (e.g., 2 µL) and units (ng/µL). Insert tube, close lid, tap <em>Read tube</em> (≤5 s), remove immediately.
1. <strong>Export Data:</strong> Save CSV or PDF to a USB flash drive or via USB cable.

#### Cleaning and shutdown

- Remove final tube and close chamber lid to keep dust out. Unplug power cord to power down completely.
- <strong>Unplug power cable before cleaning.</strong>
- Wipe exterior and touchscreen gently with a soft cloth lightly moistened with <strong>water, 70% ethanol, 70% isopropanol, or 10% bleach (0.6% NaOCl)</strong>.

#### Routine maintenance

- No user-serviceable internal parts and no routine mechanical maintenance required.
- Run fresh kit standards every session for peak accuracy.
- Run the optional <strong>Qubit 4 System Verification Assay</strong> periodically for QA compliance and update firmware via USB as needed.

<div class="warn-box" markdown="1">

#### ⚠️ Critical warnings

- <strong>DO NOT</strong> hold assay tubes in your hand or leave tubes inside the chamber—heat lowers fluorescence.
- <strong>DO NOT</strong> label tube sides, operate in direct sunlight, or spray/pour liquid into the sample chamber.

</div>

<p class="source-note">Source: Thermo Fisher Qubit™ 4 User Guide (MAN0017209) & 1X dsDNA HS Kit Guide (MAN0017455). This section matches the laminated benchtop placard.</p>

---

## qPCR

### Quantabio Q qPCR Instrument

*Magnetic Induction Cycler — Genomic DNA Detection* &nbsp;·&nbsp; *Manufacturer reference:* [Q qPCR Instrument (Quantabio)](https://www.quantabio.com/product/products-pcr-instrumentation-q/)

<div class="guide-box">
  <p class="guide-label">🎧 3-minute audio guide <span class="guide-time">2:55</span></p>
  <audio controls preload="none" aria-label="Audio guide for Quantabio Q qPCR Instrument" src="{{ '/assets/audio-guides/' | relative_url }}audio/quantabio_q_qpcr_gdna.mp3"></audio>
  <p class="guide-links">
    <a class="btn btn-primary" href="{{ '/assets/audio-guides/' | relative_url }}placards/Quantabio_Q_qPCR_gDNA_Placard.pdf">View printable placard (PDF)</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}#quantabio-q">Open benchtop audio page</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}audio/quantabio_q_qpcr_gdna.mp3" download>Download MP3</a>
  </p>
</div>

| At a glance | Detail |
|:--|:--|
| Capacity / Volume | 48-well rotor • 5–30 µL / tube |
| Consumables | 0.1 mL 4-tube oil-preloaded strips |
| Run Speed / ROX | ~25 min (35 cycles) • No ROX needed |
| Routine Calibration | NEVER required (factory-sealed) |

#### Before you start

- <strong>Stable Power & Link:</strong> Plug power brick into a stable wall outlet (or pure sine-wave UPS), power ON, connect via <strong>USB or Bluetooth</strong>, and confirm online in Q software.
- <strong>Verify Empty Rotor:</strong> Lift the magnetic lid and confirm <strong>no leftover tubes</strong> remain—old fluorescent tubes skew automatic signal gain scaling.
- <strong>No ROX / No Heated Lid:</strong> Tubes come pre-loaded with silicone oil (no evaporation), and rotary optics read every tube at one fixed position (no ROX needed).

#### Step-by-step operation

1. <strong>Prep Reactions (5–30 µL):</strong> Pipette master mix, primers, probe/SYBR dye, and gDNA cleanly to the bottom of Quantabio Q <strong>0.1 mL 4-tube strips</strong> (include + control & NTC).
1. <strong>Cap Flush:</strong> Press matching cap strips completely flush using the <strong>dedicated capping tool</strong> so caps cannot catch while spinning.
1. <strong>Fill All 48 Positions:</strong> Load strips into the aluminum rotor (align Tube #1 tab). Place <strong>water-filled balance tubes</strong> (same volume) in all unused slots for uniform thermal mass.
1. <strong>Close Magnetic Lid:</strong> Replace the magnetic lid securely. No external mini-centrifuge is needed—the Q spins samples down automatically at run start.
1. <strong>Configure & Start:</strong> Select fluorescence channels, set gDNA thermal profile (add melt curve if using SYBR Green), map samples, and click <em>Start</em>.
1. <strong>Prompt Unload:</strong> Remove all sample and balance strips immediately when the run ends.

#### Cleaning and shutdown

- Dispose of <strong>sealed</strong> post-PCR strips directly in biohazard waste—never open amplified tubes near pre-PCR benches.
- Close the magnetic lid immediately after unloading to keep dust out.
- <strong>Unplug before cleaning.</strong> Wipe exterior housing gently with a soft cloth slightly dampened with <strong>water or 70% ethanol</strong>.

#### Routine maintenance

- <strong>Zero routine maintenance or calibration required—ever.</strong> Solid-state induction heating and sealed fixed optics have no moving optical parts.
- Keep cooling air vents unobstructed for fast fan-forced cooling.
- Inspect rotor wells regularly to ensure they remain clean, dry, and free of lint or oil residue.

<div class="warn-box" markdown="1">

#### ⚠️ Critical warnings

- <strong>DO NOT</strong> leave old tubes in the rotor (causes weak gain scaling) or run with empty un-balanced rotor slots.
- <strong>DO NOT</strong> pour liquids, condensation, or bleach into the aluminum rotor or optical chamber.

</div>

<p class="source-note">Source: Quantabio Q Product Guide & Bio Molecular Systems Mic/Q User Manual & Technical Support. This section matches the laminated benchtop placard.</p>

---

## Plate Readers

Confirm the instrument model and software before selecting a protocol.

### Cerillo Bio (Alto) Plate Reader

*Manufacturer reference:* [Alto Plate Reader (Cerillo)](https://cerillo.bio/alto)

#### Manufacturer video

<div class="video-embed">
  <iframe
    src="https://www.youtube-nocookie.com/embed/_UtEkia08BQ"
    title="Cerillo Stratus and Alto plate reader demonstration"
    loading="lazy"
    referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen></iframe>
</div>

<p><a href="https://www.youtube.com/watch?v=_UtEkia08BQ">Watch the Cerillo Alto demonstration on YouTube</a>.</p>

#### Safe use
1. Only use sealed, clean plates with no liquid on the outside.
2. Keep fingers away from moving tray parts.
3. Do not move the reader while it is running.

#### Quick steps
1. Power on and open the Cerillo control software.
2. Choose the correct protocol (OD, kinetics, endpoint, etc.).
3. Check plate orientation (A1 corner matches software map).
4. Insert plate gently and start run.
5. Export data to the assigned lab folder.

#### Care checklist
- Wipe spills immediately with approved lab wipes.
- Keep tray and plate path free of dust and tape residue.
- Report unusual noise or tray movement right away.

---

### BioTek Synergy HT Plate Reader

*Multi-Mode Microplate Reader — Biolog Assay at A590* &nbsp;·&nbsp; *Manufacturer reference:* [Synergy Multi-Mode Readers (Agilent/BioTek)](https://www.agilent.com/en/product/microplate-readers-imagers/multimode-microplate-readers/synergy-multi-mode-readers)

<div class="guide-box">
  <p class="guide-label">🎧 3-minute audio guide <span class="guide-time">3:10</span></p>
  <audio controls preload="none" aria-label="Audio guide for BioTek Synergy HT Plate Reader" src="{{ '/assets/audio-guides/' | relative_url }}audio/biotek_synergy_ht_biolog_a590.mp3"></audio>
  <p class="guide-links">
    <a class="btn btn-primary" href="{{ '/assets/audio-guides/' | relative_url }}placards/BioTek_SynergyHT_Biolog_A590_Placard.pdf">View printable placard (PDF)</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}#synergy-ht">Open benchtop audio page</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}audio/biotek_synergy_ht_biolog_a590.mp3" download>Download MP3</a>
  </p>
</div>

| At a glance | Detail |
|:--|:--|
| Absorbance Optics | Xenon flash + 200–999 nm mono. |
| Biolog Wavelengths | 590 nm (+ optional 750/740 nm ref) |
| Control Software | BioTek Gen5™ (Endpoint Read) |
| Routine Verification | BioTek Absorbance Test Plate |

#### Before you start

- <strong>Power On & Self-Test:</strong> Flip the <strong>front-panel power switch</strong> ON (below Carrier Eject). Wait for the automatic <strong>System Test</strong>—it auto-calibrates stored absorbance wavelengths and ejects the carrier.
- <strong>Launch Gen5™:</strong> Open <strong>Gen5</strong> software on the host PC and confirm reader communication.
- <strong>Prep Biolog Plate:</strong> Gently <strong>remove the plastic plate lid</strong> (condensation/scratches scatter light) and wipe the plate underside dry with a lint-free wipe.

#### Step-by-step operation

1. <strong>Load Plate (Align A1):</strong> Seat the 96-well Biolog plate (e.g., EcoPlate or GEN III) firmly on the extended carrier with <strong>well A1 aligned</strong> to the marked corner.
1. <strong>Configure Absorbance:</strong> In Gen5, open your Biolog protocol (or <em>Procedure → Read → Absorbance → Endpoint</em>). No filter swap needed—Synergy HT uses its xenon monochromator automatically.
1. <strong>Set 590 nm (+ Ref):</strong> Enter <strong>590 nm</strong> to quantify purple tetrazolium dye reduction. For turbid samples (e.g., soil EcoPlates), add a <strong>750 nm</strong> reference (740 nm for GEN III).
1. <strong>Optional Gentle Shake:</strong> Add a brief 5-sec gentle shake before reading if cells settled (keep gentle on unlidded plates to prevent splashes).
1. <strong>Read & Correct:</strong> Click <em>Read</em> (~15–20 s scan). Calculate <strong>A590 − A750</strong> (if dual-wavelength) and subtract your A1 water blank well; export to Excel/CSV.
1. <strong>Unload & Retract:</strong> Press front <em>Carrier Eject</em> button, remove plate, and retract empty carrier before powering off.

#### Cleaning and shutdown

- <strong>Always turn off and unplug</strong> the Synergy HT before any cleaning or decontamination.
- Routine cleaning: wipe exterior and microplate carrier with a soft lint-free cloth dampened with <strong>water or mild detergent</strong>.
- Decontamination: use <strong>70% isopropyl alcohol</strong> OR diluted <strong>sodium hypochlorite (bleach)</strong>—rinse and wipe thoroughly with clean water afterward.

#### Routine maintenance

- Keep the plate carrier and read bay dust- and spill-free; retract carrier when idle.
- If splashes cloud top or bottom <strong>optical probes</strong>, clean carefully per manual using lens tissue lightly dampened with water or 70% IPA.
- Periodically verify absorbance accuracy with the <strong>BioTek Absorbance Test Plate</strong> (and flush/clean injectors after every run if installed).

<div class="warn-box" markdown="1">

#### ⚠️ Critical warnings

- <strong>CAUTION — BLEACH LIMIT:</strong> Never leave sodium hypochlorite in contact with surfaces for <strong>>30 minutes</strong>; rinse thoroughly with water to prevent corrosion.
- <strong>DO NOT</strong> spray liquid directly into the carrier bay or leave plates on the carrier when shutting down.

</div>

<p class="source-note">Source: BioTek Synergy™ HT Operator's Manual, Gen5™ User's Guide & Biolog MicroPlate Guidelines. This section matches the laminated benchtop placard.</p>

---

### LogPhase 600 Plate Reader

*Microbiology Reader — Automated Kinetic OD₆₀₀ Growth Curves* &nbsp;·&nbsp; *Manufacturer reference:* [BioTek LogPhase 600 Microbiology Reader (Agilent)](https://www.agilent.com/en/product/microplate-instrumentation/microplate-readers/multiplate-absorbance-reader/biotek-logphase-600-microbiology-reader-1623185)

<div class="guide-box">
  <p class="guide-label">🎧 3-minute audio guide <span class="guide-time">3:00</span></p>
  <audio controls preload="none" aria-label="Audio guide for Agilent BioTek LogPhase 600" src="{{ '/assets/audio-guides/' | relative_url }}audio/logphase_600_growth_curves.mp3"></audio>
  <p class="guide-links">
    <a class="btn btn-primary" href="{{ '/assets/audio-guides/' | relative_url }}placards/LogPhase600_GrowthCurves_Placard.pdf">View printable placard (PDF)</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}#logphase600">Open benchtop audio page</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}audio/logphase_600_growth_curves.mp3" download>Download MP3</a>
  </p>
</div>

| At a glance | Detail |
|:--|:--|
| Wavelength / Capacity | Fixed 600 nm • Up to 4 × 96-well |
| Max Well Volume | ≤150 µL (strict limit) |
| Temp / Shaking | 30–45 °C • Orbital (500–800 rpm) |
| Routine Verification | Absorbance Test Plate (periodic) |

#### Before you start

- <strong>Power On & Connect:</strong> Flip the instrument power switch ON, confirm the USB cable connects to the host PC, and launch the <strong>LogPhase 600 App</strong>.
- <strong>Plate Selection:</strong> Use standard, clear, flat-bottom 96-well microplates and include <strong>media-only blank wells</strong> on every plate.
- <strong>Sealing Membranes:</strong> Apply an optically clear <strong>gas-permeable seal</strong> for aerobic/long-term runs, or optically clear impermeable seal for short/anaerobic runs.

#### Step-by-step operation

1. <strong>Dispense ≤150 µL/Well:</strong> Never exceed 150 µL per well—orbital shaking swirls liquid upward as microbial growth lowers surface tension.
1. <strong>Load Plates (1–4):</strong> Open the top access lid, seat up to four plates firmly into carrier positions 1–4 with <strong>well A1 aligned</strong> as marked, and close lid.
1. <strong>Set Temperature:</strong> In the LogPhase 600 App, select active plate slots and set temperature between <strong>30–45 °C</strong> (e.g., 37 °C bacteria, 30 °C yeast).
1. <strong>Enable Condensation Control:</strong> Turn ON Condensation Control to apply a slight top-to-bottom thermal gradient that prevents lid/seal fogging.
1. <strong>Set Shaking & Timing:</strong> Configure orbital shaking (typically <strong>500–800 rpm</strong>), read interval (e.g., every 10–20 min), and duration (e.g., 16–48 h).
1. <strong>Run & Export:</strong> Click <em>Start</em> to track all 4 plates live; export growth curves, lag times, and max growth rates when done.

#### Cleaning and shutdown

- Remove all microplates promptly after runs and autoclave/dispose per lab biosafety rules.
- <strong>Power off and unplug before cleaning.</strong>
- Wipe exterior and plate carrier surfaces with a soft lint-free cloth lightly dampened with <strong>mild detergent or 70% ethanol / isopropanol</strong>.
- Clean any media spills immediately so dried residue never prevents plates from seating flat.

#### Routine maintenance

- Inspect plate carrier holders regularly for sticky residue so plates stay locked level during high-speed shaking.
- Keep rear/side cooling vents clear of clutter for stable temperature uniformity.
- Periodically verify optical accuracy with an <strong>Agilent BioTek Absorbance Test Plate</strong> and keep the LogPhase 600 App updated.

<div class="warn-box" markdown="1">

#### ⚠️ Critical warnings

- <strong>DO NOT</strong> exceed <strong>150 µL per well</strong>—splashing onto seals causes aberrant OD₆₀₀ spikes.
- <strong>DO NOT</strong> spray disinfectants directly into the chamber or onto optical apertures; keep all optics dry.

</div>

<p class="source-note">Source: Agilent BioTek LogPhase 600 Technical Overview (5994-3452EN) & Microbiology App Guidelines. This section matches the laminated benchtop placard.</p>

---

## Sample Preparation

### Eppendorf SpinPro 6 R Centrifuge

*Refrigerated Multipurpose Centrifuge — Spinning 15–30 mL Cultures* &nbsp;·&nbsp; *Manufacturer reference:* [SpinPro® 6 R Multipurpose Centrifuge (Eppendorf)](https://www.eppendorf.com/us-en/Products/Centrifugation/Multipurpose-Centrifuges/SpinPro6R-p-PF-14012022)

<div class="guide-box">
  <p class="guide-label">🎧 3-minute audio guide <span class="guide-time">3:02</span></p>
  <audio controls preload="none" aria-label="Audio guide for Eppendorf SpinPro 6 R" src="{{ '/assets/audio-guides/' | relative_url }}audio/eppendorf_spinpro_6r_cultures.mp3"></audio>
  <p class="guide-links">
    <a class="btn btn-primary" href="{{ '/assets/audio-guides/' | relative_url }}placards/Eppendorf_SpinPro6R_Cultures_Placard.pdf">View printable placard (PDF)</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}#spinpro-6r">Open benchtop audio page</a>
    <a class="btn" href="{{ '/assets/audio-guides/' | relative_url }}audio/eppendorf_spinpro_6r_cultures.mp3" download>Download MP3</a>
  </p>
</div>

| At a glance | Detail |
|:--|:--|
| Culture Tubes | 50 mL conicals (≤1.2 g/mL density) |
| Max RCF (Rotors) | 4,300 × g (S-2xUniv) • 20,020 × g (FA) |
| Typical Harvest | 3,200–4,000 × g • 5–10 min • 4 °C |
| Cooling / Temp | CO₂ cooling • −11 °C to +40 °C |

#### Before you start

- <strong>Power On & Login:</strong> Flip main power switch to boot the 7-inch VisioNize® touchscreen (tap RFID badge if enabled). Use the <strong>electric lid drive</strong> button—never force the lid manually.
- <strong>RFID Rotor Check:</strong> Verify automatic RFID rotor recognition on screen (e.g., <em>S-2xUniversal ID</em> or <em>FA-10x50 ID</em>) and inspect rotor, buckets, and tubes for damage.
- <strong>Pre-Cool (FastTemp):</strong> Close lid, set <strong>4 °C</strong>, and tap <strong>FastTemp</strong> to pre-cool the chamber before loading cultures.

#### Step-by-step operation

1. <strong>Use 50 mL Conicals:</strong> Transfer 15–30 mL cultures into 50 mL conical tubes rated for your target RCF (safe headspace prevents leaks). Tighten caps securely.
1. <strong>Balance by Weight:</strong> Weigh opposing tubes on a <strong>scale</strong>—never by eye. Load symmetrically opposite each other (install all buckets with matching adapters on swing rotors).
1. <strong>Seal Aerosol-Tight:</strong> Lock on the ergonomic one-hand quarter-turn <strong>Eppendorf QuickLock® Pro lid</strong> for live biological cultures.
1. <strong>Program in RCF (× g):</strong> Close electric lid. Set <strong>RCF</strong> (not RPM)—typically <strong>3,200–4,000 × g, 5–10 min, 4 °C</strong> for bacteria/yeast—and choose a gentle brake for fragile pellets.
1. <strong>Start & Monitor:</strong> Press <em>Start</em> and remain until full speed is reached. <strong>Stop immediately</strong> if you hear unusual noises.
1. <strong>Safe Unload:</strong> Open electric lid, remove tubes (open QuickLock Pro lids in a biosafety cabinet if BSL-2), and check buckets for drips.

#### Cleaning and shutdown

- <strong>Wipe condensation water</strong> out of the rotor chamber with a soft absorbent cloth after cold runs; leave lid open briefly to dry.
- <strong>Switch off & unplug from mains</strong> before cleaning or disinfection.
- Clean chamber, rotors, and adapters with water and <strong>neutral-pH mild detergent (pH 6–8)</strong>; rinse with distilled water and dry completely. Disinfect with 70% ethanol or approved neutral agents.

#### Routine maintenance

- Check touchscreen <strong>rotor-lifetime management</strong> cycle alerts regularly and inspect rotors/buckets for scratches or corrosion.
- Lightly lubricate <strong>swing-bucket pivot grooves & rotor O-rings</strong> with Eppendorf pivot grease so buckets swing freely.
- If swapping rotors: always <strong>remove buckets before removing the rotor</strong>, and insert the rotor without buckets. Keep vents unobstructed.

<div class="warn-box" markdown="1">

#### ⚠️ Critical warnings

- <strong>NEVER grease the motor shaft</strong> (explicit Eppendorf SpinPro 6 R warning).
- <strong>NEVER use bleach, chlorine, or alkaline cleaners</strong> on aluminum rotors—causes pitting corrosion and rotor failure.

</div>

<p class="source-note">Source: Eppendorf SpinPro® 6 R Operating Manual (Dec 2025) & S-2xUniversal ID / FA-Series Rotor Manuals. This section matches the laminated benchtop placard.</p>

---

### USA Scientific Digital Disruptor Genie

*Manufacturer reference:* [Digital Disruptor Genie (USA Scientific)](https://www.usascientific.com/digital-disruptor-genie/p/7403-3380)

#### Safe use
1. Use only properly closed 1.5 or 2.0 mL microtubes in the correct holder setup.
2. Keep tube caps and holder locked before starting to avoid leaks or ejection during high-speed mixing.
3. Wear eye and hand protection when disrupting samples with beads or hazardous material.

#### Quick steps
1. Install the universal microtube holder and confirm it is seated securely.
2. Load tubes in balanced positions and include blanks/balance tubes as needed.
3. Set digital speed and timer according to your lab SOP.
4. Start the run and monitor tube integrity and instrument stability.
5. Allow samples to cool between cycles if your protocol requires temperature control.
6. Remove tubes carefully and clean any spills immediately.

#### Care checklist
- Wipe holder and cup surfaces after each use.
- Do not run with unbalanced tube placement.
- Report unusual vibration, noise, or speed instability before next use.

---

## Media Preparation

### KREO Universal Plate Pourer

*Manufacturer reference:* [KREO Technologies](https://kreotechnologies.com)

#### Safe use
1. Use sterile media pathways and confirm tubing/nozzle are properly installed before pouring.
2. Keep the enclosure closed during operation to reduce contamination risk.
3. Verify plate stacks are clean, undamaged, and correctly loaded before starting.

#### Quick steps
1. Power on the unit and select the plate format/program.
2. Prime the media line and confirm target dispense volume.
3. Load plate stacks and start the automated pour cycle.
4. Check early plates for fill consistency and adjust settings if needed.
5. Unload poured plates carefully and transfer to the designated cooling/solidification area.

#### Care checklist
- Flush or clean fluid-contact parts after each media session per lab SOP.
- Wipe internal and external surfaces with approved disinfectant.
- Document run settings and any errors in the equipment log.

---

## General Good Habits for All Equipment

- Label every sample clearly before approaching an instrument.
- Keep food, drinks, and personal items away from equipment benches.
- Record instrument use and issues in the lab log.
- If you are unsure, stop and ask your TA or instructor before continuing.

**Questions about an instrument?** Contact Dr. Carlos C. Goller: [ccgoller@ncsu.edu](mailto:ccgoller@ncsu.edu), 919-513-3311.

---

*Return to [Hub Home](/cgs/)*
