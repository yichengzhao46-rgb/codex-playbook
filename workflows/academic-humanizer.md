# Academic Humanizer

Use this final editing pass within [PR-AUTH](pr-auth-academic-writing.md) for an explicit
`academic-humanizer` request or author-voice calibration of near-final academic prose. It applies
to manuscripts, theses, confirmation reports, and rebuttals. For review-only requests, return the
diagnosis in the requested format. For broader research review, use the standard PR-AUTH workflow.

## Inputs

- The passage to review or revise and, when provided, its section and target venue.
- Optional writing samples as pasted text or attached PDFs. Use passages the author wrote or
  published examples they designate as style references.
- The figures, tables, citations, and other supporting material the author has supplied or identified.

## Editing pass

1. **Check the evidence.** Apply PR-AUTH's meaning lock and scientific evidence audit before
   editing. Identify the strength and scope of each claim, including its measured quantity,
   comparison, conditions, organism or population, uncertainty, and evidence pointer. Record any
   unresolved claim or citation question for the author. Use [PR-CAL](pr-cal-evidence-calibration.md)
   to keep claims within the evidence corridor—preventing both overclaiming and unnecessary
   underclaiming—whenever claim strength is evaluated or adjusted. The strongest defensible wording,
   rather than the most cautious wording, is the target. PR-CAL calibration does not license stronger
   wording from precedent alone: the manuscript's own evidence determines the exact verb, attribution,
   and specificity.

2. **Set the section boundary.** Identify whether the target passage is Results, Discussion,
   or another section, and apply [PR-AUTH Stage 3](pr-auth-academic-writing.md)
   before style editing. For Results, preserve sufficient quantitative description, distinguish
   observations from patterns and bounded interpretations, and retain relevant literature citations
   when they explain an established function, assay, or directly comparable observation. Results
   need not be citation-free or interpretation-free. Keep three evidence levels distinct:
   (i) directly measured or experimentally tested effects, which should be stated directly at the
   level measured; (ii) interpretations supported by convergent evidence, which should retain the
   strongest conclusion warranted by that evidence; and (iii) untested mechanistic explanations,
   which must remain appropriately qualified or be flagged for Discussion. If a mechanism was
   directly tested, report the mechanistic conclusion at the level that the experiment establishes.
   Do not weaken a measured effect merely because a more detailed mechanism remains unresolved.
   Equally, do not expand a local interpretation into an untested mechanism, broad literature
   synthesis, or ecological implication. For Discussion, preserve the section's role in integrating
   findings, evaluating mechanisms and alternatives, comparing literature, and explaining
   implications. Retain the strongest defensible synthesis while distinguishing established
   observations from inferential mechanisms and unresolved alternatives. Apply PR-CAL in both
   directions: do not overstate the evidence, and do not dilute a well-supported conclusion into
   unnecessary agnosticism. Flag proposed movement between Results and Discussion separately; do
   not silently relocate substantive content during a style pass.

3. **Read for style.** Read the relevant sections of the supplied samples before rewriting. When the repository's [academic-writing sample library](../examples/academic-writing/README.md) is available, inspect its index and select a relevant profile such as [CORE-01](../examples/academic-writing/zhou-et-al-aerobic-methanotroph-dnra-reference.md). Treat sample profiles as section-specific rhetorical references, not as scientific evidence or phrase banks. Prefer passages that match the target's article type and the same manuscript section. Prefer
   passages that match the target's article type and the same manuscript section. Use Results
   samples to calibrate Results prose and Discussion samples to calibrate Discussion prose.
   Use author-written samples to calibrate personal voice and author-selected publications to
   calibrate the requested venue or section style. Identify useful habits such as sentence rhythm,
   paragraph openings, transitions, and placement of qualifiers. Apply them in fresh wording that
   fits the section and any applicable venue requirements. Draw scientific details solely from the
   target text and its supporting material. When a representative sample is unavailable, use
   restrained academic English and report that the style pass used the target section as its guide.

4. **Make targeted edits.** Replace stock openings, redundant transitions, clause-heavy sentences,
   and vague wording when the revision makes the point clearer. Keep disciplinary terminology and
   evidence-matched qualifiers. Do not add mechanical hedging (such as gratuitous `may`, `might`,
   `appeared to`, or `seems to`) to direct measurements, established patterns, or directly tested
   effects. Retain qualifiers when they express genuine uncertainty, indirect attribution, conditionality,
   or an unresolved mechanism. Do not change a claim's evidential tier as a style choice; when claim
   strength genuinely needs adjustment, apply PR-CAL and record the substantive change for author
   verification. Retain every citation, equation, number, unit, and figure or table reference, with
   each citation still supporting the same proposition. Put proposed changes to data, interpretation,
   or citation support in the review notes for author verification. Continue with wording edits whose
   meaning is clear.

