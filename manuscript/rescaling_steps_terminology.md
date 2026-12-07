## Question 1

User: #attachment:terms_table.qmd 

I am not satisfied with the terminology we set up here: I would be happy to keep the main term as "rescaling" ("normalisation" has a specific meaning in stats). But then I will need to find and suggest new names to the three "sub-steps" proposed by my colleague (and especially to "scaling", which is too close to "rescaling"). Do you have any good suggestions? (You can get inspiration from the math / stats literature, from WFD (where similar steps are described during the creation of EQRs and nEQRs...), from other communities, from common language... etc.) Thanks! 

## Answer 1

*(Gemini 4 Carbon)*

Copilot: I'll read `terms_table.qmd` and check `manuscript.qmd` to see how the overall process and the three sub-steps are currently defined and used in context before suggesting alternative terminology.

Read 
Completed with input: {
  "path": "C:\\Users\\balint.czucz\\Code\\aggregationPathways\\manuscript\\terms_table.qmd"
}

Search for `(?i)(normalis|rescal|truncat|transform|scaling)`

Search for `(sec-norm|EQR|tbl-pathways|fig-term)`

Read , lines 100 to 150
Completed with input: {
  "path": "C:\\Users\\balint.czucz\\Code\\aggregationPathways\\manuscript\\manuscript.qmd",
  "view_range": [
    100,
    150
  ]
}

Read , lines 310 to 430
Completed with input: {
  "path": "C:\\Users\\balint.czucz\\Code\\aggregationPathways\\manuscript\\manuscript.qmd",
  "view_range": [
    310,
    430
  ]
}

Read 
Completed with input: {
  "path": "C:\\Users\\balint.czucz\\Code\\aggregationPathways\\img\\terminologi.PNG"
}

Read 
Completed with input: {
  "path": "C:\\Users\\balint.czucz\\Code\\aggregationPathways\\img\\aggregationPathways.png"
}

Search for `(van_de_bund|pollesch|jakobsson|czucz|langhans|unitednations)`

Read , lines 1 to 120
Completed with input: {
  "path": "C:\\Users\\balint.czucz\\Code\\aggregationPathways\\presentations\\understanding the problem.qmd",
  "view_range": [
    1,
    120
  ]
}

Read , lines 1 to 80
Completed with input: {
  "path": "C:\\Users\\balint.czucz\\Code\\aggregationPathways\\R\\jensens_inequality.qmd",
  "view_range": [
    1,
    80
  ]
}

Switching the umbrella term back to **rescaling** makes a lot of sense—in fact, after checking `terms_table.qmd`, `manuscript.qmd`, `terminologi.PNG`, and `aggregationPathways.png`, there are **three** strong reasons you can use with your co-author:

1. **SEEA EA alignment:** SEEA EA Ch. 5 (§5.60, §5.75–5.78) explicitly uses *rescaling* for converting a condition variable into a $[0,1]$ indicator using reference levels.
2. **Statistical clash:** In statistics, *normalisation* usually refers to distributional transformation toward normality, dividing by a norm / sum ($\sum p_i = 1$), or *empirical* sample min–max scaling $[V_{\min}, V_{\max}]$ rather than normative reference levels $[X_0, X_{100}]$.
3. **Direct clash with WFD inside your own Example 3:** In WFD (`manuscript.qmd`), turning an EQR into an **nEQR** (*normalised* EQR) refers specifically to **sub-step 3** (mapping unequal class widths to equidistant $0.2$ intervals), *not* the whole 3-step process. Calling the umbrella process "normalisation" collides with WFD's own terminology.
4. **Bonus benefit of dropping "scaling":** In a paper about *spatial* aggregation, bare *"scaling"* (e.g., *"always scaling early"* in Recommendation 2 of `manuscript.qmd`) constantly risks being misread as spatial *upscaling/downscaling*.

---

### A quick look at the other two sub-steps too

Since your motivation is avoiding clashes with established math/stats meanings, it is worth noting that **"truncation"** and **"transformation"** also have mild friction:

* **"Truncation" in statistics** strictly means *discarding/dropping* observations outside $[a, b]$ (which would alter sample sizes and area weights during spatial aggregation!). Recoding $<0 \mapsto 0$ and $>1 \mapsto 1$ (creating point masses at $0$ and $1$) is statistically closer to *censoring / Winsorisation / top- and bottom-coding*, and in math/signal processing/GIS is called **clamping** or **clipping** (or in WFD/indicator practice, **capping**).
* **"Transformation" in math/stats** applies to *any* function—including linear rescaling and clamping—which forces the awkward disclaimer currently in the caption of Figure 1 (`manuscript.qmd`): *"Although truncation, scaling and categorisation can be seen as types of transformations, we exclude these methods from the definition here."*

