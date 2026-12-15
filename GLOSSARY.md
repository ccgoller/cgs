---
layout: default
title: Onboarding Glossary
nav_order: 7
permalink: /glossary
---

# Onboarding Glossary

Searchable lab onboarding reference for undergraduate researchers covering CGS Lab safety practices, Electronic Lab Notebook (ELN) workflows, microbiology and molecular genetics concepts, and benchtop instruments. Switch on **Study mode** to quiz yourself before your first wet-lab session.

<div id="glossary-progress-bar" class="glossary-progress">
  <div class="glossary-progress-top">
    <span id="glossary-count" class="glossary-count">0 of 36 reviewed</span>
    <div class="glossary-toolbar-actions">
      <button type="button" id="glossary-study-toggle" class="glossary-tool-btn" aria-pressed="false">Study mode</button>
      <button type="button" id="glossary-reveal-all" class="glossary-tool-btn" hidden>Reveal all</button>
      <button type="button" id="glossary-hide-all" class="glossary-tool-btn" hidden>Hide all</button>
      <button type="button" id="glossary-unreviewed-toggle" class="glossary-tool-btn" aria-pressed="false">Unreviewed only</button>
      <button type="button" id="glossary-reset-progress" class="glossary-tool-btn">Reset progress</button>
    </div>
  </div>
  <div id="glossary-progressbar" class="checklist-bar-track" role="progressbar" aria-label="Reviewed glossary terms progress" aria-valuemin="0" aria-valuemax="36" aria-valuenow="0" aria-valuetext="0 of 36 terms reviewed">
    <div id="glossary-bar-fill" class="checklist-bar-fill"></div>
  </div>
</div>

<section class="glossary-panel" aria-label="Glossary search and filters">
  <div id="glossary-filter-form" role="search">
    <label for="glossary-search">Filter glossary by term, acronym, protocol, or instrument</label>
    <input id="glossary-search" type="search" placeholder="e.g., A260/280, Qubit, bleach, ELN, OD600..." autocomplete="off">
    <button type="button" id="glossary-clear">Clear filters</button>
  </div>
  <div class="glossary-cat-filters" role="group" aria-label="Filter by category">
    <button type="button" class="glossary-cat-btn" data-category="all" aria-pressed="true">All (36)</button>
    <button type="button" class="glossary-cat-btn" data-category="Safety &amp; Lab Ops" aria-pressed="false">Safety &amp; Lab Ops</button>
    <button type="button" class="glossary-cat-btn" data-category="ELN &amp; Data" aria-pressed="false">ELN &amp; Data</button>
    <button type="button" class="glossary-cat-btn" data-category="Microbiology &amp; Media" aria-pressed="false">Microbiology &amp; Media</button>
    <button type="button" class="glossary-cat-btn" data-category="Molecular Genetics" aria-pressed="false">Molecular Genetics</button>
    <button type="button" class="glossary-cat-btn" data-category="Instruments &amp; Pipetting" aria-pressed="false">Instruments &amp; Pipetting</button>
  </div>
  <div class="glossary-alpha-bar" id="glossary-alpha-bar" role="group" aria-label="Filter by starting letter or digit">
    <button type="button" class="glossary-alpha-btn" data-letter="all" aria-pressed="true" aria-label="Show all starting letters">All</button>
    <button type="button" class="glossary-alpha-btn" data-letter="0-9" aria-pressed="false" aria-label="Filter terms starting with a digit 0 to 9">0–9</button>
    <button type="button" class="glossary-alpha-btn" data-letter="A" aria-pressed="false" aria-label="Filter terms starting with A">A</button>
    <button type="button" class="glossary-alpha-btn" data-letter="B" aria-pressed="false" aria-label="Filter terms starting with B">B</button>
    <button type="button" class="glossary-alpha-btn" data-letter="C" aria-pressed="false" aria-label="Filter terms starting with C">C</button>
    <button type="button" class="glossary-alpha-btn" data-letter="D" aria-pressed="false" aria-label="Filter terms starting with D">D</button>
    <button type="button" class="glossary-alpha-btn" data-letter="E" aria-pressed="false" aria-label="Filter terms starting with E">E</button>
    <button type="button" class="glossary-alpha-btn" data-letter="F" aria-pressed="false" aria-label="Filter terms starting with F">F</button>
    <button type="button" class="glossary-alpha-btn" data-letter="G" aria-pressed="false" aria-label="Filter terms starting with G">G</button>
    <button type="button" class="glossary-alpha-btn" data-letter="H" aria-pressed="false" aria-label="Filter terms starting with H">H</button>
    <button type="button" class="glossary-alpha-btn" data-letter="I" aria-pressed="false" aria-label="Filter terms starting with I">I</button>
    <button type="button" class="glossary-alpha-btn" data-letter="J" aria-pressed="false" aria-label="Filter terms starting with J">J</button>
    <button type="button" class="glossary-alpha-btn" data-letter="K" aria-pressed="false" aria-label="Filter terms starting with K">K</button>
    <button type="button" class="glossary-alpha-btn" data-letter="L" aria-pressed="false" aria-label="Filter terms starting with L">L</button>
    <button type="button" class="glossary-alpha-btn" data-letter="M" aria-pressed="false" aria-label="Filter terms starting with M">M</button>
    <button type="button" class="glossary-alpha-btn" data-letter="N" aria-pressed="false" aria-label="Filter terms starting with N">N</button>
    <button type="button" class="glossary-alpha-btn" data-letter="O" aria-pressed="false" aria-label="Filter terms starting with O">O</button>
    <button type="button" class="glossary-alpha-btn" data-letter="P" aria-pressed="false" aria-label="Filter terms starting with P">P</button>
    <button type="button" class="glossary-alpha-btn" data-letter="Q" aria-pressed="false" aria-label="Filter terms starting with Q">Q</button>
    <button type="button" class="glossary-alpha-btn" data-letter="R" aria-pressed="false" aria-label="Filter terms starting with R">R</button>
    <button type="button" class="glossary-alpha-btn" data-letter="S" aria-pressed="false" aria-label="Filter terms starting with S">S</button>
    <button type="button" class="glossary-alpha-btn" data-letter="T" aria-pressed="false" aria-label="Filter terms starting with T">T</button>
    <button type="button" class="glossary-alpha-btn" data-letter="U" aria-pressed="false" aria-label="Filter terms starting with U">U</button>
    <button type="button" class="glossary-alpha-btn" data-letter="V" aria-pressed="false" aria-label="Filter terms starting with V">V</button>
    <button type="button" class="glossary-alpha-btn" data-letter="W" aria-pressed="false" aria-label="Filter terms starting with W">W</button>
    <button type="button" class="glossary-alpha-btn" data-letter="X" aria-pressed="false" aria-label="Filter terms starting with X">X</button>
    <button type="button" class="glossary-alpha-btn" data-letter="Y" aria-pressed="false" aria-label="Filter terms starting with Y">Y</button>
    <button type="button" class="glossary-alpha-btn" data-letter="Z" aria-pressed="false" aria-label="Filter terms starting with Z">Z</button>
  </div>
  <p id="glossary-status" class="glossary-status" role="status" aria-live="polite">Showing all 36 terms.</p>
