---
title: CSP 3D Renderer
description: "A procedural botanical rendering pipeline that turns trait and morphological data into 259 scale-true 3D plant specimens for the web."
categories: [Data Visualization, AI Design + Tooling]
tools: [TypeScript, Three.js, GLSL, Python, glTF, Claude Code, Google Antigravity]
skills: Procedural 3D rendering, data engineering, GLSL shaders, iterative design
hero: ./hero.jpg
heroAlt: Nine 3D plant specimens rotating smoothly in a 3x3 Lookdev grid
heroVideo: csp-3d-renderer/hero-9up.mp4
layout: essay
hoverVideos: true
order: 2
date: 2026-12-08
---

## From Flat Plates to 3D

Plants are represented in botany collections as botanical plates of scientific illustrations or pressed herbarium sheets of preserved plant specimens. This literally flattens the plant and its physical form into a convenient format for archival purposes, rather than an accurate representation of the plant's morphology.

While I was considering how to visualize 259 Culturally Significant Plants (CSP) from the USDA's list for an [interactive web interface](https://psam5505-javascript.github.io/CSP-viz/), I pulled many archival botanical plates and herbarium sheets from some of the most extensive collections, including [Royal Botanic Gardens, Kew](https://www.kew.org/), the [New York Botanical Garden](https://www.nybg.org/), and the [Smithsonian](https://www.si.edu/). I initially toyed with two-tone plant silhouettes traced from pressed plant specimens, but realized I would be perpetuating this reduced representation of the plant.

Ultimately, I decided to create 3D plant renders to retain the plants' physical forms and give them life in the digital world. This requires discretization of morphological traits, plant categories, and selected rules:

- All plants are synthesized procedurally from botanical records instead of individually coded.
- Each of the 259 species passes through a procedural geometry builder without species-specific code branches so fixes apply across shared rules.
- Every measurement stores its value, source, and exact quote (`{v, src, quote}`) so all dimensions stay auditable and verifiable.
- Renders start from the ground up, while underground organs like roots, bulbs, and corms inform plant classification.

### Visual direction

I established the visual direction by selecting a moodboard of visual references, as well as three test plant species: butterfly milkweed `[ASTU]`, sassafras `[SAAL5]`, and broadleaf cattail `[TYLA]` (paired with their USDA plant symbols in brackets to match the review boards below) across the plant forms of an herb, a woody branch, and a monocot.

![Lo-fi voxel topographic relief map reference](./ref-lofi-1.jpg)
![Lo-fi pixel mosaic tulip field reference](./ref-lofi-2.jpg)
![Lo-fi voxel flower sculpture reference](./ref-lofi-3.jpg)

<p class="figure-note">Lo-fi visual references: voxel topographic relief, pixel-mosaic color, and voxel botanical form.</p>

![Hi-fi layered laser-cut botanical leaf relief](./ref-hifi-1.jpg)
![Hi-fi miniature architectural forest diorama on grid](./ref-hifi-2.jpg)
![Hi-fi contour wireframe over green terrain model](./ref-hifi-3.jpg)
![Hi-fi 3D terrain contour map](./ref-hifi-4.jpg)

<p class="figure-note">Hi-fi visual references: layered botanical cutouts, miniature architectural dioramas, and terrain contour models.</p>

Early shader tests compared flat color, photorealistic lighting, voxel forms, and herbarium-sheet-mapped textures. I settled on a botanical illustration look and feel as a nod to the heritage of these renders, derived from existing botanical plates. It keeps the color from the plate reference with a darker shadow step, single-direction hatching restricted to deep shadows to evoke the sketched appearance (grid cross-hatching was tested and cut), ink outlines, and slight vertex wobble for personality.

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

## Rebuilding on Trait Data

Once I was happy with the three hand-built prototypes, I tried to scale four parametric templates: an upright leafy **herb**, a branching woody **branch**, a needle-bearing **conifer** shoot, and a grass-like **strap** monocot. These were driven by shapes traced from botanical plates, sourced from the collections I mentioned and hand-selected for accuracy.

