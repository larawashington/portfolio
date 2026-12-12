---
title: CSP 3D Renderer
description: "A procedural botanical rendering pipeline that turns trait and morphological data into 259 scale-true 3D plant specimens for the web."
categories: [Data Visualization, AI Design + Tooling]
tools: [TypeScript, Three.js, GLSL, Python, glTF, Claude Code]
skills: Procedural 3D, botanical data engineering, GLSL shaders, lookdev tooling
hero: ./hero.jpg
heroAlt: Nine 3D plant specimens rotating smoothly in a 3x3 Lookdev grid
heroVideo: csp-3d-renderer/hero-9up.mp4
layout: essay
hoverVideos: true
order: 5
date: 2026-12-08
---

## Overview & Direction

<aside><span class="data">Scope</span><span>259 species · 115 trait fields · 13 archetypes · 294 board reviews</span></aside>

Plants are represented in botany collections as botanical plates of scientific illustrations, or pressed herbarium sheets of preserved plant specimens. This literally flattens the plant and its physical form into a convenient format for archival purposes, rather than an accurate representation of the plant's morphology.

While I was considering how to visualize 259 Culturally Significant Plants from the USDA's list for another project, I pulled many archival botanical plates and herbarium sheets from some of the most extensive collections, including Royal Botanic Gardens, Kew, the New York Botanical Garden, and the Smithsonian. I initially toyed with two-tone plant silhouettes traced from pressed plant specimens, but realized I would be perpetuating this reduced representation of the plant.

Ultimately, I decided to create 3D plant renders to retain the plants' physical forms and give them life in the digital world.

Turning a living organism into a digital 3D specimen requires discretization of morphological traits, plant categories, and selected rules:

- All plants are synthesized procedurally from botanical records.
- Each of the 259 species pass through a single procedural geometry builder with zero species-specific code branches.
- Every measurement stores its value, source, and exact quote (`{v, src, quote}`) from the original reference or shared-rule. 
- Renders start from the ground up, but roots, bulbs, and corms can help classification. 

### Visual direction

I started by establishing the visual direction by selecting a moodboard of visual references, as well as three test plant species: butterfly milkweed `[ASTU]`, sassafras `[SAAL5]`, and broadleaf cattail `[TYLA]` (paired with their USDA plant symbols in brackets to match the review boards) across the plant forms of an herb, a woody branch, and a monocot.

![Lo-fi voxel topographic relief map reference](./ref-lofi-1.jpg)
![Lo-fi pixel mosaic tulip field reference](./ref-lofi-2.jpg)
![Lo-fi voxel flower sculpture reference](./ref-lofi-3.jpg)

<p class="figure-note">Lo-fi visual references: voxel topographic relief, pixel-mosaic color, and voxel botanical form.</p>

![Hi-fi layered laser-cut botanical leaf relief](./ref-hifi-1.jpg)
![Hi-fi miniature architectural forest diorama on grid](./ref-hifi-2.jpg)
![Hi-fi contour wireframe over green terrain model](./ref-hifi-3.jpg)
![Hi-fi 3D terrain contour map](./ref-hifi-4.jpg)

<p class="figure-note">Hi-fi visual references: layered botanical cutouts, miniature architectural dioramas, and terrain contour models.</p>

Early shader tests compared flat color, photorealistic lighting, voxel forms, and sheet-mapped textures. I settled on a botanical illustration look and feel as a nod to the heritage of these renders, derived from existing botanical plates. It keeps the color from the plate reference with a darker shadow step, single-direction hatching restricted to deep shadows to evoke the sketched appearance (grid cross-hatching was tested and cut), ink outlines, and slight vertex wobble for personality.