---

### Requirements any new terms must satisfy in your manuscript
Looking at Figure 1 (`terminologi.PNG`) and Table 2 (`aggregationPathways.png`), each term needs:
* Clean **noun**, **verb**, and **participle** forms (for prose and Figure 1 labels: *1) Variable → 2) … → 3) … → 4) …*),
* A crisp **abbreviation** for your pathway notation (`[... - ... - ...] - sp. agg.`), and
* Flexibility when **permuted** (Pathway 5 applies Step 2 to raw variables *before* Step 1; Pathway 6 applies Step 3 *before* Step 2, on values $>1$).

---

### Candidate names by sub-step

#### Sub-step 1 (currently *"Scaling"*): $y = \frac{V - X_0}{X_{100} - X_0}$
*Essence: strictly linear/affine mapping onto a unitless, unbounded, polarity-aligned scale ($X_0 \mapsto 0$, $X_{100} \mapsto 1$). Crucially, this step alone is affine and therefore commutes with area-weighted means when $X_0, X_{100}$ are spatially constant—no Jensen's inequality.*

| Candidate | Forms & Shorthand | Origin / Inspiration | Pros & Cons |
| :--- | :--- | :--- | :--- |
| **Relativisation** | *relativise*, *relativised*, `rel.` | Quantitative ecology (McCune & Grace) & WFD EQR logic (*ratio* relative to reference) | **Very strong fit.** Expressing $V$ *relative* to the reference span $[X_0, X_{100}]$. Zero clash with spatial scale or Gaussian stats; works naturally in `[rel. - clamp. - ...]`. |
| **Alignment** *(or Reference alignment)* | *align*, *aligned*, `align.` | Geometry / data harmonisation | Captures *both* polarity alignment (flipping when $X_{100} < X_0$) and aligning $X_0 \mapsto 0, X_{100} \mapsto 1$. Short and intuitive. |
| **Two-point calibration** *(or Linear calibration)* | *calibrate*, *calibrated*, `cal.` | Metrology / instrumentation | **Exact physical analogy:** calibrating Celsius to freezing ($0$) and boiling ($100$) while still allowing $<0^\circ$ and $>100^\circ$. *Caveat:* WFD readers may associate "(inter)calibration" with Step 3 ($X_{60}$). |
| **Benchmarking** | *benchmark*, *benchmarked*, `bench.` | Policy / composite indicators / WFD | Very intuitive for SEEA EA readers ("benchmarking against $X_0$ and $X_{100}$"), though sounds slightly less like a mathematical operator in shorthand. |
| **Unitisation** *(or Nondimensionalisation)* | *unitise*, *unitised*, `unit.` | Applied math / physics / composite indices | Highlights stripping physical units so $1\text{ unit} = X_{100} - X_0$. *Nondimensionalisation* is exact in physics but a mouthful; *unitisation* is compact (`unit.`). |
| **Affine mapping** | *map affinely*, *affinely mapped*, `aff.` | Mathematics | Mathematically 100% exact and immediately explains *why* it commutes with linear aggregation—but heavy jargon for applied accountants. |

*(Terms to avoid here: **Standardisation**—clashes with $z$-scores $(V-\mu)/\sigma$; **Linearisation**—implies making a non-linear relationship linear, which is backwards.)*

---

#### Sub-step 2 (currently *"Truncation"*): $\min(\max(y, 0), 1)$
*Essence: restricting out-of-range values to the terminal bounds ($<0 \mapsto 0$, $>1 \mapsto 1$), preventing spatial compensation beyond $X_0$ and $X_{100}$.*

