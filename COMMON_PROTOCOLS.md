---
layout: default
title: Common Protocols
nav_order: 4
permalink: /protocols
---
# Common Protocols

> Standard operating procedures (SOPs) used in the Gordy–Goller teaching labs.  
> Always confirm with your instructor/mentor if a protocol has been modified for your specific experiment.

{% include download_links.html markdown_url="/downloads/common-protocols.md" pdf_url="/downloads/common-protocols.pdf" %}

<!--
  =====================================================================
  HOW TO ADD OR UPDATE A PROTOCOL
  =====================================================================
  1. Click "Edit on GitHub" (or open COMMON_PROTOCOLS.md in the repo).
  2. Copy the template below and paste it under the matching category.
     The Protocol Navigator, category filters, and search index update
     automatically from numbered ## headings!

  ## 11. Protocol Title
  {: data-category="Microbiology & Media" }

  **Purpose:** ...
  **Materials:** ...
  **Procedure:**
  1. ...
  =====================================================================
-->

---

## Table of Contents

<nav id="protocol-navigator" class="protocol-navigator" aria-label="Protocol navigator">
  <div class="protocol-nav-header">
    <p><strong>Find a protocol quickly:</strong> filter by category or search titles, reagents, and steps.</p>
    <a class="protocol-edit-link" href="https://github.com/ccgoller/cgs/edit/main/COMMON_PROTOCOLS.md" target="_blank" rel="noopener">Edit protocols on GitHub<span class="sr-only"> (opens in a new tab)</span></a>
  </div>
  <form aria-label="Protocol filter">
    <label for="protocol-search">Search protocols</label>
    <input id="protocol-search" type="search" placeholder="e.g., PCR, agar, transformation, staining, ampicillin" autocomplete="off" aria-describedby="protocol-search-status">
    <button id="protocol-search-submit" type="submit">Search</button>
    <button id="protocol-search-clear" type="button">Clear</button>
  </form>
  <div id="protocol-category-filters" class="protocol-category-filters" role="group" aria-label="Filter protocols by category"></div>
  <div class="protocol-view-controls">
    <p id="protocol-search-status" role="status" aria-live="polite">Loading protocol links…</p>
    <div class="protocol-expand-actions">
      <button id="protocol-expand-all" type="button">Expand all</button>
      <button id="protocol-collapse-all" type="button">Collapse all</button>
    </div>
  </div>
  <ul id="protocol-search-results">
    <li><a href="#1-aseptic-technique">1. Aseptic Technique</a></li>
    <li><a href="#2-preparing-liquid-media">2. Preparing Liquid Media</a></li>
    <li><a href="#3-preparing-agar-plates">3. Preparing Agar Plates</a></li>
    <li><a href="#4-bacterial-transformation-heat-shock">4. Bacterial Transformation (Heat Shock)</a></li>
    <li><a href="#5-pcr-amplification">5. PCR Amplification</a></li>
    <li><a href="#5a-16s-or-its-colony-pcr">5a. 16S or ITS Colony PCR</a></li>
    <li><a href="#6-agarose-gel-electrophoresis-using-e-gel-system">6. Agarose Gel Electrophoresis using E-Gel System</a></li>
    <li><a href="#7-restriction-enzyme-digest">7. Restriction Enzyme Digest</a></li>
    <li><a href="#8-gram-staining">8. Gram Staining</a></li>
    <li><a href="#9-serial-dilution-and-plate-counting">9. Serial Dilution and Plate Counting</a></li>
    <li><a href="#10-micropipette-calibration-and-usage">10. Micropipette Calibration and Usage</a></li>
  </ul>
  <noscript><p>JavaScript is off. Use your browser's Find feature (Ctrl/Cmd+F) to search this page.</p></noscript>
</nav>

---

## 1. Aseptic Technique
{: data-category="Core Lab Skills" }

**Purpose:** Prevent contamination of cultures and reagents.

**Materials:** 70% ethanol, sterile loops/pipettes.

**Procedure:**
1. Wipe bench with 70% ethanol; allow to dry.
2. Activate biosafety cabinet (if available).
3. Keep all media containers open for the minimum time necessary.
4. Never set down lids — hold them or place upside down on a clean surface.
5. Dispose of used loops and pipettes in appropriate waste immediately.

---

## 2. Preparing Liquid Media
{: data-category="Microbiology & Media" }

**Example:** LB broth (1 L)

| Reagent | Amount |
|---|---|
| Tryptone | 10 g |
| Yeast extract | 5 g |
| NaCl | 10 g |
| dH₂O | to 1 L |

> **Important:** We often use pre-mixed powders that have agar for plates or without it for broth. Please get help from one of your peers before autoclaving.