</section>

## Terms

<div id="glossary-list" class="glossary-grid">
<article class="glossary-card" id="term-10-bleach-and-70-ethanol" data-category="Safety &amp; Lab Ops" data-letter="0-9" style="--g-accent: #CC0000;" aria-labelledby="term-10-bleach-and-70-ethanol-title">
<div class="glossary-card-head">
<h3 id="term-10-bleach-and-70-ethanol-title">10% Bleach &amp; 70% Ethanol (Decontamination)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Safety &amp; Lab Ops</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-10-bleach-and-70-ethanol"><span>Reviewed<span class="sr-only">: 10% Bleach &amp; 70% Ethanol (Decontamination)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-10-bleach-and-70-ethanol-body">
<p>Standard lab surface disinfectants used during bench decontamination and incubator cleanup (<strong>10% bleach</strong>, followed by <strong>70% ethanol</strong>, then distilled water). Instrument-specific precautions apply: never use bleach or chlorine cleaners on aluminum rotors in the <strong>Eppendorf SpinPro 6 R</strong> centrifuge (causes pitting corrosion), and never leave sodium hypochlorite in contact with the <strong>BioTek Synergy HT</strong> for more than 30 minutes without rinsing.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/maintenance#2-incubator-cleanup' | relative_url }}">Incubator Cleanup</a> &middot; <a href="{{ '/assets/audio-guides/#spinpro-6r' | relative_url }}">SpinPro 6 R Guide</a> &middot; <a href="{{ '/assets/audio-guides/#synergy-ht' | relative_url }}">Synergy HT Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-16s-its-colony-pcr" data-category="Molecular Genetics" data-letter="0-9" style="--g-accent: #990000;" aria-labelledby="term-16s-its-colony-pcr-title">
<div class="glossary-card-head">
<h3 id="term-16s-its-colony-pcr-title">16S / ITS Colony PCR</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Molecular Genetics</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-16s-its-colony-pcr"><span>Reviewed<span class="sr-only">: 16S / ITS Colony PCR</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-16s-its-colony-pcr-body">
<p>Polymerase chain reaction started directly from an isolated microbial colony without a separate genomic DNA extraction step. The <strong>16S</strong> ribosomal RNA gene region is amplified for bacterial isolates, while the <strong>ITS</strong> (Internal Transcribed Spacer) region is amplified for fungal isolates.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/protocols#5a-16s-or-its-colony-pcr' | relative_url }}">16S or ITS Colony PCR Protocol</a> &middot; <a href="{{ '/protocols#5-pcr-amplification' | relative_url }}">PCR Amplification</a></p>
</div>
</article>

<article class="glossary-card" id="term-a260-230" data-category="Molecular Genetics" data-letter="A" style="--g-accent: #990000;" aria-labelledby="term-a260-230-title">
<div class="glossary-card-head">
<h3 id="term-a260-230-title">A260/230 Purity Ratio</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Molecular Genetics</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-a260-230"><span>Reviewed<span class="sr-only">: A260/230 Purity Ratio</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-a260-230-body">
<p>Secondary UV-Vis absorbance ratio measured on the <strong>Implen NanoPhotometer NP80</strong> comparing nucleic acid absorbance at 260 nm against contaminants absorbing near 230 nm. Pure double-stranded DNA typically yields <strong>A260/230 &asymp; 2.0&ndash;2.2</strong>; lower values indicate carryover of salts or organic compounds.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/equipment-tutorials#implen-np80-nano-spectrophotometer' | relative_url }}">Implen NP80 Tutorial</a> &middot; <a href="{{ '/assets/audio-guides/#implen-np80' | relative_url }}">NP80 Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-a260-280" data-category="Molecular Genetics" data-letter="A" style="--g-accent: #990000;" aria-labelledby="term-a260-280-title">
<div class="glossary-card-head">
<h3 id="term-a260-280-title">A260/280 Purity Ratio</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Molecular Genetics</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-a260-280"><span>Reviewed<span class="sr-only">: A260/280 Purity Ratio</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-a260-280-body">
<p>Primary UV-Vis absorbance purity ratio read on the <strong>Implen NanoPhotometer NP80</strong> comparing nucleic acid absorbance at 260 nm to aromatic amino acid/phenol absorbance near 280 nm. Pure double-stranded DNA is <strong>A260/280 &asymp; 1.8</strong>; ratios below 1.8 suggest protein or phenol contamination, while ratios above 2.0 suggest RNA presence.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/equipment-tutorials#implen-np80-nano-spectrophotometer' | relative_url }}">Implen NP80 Tutorial</a> &middot; <a href="{{ '/assets/audio-guides/#implen-np80' | relative_url }}">NP80 Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-agar-tempering" data-category="Microbiology &amp; Media" data-letter="A" style="--g-accent: #008473;" aria-labelledby="term-agar-tempering-title">
<div class="glossary-card-head">
<h3 id="term-agar-tempering-title">Agar Plate Tempering (50&ndash;55 &deg;C)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Microbiology &amp; Media</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-agar-tempering"><span>Reviewed<span class="sr-only">: Agar Plate Tempering (50–55 °C)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-agar-tempering-body">
<p>Equilibrating freshly autoclaved molten agar medium in a <strong>50&ndash;55 &deg;C</strong> water bath before adding heat-sensitive antibiotics or pouring plates manually or with the <strong>KREO Universal Plate Pourer</strong>. Swirl gently without bubbles; proper tempering prevents antibiotic inactivation, lid condensation, and premature gelling inside dispenser tubing.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/protocols#3-preparing-agar-plates' | relative_url }}">Preparing Agar Plates</a> &middot; <a href="{{ '/assets/audio-guides/#kreo-pourer' | relative_url }}">KREO Plate Pourer Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-aseptic-technique" data-category="Microbiology &amp; Media" data-letter="A" style="--g-accent: #008473;" aria-labelledby="term-aseptic-technique-title">
<div class="glossary-card-head">
<h3 id="term-aseptic-technique-title">Aseptic Technique</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Microbiology &amp; Media</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-aseptic-technique"><span>Reviewed<span class="sr-only">: Aseptic Technique</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-aseptic-technique-body">
<p>Set of sterile laboratory practices used to manipulate microbial cultures and media without introducing environmental contaminants or contaminating work surfaces—including disinfecting the bench before and after work, keeping vessels covered whenever possible, and handling sterile tips, loops, and media cleanly.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/protocols#1-aseptic-technique' | relative_url }}">Aseptic Technique Protocol</a> &middot; <a href="{{ '/protocols#2-preparing-liquid-media' | relative_url }}">Preparing Liquid Media</a></p>
</div>
</article>