<div class="case-slider" aria-roledescription="carousel" aria-label="Shader development passes">
  <figure class="slide" data-label="Pass 1: Form &amp; Voxel">
    <video class="case-video" src="/media/csp-3d-renderer/visual-v1.mp4" poster="/media/csp-3d-renderer/visual-v1.webp" width="1280" height="718" muted loop playsinline preload="none" aria-label="Shader pass 1 comparing flat color, textured surfaces, and voxel shading on butterfly milkweed [ASTU], sassafras [SAAL5], and broadleaf cattail [TYLA]"></video>
    <figcaption>Pass 1: comparing flat color, textured surfaces, and shaded voxel forms (128 voxels per height) across butterfly milkweed [ASTU], sassafras [SAAL5], and broadleaf cattail [TYLA].</figcaption>
  </figure>
  <figure class="slide" data-label="Pass 2: Shading Modes" hidden>
    <video class="case-video" src="/media/csp-3d-renderer/visual-v2.mp4" poster="/media/csp-3d-renderer/visual-v2.webp" width="1280" height="718" muted loop playsinline preload="none" aria-label="Shader pass 2 comparing flat color, photorealistic mapping, and illustration shading"></video>
    <figcaption>Pass 2: comparing flat plate color, photorealistic photo and herbarium-sheet mapping, and botanical illustration shading.</figcaption>
  </figure>
  <figure class="slide" data-label="Approved Shader" hidden>
    <video class="case-video" src="/media/csp-3d-renderer/visual-approved.mp4" poster="/media/csp-3d-renderer/visual-approved.webp" width="1280" height="718" muted loop playsinline preload="none" aria-label="Approved botanical illustration shader on butterfly milkweed [ASTU], sassafras [SAAL5], and broadleaf cattail [TYLA]"></video>
    <figcaption>Approved botanical illustration shader on butterfly milkweed [ASTU], sassafras [SAAL5], and broadleaf cattail [TYLA].</figcaption>
  </figure>
</div>

## Botanical Trait Data

<aside><span class="data">Dataset</span><span>6,710 sourced facts · 60 numeric + 55 descriptive fields · 14 secondary floras</span></aside>

Once I was happy with the three hand-built prototypes, I tried to scale four parametric templates: an upright leafy **herb**, a branching woody **branch**, a needle-bearing **conifer** shoot, and a grass-like **strap** monocot. These were driven by shapes traced from botanical plates, sourced from the collections I mentioned and hand-selected for accuracy.

It didn't work.

All trees took the structure of sassafras `[SAAL5]`, every monocot looked like broadleaf cattail `[TYLA]`, and flowers floated in mid-air.

![Four-form parametric template failure](./four-forms-fail-nov15.png "Four-template failure: black cottonwood, Fremont cottonwood, frosted mint, quaking aspen [POTR5], American plum, and bitter cherry collapse into one silhouette with floating flowers.")

I realized visual plates were insufficient as templates. I shifted to a 15-species **Gold-Seed 1** benchmark set and rebuilt the pipeline around botanical trait and morphological data across **115 spec fields**: **60 numeric measurements** (plant height, leaf length and width, petiole length, leaflet pairs, internode spacing, floral tubes, acorn cup cover) and **55 qualitative morphological terms** (growth habit, leaf arrangement, attachment, blade outline, margin, stem posture, inflorescence type, flower form, petal markings).

Visual archives were narrowed strictly to plate color swatches and ruler-calibrated pixel-to-centimeter scale from GBIF herbarium sheets. Leaf ink texture maps were later cut altogether so blades generate directly from botanical descriptions and shader ink.

I found additional datasets to pull this structural data from:
<!-- add links -->
| Source | Role in pipeline | Coverage & scale | Access / caveat |
|---|---|---|---|
| **Flora of North America (FNA)** | Primary morphological prose & sizes | 563 XML files · 239 species · 5,121 facts | 20 species sit in unpublished volumes 15, 16, and 18 |
| **TRY Plant Trait DB (v54036)** | Numeric trait gap-fill | 791 MB raw dump · 249 species · 105 traits | Raw archive kept local-only; derived medians in git |
| **USDA PLANTS & Guides** | Growth habit & trait proposals | 259 species · 617 facts | Coarse habit strings overrode FNA until split |
| **14 Secondary Floras** | Missing counts, leaflets & non-FNA species | 1,043 rows across 196 species (Plant Guides, Gleason, E-Flora BC, Go Botany, Jepson, SEINet, Weakley, FoC) | Ingested only from cached local pages |
| **Plates, Photos & GBIF** | Color swatches & ruler scale | 127 plates · 121 field photos · 8 related-species proxies · 3 hand-matched | Used for color & scale, never structural size |

