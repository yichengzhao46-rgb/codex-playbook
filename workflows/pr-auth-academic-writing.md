# PR-AUTH Academic Authorship and AI-Writing Risk Workflow

Use this specialist checklist under `PR-RSCH` when revising manuscripts, thesis or
confirmation-report chapters, proposals, or other academic prose where scientific
validity, institutional academic style, author-specific voice, and formulaic or
AI-like writing patterns all need to be controlled.

`PR-AUTH` is **not** a PR class. The authoritative object remains academic prose,
so the primary class is normally `PR-RSCH`.

## Governing priority

Apply the following precedence. Lower-priority goals must never override a
higher-priority requirement.

1. Scientific validity and evidence boundaries
2. Institutional and disciplinary academic-writing requirements
3. Author-specific academic voice and information density
4. Formulaic / AI-writing risk reduction

Never change claim strength, evidence attribution, species attribution, numerical
meaning, causal interpretation, citation relationship, or unresolved uncertainty
merely to reduce an AI-detector score or make prose appear more human-written.

## Authoritative references

For PolyU research writing, use both:

- the repository's `PR-RSCH` validation gate and evidence-boundary rules; and
- PolyU English Language Centre, **Academic Writing Style Guide**:
  https://elc.polyu.edu.hk/RPg/wr_guidelines_style.htm

Where a local assignment prompt, supervisor instruction, journal guide, rubric,
or project-specific rule conflicts with a generic style preference, follow the
more specific authoritative instruction unless it would violate scientific
accuracy or research integrity.

## Author-voice final pass

Use [academic-humanizer](academic-humanizer.md) for explicit invocations and near-final
author-voice calibration. Run the meaning lock and evidence audit before rewriting and use
the meaning-diff validation below to check the result.

For reusable, section-matched style references, consult the [academic-writing sample library](../examples/academic-writing/README.md). Sample profiles document rhetorical structure and writing conventions; they do not supply evidence for the manuscript under review. Apply the target manuscript's data, evidence boundaries, journal instructions, and PolyU requirements first. See [CORE-01](../examples/academic-writing/zhou-et-al-aerobic-methanotroph-dnra-reference.md) for a Bath-focused methanotroph research article and its explicit Results–Discussion boundary cautions.

## Stage 1 — Meaning lock

Before rewriting, identify and lock the following where present:

- numerical values, units, statistical results, sample sizes, and time points;
- experimental groups, conditions, controls, and interventions;
- organism / species attribution;
- figure, table, section, and supplementary references;
- citations and which claim each citation supports;
- direct observations versus interpretations versus mechanistic inferences;
- uncertainty, limitations, unresolved controls, and alternative explanations.

If a proposed wording change alters one of these, treat it as a scientific edit
and return it to `PR-RSCH` review rather than silently accepting it as style work.

## Stage 2 — Scientific evidence audit

Classify material claims as one of:

- directly observed or experimentally verified;
- supported by multiple converging observations but not directly isolated;
- source-backed contextual knowledge;
- inferred or transferred by analogy;
- unresolved, speculative, or not checked.

Check that verbs and certainty match the evidence category. In particular, do
not replace cautious interpretations with causal or species-specific claims unless
the corresponding direct test exists.

### Quantitative consistency and false-conflict prevention

Before flagging two numerical statements as contradictory, establish that they
refer to the same quantitative object on the same basis. Check, where applicable:

- analyte or response variable;
- sample, treatment, replicate set, and time point;
- direct measurement versus transformed or derived quantity;
- numerator, denominator, sample mass, total-carbon basis, biomass basis, protein
  normalization, volume basis, or other sample-specific normalizer;
- background subtraction, blank correction, baseline correction, or natural-
  abundance correction;
- unit conversion, percentage versus fraction, logarithmic or isotopic notation,
  and rounding;
- whether two values are alternative mathematical representations of the same
  measurement rather than independent measurements.