<article class="glossary-card" id="term-autoclave" data-category="Safety &amp; Lab Ops" data-letter="A" style="--g-accent: #CC0000;" aria-labelledby="term-autoclave-title">
<div class="glossary-card-head">
<h3 id="term-autoclave-title">Autoclave Sterilization &amp; Waste Disposal</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Safety &amp; Lab Ops</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-autoclave"><span>Reviewed<span class="sr-only">: Autoclave Sterilization &amp; Waste Disposal</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-autoclave-body">
<p>Pressurized steam sterilization in the <strong>Room 101 prep room</strong> used to sterilize fresh media/tubing kits and decontaminate biological waste. Documented settings run at <strong>121 &deg;C and 15 psi</strong> for <strong>30 minutes (gravity cycle)</strong> or <strong>45 minutes (liquid cycle)</strong> with bottle caps loosened a <strong>half-turn</strong> so bottles do not pressurize.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/maintenance#3-collect-and-label-autoclave-waste' | relative_url }}">Collect &amp; Label Autoclave Waste</a> &middot; <a href="{{ '/protocols#2-preparing-liquid-media' | relative_url }}">Preparing Liquid Media</a></p>
</div>
</article>

<article class="glossary-card" id="term-transformation" data-category="Molecular Genetics" data-letter="B" style="--g-accent: #990000;" aria-labelledby="term-transformation-title">
<div class="glossary-card-head">
<h3 id="term-transformation-title">Bacterial Transformation (Heat Shock)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Molecular Genetics</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-transformation"><span>Reviewed<span class="sr-only">: Bacterial Transformation (Heat Shock)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-transformation-body">
<p>Method for introducing exogenous plasmid DNA into competent bacterial cells using a brief cold-to-heat pulse, followed by nutrient outgrowth recovery and plating onto selective media to isolate transformed colonies.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/protocols#4-bacterial-transformation-heat-shock' | relative_url }}">Bacterial Transformation Protocol</a></p>
</div>
</article>

<article class="glossary-card" id="term-bead-beating" data-category="Instruments &amp; Pipetting" data-letter="B" style="--g-accent: #427E93;" aria-labelledby="term-bead-beating-title">
<div class="glossary-card-head">
<h3 id="term-bead-beating-title">Bead Beating (Microtube Homogenization)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Instruments &amp; Pipetting</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-bead-beating"><span>Reviewed<span class="sr-only">: Bead Beating (Microtube Homogenization)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-bead-beating-body">
<p>High-speed mechanical cell disruption on the <strong>USA Scientific Digital Disruptor Genie</strong> (<strong>1,000&ndash;3,000 RPM</strong>, up to 12 sealed 1.5 or 2.0 mL microtubes) using <strong>0.1 mm</strong> beads for bacteria or <strong>0.5 mm</strong> beads for yeast (&ge;1 part beads to 2 parts liquid). Pre-chill tubes on ice, keep room-temperature runs &le;3 minutes, and lift the instrument only by its metal base.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/equipment-tutorials#usa-scientific-digital-disruptor-genie' | relative_url }}">Disruptor Genie Tutorial</a> &middot; <a href="{{ '/assets/audio-guides/#disruptor-genie' | relative_url }}">Disruptor Genie Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-biohazard-waste" data-category="Safety &amp; Lab Ops" data-letter="B" style="--g-accent: #CC0000;" aria-labelledby="term-biohazard-waste-title">
<div class="glossary-card-head">
<h3 id="term-biohazard-waste-title">Biohazard Bag &amp; Waste Labeling</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Safety &amp; Lab Ops</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-biohazard-waste"><span>Reviewed<span class="sr-only">: Biohazard Bag &amp; Waste Labeling</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-biohazard-waste-body">
<p>Designated containment for used culture plates, inoculated tips/tubes, and sealed post-PCR tube strips prior to autoclave treatment in Room 101. Never open amplified PCR strips near pre-PCR work benches, and label bags clearly before transport.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/maintenance#3-collect-and-label-autoclave-waste' | relative_url }}">Autoclave Waste Procedure</a> &middot; <a href="{{ '/assets/audio-guides/#quantabio-q' | relative_url }}">Quantabio Q Cleanup</a></p>
</div>
</article>

<article class="glossary-card" id="term-biolog-assay" data-category="Microbiology &amp; Media" data-letter="B" style="--g-accent: #008473;" aria-labelledby="term-biolog-assay-title">
<div class="glossary-card-head">
<h3 id="term-biolog-assay-title">Biolog Assay (A590 Dye Reduction)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Microbiology &amp; Media</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-biolog-assay"><span>Reviewed<span class="sr-only">: Biolog Assay (A590 Dye Reduction)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-biolog-assay-body">
<p>Microplate substrate-utilization assay (such as <strong>EcoPlate</strong> or <strong>GEN III</strong>) read in <strong>BioTek Gen5</strong> on the <strong>Synergy HT Plate Reader</strong>. Metabolic respiration reduces tetrazolium dye to purple, quantified at <strong>590 nm</strong> with optional dual-wavelength correction (<strong>750 nm</strong> for EcoPlates; <strong>740 nm</strong> for GEN III) and A1 water-blank subtraction.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/equipment-tutorials#biotek-synergy-ht-plate-reader' | relative_url }}">Synergy HT Tutorial</a> &middot; <a href="{{ '/assets/audio-guides/#synergy-ht' | relative_url }}">Synergy HT Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-ccgoller-eln" data-category="ELN &amp; Data" data-letter="C" style="--g-accent: #4156A1;" aria-labelledby="term-ccgoller-eln-title">
<div class="glossary-card-head">
<h3 id="term-ccgoller-eln-title">ccgoller/eln Onboarding Repository</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">ELN &amp; Data</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-ccgoller-eln"><span>Reviewed<span class="sr-only">: ccgoller/eln Onboarding Repository</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-ccgoller-eln-body">
<p>Companion GitHub onboarding resource providing student guidelines, starter Markdown templates, a worked example experiment entry, instructor setup notes, and an FAQ for running an Electronic Lab Notebook on GitHub alongside Google Drive data storage.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/eln#using-github-for-your-eln' | relative_url }}">ELN Template Setup</a> &middot; <a href="https://github.com/ccgoller/eln/tree/main" target="_blank" rel="noopener noreferrer">ccgoller/eln on GitHub<span class="sr-only"> (opens in a new tab)</span></a></p>
</div>
</article>