<div class="rule-chain">
  <span class="label">Parameter precedence</span>
  Clamped review notes → FNA → Secondary flora → TRY → USDA → Same-genus flora fallback → Default
</div>

### Cleaning botanical prose

Botanical reference guides like Flora of North America are dense paragraphs written for taxonomists identifying plants in the field. These written descriptions are qualitatively rich datapoints, and in order to turn this prose into geometry, I designed an automated parser to scan each description for trait keyword and measurement ranges. They're then mapped onto an 115-field schema. I found that botanical writing relies heavily on qualifiers, nested parentheticals, and assumed anatomy, which lead to some challenges:
<!-- too technical and long, just quick examples and the fix, combine where poss -->
- **Negations read backward:** `"margins thick, not revolute"` gave buckbrush `[CECU]` rolled margins, `"distal leaf-blade not needlelike"` turned pinegrass `[PEGR7]` into a conifer, and `"Branches without thorns"` armed thornless hackberry `[CELA]`. I added a negation-aware parser filter and an automated lint check that catches and rejects negated traits before they enter a species record.
- **Parenthetical sub-parts read as whole organs:** prairie sagewort `[ARFR4]` reads `"blades ovate, 0.5–1.5 cm ... (lobes 0.2–0.5 mm wide)"`. When a 0.1 cm TRY value filled the missing whole-blade width, leaves shrank to specks. I separated lobe width from whole-blade width and rejected any blade width narrower than three times its lobe width.
- **Swapped dimensions & small-sample outliers:** some botanical records reversed length and width (such as `20–90 × 0.7–2 cm`), distorting leaf proportions, while standard quantile calculations extrapolated negative widths whenever a trait had only 2 to 4 raw observations.
- **Structural silence in floras:** botanical descriptions record organ dimensions thoroughly but rarely state whole-plant architecture—initially only **10 of 239 species** had a recorded stem count. I added a pre-build admission gate that flags missing structural fields before any 3D geometry is generated.

## Botany & Composition

<aside><span class="data">Architecture</span><span>Two-layer pipeline: botanical data vs. 3D composition · 15 benchmark rounds</span></aside>

The renders created from textbook measurements alone look stiff, flat, and lifeless in 3D space. Leaves stack on top of one another, branches lay flat, stems stuck in odd orientations that left large gaps when viewed from behind. In the wild, plants are shaped continuously by their habitat: soil, light, wind, climate, and neighboring species. Once removed from that environment into an empty 3D space, there's nothing to respond to anymore. 

![Early pre-composition renders of six Gold-Seed 1 species built from literal measurements](./pre-composition-stiff.png "Early renders built from literal measurements before organic growth and composition: rigid stems, flat blade orientations, and edge-on leaflets across butterfly milkweed [ASTU], sassafras [SAAL5], broadleaf cattail [TYLA], honey mesquite [PRGL2], quaking aspen [POTR5], and Rocky Mountain iris [IRMI].")