5. **Compare with the original.** Apply PR-AUTH's meaning-diff check to the revised passage. Check
   that the same result, comparison, attribution, causal direction, and uncertainty are conveyed
   after splitting or reordering sentences. Check citation placement as well as citation presence.
   Check both directions: the revision must neither overstate the evidence nor dilute well-supported
   claims into overly tentative prose. Restore the original wording where an edit changes the evidence
   boundary without an approved scientific reason. Follow the
   [academic AI-writing integrity rule](../rules/academic-ai-writing-integrity.md) for recoverable
   file edits, author verification, and disclosure.

## Output

Return the revised passage in the requested language and a short note on substantive wording
changes and their reasons. Include author verification items when any remain. Apply the requested
markup or tracked-edit convention if one was specified.

Direct invocations in a workspace with this playbook available include:

> Run academic-humanizer on my Results section. Use the Results sections of the attached
> Nature Communications papers as style references and the supplied figures and tables as
> evidence. Check the Results–Discussion boundary, retain appropriate Results citations, and
> preserve the quantitative findings. Show the revision and explain consequential changes.

> Run academic-humanizer on my Discussion. Use the relevant Discussion sections of the attached
> PDFs as style references and the supplied figures as evidence. Show the revision and briefly
> explain the consequential wording changes.

## Validation examples

- **Author-sample pass.** The author supplies a near-final Discussion passage and a representative
  sample with short result sentences and a separate sentence for interpretation. Keep a bulk
  isotope result attributed to the whole coculture, retain its figure reference, and keep
  diffusible exchange framed as a possible explanation. The author sample guides sentence
  structure.
- **Published PDF references.** For a research manuscript Discussion with one research article
  and two review samples, use the research article's relevant sections to see how the authors
  connect results, controls, and interpretation. Draw on review sections to frame context or
  synthesize evidence where relevant.
- **Results boundary and citation.** A Results paragraph reports a measured metabolite
  difference and cites prior work for the established physiological role of that metabolite.
  Retain the concise citation and the quantitative observation, but do not infer an unmeasured
  interspecies flux. Flag any broader mechanistic explanation for Discussion.
- **Results interpretation.** Keep a concise statement that directly summarizes a measured
  community-level isotope response. Do not remove all interpretation from Results, but do not
  assign the bulk signal to a particular species without species-resolved evidence.
- **Directly tested response without mechanical hedging.** A high-O₂ perturbation produces a
  statistically supported decrease in a measured coculture response. State the measured contrast
  directly rather than writing that the response `appeared to` decrease or `might indicate` a
  decrease. Keep the interpretation at the measured coculture level; do not infer a specific
  interspecies carrier, flux, or species-specific response unless that was independently tested.
- **Section-matched style.** When revising Results, use Results passages as the primary style
  references; when revising Discussion, use Discussion passages. Do not transfer the rhetorical
  register of one section mechanically to the other.
- **Evidence question.** A bulk isotope measurement is cited for species-specific fixation. Flag
  the attribution for review and continue with safe wording changes elsewhere in the passage.
- **Routing control.** A request to recalculate isotope enrichment from a spreadsheet follows
  PR-DATA. A general scientific manuscript review follows PR-RSCH with the relevant PR-AUTH checks.

## Style and evidence rules

- **Balanced evidence calibration.** Preserve the strongest, clearest conclusion supported at the
  measured level. Avoid both unsupported certainty and unnecessary underclaiming.
- **No mechanical hedging.** When a Results passage reports a directly measured treatment response
  or experimentally tested perturbation with appropriate statistical support, state the observed
  response directly. Do not weaken it with gratuitous qualifiers such as `appeared to` or
  `might indicate`. Preserve genuine statistical uncertainty and keep unmeasured mechanisms,
  species attributions, and fluxes properly bounded.
- **Section-matched style.** When revising Results, use Results passages as the primary style
  references; when revising Discussion, use Discussion passages. Do not transfer the rhetorical
  register of one section mechanically to the other.
- **Evidence question.** A bulk isotope measurement is cited for species-specific fixation. Flag
  the attribution for review and continue with safe wording changes elsewhere in the passage.
- **Routing control.** A request to recalculate isotope enrichment from a spreadsheet follows
  PR-DATA. A general scientific manuscript review follows PR-RSCH with the relevant PR-AUTH checks.

This workflow is experimental pending use on author-approved manuscript excerpts. Its author-sample
and venue calibration procedure was adapted from
[AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer/blob/main/SKILL.md).