| Candidate | Forms & Shorthand | Origin / Inspiration | Pros & Cons |
| :--- | :--- | :--- | :--- |
| **Clamping** | *clamp*, *clamped*, `clamp.` | Mathematics, CS, GIS/raster algebra | Exact standard term for $\min(\max(x, a), b)$; symmetric (covers both $<0$ and $>1$); crisp verb/participle; no stats clash. |
| **Clipping** | *clip*, *clipped*, `clip.` | Signal processing, GIS, NumPy/R | Great visual metaphor ("clipping peaks above $1$ and troughs below $0$"). |
| **Capping** *(or Bounding)* | *cap / bound*, *capped / bounded*, `cap.` / `bound.` | WFD & composite indicators (OECD/JRC) | *Capping* is how WFD practitioners usually talk about $\text{EQR} > 1 \mapsto 1$, though strictly it sounds upper-bound-only when $V < X_0$ is possible. *Bounding* covers both ends and pairs nicely with Step 1's "unbounded scale". |
| **Keep "Truncation"** *(with a caveat)* | *truncate*, *truncated*, `trunc.` | Already used in SEEA EA / ecological indicator papers | Lowest friction with your co-author, though you could note in `terms_table.qmd` that in statistics this operation corresponds to *clamping/censoring* rather than sample truncation. |

---

#### Sub-step 3 (currently *"Transformation"*): monotonic curve/kink fixing $(0,0)$ and $(1,1)$
*Essence: introducing curvature or piecewise-linear kinks (e.g. via $X_{60} \mapsto 0.6$, sigmoid, exponential) so intervals reflect normative ecological condition.*