<article class="glossary-card" id="term-centrifuge-balancing" data-category="Safety &amp; Lab Ops" data-letter="C" style="--g-accent: #CC0000;" aria-labelledby="term-centrifuge-balancing-title">
<div class="glossary-card-head">
<h3 id="term-centrifuge-balancing-title">Centrifuge Weight Balancing</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Safety &amp; Lab Ops</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-centrifuge-balancing"><span>Reviewed<span class="sr-only">: Centrifuge Weight Balancing</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-centrifuge-balancing-body">
<p>Before running any centrifuge such as the <strong>Eppendorf SpinPro 6 R</strong>, weigh opposing tubes on a <strong>scale&mdash;never by eye</strong>, place them symmetrically opposite in the rotor, install all matching swing-rotor buckets/adapters, keep safe tube headspace (e.g., 15&ndash;30 mL in 50 mL conicals), and lock aerosol-tight QuickLock Pro lids for live cultures.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/equipment-tutorials#eppendorf-spinpro-6-r-centrifuge' | relative_url }}">SpinPro 6 R Tutorial</a> &middot; <a href="{{ '/assets/audio-guides/#spinpro-6r' | relative_url }}">SpinPro 6 R Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-cv-and-goals" data-category="ELN &amp; Data" data-letter="C" style="--g-accent: #4156A1;" aria-labelledby="term-cv-and-goals-title">
<div class="glossary-card-head">
<h3 id="term-cv-and-goals-title">CV &amp; Semester Skills Inventory</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">ELN &amp; Data</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-cv-and-goals"><span>Reviewed<span class="sr-only">: CV &amp; Semester Skills Inventory</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-cv-and-goals-body">
<p>Ongoing professional record tracking your semester research objectives, wet-lab and computational skills gained, poster presentations, scientific conferences, and external fellowships or career milestones.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/professional-development' | relative_url }}">Professional Development</a></p>
</div>
</article>

<article class="glossary-card" id="term-delftia-project" data-category="Microbiology &amp; Media" data-letter="D" style="--g-accent: #008473;" aria-labelledby="term-delftia-project-title">
<div class="glossary-card-head">
<h3 id="term-delftia-project-title">The <em>Delftia</em> Project</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Microbiology &amp; Media</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-delftia-project"><span>Reviewed<span class="sr-only">: The Delftia Project</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-delftia-project-body">
<p>Flagship CGS Lab research theme examining <em>Delftia</em> biology alongside our lab&rsquo;s <strong>Wax Worm Microbiomes and Genomics</strong> and <strong>Fungal Genomics</strong> projects.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/research#delftia-project' | relative_url }}">Research &mdash; The Delftia Project</a></p>
</div>
</article>

<article class="glossary-card" id="term-e-gel" data-category="Molecular Genetics" data-letter="E" style="--g-accent: #990000;" aria-labelledby="term-e-gel-title">
<div class="glossary-card-head">
<h3 id="term-e-gel-title">E-Gel Agarose Electrophoresis</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Molecular Genetics</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-e-gel"><span>Reviewed<span class="sr-only">: E-Gel Agarose Electrophoresis</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-e-gel-body">
<p>Pre-cast agarose gel cassette workflow used in the CGS Lab to separate and visualize PCR products or restriction-digested DNA fragments by size against a molecular weight ladder without hand-casting buffer gels.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/protocols#6-agarose-gel-electrophoresis-using-e-gel-system' | relative_url }}">Agarose Gel Electrophoresis (E-Gel)</a></p>
</div>
</article>

<article class="glossary-card" id="term-eln" data-category="ELN &amp; Data" data-letter="E" style="--g-accent: #4156A1;" aria-labelledby="term-eln-title">
<div class="glossary-card-head">
<h3 id="term-eln-title">ELN (Electronic Lab Notebook)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">ELN &amp; Data</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-eln"><span>Reviewed<span class="sr-only">: ELN (Electronic Lab Notebook)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-eln-body">
<p>Structured, date-stamped record documenting every experiment&rsquo;s objective, protocol steps, deviations, reagent lot numbers, calculations, and raw results on the day performed using the CGS 6-section template.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/eln' | relative_url }}">Electronic Lab Notebook Template</a></p>
</div>
</article>

<article class="glossary-card" id="term-eyewash-check" data-category="Safety &amp; Lab Ops" data-letter="E" style="--g-accent: #CC0000;" aria-labelledby="term-eyewash-check-title">
<div class="glossary-card-head">
<h3 id="term-eyewash-check-title">Emergency Eyewash Check</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Safety &amp; Lab Ops</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-eyewash-check"><span>Reviewed<span class="sr-only">: Emergency Eyewash Check</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-eyewash-check-body">
<p>Weekly lab maintenance inspection across eyewash stations in <strong>Rooms 1520, 1503, the prep lab, and the instrument room</strong>, running each unit for a <strong>30-second flow</strong> to flush stagnant water and confirm proper operation.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/maintenance#1-weekly-eye-wash-station-checks' | relative_url }}">Weekly Eye Wash Station Checks</a></p>
</div>
</article>

<article class="glossary-card" id="term-file-naming" data-category="ELN &amp; Data" data-letter="F" style="--g-accent: #4156A1;" aria-labelledby="term-file-naming-title">
<div class="glossary-card-head">
<h3 id="term-file-naming-title">File Naming Convention</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">ELN &amp; Data</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-file-naming"><span>Reviewed<span class="sr-only">: File Naming Convention</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-file-naming-body">
<p>Standardized filenames for traceable documentation: <code>YYYY-MM-DD_ExperimentTitle.md</code> for dated Markdown ELN entries, and <code>LastName_FirstName_YYYYMMDD_ExperimentTitle.ext</code> (e.g., <code>Smith_Jordan_20260902_BacterialTransformation.pdf</code>) for submitted files.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/eln#file-naming-convention' | relative_url }}">ELN Template &mdash; File Naming Convention</a></p>
</div>
</article>