1. Combine ingredients in a 2 L flask. Please note that we often use premixed media: all components in a single powder.
2. Stir to dissolve.
3. Autoclave at 121 °C, 15 psi, 20 min (liquid cycle).
4. Allow to cool to ~55 °C before adding heat-sensitive supplements.
5. Store at 4 °C for up to 4 weeks.

---

## 3. Preparing Agar Plates
{: data-category="Microbiology & Media" }

**Paired Instrument:** [KREO Universal Plate Pourer tutorial]({{ '/equipment-tutorials#kreo-universal-plate-pourer' | relative_url }}) · [3-min audio guide]({{ '/assets/audio-guides/#kreo-pourer' | relative_url }})

1. Prepare LB broth as above; add **15 g agar** per liter before autoclaving.
2. After autoclaving, cool in a 55 °C water bath until the flask is comfortable to hold.
3. Add any antibiotics or supplements at this stage (see supplement table below).
4. Pour ~25 mL per 100-mm plate in a laminar-flow hood. If available and using the correct flask, use the [KREO plate pourer]({{ '/assets/audio-guides/#kreo-pourer' | relative_url }}).
5. Allow to solidify at room temperature (~20 min), then invert and store at 4 °C.

**Common Antibiotics (stock → working concentration):**

| Antibiotic | Stock | Working | Solvent |
|---|---|---|---|
| Ampicillin | 100 mg/mL | 100 µg/mL | dH₂O (sterile) |
| Kanamycin | 50 mg/mL | 50 µg/mL | dH₂O (sterile) |
| Chloramphenicol | 25 mg/mL | 25 µg/mL | 100% ethanol |

---

## 4. Bacterial Transformation (Heat Shock)
{: data-category="Molecular Biology" }

**Materials:** Chemically competent *Escherichia coli*, plasmid DNA, SOC medium, LB+antibiotic plates.

1. Thaw competent cells on ice (10 min).
2. Add 1–5 ng plasmid DNA to 50 µL cells; flick gently to mix — **do not pipette**.
3. Incubate on ice for 30 min.
4. Heat shock at **42 °C for exactly 45 s** in a water bath.
5. Return to ice for 2 min.
6. Add 950 µL of room-temperature SOC medium.
7. Incubate at 37 °C, 200 rpm, for 1 h (recovery).
8. Plate 100–200 µL on selective plates; spread with sterile beads or a spreader.
9. Incubate plates inverted at 37 °C overnight.

---

## 5. PCR Amplification
{: data-category="Molecular Biology" }

**Paired Instruments:** Quantify DNA first with [Implen NP80]({{ '/assets/audio-guides/#implen-np80' | relative_url }}) or [Qubit 4]({{ '/assets/audio-guides/#qubit4' | relative_url }}); for rapid qPCR see [Quantabio Q]({{ '/assets/audio-guides/#quantabio-q' | relative_url }}).

**Typical 25 µL reaction:**

| Component | Volume |
|---|---|
| 2× Master Mix | 12.5 µL |
| Forward primer (10 µM) | 1.0 µL |
| Reverse primer (10 µM) | 1.0 µL |
| Template DNA | 1.0 µL |
| Nuclease-free H₂O | 9.5 µL |

**Typical 50 µL reaction:**

| Component | Volume |
|---|---|
| 2× Master Mix | 25 µL |
| Forward primer (10 µM) | 2.0 µL |
| Reverse primer (10 µM) | 2.0 µL |
| Template DNA | 2.0 µL |
| Nuclease-free H₂O | 19 µL |

**Cycling conditions (adjust annealing Tm as directed):**

| Step | Temp | Time | Cycles |
|---|---|---|---|
| Initial denaturation | 95 °C | 3 min | 1× |
| Denaturation | 95 °C | 30 s | 30× |
| Annealing | *Tm − 5 °C* | 30 s | 30× |
| Extension | 72 °C | 1 min/kb | 30× |
| Final extension | 72 °C | 5 min | 1× |
| Hold | 4 °C | N/A | — |

---

## 5a. 16S or ITS Colony PCR
{: data-category="Molecular Biology" }

**Purpose:** Amplify 16S (bacteria) or ITS (yeast/fungi) regions for identification of microbes.

**Materials:** Plates with isolated colonies, unused plates containing the same medium as the plates with isolated colonies, sterile pipet tips, PCR tubes, 2× Phusion polymerase master mix, nuclease-free water, 10 µM primers (27F and 1492R for 16S; ITS1F and ITS4 for ITS).