Do not infer a data conflict merely because values differ numerically across
representations or derived metrics. Reconstruct the stated conversion or formula
first when the document provides enough information. If the required source data,
normalizer, or formula is unavailable, classify the item as **unresolved / needs
verification**, not as a confirmed contradiction.

For derived absolute quantities, inspect all quantity-dependent terms before
comparing magnitudes. A small difference in a concentration, fraction, enrichment,
or atom percentage can produce a non-zero absolute amount when multiplied by a
sample-specific mass or total content. Conversely, similar relative values can
produce different absolute amounts when sample totals differ.

Isotope example: `δ13C`, `atom% 13C`, and background-corrected absolute `13C
excess` are related but not interchangeable reporting layers. `δ13C` and `atom%
13C` can represent the same isotopic composition in different notation, whereas
absolute `13C excess` additionally depends on the amount of carbon in the analyzed
sample and the selected background correction. Do not classify these as mutually
inconsistent until the conversion, sample identity, total-carbon basis, and
background are aligned.

Use severity labels conservatively:

- **confirmed conflict** only when values remain incompatible after matching the
  same sample, basis, transformation, units, and calculation definition;
- **apparent discrepancy** when the mismatch may be explained by a different
  representation, denominator, normalization, or derived calculation;
- **needs source-data verification** when the manuscript alone cannot resolve the
  relationship.

If reconstruction requires raw data or deterministic recalculation, route the
item to the `PR-DATA` validation gate before escalating its scientific severity.

For Bath-RP / MOB-EET work, preserve the existing `PR-RSCH` constraints: do not
infer RP-specific carbon fixation from bulk community isotope incorporation, do
not assign mixed-community ATP/NAD(H) to RP, do not convert metabolite depletion
into a confirmed Bath-to-RP flux, and do not call a conductive-material response
DIET without the required evidence.

## Stage 3 — Section function and Results–Discussion boundary audit

Identify the target section and its rhetorical function before editing. Apply the target
journal's instructions where available. Do not assume that Results must be citation-free
or interpretation-free, and do not treat every interpretive sentence as Discussion.

### Results: describe the data and interpret within the evidence

The Results section should:

- report the observations that matter to the paper's central argument, with sufficient
  quantitative detail: measured values or ranges, direction and magnitude of change,
  relevant comparisons, conditions, time points, variability, and statistical support;
- identify the principal patterns across treatments, time points, populations, or
  measurements rather than narrating every plotted value or listing every gene;
- state concise conclusions that follow directly from the presented data;
- include a brief local interpretation when it helps explain what the observed pattern
  means at the level actually measured.

Do not reduce Results to a raw data inventory. A Results paragraph may move from a
specific observation to a pattern and then to a bounded interpretation. The interpretation
must not exceed the measurement's resolution or the experiment's causal power.

### Literature citations in Results

Citations are permitted in Results when they serve the immediate interpretation of the
current experiment. Appropriate uses include:

- establishing a known biochemical or physiological function relevant to a measured
  marker, metabolite, pathway, inhibitor, or gene;
- briefly explaining the biological basis of an assay or experimental comparison;
- giving concise precedent for a directly comparable observation;
- providing the minimum context needed to understand why a particular result matters.

A citation in Results must support the specific statement to which it is attached.
Keep the citation attached to the same proposition during editing. Do not remove a
citation merely because it appears in Results, and do not use a citation as a substitute
for reporting the current study's data.

Keep literature context selective. A long survey of previous studies, extended
comparison of competing mechanisms, or broad ecological synthesis normally belongs
in Discussion.

### What belongs primarily in Discussion

Develop the following mainly in Discussion:

- why the observed pattern may have occurred when the cause was not directly tested;
- mechanistic explanations that integrate several findings but remain inferential;
- extended comparison with previous studies, including agreement, disagreement, and
  differences in experimental systems;