<article class="glossary-card" id="term-qubit-fluorometry" data-category="Instruments &amp; Pipetting" data-letter="F" style="--g-accent: #427E93;" aria-labelledby="term-qubit-fluorometry-title">
<div class="glossary-card-head">
<h3 id="term-qubit-fluorometry-title">Fluorometric dsDNA Quantification (Qubit 4)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Instruments &amp; Pipetting</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-qubit-fluorometry"><span>Reviewed<span class="sr-only">: Fluorometric dsDNA Quantification (Qubit 4)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-qubit-fluorometry-body">
<p>Selective dye-binding measurement on the <strong>Invitrogen Qubit 4 Fluorometer</strong> (<strong>1X dsDNA HS Assay</strong>: 0.2&ndash;100 ng core range; 1&ndash;20 &mu;L DNA in 200 &mu;L total) using thin-wall clear 0.5 mL tubes (<code>Q32856</code>) labeled on <strong>lids only</strong>, equilibrated to room temperature, calibrated with fresh Standards #1 (0 ng/&mu;L) and #2 (10 ng/&mu;L), and incubated 2 minutes away from direct light.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/equipment-tutorials#invitrogen-fluorometer-qubit-40' | relative_url }}">Qubit 4 Tutorial</a> &middot; <a href="{{ '/assets/audio-guides/#qubit4' | relative_url }}">Qubit 4 Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-github-and-google-drive" data-category="ELN &amp; Data" data-letter="G" style="--g-accent: #4156A1;" aria-labelledby="term-github-and-google-drive-title">
<div class="glossary-card-head">
<h3 id="term-github-and-google-drive-title">GitHub Notebook + Google Drive Workflow</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">ELN &amp; Data</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-github-and-google-drive"><span>Reviewed<span class="sr-only">: GitHub Notebook + Google Drive Workflow</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-github-and-google-drive-body">
<p>The CGS Lab&rsquo;s recommended data workflow: keep dated Markdown notebook entries in a <strong>private GitHub repository</strong> while storing larger raw datasets, gel photos, sequencing reads, and spreadsheets in <strong>Google Drive</strong>, linking directly to each Drive dataset inside your GitHub entry.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/eln#platform-recommendation' | relative_url }}">ELN Platform Recommendation</a> &middot; <a href="https://github.com/ccgoller/eln/tree/main" target="_blank" rel="noopener noreferrer">ccgoller/eln Guide<span class="sr-only"> (opens in a new tab)</span></a></p>
</div>
</article>

<article class="glossary-card" id="term-gram-staining" data-category="Microbiology &amp; Media" data-letter="G" style="--g-accent: #008473;" aria-labelledby="term-gram-staining-title">
<div class="glossary-card-head">
<h3 id="term-gram-staining-title">Gram Staining</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Microbiology &amp; Media</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-gram-staining"><span>Reviewed<span class="sr-only">: Gram Staining</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-gram-staining-body">
<p>Differential microscopy staining procedure used to distinguish bacteria by cell-wall architecture (Gram-positive vs. Gram-negative) and cell morphology prior to downstream physiological or genetic assays.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/protocols#8-gram-staining' | relative_url }}">Gram Staining Protocol</a></p>
</div>
</article>

<article class="glossary-card" id="term-inventory-search" data-category="Safety &amp; Lab Ops" data-letter="I" style="--g-accent: #CC0000;" aria-labelledby="term-inventory-search-title">
<div class="glossary-card-head">
<h3 id="term-inventory-search-title">Inventory Search &amp; Location Codes</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Safety &amp; Lab Ops</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-inventory-search"><span>Reviewed<span class="sr-only">: Inventory Search &amp; Location Codes</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-inventory-search-body">
<p>Live searchable lab catalog of reagents, media, plasmids, and consumables synchronized from the lab inventory spreadsheet. Use location filters and search terms before beginning an experiment to confirm reagent availability and storage location.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/inventory' | relative_url }}">Inventory Search</a></p>
</div>
</article>

<article class="glossary-card" id="term-media-blank" data-category="Microbiology &amp; Media" data-letter="M" style="--g-accent: #008473;" aria-labelledby="term-media-blank-title">
<div class="glossary-card-head">
<h3 id="term-media-blank-title">Media-Only Blank Well</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Microbiology &amp; Media</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-media-blank"><span>Reviewed<span class="sr-only">: Media-Only Blank Well</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-media-blank-body">
<p>Uninoculated sterile growth-medium wells included on every microplate in the <strong>LogPhase 600</strong> (or A1 water blank on Biolog plates read in <strong>Synergy HT</strong>) so optical absorbance caused by medium color and microplate plastic can be subtracted cleanly from microbial growth curves.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/assets/audio-guides/#logphase600' | relative_url }}">LogPhase 600 Guide</a> &middot; <a href="{{ '/assets/audio-guides/#synergy-ht' | relative_url }}">Synergy HT Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-melt-curve" data-category="Molecular Genetics" data-letter="M" style="--g-accent: #990000;" aria-labelledby="term-melt-curve-title">
<div class="glossary-card-head">
<h3 id="term-melt-curve-title">Melt Curve Analysis (SYBR Green qPCR)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Molecular Genetics</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-melt-curve"><span>Reviewed<span class="sr-only">: Melt Curve Analysis (SYBR Green qPCR)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-melt-curve-body">
<p>Thermal dissociation step added after cycling when using intercalating <strong>SYBR Green</strong> dye on the <strong>Quantabio Q qPCR</strong> instrument to verify product specificity by checking whether amplicons dissociate at a single characteristic melting peak.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/equipment-tutorials#quantabio-q-qpcr-instrument' | relative_url }}">Quantabio Q Tutorial</a> &middot; <a href="{{ '/assets/audio-guides/#quantabio-q' | relative_url }}">Quantabio Q Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-micropipette-stops" data-category="Instruments &amp; Pipetting" data-letter="M" style="--g-accent: #427E93;" aria-labelledby="term-micropipette-stops-title">
<div class="glossary-card-head">
<h3 id="term-micropipette-stops-title">Micropipette Calibration &amp; First/Second Stop</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Instruments &amp; Pipetting</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-micropipette-stops"><span>Reviewed<span class="sr-only">: Micropipette Calibration &amp; First/Second Stop</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-micropipette-stops-body">
<p>Core liquid-handling technique for accurate microliter transfers: press plunger smoothly to the <strong>first stop</strong> to draw the selected volume vertically from the liquid surface, and depress through the <strong>second stop</strong> (blow-out) to expel residual liquid when dispensing. Verify calibration and never dial outside the pipette&rsquo;s rated range.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/protocols#10-micropipette-calibration-and-usage' | relative_url }}">Micropipette Calibration &amp; Usage</a></p>
</div>
</article>