**Procedure:**
1. Prepare 50 µL reaction master mix as described above in Protocol 5. Increase nuclease-free water by 2 µL, and omit template DNA.
2. Select an isolated colony on the plate. Circle the colony on the bottom of the plate. If selecting more than one colony, circle and number each colony.
3. Gently touch the selected colony with a sterile pipet tip. Do not "scoop" the entire colony off the plate.
4. Gently touch the pipet tip to the unused plate.
5. Place the pipet tip into the PCR tube containing the 50 µL master mix and gently swirl.
6. Dispose of the pipet tip.
7. Using another sterile pipet tip or sterile loop, streak the microbes transferred to the new plate following standard T-streaking technique.
8. Incubate the new plate at 30–37 °C.

**Cycling conditions (adjust annealing Tm as directed):**

| Step | Temp | Time | Cycles |
|---|---|---|---|
| Initial denaturation | 95 °C | 3 min | 1× |
| Denaturation | 95 °C | 30 s | 30× |
| Annealing | *Tm − 5 °C* | 30 s | 30× |
| Extension | 72 °C | 1 min/kb | 30× |
| Final extension | 72 °C | 5 min | 1× |
| Hold | 4 °C | N/A | — |

---

## 6. Agarose Gel Electrophoresis using E-Gel System
{: data-category="Molecular Biology" }

Review the [E-Gel walkthrough video on YouTube](https://youtu.be/6_TtIGAm45w).

1. Prepare the E-Gel system by obtaining an E-Gel base and an appropriate E-Gel.
2. Place the E-Gel in the base until it clicks into position.
3. Load 5–20 µL DNA ladder (with loading dye as required) for a total of 20 µL per ladder well.
4. Load 5–20 µL sample buffer + 5 µL sample (mixed with 6× loading dye) per sample well.
5. Run at **100 V for 30–45 min** in 1× TAE (or run the preset E-Gel program as directed by your instructor).
6. Image on the transilluminator — **wear a UV-blocking face shield** if using UV imaging.

---

## 7. Restriction Enzyme Digest
{: data-category="Molecular Biology" }

**Typical 20 µL reaction:**

| Component | Volume |
|---|---|
| CutSmart Buffer (10×) | 2 µL |
| DNA (~1 µg) | variable |
| Enzyme 1 (20 U/µL) | 1 µL |
| Enzyme 2 (if double digest) | 1 µL |
| Nuclease-free H₂O | to 20 µL |

1. Assemble on ice; add enzyme last.
2. Incubate at **37 °C for 1 h** (or as recommended by manufacturer).
3. Heat-inactivate at **65 °C for 20 min** (check enzyme datasheet — not all enzymes are inactivatable).
4. Analyze by gel electrophoresis.

---

## 8. Gram Staining
{: data-category="Microbiology & Media" }

1. Prepare a thin bacterial smear on a clean slide; air dry, then heat-fix.
2. Flood with **crystal violet** — 1 min; rinse gently with water.
3. Flood with **Gram's iodine** — 1 min; rinse gently with water.
4. **Decolorize** with 95% ethanol — 10–15 s; rinse immediately with water. *(This step is critical — do not over-decolorize.)*
5. Flood with **safranin** — 1 min; rinse gently with water.
6. Blot dry (do not wipe); observe under 100× oil-immersion lens.

**Expected results:**

| Result | Interpretation |
|---|---|
| Purple/violet cells | Gram-positive |
| Pink/red cells | Gram-negative |

---

## 9. Serial Dilution and Plate Counting
{: data-category="Microbiology & Media" }

1. Label tubes 10⁻¹ through 10⁻⁶ (or as needed).
2. Add 900 µL sterile diluent (PBS or saline) to each tube.
3. Transfer 100 µL of original culture → 10⁻¹ tube; vortex.
4. Transfer 100 µL from 10⁻¹ → 10⁻² tube; repeat to desired dilution. **Change pipette tips between every transfer.**
5. Plate 100 µL of appropriate dilutions (aim for 30–300 CFU/plate).
6. Incubate inverted at appropriate temperature overnight.
7. Count colonies; calculate CFU/mL: `CFU/mL = colonies ÷ (dilution factor × volume plated in mL)`.

---

## 10. Micropipette Calibration and Usage
{: data-category="Core Lab Skills" }

**Calibration (gravimetric method):**
1. Set pipette to target volume; weigh a tared tube on analytical balance.
2. Dispense 10 replicate aliquots of dH₂O into tube; record weight.
3. Accuracy: measured volume should be within ±1% of target (at 20 °C, 1 µL water ≈ 1 mg).

**Usage tips:**
- Always use the correct pipette for your volume range:
  - P2: 0.2–2 µL | P10: 1–10 µL | P20: 2–20 µL | P200: 20–200 µL | P1000: 100–1000 µL
- Pre-wet tips with the sample before final aspiration when working with viscous solutions.
- Hold pipette vertically during aspiration; avoid air bubbles.

---

*Return to [Hub Home]({{ '/' | relative_url }})*