To make each render behave 'life-like' inside the viewport, the pipeline separates **the botany** (where organs can grow and how big they get) from **the picture** (how organs orient to survive and read clearly from 360°):
<!-- condense this pls, have the real-life habitat element and how we simulated it digitally -->
- **Sunlight & photosynthesis:** leaves orient toward an assumed sky to maximize surface area without shading one another. Early fixes stacked eight separate light adjustments that began fighting each other, causing regressions on Rocky Mountain iris `[IRMI]`, quaking aspen `[POTR5]`, and purple passionflower `[PAIN6]`. I replaced all eight with a single 96×96 sun-projected shade map (`ShadeMap`), which tracks where upper leaves cast shadows so lower leaves rotate into open light.
- **Pollinator access & junctions:** flowers stay clear of leaves; stems and leaf stalks flare smoothly at junctions using the botanical pipe model, where branch thickness scales with the foliage it supports; flower stalks extend only as far as the plant's anatomy justifies.
- **Gravity & 360° readability:** trees and tall shrubs render as true-size cut branches resting on their wood rather than hanging fruit, with pendent clusters pulled downward by gravity. Composition runs on its own deterministic random stream so posing a branch to read clearly from every angle never alters its underlying botanical measurements.

Every specimen was reviewed inside a custom browser **Lookdev Portal** pairing the rotating 3D model against its archival reference plate, a calibrated scale bar, its defaulted parameter count, and an automated check status. Those checks test each render in three ways: against its sourced data (height, stem and organ counts, stem lean), against itself (flagging intersecting leaves, stems piercing flowers, sharp branch kinks, flat or edge-on blades, and hidden blossoms), and against organ proportions measured on the reference plate.

![Six signed-off Gold-Seed 1 plants rotating on the Lookdev Portal](/media/csp-3d-renderer/gold1-board.mp4 "Lookdev Portal: six signed-off Gold-Seed 1 specimens — butterfly milkweed [ASTU], sassafras [SAAL5], broadleaf cattail [TYLA], honey mesquite [PRGL2], quaking aspen [POTR5], and Rocky Mountain iris [IRMI].")

Gold-Seed 1 (15 species) passed sign-off after 15 rounds and was frozen as the regression benchmark for all subsequent work.

## Plant Archetypes

<aside><span class="data">Taxonomy</span><span>13 structural archetypes · Above-ground &amp; source-priority boundaries</span></aside>

To stress-test the model beyond those first 15 plants, I selected 15 new species for **Gold-Seed 2** that were different types of plants from Gold-Seed 1, including canes, cacti, bulbs, subshrubs, and aroids. Pass 1 broke immediately as they rendered as completely different structures: giant cane `[ARGI]` drew as a woody tree branch, tarragon `[ARDR4]` as a tree, yellow mariposa lily `[CALU9]` as a bare stick, prairie sagewort `[ARFR4]` lost its leaves, and saguaro `[CAGI10]` grew misaligned spines and unrequested white tubes.

![Six pre-fix Gold-Seed 2 failures rotating in unison](/media/csp-3d-renderer/gold2-v1-failures-3x2.mp4 "Gold-Seed 2 Pass 1 before archetype categorization: giant cane [ARGI], tarragon [ARDR4], prairie sagewort [ARFR4], saguaro [CAGI10], yellow mariposa lily [CALU9], and blue wild indigo [BAAU].")

This was due to the lack of structural categorization. Plant type data was buried within USDA growth-habit strings, for example `"Graminoid; Shrub"` routed bamboo into a woody tree. I separated broad growth form from structural body plan, and established **13 plant archetypes**:

<ul class="archetype-list" aria-label="13 structural plant archetypes">
  <li>woody-shoot</li>
  <li>conifer-shoot</li>
  <li>vine-shoot</li>
  <li>forb</li>
  <li>clump-forb</li>
  <li>scape</li>
  <li>fan</li>
  <li>tuft</li>
  <li>woody-rosette</li>
  <li>cactus</li>
  <li>broom-shrub</li>
  <li>palm</li>
  <li>cane</li>
</ul>

Shared rules now targeted entire structural families, separating a multi-stem ground herb (`clump-forb`), a segmented bamboo culm (`cane`), or a photosynthetic jointed shrub (`broom-shrub`). 

Here are a couple of before and after comparisons: 