<article class="glossary-card" id="term-uv-vis-blank" data-category="Instruments &amp; Pipetting" data-letter="M" style="--g-accent: #427E93;" aria-labelledby="term-uv-vis-blank-title">
<div class="glossary-card-head">
<h3 id="term-uv-vis-blank-title">Microvolume UV-Vis Blank (Implen NP80)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Instruments &amp; Pipetting</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-uv-vis-blank"><span>Reviewed<span class="sr-only">: Microvolume UV-Vis Blank (Implen NP80)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-uv-vis-blank-body">
<p>Zero-reference baseline taken on the <strong>Implen NanoPhotometer NP80</strong> (1&ndash;16,500 ng/&mu;L dsDNA dynamic range) using <strong>1&ndash;2 &mu;L of the exact elution buffer</strong> (such as TE or nuclease-free water) your DNA is dissolved in. Wipe both the illuminated sample window and lid mirror with a lint-free wipe between every drop.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/equipment-tutorials#implen-np80-nano-spectrophotometer' | relative_url }}">Implen NP80 Tutorial</a> &middot; <a href="{{ '/assets/audio-guides/#implen-np80' | relative_url }}">NP80 Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-negative-results" data-category="ELN &amp; Data" data-letter="N" style="--g-accent: #4156A1;" aria-labelledby="term-negative-results-title">
<div class="glossary-card-head">
<h3 id="term-negative-results-title">Negative Results &amp; Protocol Deviations</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">ELN &amp; Data</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-negative-results"><span>Reviewed<span class="sr-only">: Negative Results &amp; Protocol Deviations</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-negative-results-body">
<p>Unexpected control outcomes, failed assays, and any deviations from published protocols (such as modified incubation times or lot numbers) must be documented honestly on the day run. Never erase or white-out entries&mdash;strike through once with initials or rely on Git commit history.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/eln' | relative_url }}">ELN Submission Checklist</a></p>
</div>
</article>

<article class="glossary-card" id="term-ntc" data-category="Molecular Genetics" data-letter="N" style="--g-accent: #990000;" aria-labelledby="term-ntc-title">
<div class="glossary-card-head">
<h3 id="term-ntc-title">NTC (No-Template Control)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Molecular Genetics</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-ntc"><span>Reviewed<span class="sr-only">: NTC (No-Template Control)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-ntc-body">
<p>Negative amplification control reaction prepared with master mix, primers/probe or dye, and nuclease-free water instead of DNA template. Always include both a positive control and an NTC in PCR and <strong>Quantabio Q qPCR</strong> runs to verify reagents are free of contaminating DNA.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/protocols#5-pcr-amplification' | relative_url }}">PCR Amplification</a> &middot; <a href="{{ '/assets/audio-guides/#quantabio-q' | relative_url }}">Quantabio Q Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-od600" data-category="Instruments &amp; Pipetting" data-letter="O" style="--g-accent: #427E93;" aria-labelledby="term-od600-title">
<div class="glossary-card-head">
<h3 id="term-od600-title">OD&#8326;&#8320;&#8320; (Optical Density at 600 nm)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Instruments &amp; Pipetting</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-od600"><span>Reviewed<span class="sr-only">: OD600 (Optical Density at 600 nm)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-od600-body">
<p>Turbidity measurement at <strong>600 nm</strong> tracking microbial cell density and kinetic growth curves. In the CGS Lab, measure OD&#8326;&#8320;&#8320; on the <strong>LogPhase 600</strong> (up to 4 &times; 96-well plates, <strong>&le;150 &mu;L/well</strong> strict limit, 30&ndash;45 &deg;C, 500&ndash;800 rpm orbital shaking) or miniaturized <strong>Cerillo Rayo</strong> (0.000&ndash;2.500 OD, linear &le;2.0 OD, microSD &le;32 GB FAT32, equilibrated &ge;60 min).</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/assets/audio-guides/#logphase600' | relative_url }}">LogPhase 600 Guide</a> &middot; <a href="{{ '/assets/audio-guides/#cerillo-rayo' | relative_url }}">Cerillo Rayo Guide</a> &middot; <a href="{{ '/equipment-tutorials#logphase-600-plate-reader' | relative_url }}">Full Tutorials</a></p>
</div>
</article>

<article class="glossary-card" id="term-ppe" data-category="Safety &amp; Lab Ops" data-letter="P" style="--g-accent: #CC0000;" aria-labelledby="term-ppe-title">
<div class="glossary-card-head">
<h3 id="term-ppe-title">PPE (Personal Protective Equipment)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Safety &amp; Lab Ops</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-ppe"><span>Reviewed<span class="sr-only">: PPE (Personal Protective Equipment)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-ppe-body">
<p>Protective garments and barriers—including lab coat, gloves, eye protection, and lab-appropriate attire—required before handling cultures, reagents, or shared benchtop instruments. Remove PPE when exiting the lab and keep food or beverages outside workspace zones.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/safety#3-ppe-standards' | relative_url }}">Safety Training Checklist &mdash; PPE Standards</a></p>
</div>
</article>

<article class="glossary-card" id="term-qpcr" data-category="Molecular Genetics" data-letter="Q" style="--g-accent: #990000;" aria-labelledby="term-qpcr-title">
<div class="glossary-card-head">
<h3 id="term-qpcr-title">qPCR (Quantitative PCR)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Molecular Genetics</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-qpcr"><span>Reviewed<span class="sr-only">: qPCR (Quantitative PCR)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-qpcr-body">
<p>Real-time fluorescence-monitored DNA amplification run on the <strong>Quantabio Q</strong> 48-well magnetic induction cycler using 0.1 mL 4-tube silicone-oil preloaded strips (5&ndash;30 &mu;L per tube, ~25 min for 35 cycles, no ROX reference dye required). Fill unused rotor slots with equal-volume water balance tubes for uniform thermal mass.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/equipment-tutorials#quantabio-q-qpcr-instrument' | relative_url }}">Quantabio Q Tutorial</a> &middot; <a href="{{ '/assets/audio-guides/#quantabio-q' | relative_url }}">Quantabio Q Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-rcf-xg" data-category="Instruments &amp; Pipetting" data-letter="R" style="--g-accent: #427E93;" aria-labelledby="term-rcf-xg-title">
<div class="glossary-card-head">
<h3 id="term-rcf-xg-title">RCF (Relative Centrifugal Force, &times; g)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Instruments &amp; Pipetting</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-rcf-xg"><span>Reviewed<span class="sr-only">: RCF (Relative Centrifugal Force, × g)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-rcf-xg-body">
<p>Actual gravitational force exerted on samples in a centrifuge rotor, dependent on both rotor radius and rotational speed (RPM). Program bacterial and yeast harvests on the <strong>Eppendorf SpinPro 6 R</strong> in <strong>RCF (&times; g)</strong>—typically <strong>3,200&ndash;4,000 &times; g</strong> for <strong>5&ndash;10 minutes</strong> at <strong>4 &deg;C</strong>—so pelleting force stays reproducible across rotors.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/equipment-tutorials#eppendorf-spinpro-6-r-centrifuge' | relative_url }}">SpinPro 6 R Tutorial</a> &middot; <a href="{{ '/assets/audio-guides/#spinpro-6r' | relative_url }}">SpinPro 6 R Audio Guide</a></p>
</div>
</article>