- alternative explanations and unresolved causal routes;
- broader ecological, theoretical, or biotechnological implications;
- a systematic assessment of limitations and future experiments.

A short qualification may remain in Results when it is necessary to prevent a
misinterpretation of the data. Do not move every caveat mechanically to Discussion.

### Do not impose a blanket ban on mechanisms in Results

When an experiment directly tests a mechanism, its result may and should be reported
in Results. Examples include a validated knockout/complementation test, a specific
inhibitor response with appropriate controls, a substrate-rescue experiment, or a
directly measured electron-transfer response. Report what the experiment establishes;
reserve broader mechanistic integration and implications for Discussion.

### Placement test

For each interpretive sentence, ask:

1. Does it state what the current observation shows at the level measured?
   If yes, it can remain in Results.
2. Does it explain an untested cause, combine several observations into a broader
   mechanism, or generalize beyond the tested system?
   If yes, move the explanation to Discussion or recast it as a clearly bounded
   interpretation.
3. Does it use literature only to explain a relevant established function or a
   directly comparable observation?
   If yes, a concise citation may remain in Results.
4. Does it develop a broad literature comparison or ecological implication?
   If yes, reserve it for Discussion.

Do not relocate substantive text silently during a style pass. Flag proposed
Results-to-Discussion moves separately for author review.

### Bath–RP / MOB-EET application

Apply the following measurement-specific boundaries when reviewing this project:

- Bulk ¹³C-HCO₃⁻ incorporation supports a community-level inorganic carbon
  incorporation conclusion; do not assign it to RP without species-resolved evidence.
- Lower residual H₂, formate, or acetate concentrations describe altered net
  extracellular metabolite pools; they do not alone establish production rates,
  partner uptake, or Bath-to-RP flux.
- Bulk ATP and NADH/NAD⁺ measurements describe the measured coculture-level state;
  do not assign them specifically to Bath or RP.
- Transcript abundance supports a transcriptional response or candidate pathway
  involvement, not pathway flux or functional activity by itself.
- A high-O₂ response may be described as an oxygen-dependent change in coculture
  performance; do not state that O₂ directly inhibited MIET unless that route was
  specifically tested.

These boundaries must not make the review excessively conservative. Use the
strongest and clearest conclusion that the actual evidence supports, while keeping
species attribution, causality, and mechanism at the correct level.

## Stage 4 — PolyU academic-style audit

Apply the PolyU ELC principles of formal, precise, clear, objective, and
well-organised academic writing.

### Avoid or repair when inappropriate

- informal phrasal verbs when a precise academic verb is available;
- colloquial expressions and conversational intensifiers;
- clichés and stock phrases that add little information;
- repetitive sentence-initial connectives;
- rhetorical questions in formal academic prose;
- run-on expressions such as `etc.` and `and so on` when they leave the set
  unspecified;
- informal contractions;
- unnecessary first-person `I`; use discipline-appropriate `we` only when it is
  rhetorically justified;
- awkward negative constructions when a clearer positive equivalent exists;
- vague terms such as `thing`, `something`, or an unspecified `someone`;
- ambiguous pronouns, especially unclear `it`, `this`, `these`, or `they`;
- subjective, emotional, or evaluative wording that is not evidence-based.

Do not apply these as blind word bans. Preserve standard disciplinary usage and
choose the clearest construction for the actual rhetorical function.

### Claim-strength and hedging gate

Flag unsupported certainty markers such as:

- `clearly`, `obviously`, `certainly`, `undoubtedly`, `definitely`, `absolutely`;
- categorical `always`, `never`, `every`, or `all` where the evidence is bounded;
- `prove`, `demonstrate`, or equivalent causal language when the evidence only
  supports association or interpretation.

Prefer evidence-matched devices where appropriate, including:

- verbs: `suggest`, `indicate`, `imply`, `appear`, `seem`, `tend`;
- modals: `may`, `might`, `could`, and context-appropriate `can`;
- bounded qualifiers such as `primarily`, `generally`, `likely`, `possible`, or
  `consistent with`.