<figure>
  <video class="case-video" src="/media/csp-3d-renderer/before-after-archetypes-2x2.mp4" poster="/media/csp-3d-renderer/before-after-archetypes-2x2.webp" width="1920" height="1048" muted loop playsinline preload="none" aria-label="Before and after archetype rebuilds for giant cane [ARGI] and Nevada jointfir [EPNE]"></video>
  <figcaption>
    <div class="specimen-log">
      <div class="entry"><span class="id">Giant cane [ARGI]</span><span>Rebuilt from a woody branch (39 defaults) into segmented cane culms (34 defaults).</span></div>
      <div class="entry"><span class="id">Nevada jointfir [EPNE]</span><span>Rebuilt from a single spindly twig (57 defaults) into a multi-stem broom-shrub (19 defaults).</span></div>
    </div>
  </figcaption>
</figure>

### Standing boundaries

After reviewing subterranean bulbs and corms on camas `[CAQUQ]` and wavyleaf soap plant `[CHPO3]`, I committed to **above-ground morphology only**. Underground storage terms  were kept for routing `scape` plants (species that send a leafless flower stalk up from a bulb or basal rosette), but omitted from the render since we don't see below the ground in reality either.

![Camas rendered with experimental bulb](./bulb-camas-nov29.png "Camas [CAQUQ] experimental bulb render.")
![Soap plant rendered with experimental fibrous bulb](./bulb-soapplant-nov29.png "Wavyleaf soap plant [CHPO3] bulb trial before adopting the above-ground-only rule.")

## Visual Review

<aside><span class="data">Iteration</span><span>294 board notes · 32 sessions · 95 species reviewed · 63% shared rules · 30/30 Gold baseline</span></aside>

Scaling from 30 Gold plants to all 259 species involved seemingly endless rounds of review and iteration. Through the Lookdev Portal, I logged **294 review entries** across **95 unique species** with **451 hardcoded fixes**. Every critique was traced to its source (across reference, parse, resolve, builder, or check gap) and 63% of my substantive notes became shared rules. Verification after every change involved diffing all 259 resolved species records and checking all 30 Gold-Seed plants remained unaffected.

I quickly realised how automated checks were unreliable and often invalid. 

<!-- condense this down, provide topline why it matters -->
- **When checks disagree with visual reality:** on Gold-Seed 2 Pass 1, spec-only checks stamped `7/15` plants as passing while an independent blind validator gave `0/15 PASS`. Later, three species continued passing automated checks even after reference edits stripped their flowers or flattened their stems; all three changes were reverted.
- **Measuring drawn 3D geometry:** verification shifted from checking input tables to measuring rendered 3D meshes against bounds derived from each plant's own sourced data—flagging intersecting leaves and organs, bare flower-stalk tips, sharp stem kinks, foliage balance, and stem counts.
- **Outside botanical research as a data layer:** 20 review notes pushed back to verify FNA/TRY dimensions, 18 cross-checked plates, 8 added external field photos, and 19+ brought in outside morphological references—covering details like palm trunk bootjacks on cabbage palmetto `[SAPA]`, lace-cap flower rings on American cranberrybush `[VIOPA2]`, and jointed stems on Nevada jointfir `[EPNE]`.

Even late in development, specimens regularly passed automated geometry checks while remaining botanically wrong. In every comparison below, both the broken model on the left and the rebuilt model on the right passed all checks: 
<!-- add how this was fixed, and I did more manual reviews instead, resulting in the many iterations-->