<article class="glossary-card" id="term-reporter-safety" data-category="Safety &amp; Lab Ops" data-letter="R" style="--g-accent: #CC0000;" aria-labelledby="term-reporter-safety-title">
<div class="glossary-card-head">
<h3 id="term-reporter-safety-title">REPORTER Safety Modules (EHPS Trainings)</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Safety &amp; Lab Ops</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-reporter-safety"><span>Reviewed<span class="sr-only">: REPORTER Safety Modules (EHPS Trainings)</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-reporter-safety-body">
<p>Mandatory NC State Environmental Health &amp; Public Safety compliance modules completed in REPORTER prior to lab work—including <strong>EHPS-BS201-LAB</strong>, <strong>EHPS-BS300</strong>, and <strong>EHPS-BS100-001</strong>. Save every completion certificate emailed to your <code>@ncsu.edu</code> address before checklist sign-off.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/safety' | relative_url }}">Safety Training Checklist</a> &middot; <a href="{{ '/safety#sign-off' | relative_url }}">Checklist Sign-Off</a></p>
</div>
</article>

<article class="glossary-card" id="term-restriction-digest" data-category="Molecular Genetics" data-letter="R" style="--g-accent: #990000;" aria-labelledby="term-restriction-digest-title">
<div class="glossary-card-head">
<h3 id="term-restriction-digest-title">Restriction Enzyme Digest</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Molecular Genetics</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-restriction-digest"><span>Reviewed<span class="sr-only">: Restriction Enzyme Digest</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-restriction-digest-body">
<p>Enzymatic cleavage of double-stranded DNA at specific recognition motifs using matched reaction buffers to verify plasmid constructs via diagnostic band sizing on gel electrophoresis or to prepare fragments for cloning.</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/protocols#7-restriction-enzyme-digest' | relative_url }}">Restriction Enzyme Digest Protocol</a> &middot; <a href="{{ '/protocols#6-agarose-gel-electrophoresis-using-e-gel-system' | relative_url }}">E-Gel Electrophoresis</a></p>
</div>
</article>

<article class="glossary-card" id="term-serial-dilution" data-category="Microbiology &amp; Media" data-letter="S" style="--g-accent: #008473;" aria-labelledby="term-serial-dilution-title">
<div class="glossary-card-head">
<h3 id="term-serial-dilution-title">Serial Dilution &amp; Plate Counting</h3>
<div class="glossary-card-tools">
<span class="glossary-cat-tag">Microbiology &amp; Media</span>
<label class="glossary-check-label"><input type="checkbox" class="glossary-check" data-term="term-serial-dilution"><span>Reviewed<span class="sr-only">: Serial Dilution &amp; Plate Counting</span></span></label>
</div>
</div>
<div class="glossary-card-body" id="term-serial-dilution-body">
<p>Stepwise dilution series of a liquid culture before plating onto solid agar media so well-isolated single colonies form in a countable range, enabling calculation of viable cells per milliliter (CFU/mL).</p>
<p class="glossary-where"><strong>Where used:</strong> <a href="{{ '/protocols#9-serial-dilution-and-plate-counting' | relative_url }}">Serial Dilution &amp; Plate Counting Protocol</a></p>
</div>
</article>
</div>

<p id="glossary-empty" class="glossary-empty" hidden>No glossary terms match your current filters. Clear search or reset category and letter filters to view all 36 terms.</p>

*Return to [Hub Home]({{ '/' | relative_url }})*