Do not add hedging mechanically. Direct measurements and established procedural
facts should remain direct when uncertainty is not present.

## Stage 5 — Authorship and information-density audit

The goal is not to make academic writing informal. The goal is to make the prose
traceable to the researcher's actual evidence and reasoning.

Flag paragraphs that rely heavily on:

- generic significance statements that could fit many unrelated studies;
- repeated structures such as `These findings suggest that...`;
- stock transitions such as repeated `Moreover`, `Furthermore`, `In addition`,
  `Taken together`, `Notably`, or `Interestingly`;
- highly uniform sentence lengths or repeated grammatical frames;
- vague nouns such as `findings`, `mechanisms`, `interactions`, or `implications`
  where the actual observation can be named;
- polished but low-information summary language;
- paragraphs that state an interpretation without identifying the observations
  that support it.

Prefer the pattern:

`specific observation(s) -> relationship among evidence -> bounded interpretation`

Increase research specificity by naming the relevant condition, comparison,
measurement, temporal pattern, or converging evidence when that information is
already supported by the source text.

## Stage 6 — AI-writing risk classification

Do not report an invented probability of AI authorship. Use a qualitative
formulaic-writing risk classification instead:

| Level | Interpretation | Default action |
| --- | --- | --- |
| A | research-specific, natural academic prose | keep |
| B | minor formulaic wording | optional edit |
| C | noticeable repetition or generic framing | revise selectively |
| D | strongly formulaic, over-smoothed, or low-specificity prose | priority rewrite |
| E | pervasive template structure with weak author-specific reasoning | deep restructure |

AI-detector outputs, including institutional detector reports, are external
signals only. They must not be treated as proof of authorship and must not
supersede scientific or academic-writing requirements.

## Stage 7 — Evidence-preserving rewrite

For each revised paragraph:

1. retain the locked scientific content;
2. remove only genuine style, clarity, repetition, or authorship problems;
3. strengthen specificity using information already supported by the document;
4. vary sentence architecture only where it improves clarity or emphasis;
5. keep disciplinary terminology stable;
6. preserve the original evidence boundary and uncertainty level.

Avoid thesaurus-style synonym replacement, random sentence inversion,
intentional grammatical errors, artificial burstiness, or any other tactic whose
sole purpose is to bypass an AI detector.

## Stage 8 — Meaning-diff validation

Compare original and revised versions and explicitly check:

- claim strength unchanged unless separately approved by `PR-RSCH`;
- numerical and experimental meaning unchanged;
- causal direction unchanged;
- species attribution unchanged;
- citations still support the same proposition;
- no new mechanism or conclusion introduced;
- no limitation or alternative explanation removed accidentally.

If any item changes, record it as a substantive scientific revision rather than
an authorship/style edit.

## Recommended audit output

Use a table with at least:

| Section | Paragraph | Scientific status | PolyU style | Authorship risk | Main trigger | Action |
| --- | --- | --- | --- | --- | --- | --- |

For changed high-risk paragraphs, provide:

- the exact problem;
- the evidence that must remain locked;
- the revised wording;
- a short meaning-diff note.

For quantitative issues, distinguish explicitly among **confirmed conflict**,
**apparent discrepancy**, and **needs source-data verification**; do not collapse
all three into a high-severity inconsistency label.

## Completion criteria

- Scientific validity takes precedence over detector-related goals.
- PolyU / local academic-style constraints have been checked where applicable.
- Formulaic-writing risk is reported qualitatively, not as a fabricated AI
  probability.
- Revised prose is more specific to the actual study rather than merely more
  lexically varied.
- Every substantive wording change passes the meaning-diff validation.
- Quantitative conflict labels have passed the same-basis and derived-metric
  checks before severity is assigned.
- External AI-detector results, if supplied, are treated only as locations for
  additional review rather than as definitive evidence.