<div class="case-slider" aria-roledescription="carousel" aria-label="Before and after plant comparisons">
  <figure class="slide" data-label="Cabbage palmetto &amp; Western redcedar">
    <video class="case-video" src="/media/csp-3d-renderer/before-after-palms-conifers-2x2.mp4" poster="/media/csp-3d-renderer/before-after-palms-conifers-2x2.webp" width="1920" height="1048" muted loop playsinline preload="none" aria-label="Before and after palm and conifer geometry rebuilds for cabbage palmetto [SAPA] and western redcedar [THPL]"></video>
    <figcaption>
      <div class="specimen-log">
        <div class="entry"><span class="id">Cabbage palmetto [SAPA]</span><span class="verdict">checks pass</span><span>Bare pole with flat tip stubs (31 defaults) rebuilt with a bootjack trunk and arching fan fronds (29 defaults).</span></div>
        <div class="entry"><span class="id">Western redcedar [THPL]</span><span class="verdict">checks pass</span><span>Flat jagged sprigs on a straight stick (56 defaults) rebuilt as layered 3D scale sprays with cones (52 defaults).</span></div>
      </div>
    </figcaption>
  </figure>
  <figure class="slide" data-label="Evening primrose &amp; Cranberrybush" hidden>
    <video class="case-video" src="/media/csp-3d-renderer/before-after-checks-pass-a-2x2.mp4" poster="/media/csp-3d-renderer/before-after-checks-pass-a-2x2.webp" width="1920" height="1048" muted loop playsinline preload="none" aria-label="Before and after passing-check illusions for common evening primrose [OEBI] and American cranberrybush [VIOPA2]"></video>
    <figcaption>
      <div class="specimen-log">
        <div class="entry"><span class="id">Common evening primrose [OEBI]</span><span class="verdict">checks pass</span><span>Clumped yellow tip mass (30 defaults) fixed to spaced 4-petal flowers along the upper stem (30 defaults).</span></div>
        <div class="entry"><span class="id">American cranberrybush [VIOPA2]</span><span class="verdict">checks pass</span><span>Bare flower stalks above foliage (31 defaults) rebuilt as lace-cap flower clusters with sterile outer florets (31 defaults).</span></div>
      </div>
    </figcaption>
  </figure>
  <figure class="slide" data-label="Buckhorn cholla &amp; Deergrass" hidden>
    <video class="case-video" src="/media/csp-3d-renderer/before-after-checks-pass-b-2x2.mp4" poster="/media/csp-3d-renderer/before-after-checks-pass-b-2x2.webp" width="1920" height="1048" muted loop playsinline preload="none" aria-label="Before and after passing-check illusions for buckhorn cholla [CYACA2] and deergrass [MURI2]"></video>
    <figcaption>
      <div class="specimen-log">
        <div class="entry"><span class="id">Buckhorn cholla [CYACA2]</span><span class="verdict">checks pass</span><span>Single vertical pole (26 defaults) rebuilt with antler-branching stems (25 defaults).</span></div>
        <div class="entry"><span class="id">Deergrass [MURI2]</span><span class="verdict">checks pass</span><span>Stiff upright bundle (39 defaults) rebuilt as a wide arching bunchgrass mound (34 defaults).</span></div>
      </div>
    </figcaption>
  </figure>
</div>

## Optimizing for the Web

<aside><span class="data">Web Budget</span><span>Median tris: 326k → 34k · Wire median: 558 KB → 109 KB br · Full bake: 2.8 min</span></aside>

Since these renders would ultimately ship to browser interfaces, they had to be specced accordingly. 
<!-- update with more accurate language, explain why it matters for this project context. can condense this entire section: why does it matter, what did we find, how we fixed it. -->

| Metric | Before optimization | Final export |
|---|---|---|
| **Triangles / plant (median / worst non-instanced)** | 326k / 23.9M | **34k / 120k** |
| **Full inspection model `.glb` (median / worst)** | 1,494 KB / ~111 MB | **226 KB / 967 KB** |
| **Per-plant wire transfer (brotli median)** | 558 KB | **109 KB** |
| **Network graph `.node.glb` (median tris / brotli)** | — | **1,248 tris / 9.5 KB** |
| **Full 259-plant export time** | ~8 min (single thread) | **2.8 min** (3 workers) |

Geometry shrank nearly tenfold while keeping silhouettes recognizable, though every budget decision determined which botanical details survived web delivery:

- **Screen-size detail budgets:** blade margins and composite rays cap sampling to what reads at full-plant zoom, while sub-pixel anthers and styles simplify to low-poly geometry.
- **Branchlet sprays & GPU instancing:** Cupressaceae conifers dropped from hundreds of thousands of individual scale meshes to layered 3D scale-spray branchlets (western redcedar `[THPL]` fell from 753k to 52.3k triangles). Saguaro `[CAGI10]` spines use GPU instancing—reusing one spine mesh across hundreds of positions on the graphics card, capped at 6 spines per cluster without ink outlines.
- **Dual-tier glTF export:** an automated export bakes two compressed web models per species—a quantized, mesh-compressed `.glb` for 360° inspection and a lightweight ~1.2k-triangle single-mesh `.node.glb` for 3D network views—followed by a contract check so the downstream web app never depends on studio code or raw botanical tables.

### Pipeline overview

Behind the renderer, 15 studio scripts run five stages from botanical ingest to validated web assets:
<!-- need more context, how does this releate to optimisation and help browser budgets or should this be its own concluding section with limitations.  -->
| Stage | What it does |
|---|---|
| **Ingest** | Extracts traits, descriptions, color swatches, and ruler scale from FNA, TRY, USDA, secondary floras, and herbarium plates. |
| **Audit & Gate** | Flags missing structural fields before build, resolves precedence across sources, and catches whole-catalog regressions. |
| **Verify** | Measures rendered 3D geometry against each plant's sourced dimensions to catch collisions, kinks, and bare stems. |
| **Review & Capture** | Logs Lookdev Portal critiques and records multi-angle turntables for visual sign-off. |
| **Export** | Bakes compressed `.glb` and `.node.glb` models and validates the runtime shader contract. |

## Limitations & Boundaries

<aside><span class="data">Ledger</span><span>20 non-FNA species · above-ground only · single growth stage · ~25–35 defaults/plant</span></aside>
<!-- dont see the relevance of these points. should focus on summarizing findings and notes on data sources, what can be improved to scale beyond 259 plants to even more. create more plant types, tighten pipeline to ingest more species data -->
- **What is revealed:** scale-true 3D morphology across 259 species, showing both where botanical archives are exact (organ dimensions, color, venation) and where prose breaks down once forced into 3D space (stem counts, branching angles, spatial posture).
- **What is lost or omitted:** 20 species in unpublished FNA volumes rely on TRY, USDA, and secondary floras; roots, bulbs, and rhizomes are omitted by design; leaf vein ink maps and microscopic hairs are absent; each specimen freezes one growth and bloom stage; each specimen is isolated in an empty viewport, removed from the habitat—soil, climate, competition, and disturbance—that determines its morphological traits in the field; roughly 25–35 structural defaults per plant still fill gaps where floras stay silent; and whole-shrub stem budgets remain open work.
- **What stays private:** the 791 MB raw TRY trait archive stays local-only under data-sharing restrictions; only derived species medians with explicit source attribution live in version control.
- **What's next:** handing the frozen 259-plant glTF release and runtime shader contract off to the separate interactive 3D ethnobotanical web experience.

## Critical Reflection

<aside><span class="data">Reflection</span><span>Morphological discretization · Domain theory · Diagnostic failure · Implementation as aesthetics</span></aside>

Each rendered specimen is a digital object formalized by a declared schema—115 trait fields, 13 archetypes, and `{v, src, quote}` provenance (Hui 2012). Following Fazi (2018), discretizing a plant into formal parameters is not merely a reduction of a richer reality; it is a productive operation that turns unstructured taxonomic prose into determinate 3D form. At the same time, every schema acts as a lossy coarse-graining (Farrell and Shalizi 2026) whose cuts normally disappear inside software (Bowker and Star 1999): USDA's coarse `"Graminoid; Shrub"` category turned giant cane `[ARGI]` into a woody tree, and flora descriptions recorded leaf lobes to fractions of a millimeter while leaving stem counts unstated in 229 of 239 species.