<script>
(function () {
  const STORAGE_KEY = 'cgs-glossary-reviewed-v1';
  const cards = Array.from(document.querySelectorAll('#glossary-list .glossary-card'));
  const totalCount = cards.length;
  const searchInput = document.getElementById('glossary-search');
  const filterForm = document.getElementById('glossary-filter-form');
  const clearBtn = document.getElementById('glossary-clear');
  const statusEl = document.getElementById('glossary-status');
  const emptyEl = document.getElementById('glossary-empty');
  const countEl = document.getElementById('glossary-count');
  const progressBar = document.getElementById('glossary-progressbar');
  const barFill = document.getElementById('glossary-bar-fill');
  const catBtns = Array.from(document.querySelectorAll('.glossary-cat-btn'));
  const alphaBtns = Array.from(document.querySelectorAll('.glossary-alpha-btn'));
  const studyToggle = document.getElementById('glossary-study-toggle');
  const revealAllBtn = document.getElementById('glossary-reveal-all');
  const hideAllBtn = document.getElementById('glossary-hide-all');
  const unreviewedToggle = document.getElementById('glossary-unreviewed-toggle');
  const resetBtn = document.getElementById('glossary-reset-progress');
  let activeCat = 'all';
  let activeLetter = 'all';
  let studyMode = false;
  let unreviewedOnly = false;
  let reviewedMap = {};
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      const parsed = JSON.parse(raw);
      if (parsed && typeof parsed === 'object') reviewedMap = parsed;
    }
  } catch (_) {}
  function saveReviewed() {
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(reviewedMap)); } catch (_) {}
  }
  function getTermTitle(card) {
    const h = card.querySelector('h3');
    return h ? h.textContent.trim() : '';
  }
  function updateProgress() {
    let checked = 0;
    cards.forEach(function (card) {
      const cb = card.querySelector('.glossary-check');
      const isChecked = !!(cb && cb.checked);
      card.classList.toggle('is-reviewed', isChecked);
      if (isChecked) checked += 1;
    });
    const pct = totalCount ? Math.round((checked / totalCount) * 100) : 0;
    if (countEl) countEl.textContent = checked + ' of ' + totalCount + ' reviewed';
    if (progressBar) {
      progressBar.setAttribute('aria-valuenow', String(checked));
      progressBar.setAttribute('aria-valuetext', checked + ' of ' + totalCount + ' terms reviewed (' + pct + '%)');
    }
    if (barFill) barFill.style.width = pct + '%';
  }
  function setCardRevealed(card, revealed) {
    const body = card.querySelector('.glossary-card-body');
    const btn = card.querySelector('.glossary-reveal-btn');
    const title = getTermTitle(card);
    if (body) body.hidden = !revealed;
    if (btn) {
      btn.setAttribute('aria-expanded', revealed ? 'true' : 'false');
      btn.textContent = revealed ? 'Hide definition' : 'Show definition';
      btn.setAttribute('aria-label', (revealed ? 'Hide' : 'Show') + ' definition for ' + title);
    }
  }
  function ensureRevealBtn(card) {
    let btn = card.querySelector('.glossary-reveal-btn');
    if (btn) return btn;
    const body = card.querySelector('.glossary-card-body');
    if (!body) return null;
    btn = document.createElement('button');
    btn.type = 'button';
    btn.className = 'glossary-reveal-btn';
    btn.setAttribute('aria-controls', body.id);
    card.insertBefore(btn, body);
    btn.addEventListener('click', function () {
      const expanded = btn.getAttribute('aria-expanded') === 'true';
      setCardRevealed(card, !expanded);
    });
    return btn;
  }
  function setStudyMode(enabled) {
    studyMode = enabled;
    if (studyToggle) studyToggle.setAttribute('aria-pressed', enabled ? 'true' : 'false');
    if (revealAllBtn) revealAllBtn.hidden = !enabled;
    if (hideAllBtn) hideAllBtn.hidden = !enabled;
    cards.forEach(function (card) {
      const btn = enabled ? ensureRevealBtn(card) : card.querySelector('.glossary-reveal-btn');
      if (btn) btn.hidden = !enabled;
      setCardRevealed(card, !enabled);
    });
    if (statusEl) {
      statusEl.textContent = enabled
        ? 'Study mode enabled: definitions hidden until revealed.'
        : 'Study mode turned off: all definitions visible.';
    }
  }
  function matchesBaseFilters(card, q) {
    if (activeCat !== 'all' && card.dataset.category !== activeCat) return false;
    if (unreviewedOnly) {
      const cb = card.querySelector('.glossary-check');
      if (cb && cb.checked) return false;
    }
    if (q) {
      const text = card.textContent.toLowerCase();
      if (!text.includes(q)) return false;
    }
    return true;
  }
  function applyFilters(announceStatus) {
    const q = searchInput ? searchInput.value.trim().toLowerCase() : '';
    const availableLetters = new Set();
    let visible = 0;
    cards.forEach(function (card) {
      const baseMatch = matchesBaseFilters(card, q);
      if (baseMatch && card.dataset.letter) availableLetters.add(card.dataset.letter);
      const show = baseMatch && (activeLetter === 'all' || card.dataset.letter === activeLetter);
      card.hidden = !show;
      if (show) visible += 1;
    });
    alphaBtns.forEach(function (btn) {
      const letter = btn.dataset.letter;
      btn.setAttribute('aria-pressed', letter === activeLetter ? 'true' : 'false');
      if (letter !== 'all') {
        const hasMatch = availableLetters.has(letter) || letter === activeLetter;
        btn.disabled = !hasMatch;
      }
    });
    catBtns.forEach(function (btn) {
      btn.setAttribute('aria-pressed', btn.dataset.category === activeCat ? 'true' : 'false');
    });
    if (emptyEl) emptyEl.hidden = visible > 0;
    if (announceStatus !== false && statusEl) {
      statusEl.textContent = visible === totalCount
        ? 'Showing all ' + totalCount + ' terms.'
        : 'Showing ' + visible + ' of ' + totalCount + ' terms.';
    }
  }
  cards.forEach(function (card) {
    const cb = card.querySelector('.glossary-check');
    if (!cb) return;
    const key = cb.dataset.term || card.id;
    cb.checked = !!reviewedMap[key];
    cb.addEventListener('change', function () {
      if (cb.checked) {
        reviewedMap[key] = true;
      } else {
        delete reviewedMap[key];
      }
      saveReviewed();
      updateProgress();
      if (unreviewedOnly) applyFilters(true);
    });
  });
  updateProgress();
  if (filterForm) {
    filterForm.addEventListener('submit', function (e) {
      e.preventDefault();
      applyFilters(true);
    });
  }
  if (searchInput) {
    searchInput.addEventListener('input', function () { applyFilters(true); });
  }
  catBtns.forEach(function (btn) {
    btn.addEventListener('click', function () {
      activeCat = btn.dataset.category || 'all';
      applyFilters(true);
    });
  });
  alphaBtns.forEach(function (btn) {
    btn.addEventListener('click', function () {
      if (btn.disabled) return;
      activeLetter = btn.dataset.letter || 'all';
      applyFilters(true);
    });
  });
  if (clearBtn) {
    clearBtn.addEventListener('click', function () {
      if (searchInput) searchInput.value = '';
      activeCat = 'all';
      activeLetter = 'all';
      unreviewedOnly = false;
      if (unreviewedToggle) unreviewedToggle.setAttribute('aria-pressed', 'false');
      applyFilters(true);
      if (searchInput) searchInput.focus();
    });
  }
  if (studyToggle) {
    studyToggle.addEventListener('click', function () { setStudyMode(!studyMode); });
  }
  if (revealAllBtn) {
    revealAllBtn.addEventListener('click', function () {
      cards.forEach(function (card) {
        if (!card.hidden) setCardRevealed(card, true);
      });
      if (statusEl) statusEl.textContent = 'All visible definitions revealed.';
    });
  }
  if (hideAllBtn) {
    hideAllBtn.addEventListener('click', function () {
      cards.forEach(function (card) {
        if (!card.hidden) setCardRevealed(card, false);
      });
      if (statusEl) statusEl.textContent = 'All visible definitions hidden for self-quiz.';
    });
  }
  if (unreviewedToggle) {
    unreviewedToggle.addEventListener('click', function () {
      unreviewedOnly = !unreviewedOnly;
      unreviewedToggle.setAttribute('aria-pressed', unreviewedOnly ? 'true' : 'false');
      applyFilters(true);
    });
  }
  if (resetBtn) {
    resetBtn.addEventListener('click', function () {
      reviewedMap = {};
      saveReviewed();
      cards.forEach(function (card) {
        const cb = card.querySelector('.glossary-check');
        if (cb) cb.checked = false;
      });
      updateProgress();
      applyFilters(false);
      if (statusEl) statusEl.textContent = 'Reviewed progress reset to 0 of ' + totalCount + ' terms.';
    });
  }
  function handleHash(shouldScroll) {
    const id = location.hash.slice(1);
    if (!id || !id.startsWith('term-')) return;
    const card = document.getElementById(id);
    if (!card) return;
    if (searchInput) searchInput.value = '';
    activeCat = 'all';
    activeLetter = 'all';
    unreviewedOnly = false;
    if (unreviewedToggle) unreviewedToggle.setAttribute('aria-pressed', 'false');
    applyFilters(false);
    if (studyMode) setCardRevealed(card, true);
    const heading = card.querySelector('h3');
    if (heading) {
      heading.setAttribute('tabindex', '-1');
      heading.focus({ preventScroll: true });
    }
    if (shouldScroll) {
      const reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
      card.scrollIntoView({ behavior: reduceMotion ? 'auto' : 'smooth', block: 'center' });
    }
  }
  applyFilters(false);
  handleHash(false);
  window.addEventListener('hashchange', function () { handleHash(true); });
})();
</script>
