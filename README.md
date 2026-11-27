# tachygraphic_ms_408
i named the test after stolfi bc hes a g


# A Medieval Latin Tachygraphic & Biomechanical Model of the Voynich Manuscript (Beinecke MS 408)

[![License: MIT](https://img.shields.io/badge/Code_License-MIT-blue.svg)](LICENSE)
[![License: CC BY 4.0](https://img.shields.io/badge/Paper_License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B_(Standard_Library_Only)-green.svg)](https://www.python.org/)

Reproducible structural analysis, biomechanical pen-ductus physics engine, 5-stage forward tachygraphic compiler, reverse Viterbi decoder, and adversarial falsification suite accompanying the research on Beinecke MS 408.

---

## Core Thesis & Epigraphic Scope

This repository presents a structural and cryptanalytic decipherment of the **writing system and encoding mechanics** of Beinecke MS 408 (encoded in the **Currier** transcription system).

The manuscript is written in a **customized medieval Latin tachygraphic shorthand**, a compressed abjad/syllabary closely allied to Tironian notation and late-medieval alchemical/apothecary shorthand, governed by **biomechanical pen-ductus efficiency**:

1. **Middle-Line Return Gravity & Stroke Conditioning:** The scribe prioritizes returning efficiently to the x-height middle line. Depending on whether the terminal stroke of a word exits on or off the middle line (and in which direction), the opening glyph of the following word is biomechanically constrained to select an allograph that both expresses the required phoneme and returns the nib to the middle line without clashing (an effect that disappears across physical line breaks when the pen lifts).
2. **Compressed Abjad / Triradical Skeletons (`[C1-V1-C2]`):**
   - Initial vowels are expressed; medial vowels are suppressed unless carrying a stressed diphthong.
   - Frequent lexical roots are compressed into triradical-style consonant skeletons (`concussion` -> `cnc`, `ability` -> `abl`, `water` -> `wtr`) and inflected with regular terminal suspension hooks (`-9`, `-89`, `-79`, `-am/-an/-ap`, `-ae/-ay`, `-oe/-oy`, `-az`).
   - Proclitic markers (`4-` = *in / cum / de / ad*) attach productively in linear prose (`14.5%`) while dropping out in cramped diagram labels/rings (`1.4%–3.3%`), a mechanism attested in medieval Latin alchemical shorthand.
3. **The Epigraphic Rebus Principle (How the Phonetics Were Unlocked):**
   - Just as ancient and medieval scripts spell out foreign names, proper nouns, or rare terms phonetically when standard logograms/contractions fail, a tachygraphic system must spell out rare ingredients and header titles phonetically, requiring its signs to retain strict phonetic values without arbitrary substitution.
   - By isolating the structural grammar *first* (`shorthand1–18`, `4and9`, `scribes1–5`, `blockade1–2`) and then isolating rare/uncompressed tokens in pharmaceutical jar labels, herbal `.1` titles, and zodiac rings (`danam.py`, `stolfi.py`), the phonetic core was derived blindly via Latin phonotactic and ductus constraints (`danam_frozen.py`, `danam_frozen3.py`) rather than guessed from running prose.

**What This Work Claims (and Does Not Claim):**
- **Claimed & Verified:** The complete internal mechanics of the script, its signary, ductus-driven allography, 5-scribe invariance, 4-slot morphological assembly, syllabic compression rules, and explicit label/title readings, verified cryptanalytically against Monte Carlo, length-stratified Markov, cross-linguistic, and genre null controls.
- **Explicitly Not Claimed:** A complete philological translation of all running prose. Like any lossy, highly compressed tachygraphic shorthand, `[C1-V1-C2]` prose skeletons exhibit systematic many-to-one ambiguity that requires domain specialists in 15th-century *antidotaria* and *ricettari* to disambiguate folio by folio.

---

## Quickstart & Corpus Tokenization Tiers

The entire pipeline runs on **pure Python 3.8+ standard library modules** (`ast`, `collections`, `itertools`, `json`, `os`, `pathlib`, `re`, `subprocess`, `sys`, `time`). No third-party packages (`pip install`) or external ML models are required.

### Corpus Tokenization Tiers (`voynich_parser.py`)
All scripts resolve `full_voynich.txt` relative to `Path(__file__).resolve().parent` and operate across two explicitly documented tokenization tiers:
- **Raw Delimited Corpus (`40,858` chunks / `9,174`–`9,611` types):** Every delimited Currier unit in `full_voynich.txt`, including damaged, uncertain, or high-ASCII scribal readings (`%`, `(`, `*`, `+`, `à`, `â`), used in broad forward-compilation sweeps (`forward2.py`, `stolfi.py`) so no candidate forms are pre-filtered.
- **Canonical Clean Alphanumeric Sub-Corpus (`38,364` tokens / `8,654` types):** Standardized via `voynich_parser.py` (`TAG`, `FOLIO` including rosette/foldout suffixes `(?:\d+)?`, and `VALID = ^[A-Za-z0-9]+$`) across `4,397` lines and `223` unique folio sides (`34,499` numbered prose tokens + `3,865` rosette, circular ring, and label tokens), stripping `1,331` damaged/uncertain glyph chunks so biomechanical and morphological statistics are never skewed by paleographic uncertainties.

### 1. Fast Core Verification Chain (~32 seconds)
Executes the **13 load-bearing scripts** in strict methodological sequence, from structural label anchoring, blind phonotactic sweeps, nib-lift pen physics, and 5-scribe invariance through forward compilation, grammar proofs, adversarial nulls, sample folio parsing, and construction-anomaly isolation, writing `CORE_12_VERIFICATION_LOG.txt`:

```bash
python core_13.py
```

### 2. Sample Folio Structural Parse (<1 second)
Runs the morpheme-level and ratio-bracketed (`[material + quantifier]`) structural readout of Folio 76 (`f76r` & `f76v`):

```bash
python 76r.py
```

### 3. Complete 101-Script Experimental Archive (~5.5 minutes)
Executes all 101 unique analytical scripts across 8 domain batches, generating individual batch logs (`log_batch1_core.txt` – `log_batch8_cribs.txt`), `reproducibility_log_master.txt`, and `MASTER_VERIFICATION_SUMMARY.md`:

```bash
python master_run_all.py
```

---

## Frozen Architecture v2.2 Overview (`key.txt`)

The canonical structural specification and locked lexical paradigms are documented in **`key.txt`**:

1. **Orthogonal 4-Slot Morphological Assembly (Stage 0):**
   `[Proclitic 4-] + [Root / 9- Prefix] + [+c/C/1c Derivational Switch] + [Case/Tense/Mood Hook]`
   - `9-` (left margin) = *con- / com- / cum-* (mutually exclusive with proclitic `4-`: `*49-` / `*94-` forbidden)
   - `4-` (left margin) = proclitic *in / cum / de / ad* (biomechanical upward launch shaft triggered after deep clockwise descenders `-9`, `-89`, `-79`)
   - `+c/C/1c` (medial switch) = derives participial/adjectival stems (`oh` *aqua* -> `ohc` *aquatus*, `ok` *coqu-* -> `okc` *coctus*), shifting terminal endings 10x–13x toward oblique plural `-89 / -79`
   - Terminal suspension hooks: `-9` (*-us/-um*), `-89` (*-is/-ibus/-ris*), `-79` (*-alis/-lis*), `-am/-an/-ap` (*-am* accusative nasal allographs), `-ae/-ay` (*-ae/-a*), `-oe/-oy` (*-o/-e/-i*), and `-az/-aZ` (*-atur/-ari/-are* passive jussive / infinitive verbal hook)
2. **Frozen Phonetic Core & Ductus-Conditioned Allographs:**
   - **Fixed Consonants & Clusters:** `c/C/T = t`, `k/K/g/G = c`, `h/H/ch/hc = qu`, `f/F/p = p`, `x = x`, `m/M = m`, `n/N = n`, `W = v`, `u_init = vi`, `u_med/U = i`
   - **Stroke-Vector Allography (84.8% deterministic prediction):**
     - `/s/` -> `#8` (word/prefix onset), `2` (before high crossbar `c = t`), `s/S` (elsewhere)
     - `/r/` -> `-8-` (medial/post-vowel loop), `j/J` (after `o/c` before front vowel), `z/Z/3` (coda tail)
     - `/l/` -> `I` (before consonant `s`), `1` (intervocalic bowl-to-bowl glide `o-1-o`), `7/l/L` (hooked onset/elsewhere)
     - `d` -> `d/l` (word-initial/intervocalic) vs. `0` (epenthetic gallows-to-hook transition loop in `ohd9`, `okd9`, `ds`, collapsing 82.9% of minimal pairs)
     - `9` -> `con-` (left margin), `o/to` or unspaced `W1-9#W2` compound boundary (medial), `-us/-um` (right-margin suspension)

---

## Core Verification Chain (`core_13.py`)

| # | File | Role | Key Verified Result |
| :--- | :--- | :--- | :--- |
| **01** | **`danam.py`** | Cross-Section Label Anchors | Isolates **120 label-to-herbal-line-1 pairs** using opaque glyph IDs prior to phonetic assignment. |
| **02** | **`danam_frozen.py`** | Blind Latin Phonotactic Sweep | Sweeps 4,752 secondary-glyph models across 58 rare/label targets; locks phonetic core at **98.3%** strict compliance (`MeanScore = 0.956`). |
| **03** | **`danam_frozen3.py`** | Pen-Ductus Allograph Engine | Predicts allograph choice from stroke entry/exit vectors at **84.8% (56/66)** accuracy (`/s/` 91.7%, `/l/` 83.3%, `/r/` 80.0%). |
| **04** | **`blockade2.py`** | Line-Break Kinetic Reset Physics | Same-line minim-bridge boost (**+25.2%**) collapses to **-0.6%** across line breaks when the quill lifts; gallows return to x-height **61.3%** (`0.0%` double-gallows clash across 17,646 transitions). |
| **05** | **`investigation2.py`** | 5-Scribe Invariance & Long Tokens | Confirms identical script mechanics across all **5 Davis scribes** (`Currier A/B`); resolves **42/50 (84.0%)** of top long types and **1,201/1,345 (89.3%)** of long tokens. |
| **06** | **`forward3v2.py`** | 5-Stage Forward Compiler Ablation | Monotonic progression from **16.9%** (Stage 0) -> **66.9%** (`87/130` verbatim hits at Stage 4) vs. **4.7%** scrambled-key mean (`p = 0.0000`). |
| **07** | **`grammar2.py`** | Orthogonal 4-Slot Case Grammar | Proves `+c/C` stems exhibit **45.8%** same-ending concord (`+9.9%` over null) and `sal` stems lock at **0.0%** `4-` prefixing. |
| **08** | **`scope.py`** | Postpositive Quantifier Syntax | Audits **241** `5-` quantifier tokens (`5c89/5c9`), proving left-neighbor (`t-1`) material attachment and oblique plural agreement. |
| **09** | **`attempted_murder2.py`** | Length-Stratified Markov Nulls | Separates real MS 408 (**14.2%**) from length-matched Markov fake-Voynich (**2.4%** mean, **5.0%** max) and stem-scrambled controls (**8.1%** mean) on tokens >= 6 glyphs. |
| **10** | **`genres.py`** | Historical Genre Discrimination | Four mismatched 4-syllable scholastic panels (*Anatomy*, *Compound Pharma*, *Alchemy*, *Regimen*) flatline at **3–5/40 (7.5%–12.5%)**. |
| **11** | **`folios2.py`** | Corpus-Wide Semantic Audit | Tracks `e3c89` (*ad tertias*, boil down to 1/3): **8/8 (100%)** co-occurrence with both heat and liquid contexts. |
| **12** | **`76r.py`** | Full-Folio Structural Parse (`f76r/v`) | Maps **67.3%** (`f76r`) and **63.9%** (`f76v`), reaching **72.0%** across the `f76v.30–41` ratio-balanced reduction sequence. |
| **13** | **`stolfi.py`** | Epigraphic Rebus Anomaly Isolation | Separates **300** construction-anomalous types (`score >= 15.00`, e.g., `fa19s`, `esais`, `u1cU9`) from the **296** common prose baseline types where standard compression switches to explicit phonetic spelling. |

---

## Citation

If you use or build upon this code, structural grammar (`key.txt`), or ductus model, please cite:

```bibtex
@misc{redder2026voynich,
  author       = {Redder, Joseph},
  title        = {Structural & Paleographic Audit of MS 408},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24588062},
  url          = {[https://doi.org/10.5281/zenodo.24588062](https://doi.org/10.5281/zenodo.24588062)}
}
```

---

## License & Attribution

- **Source Code (`*.py`):** Licensed under the [MIT License](LICENSE).
- **Research Paper (`*.pdf`), Documentation (`README.md`), and Derived Structural/Phonetic Tables (`key.txt`):** Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
- **Transcription Corpus (`full_voynich.txt`):** Currier transcription of Yale Beinecke MS 408 (standard public research transcription).