Abandoning four plate-traced templates in favor of a 115-field botanical schema reflects Andrews's (2026) critique of the "theory-free ideal": data are abstract records, not raw physical objects, and modeling succeeded only once explicit botanical theory entered the schema, parsing rules, and evaluation. Yet literal organ dimensions alone still yielded stiff, lifeless geometry—echoing Thacker's (2009) distinction between *the living* (measurable parts and instances) and *Life* (their organizing principle). Modeling light (`ShadeMap`), gravity, and pipe-model branching restored recognizable posture, but every specimen remains detached from the habitat that actively produces those morphological traits in the field.

The most revealing artifacts in this build were not crashes, but broken models—cabbage palmetto `[SAPA]`, western redcedar `[THPL]`, common evening primrose `[OEBI]`, American cranberrybush `[VIOPA2]`, buckhorn cholla `[CYACA2]`, and deergrass `[MURI2]`—that all returned `checks pass`. As Munster (2025) observes, performance scores compress an unfolding process into a passing mark; here, `checks pass` proved internal geometric consistency while exposing the gap between computational validity and botanical recognition. Following Agre's (1997) critical technical practice, treating those 294 board impasses as diagnostic evidence rather than private bugs turned the review log into a record of what the representation could and could not see.

Technical budgets and scope cutoffs are aesthetic decisions, not neutral afterthoughts. As Cecchetto (2022) argues, implementation choices—capping leaf-margin detail to screen zoom, replacing 753k individual western redcedar `[THPL]` scales with layered branchlets, or splitting inspection `.glb` assets from `.node.glb` network models—directly determine what form survives web delivery. Reading the limitations ledger through Brinkema's (2014) *mise-n'en-scène*—attending to what is withheld or structurally absent—treats the omitted roots, frozen single growth stage, habitat isolation, and 25–35 defaults per plant as part of the form itself rather than hidden technical debt.

### References

<ul class="ref-list">
  <li>Agre, Philip E. 1997. "Toward a Critical Technical Practice: Lessons Learned in Trying to Reform AI." In <em>Social Science, Technical Systems, and Cooperative Work: Beyond the Great Divide</em>, edited by Geoffrey C. Bowker, Susan Leigh Star, William Turner, and Les Gasser, 131–57. Erlbaum.</li>
  <li>Andrews, Mel. 2026. "The Immortal Science of ML: Machine Learning and the Theory-Free Ideal." <em>Erkenntnis</em> 91: 2685–707.</li>
  <li>Bowker, Geoffrey C., and Susan Leigh Star. 1999. <em>Sorting Things Out: Classification and Its Consequences</em>. MIT Press.</li>
  <li>Brinkema, Eugenie. 2014. "Film Theory’s Absent Center." In <em>The Forms of the Affects</em>, 26–46. Duke University Press.</li>
  <li>Cecchetto, David. 2022. "Incomputable and Integral Incommunications." In <em>Listening in the Afterlife of Data: Aesthetics, Pragmatics, and Incommunication</em>, 62–83. Duke University Press.</li>
  <li>Farrell, Henry, and Cosma Rohilla Shalizi. 2026. "AI as Social Technology." Knight First Amendment Institute, May 11, 2026.</li>
  <li>Fazi, M. Beatrice. 2018. <em>Contingent Computation: Abstraction, Experience, and Indeterminacy in Computational Aesthetics</em>. Rowman &amp; Littlefield International.</li>
  <li>Hui, Yuk. 2012. "What Is a Digital Object?" <em>Metaphilosophy</em> 43 (4): 380–95.</li>
  <li>Munster, Anna. 2025. <em>DeepAesthetics</em>. Duke University Press.</li>
  <li>Thacker, Eugene. 2009. "After Life: De anima and Unhuman Politics." <em>Radical Philosophy</em> 155 (May/June): 31–40.</li>
</ul>