It didn't work.

All trees took the structure of sassafras `[SAAL5]`, every monocot looked like broadleaf cattail `[TYLA]`, and flowers floated in mid-air.

![Four-form parametric template failure](./four-forms-fail-nov15.png "Four-template failure: black cottonwood, Fremont cottonwood, frosted mint, quaking aspen, American plum, and bitter cherry collapse into one silhouette with floating flowers.")

I realized visual plates were insufficient as templates because they capture only one posed 2D view without any information on plant structure and branching rules to grow a plant in 3D. Instead, I shifted to a 15-species **Gold-Seed 1** benchmark set and rebuilt the pipeline around botanical trait and morphological data across **115 spec fields**: **60 numeric measurements** (plant height, leaf length and width, petiole length, leaflet pairs, internode spacing, floral tubes, acorn cup cover) and **55 qualitative morphological terms** (growth habit, leaf arrangement, attachment, blade outline, margin, stem posture, inflorescence type, flower form, petal markings).

Visual archives were narrowed strictly to plate color swatches and ruler-calibrated pixel-to-centimeter scale from Global Biodiversity Information Facility (GBIF) herbarium sheets. Leaf ink texture maps were later cut altogether so blades generate directly from botanical descriptions and shader ink.

I found additional datasets to pull this structural data from:

| Source | Role in pipeline | Coverage & scale | Access / caveat |
|---|---|---|---|
| **[Flora of North America (FNA)](https://floranorthamerica.org/)** | Primary morphological prose & sizes | 563 XML files, 239 species, 5,121 facts | 20 species sit in unpublished volumes 15, 16, and 18 |
| **[TRY Plant Trait DB](https://www.try-db.org/) (v54036)** | Numeric trait gap-fill | 791 MB raw dump, 249 species, 105 traits | Raw archive kept local-only; derived medians in git |
| **[USDA PLANTS](https://plants.usda.gov/) & Guides** | Growth habit & trait proposals | 259 species, 617 facts | Coarse habit strings overrode FNA until split |
| **14 Secondary Floras** | Missing counts, leaflets & non-FNA species | 1,043 rows across 196 species ([Plant Guides](https://plants.usda.gov/), Gleason, [E-Flora BC](https://linnet.geog.ubc.ca/biodiversity/eflora/), [Go Botany](https://gobotany.nativeplanttrust.org/), [Jepson](https://ucjeps.berkeley.edu/eflora/), [SEINet](https://swbiodiversity.org/seinet/), [Weakley](https://fsus.ncbg.unc.edu/), [Flora of China](http://www.efloras.org/flora_page.aspx?flora_id=2)) | Ingested only from cached local pages |
| **Plates, Photos & [GBIF](https://www.gbif.org/)** | Color swatches & ruler scale | 127 plates, 121 field photos, 8 related-species proxies, 3 hand-matched | Used for color & scale, never structural size |

In case of conflict between sources, the following precedence chain decides the priority order: 

<div class="rule-chain">
  <span class="label">Parameter precedence</span>
  Bounded review overrides → FNA → Secondary flora → TRY → USDA → Same-genus flora fallback → Default
</div>

### Cleaning botanical prose

Botanical reference guides like Flora of North America are dense paragraphs written for taxonomists identifying plants in the field. These written descriptions are qualitatively rich data points, and in order to turn this prose into geometry, I designed an automated parser to scan each description for trait keywords and measurement ranges. They're then mapped onto a 115-field schema. I found that botanical writing relies heavily on qualifiers, nested parentheticals, and assumed anatomy, which led to some challenges.

Parsing prose directly introduced three recurring errors: backward negations (where `"margins thick, not revolute"` curled buckbrush `[CECU]` leaves and `"Branches without thorns"` armed thornless hackberry `[CELA]`), parenthetical sub-parts mistaken for whole organs (such as `"lobes 0.2–0.5 mm wide"` shrinking prairie sagewort `[ARFR4]` leaves to specks), and inverted or sparse measurements producing impossible dimensions. I fixed these by adding a negation-aware lint check, separating lobe widths from whole-blade widths, and rejecting swapped or small-sample outliers before they enter a species record.

Floras also omit whole-plant architecture even while measuring petals to fractions of a millimeter—initially, only **10 of 239 species** had a recorded stem count. I added a pre-build admission gate that flags missing structural fields before any 3D geometry is generated.

## Simulating Habitat & Form

The renders created from textbook measurements alone look stiff, flat, and lifeless in 3D space. Leaves stack on top of one another, branches lie flat, and stems stick out at odd orientations that leave large gaps when viewed from behind. In the wild, plants are shaped continuously by their habitat: soil, light, wind, climate, and neighboring species. Once removed from that environment into an empty 3D space, there's nothing to respond to anymore.

![Early pre-composition renders of six Gold-Seed 1 species built from literal measurements](./pre-composition-stiff.png "Early renders built from literal measurements before organic growth and composition: rigid stems, flat blade orientations, and edge-on leaflets across butterfly milkweed [ASTU], sassafras [SAAL5], broadleaf cattail [TYLA], honey mesquite [PRGL2], quaking aspen [POTR5], and Rocky Mountain iris [IRMI].")

To make each render feel "lifelike" inside the viewport, the pipeline separates **the botany** (where organs can grow and how big they get) from **the picture** (how organs orient to survive and read clearly from 360°):

| Real-life habitat element | Digital simulation |
|---|---|
| **Sunlight & photosynthesis** | Replaced eight competing light rules—which broke Rocky Mountain iris `[IRMI]`, quaking aspen `[POTR5]`, and purple passionflower `[PAIN6]`—with a single 96×96 sun-projected `ShadeMap` so lower leaves rotate out of upper-leaf shadow into open light. |
| **Pollinator access & junctions** | Kept flowers clear of foliage, bounded flower stalks to what the anatomy justifies, and flared stem junctions using the botanical pipe model so branch thickness scales with supported foliage. |
| **Gravity & 360° readability** | Rendered tall trees and shrubs as true-size cut branches resting on their wood with gravity pulling pendent clusters downward, using a separate deterministic random stream so 360° posing never alters botanical measurements. |

Every specimen was reviewed inside a custom browser **Lookdev Portal** pairing the rotating 3D model with its archival reference plate, a calibrated scale bar, its defaulted parameter count (how many of the 115 fields fell back to defaults for lack of sourced data), and an automated check status. Those checks test each render in three ways: against its sourced data (height, stem and organ counts, stem lean), against itself (flagging intersecting leaves, stems piercing flowers, sharp branch kinks, flat or edge-on blades, and hidden blossoms), and against organ proportions measured on the reference plate.

![Six signed-off Gold-Seed 1 plants rotating on the Lookdev Portal](/media/csp-3d-renderer/gold1-board.mp4 "Lookdev Portal: six signed-off Gold-Seed 1 specimens — butterfly milkweed [ASTU], sassafras [SAAL5], broadleaf cattail [TYLA], honey mesquite [PRGL2], quaking aspen [POTR5], and Rocky Mountain iris [IRMI].")

Gold-Seed 1 (15 species) passed sign-off after 15 rounds and was frozen as the regression benchmark for all subsequent work.

## Scaling to 13 Archetypes

To stress-test the model beyond those first 15 plants, I selected 15 structurally different species for **Gold-Seed 2**, including canes, cacti, bulbs, subshrubs, and aroids. Pass 1 broke immediately because they rendered as completely different structures: giant cane `[ARGI]` drew as a woody tree branch, tarragon `[ARDR4]` as a tree, yellow mariposa lily `[CALU9]` as a bare stick, prairie sagewort `[ARFR4]` lost its leaves, and saguaro `[CAGI10]` grew misaligned spines and unrequested white tubes.

![Six pre-fix Gold-Seed 2 failures rotating in unison](/media/csp-3d-renderer/gold2-v1-failures-3x2.mp4 "Gold-Seed 2 Pass 1 before archetype categorization: giant cane [ARGI], tarragon [ARDR4], prairie sagewort [ARFR4], saguaro [CAGI10], yellow mariposa lily [CALU9], and blue wild indigo [BAAU].")

This was due to the lack of structural categorization. Plant type data was buried within USDA growth-habit strings; for example, `"Graminoid; Shrub"` routed giant cane `[ARGI]`—a North American bamboo—into a woody tree. I separated broad growth form from structural body plan, and established **13 plant archetypes**:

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

Here are a couple of before-and-after comparisons:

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

After reviewing subterranean bulbs and corms on camas `[CAQUQ]` and wavyleaf soap plant `[CHPO3]`, I decided to only include above-ground morphology. Underground storage terms were kept for routing `scape` plants (species that send a leafless flower stalk up from a bulb or basal rosette), but omitted from the render since we don't see beneath the ground in reality either.

![Camas rendered with experimental bulb](./bulb-camas-nov29.png "Camas [CAQUQ] experimental bulb render.")
![Soap plant rendered with experimental fibrous bulb](./bulb-soapplant-nov29.png "Wavyleaf soap plant [CHPO3] bulb trial before adopting the above-ground-only rule.")

## Reviewing by Eye

Scaling from 30 Gold-Seed plants to all 259 species involved seemingly endless rounds of review and iteration. Through the Lookdev Portal, I logged **294 review entries** across **95 unique species** with **451 data-level overrides**. Every critique was traced to its source (across reference, parse, resolve, builder, or check gap) and 63% of my substantive notes became shared rules (with the rest kept as bounded parameter overrides in data rather than code branches). Verification after every change involved diffing all 259 resolved species records and checking that all 30 Gold-Seed plants remained unaffected.

I quickly realized how automated checks were unreliable and often misleading.

Even after adjusting verification to measure rendered 3D geometry to catch intersecting leaves, empty flower stalks, and sharp stem kinks, the automated passes kept missing other issues such as flattened stems, stripped flowers, or defining anatomy like cabbage palmetto `[SAPA]` bootjacks and American cranberrybush `[VIOPA2]` lace-cap flower rings. It was futile to create checks without a clear definition of success across so many plant varieties. This meant a very repetitive manual review process within the Lookdev Portal with reference plates, field photos, and supplemental botanical references, turning my feedback into updated archetype rules and geometry checks across rounds of iteration. 

In every comparison below, both the broken model on the left and the rebuilt model on the right passed all checks, illustrating this gap and the need for manual review. 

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

Since these renders ultimately ship to [the CSP web interface](https://psam5505-javascript.github.io/CSP-viz/), the exports need to stay light enough for ~60 fps WebGL rendering. Initial renders were about ten times too heavy, at a median of 326k triangles and 1,494 KB per `.glb`, with dense conifers and cacti peaking at 23.9M triangles (~111 MB).

| Metric | Before optimization | Final export |
|---|---|---|
| **Triangles / plant (median / worst non-instanced)** | 326k / 23.9M | **34k / 120k** |
| **Full inspection model `.glb` (median / worst)** | 1,494 KB / ~111 MB | **226 KB / 967 KB** |
| **Per-plant wire transfer (brotli median)** | 558 KB | **109 KB** |
| **Network graph `.node.glb` (median tris / brotli)** | — | **1,248 tris / 9.5 KB** |
| **Full 259-plant export time** | ~8 min | **2.8 min** |

To cut geometry to budget without compromising quality, I capped leaf-edge and flower detail to what registers at full zoom and replaced heavy repeated shapes with smarter abstractions. For example, swapping thousands of individual conifer scales for layered branchlets dropped western redcedar `[THPL]` from 753k to 52.3k triangles. 

Each species then exports in two compressed sizes for two web views: a full `.glb` (109 KB median over the wire) for 360° inspection, and a lightweight `.node.glb` (~1,200 triangles, 9.5 KB) so all 259 plants can render together in a 3D network view.

## The Pipeline & Limitations

### Pipeline overview

To execute the exports, five stages turn raw botanical records into validated browser assets in 2.8 minutes:

| Stage | What it does |
|---|---|
| **Ingest** | Extracts traits, descriptions, color swatches, and ruler scale from FNA, TRY, USDA, secondary floras, and herbarium plates. |
| **Audit & Gate** | Flags missing structural fields before build, resolves precedence across sources, and catches whole-catalog regressions. |
| **Verify** | Measures rendered 3D geometry against each plant's sourced dimensions to catch collisions, kinks, and bare stems. |
| **Review & Capture** | Logs Lookdev Portal critiques and records multi-angle turntables for visual sign-off. |
| **Export** | Bakes compressed `.glb` and `.node.glb` models and validates the runtime shader contract. |

Running 259 species through this pipeline highlighted clear boundaries across the botanical data sources: floras and trait tables document organ sizes and color well, while plant architecture (stem counts, branching angles, posture) had to be built throughout this process. Twenty species are currently unpublished in FNA volumes and had to be built from TRY, USDA, and secondary floras. Across the catalog, sparse structural data still leaves roughly 25–35 structural defaults per plant, while data-sharing rules keep the 791 MB raw TRY dump local-only with only attributed medians in git.

Scaling this project beyond the 259 plants requires two main improvements: creating additional structural plant types (such as ferns, aquatic species, epiphytes, and full-shrub stem architectures) with multiple growth seasons, and tightening the **Ingest** and **Audit & Gate** stages to extract richer structural data across more regional floras with fewer manual Lookdev iterations.

## Reflecting on Digital Life

Turning a living plant into 115 trait fields, 13 archetypes, and `{v, src, quote}` sourced measurements turns it into a *digital object* formalized by an inspectable schema (Hui 2012). As M. Beatrice Fazi (2018) argues about computational abstraction, discretizing a plant into formal rules does not only strip away detail from a "real" plant; it produces a determinate computational form whose assumptions can be audited through the sources, challenged, and revised. Open-ended taxonomic prose written for identification in the field becomes discrete, rule-governed 3D geometry. 

Using purely quantitative measurements results in broken and inorganic plant renders. Eugene Thacker (2009) separates *the living* (observable parts and measurable instances) from *Life* (the organizing principle that binds them together). While petal counts and leaf lengths are essential metrics, they carry no life essence. It is the constant battle for exposure to sunlight, structural physics, and gravity (albeit simulated in this case) that gives each plant recognizable "life." Introducing `ShadeMap` self-shading, pipe-model branching, and gravitational droop made the plants seem lifelike, not because deterministic geometry is alive or cognitive, but because living form emerges from environmental relationships rather than isolated organs. 

That boundary between computational validity and recognizable life surfaced most clearly when obviously broken specimens returned `checks pass`. As Anna Munster (2025) observes of quantitative metrics, a passing score hides the disconnect between numerical accuracy and qualitative form: `checks pass` proved internal geometric consistency (no intersecting structures, dimensions within cited ranges), while completely ignoring what makes a plant a plant. This is why human review and intervention are so crucial in helping define what brings the notion of *Life* into a digital invention. 

### References

<ul class="ref-list">
  <li>Fazi, M. Beatrice. 2018. <em>Contingent Computation: Abstraction, Experience, and Indeterminacy in Computational Aesthetics</em>. Rowman &amp; Littlefield International.</li>
  <li>Hui, Yuk. 2012. "What Is a Digital Object?" <em>Metaphilosophy</em> 43 (4): 380–95.</li>
  <li>Munster, Anna. 2025. <em>DeepAesthetics: Computational Experience in a Time of Machine Learning</em>. Duke University Press.</li>
  <li>Thacker, Eugene. 2009. "After Life: De anima and Unhuman Politics." <em>Radical Philosophy</em> 155 (May/June): 31–40.</li>
</ul>