| Candidate | Forms & Shorthand | Origin / Inspiration | Pros & Cons |
| :--- | :--- | :--- | :--- |
| **Warping** *(or Scale warping)* | *warp*, *warped*, `warp.` | Math, signal/time-series analysis (DTW), GIS | Exact term for a monotone map fixing $0$ and $1$ that stretches some sub-intervals and compresses others—matches Figure 1 row 4 (`terminologi.PNG`) visually! |
| **Bending** *(or Curving)* | *bend / curve*, *bent / curved*, `bend.` / `curv.` | Plain English / geometry | Plain, self-explanatory, and works for *both* smooth curves (convex/concave, linking directly to Jensen's inequality in Fig. 2) and piecewise-linear kinks at $X_{60}$. |
| **Re-grading** *(or Calibration)* | *re-grade / calibrate*, *re-graded / calibrated*, `regrad.` / `cal.` | WFD intercalibration & psychometrics | Captures what EQR $\to$ nEQR does: re-spacing/calibrating internal grade boundaries ($X_{20}, X_{40}, X_{60}, X_{80}$) onto an equidistant condition scale. |
| **Response shaping** *(or Value mapping)* | *shape*, *shaped*, `shape.` | MCDA / value functions (Beinat 1997; Langhans et al. 2013) | Highlights *why* it is done ecologically (non-linear condition response), though slightly less compact in Figure 1. |
| **Non-linear transformation** | *transform non-linearly*, `n.l. trans.` (or `trans.`) | Mathematics / minimal edit | Keeps familiar terminology while removing the paradox that Step 1 is also a transformation. |

---

### Four cohesive combinations to consider proposing

Depending on how much change your co-author is open to, here are four clean packages under **Rescaling** (`resc.`):

1. **Cleanest mathematical & ecological set (zero stats clashes, vivid in Fig. 1 & Table 2):**
   * **Rescaling** = **Relativisation** + **Clamping** (or **Clipping**) + **Warping** (or **Bending**)
   * *Figure 1 labels:* `1) Variable` → `2) Relativised` → `3) Clamped` → `4) Warped` → `5) Discretised`
   * *Pathway 1 shorthand:* `[rel. – clamp. – warp.] – sp. agg.`
   * *Pathway 6 (WFD in ECA):* `rel. – warp. – sp. agg. – clamp.`

2. **WFD / Metrology-flavoured set (very intuitive for indicator practitioners):**
   * **Rescaling** = **Relativisation** (or **Benchmarking**) + **Capping/Bounding** + **Calibration**
   * *Figure 1 labels:* `1) Variable` → `2) Relativised` → `3) Bounded` → `4) Calibrated` → `5) Discretised`
   * *Pathway 1 shorthand:* `[rel. – bound. – cal.] – sp. agg.`
   * *(Nice WFD parallel: Step 1 produces the unbounded EQR-like relative score; Step 3 calibrates it into nEQR via intermediate reference levels.)*

3. **Plain-geometry set (transparent to any reader without domain jargon):**
   * **Rescaling** = **Alignment** + **Clipping** + **Bending**
   * *Figure 1 labels:* `1) Variable` → `2) Aligned` → `3) Clipped` → `4) Bent` → `5) Discretised`
   * *Pathway 1 shorthand:* `[align. – clip. – bend.] – sp. agg.`

4. **Minimal-disruption compromise (if your co-author wants to keep Steps 2 & 3 intact):**
   * **Rescaling** = **Relativisation** (or **Reference alignment**) + **Truncation** + **(Non-linear) transformation**
   * *Pathway 1 shorthand:* `[rel. – trunc. – trans.] – sp. agg.`

*(Small side catch while checking consistency: Step 5 is called **Discretisation** in `terms_table.qmd`, **Categorised** in `terminologi.PNG`, and **Categorisation** in the caption of Figure 1 in `manuscript.qmd`—worth harmonising at the same time!)*



## Question 2

User: #attachment:manuscript.qmd 

Is there an existing/established "ontology" (or other metadata / data provenance /pipeline documentation "tool") out in the world, which already offers a "standardised solution" (controlled vocabulary, metdata format, etc) for documenting such "pathways"? 
If yes, can you list these systems, and briefly discuss the trade-offs of (partly) building on them versus setting up our own small terminology & documentation system (under ecRxiv...)?
Thanks! 


## Answer 2
*(Gemini 4 Carbon)*

Copilot: I'll first inspect the selected section of `manuscript.qmd` and check any references to `ecRxiv` in the repository so I can tailor the comparison of existing provenance/metadata ontologies to your exact recommendation text.

Read , lines 470 to 550
Completed with input: {
  "path": "C:\\Users\\balint.czucz\\Code\\aggregationPathways\\manuscript\\manuscript.qmd",
  "view_range": [
    470,
    550
  ]
}

Search for `ecrxiv|ontology|provenance|metadata|aries|FAIR`

Read , lines 160 to 190
Completed with input: {
  "path": "C:\\Users\\balint.czucz\\Code\\aggregationPathways\\manuscript\\manuscript.qmd",
  "view_range": [
    160,
    190
  ]
}

Get file or directory contents
Completed with input: {
  "fields": [
    "name",
    "type",
    "path"
  ],
  "owner": "NINAnor",
  "path": "",
  "repo": "ecRxiv"
}

Get file or directory contents
Completed with input: {
  "owner": "NINAnor",
  "path": "README.md",
  "repo": "ecRxiv"
}

Get file or directory contents
Completed with input: {
  "owner": "NINAnor",
  "path": "author_guidelines.md",
  "repo": "ecRxiv"
}

Get file or directory contents
Completed with input: {
  "fields": [
    "name",
    "type",
    "path"
  ],
  "owner": "NINAnor",
  "path": "indicators",
  "ref": "refs/heads/main",
  "repo": "ecRxiv"
}

Get file or directory contents
Completed with input: {
  "fields": [
    "name",
    "type",
    "path"
  ],
  "owner": "NINAnor",
  "path": "R",
  "repo": "ecRxiv"
}

Get file or directory contents
Completed with input: {
  "fields": [
    "name",
    "type",
    "path"
  ],
  "owner": "NINAnor",
  "path": "indicators/NO_WOLF_001/R",
  "ref": "refs/heads/main",
  "repo": "ecRxiv"
}

Get file or directory contents
Completed with input: {
  "owner": "NINAnor",
  "path": "R/template.qmd",
  "repo": "ecRxiv"
}

### Short answer

**Half yes, half no**—because documenting an aggregation pathway actually involves **two distinct layers**:

1. **The *structural container* (how to represent a sequence/graph of processing steps, inputs, parameters, and scales):** **Yes—several mature international standards exist** (e.g., W3C PROV / ProvONE, ISO 19115 Lineage, RO-Crate/CWL, openEO process graphs, DDI-CDI).
2. **The *controlled vocabulary of domain operations* (distinguishing SEEA EA reference-level relativisation, clamping/truncation, non-linear RL warping, spatial support change across BSU/HEA/EA/EAA, and thematic aggregation):** **No established ontology covers this.** Existing ontologies either stop at *what* is measured (e.g., I-ADOPT), are too coarse (GSBPM), or cover generic statistical/raster math without SEEA EA reference-level semantics (STATO, openEO).

That distinction is actually great news for `manuscript.qmd`: defining the **domain operations** is a genuine gap your paper fills, whereas inventing a complex **string syntax** (with brackets, parentheses, and footnotes inside formulas) risks reinventing a fragile mini-language where established metadata containers already exist.

---

### Existing systems & standards across relevant communities

#### 1. Data Provenance & Scientific Workflow Standards (W3C / FAIR / EOSC)
* **W3C PROV (`PROV-O` / `PROV-DM` / `PROV-N`) + `P-Plan` & `ProvONE`:**
  * *What it does:* The core W3C standard for data lineage (`Entity` $\to$ `Activity` $\to$ `Entity`). **ProvONE** (developed by DataONE specifically for ecological and earth-science repositories like KNB and the Arctic Data Center) and **P-Plan** extend PROV to represent reusable *workflow plans* as ordered steps with inputs, outputs, and parameters.
  * *Gap:* Provides the boxes-and-arrows grammar, not the controlled vocabulary of ecological/accounting operations inside each step.
* **CWL (Common Workflow Language) & Workflow Run RO-Crate:**
  * *What it does:* JSON-LD/YAML packaging of multi-step computational pipelines and their execution provenance. Increasingly standard in European biodiversity projects (EOSC, Biodiversa+, B-Cubed).
  * *Gap:* Tracks *scripts and files* rather than conceptual mathematical operations unless annotated with external ontology terms.

#### 2. Geospatial & Earth Observation Lineage Standards (ISO / OGC)
* **ISO 19115-1 / 19115-2 (`LI_Lineage` & `LE_ProcessStep`)** *(mandatory under EU INSPIRE)*:
  * *What it does:* Standardises geospatial lineage as an ordered sequence of `ProcessStep` records (`description`, `rationale`, `source`, `LE_Processing` algorithm, spatial resolution). National environment and mapping agencies already use this.
  * *Gap:* Inside `ProcessStep`, operation names are typically free text unless backed by a controlled vocabulary like yours.
* **OGC `openEO` Process Graphs & Process Catalogue:**
  * *What it does:* A JSON graph format with a standardised library of mathematical and spatial datacube operators. Remarkably, its operator granularity comes closest to your paper: e.g. `linear_scale_range`, `clip` (clamping to $[a,b]$), `aggregate_spatial` (polygon/zonal aggregation with a reducer), and `aggregate_temporal`.
  * *Gap:* Built for EO raster execution rather than SEEA EA concepts (no $X_{60}$ piecewise condition curves, HEAs/ecosystem subtypes, or thematic index aggregation).
* **GIScience Core Concept Transformation Vocabularies (`CCD` / `CCTV`, Kuhn & Scheider):**
  * *What it does:* Formal OWL ontologies describing GIS analytical operations (field vs. object, zonal aggregation, areal interpolation, support change).
  * *Gap:* Academic RDF reasoning tooling; far too heavy for practitioner indicator documentation.

#### 3. Official Statistics & Accounting Metadata (UN / Eurostat / DDI)
* **SDMX + VTL (Validation and Transformation Language) & GSBPM:**
  * *What it does:* Maintained by UNSD, Eurostat, OECD, etc. (SEEA EA's institutional home). **GSBPM** documents statistical production phases (far too high-level: *"5.5 Derive new variables"*, *"5.7 Calculate aggregates"*). **VTL 2.0** is a formal expression language for documenting indicator transformations and aggregations on statistical tables.
  * *Gap:* VTL works well once data are in tabular accounts, but does not naturally capture pre-accounting spatial ecology steps (plot $\to$ raster projection $\to$ EA polygon support).
* **DDI-CDI (Data Documentation Initiative – Cross-Domain Integration):**
  * *What it does:* A newer FAIR metadata standard explicitly designed to document step-by-step variable-to-indicator transformation pipelines across GIS, surveys, and official statistics.

#### 4. Ecology, Biodiversity & SEEA Platforms
* **ARIES for SEEA (`k.IM` / `k.LAB`, UNSD & BC3):**
  * *What it does:* Uses semantic ontologies to annotate concepts, units, and spatial/temporal scales, automatically assembling provenance graphs for ecosystem accounts.
  * *Gap:* Tightly coupled to the heavyweight `k.LAB` modelling engine; even ARIES does not offer a standalone, lightweight community vocabulary decomposing rescaling vs. aggregation order for external workflows.
* **GEO BON's *BON in a Box*:**
  * *What it does:* Documents biodiversity indicator workflows as modular **YAML pipeline specifications** linking R/Python steps via typed inputs/outputs—operationally a close cousin to `ecRxiv`.
* **I-ADOPT (RDA) & STATO (OBO Foundry Statistics Ontology):**
  * *What they do:* **I-ADOPT** (widely used in eLTER/ENVRI/EuropaBON) decomposes *what* a variable measures (property, entity, matrix, constraints), explicitly leaving *how it was computed* to provenance standards. **STATO** provides persistent URIs for statistical primitives (*weighted arithmetic mean*, *Winsorization*, *censoring*, *kriging*), which can be reused for method parameters.

---

### Trade-offs: Building on existing systems vs. your own (`ecRxiv`) system

Looking at `NINAnor/ecRxiv`'s `R/template.qmd`, `ecRxiv` currently records a single flat YAML string:
`SpatialAggregationPathway: Scale - Transform - Aggregate (length-weighted arithmetic mean) - Truncate`

Here is how the options compare:

| Approach | Strengths | Weaknesses / Risks |
| :--- | :--- | :--- |
| **A. Adopt a full external standard directly** *(e.g. W3C PROV / ISO 19115 XML / CWL)* | • Machine-actionable & FAIR out of the box.<br>• Handles branching workflows (like Pathways 8 & 9 in `aggregationPathways.png`) cleanly.<br>• Connects directly to EU/INSPIRE/EOSC infrastructure. | • **Way too heavy for ecologists** writing `.qmd` indicator reports.<br>• Obscures your paper's simple, memorable conceptual message.<br>• **Still lacks your SEEA EA operator terms**, so you have to define those anyway. |
| **B. Purely custom string notation** *(current Recommendation 1 in `manuscript.qmd`)* | • **Zero entry barrier**; immediately readable in text, tables, and `ecRxiv` fact sheets.<br>• Tailored 100% to diagnosing aggregation displacement.<br>• Full agile control by your team. | • **Flat strings break down quickly:** adding `[...]` brackets, `(municipalities)` scales, `(area-weighted mean)` methods, footnotes, and multi-indicator branching (Pathways 8–9) turns a neat shorthand into an unparseable mini-DSL.<br>• Reviewers from geo-informatics / official stats may criticise ignoring PROV / ISO 19115. |
| **C. Hybrid ("Controlled vocabulary + lightweight structured YAML mapped to PROV/ISO")** | • Keeps the **human-readable shorthand** for prose/tables *and* makes `ecRxiv` metadata clean, searchable, and validator-friendly.<br>• Positions your paper as supplying the **missing SEEA EA semantic vocabulary** that plugs *into* PROV / ISO 19115 rather than competing with them. | • Requires defining ~6–8 controlled step keywords and a tiny YAML list structure in `ecRxiv` instead of a single free-text line. |

---

### Practical suggestion for the manuscript & `ecRxiv`

A **Hybrid approach (Option C)** gives you the strongest position both scientifically in `manuscript.qmd` and practically in `ecRxiv`:

1. **In `manuscript.qmd` (Recommendation 1):**
   * Present your **controlled vocabulary of elementary operations** (the 3 rescaling sub-steps + spatial aggregation + thematic aggregation, plus optional spatial prediction/projection) as the core standardising contribution.
   * Present the linear string notation (`rel. → warp. → sp. agg. → clamp.`) explicitly as a **compact human-readable summary notation** for papers, tables, and quick comparison—and **avoid overloading it** with footnotes and nested parentheses.
   * Add **2–3 sentences bridging to existing metadata standards**: note that for machine-readable documentation, each step in a pathway corresponds directly to a `ProcessStep` in **ISO 19115 (`LI_Lineage`)** or an `Activity`/`Step` in **W3C PROV (`ProvONE` / `P-Plan`)**, with aggregation estimators optionally linked to ontologies like **STATO**. That immediately satisfies FAIR/informatics reviewers.

2. **In `ecRxiv` (`R/template.qmd` metadata):**
   * Consider evolving `SpatialAggregationPathway` from a free-text string into a **minimal structured YAML sequence** (from which `ecRxiv`'s `_common.R` can *automatically render* the compact string badge for the HTML table, while also allowing automated validation and future JSON-LD/`PROV` or ISO 19115 export):
     ```yaml
     aggregationPathway:
       - step: relativise
         spatialUnit: plot
       - step: warp
         method: piecewise-linear (X60)
       - step: aggregate_spatial
         fromUnit: plot
         toUnit: EA
         method: area-weighted arithmetic mean
       - step: clamp
     ```
   * That stays dead simple for R/Quarto authors, avoids string-parsing headaches during `ecRxiv` code review, and aligns cleanly with W3C PROV and ISO 19115 underneath.