# General IEEE Paper Writing Rules
**Status:** Shared baseline, version 1.4 (2026-12-30)  
**Applies to:** IEEE journal/conference manuscript drafting unless overridden by verified venue requirements or an approved paper-specific rulebook.  
**Canonical repository:** `enpaulson2/Paper-Writing-Rules`

## 1. Evidence, correctness, and editorial priority
1. The latest explicit author decisions and the actual scientific record take precedence over any sample paper's wording or formatting.
2. Do not introduce invented numerical results, baselines, equations, assumptions, citations or references. Do not infer experimental conditions from plots when the provenance is unknown.
3. State what the model actually optimizes, including variable scope, constraints, coordination assumptions and evaluated metrics.
4. Distinguish evidence from simulations, mathematical proof, modeling assumptions and future possibilities.
5. Maintain a change log in the relevant paper repository for substantive editorial and technical decisions.

## 2. Academic language
1. Avoid *must, can, will, shall* in ordinary research prose. Prefer *should, would, may, could* only for genuinely conditional or uncertain statements. Use direct declarative present tense for established mathematical statements and implemented algorithm operations.
2. Avoid rhetorical fillers and generic transitions (e.g., “Nowadays,” “It is worth noting,” “Overall,” “Together”). Organize paragraphs around a single technical point.
3. Do not claim “optimal,” “guaranteed,” “significant,” “state-of-the-art,” “robust” or “scalable” without proof, appropriate statistics or explicit evaluation.
4. Expand and define technical acronyms at first use in the abstract and again at first use in the main text; use consistent terminology and notation throughout.
5. Write the paper's actual technical contribution, not a marketing claim or a generic methodological summary.

## 3. Introduction, Related Work, and contributions
1. Lead from a well-supported system context to a specific research challenge, then establish a narrow, documented research gap and distinguishable contributions.
2. Organize Related Work by problem/method category rather than a chronological catalogue.
3. Characterize key prior works by objectives, decision variables, architectures, assumptions, methods and relevant guarantees. Differences of scope are not necessarily deficiencies.
4. Use a comparison table when it helps demonstrate methodological distinctions; verify every cell against original publications.
5. Cite sources next to claims they support. Group related citations selectively, with individual treatment of important technical contrasts.
6. Each contribution should map to a substantive, demonstrable part of the model, method, proof or retained evaluation.

## 4. Complete IEEE bibliographic metadata
1. Use the official IEEE abbreviated journal and conference-proceedings names consistently and format references with the appropriate IEEE bibliography style, typically `\bibliographystyle{IEEEtran}`.
2. **Journal articles:** list verified authors, published title, standard journal abbreviation, volume, issue, page range or article number, **publication month**, and **publication year**, where assigned. The month and year follow the first-online convention in item 4.
3. **Conference papers:** list verified authors, title, standard abbreviated proceedings venue, actual conference **city and country**, **month and year**, and page range or article number where available; include exact event dates when verifiable and useful.
4. Use the **first-online month and year** together with the final volume, issue and pages. When the final issue is assigned and its month falls in the **same year** as the first-online date, the issue month may be used instead (for example, online in Oct. 2026 and issued in Dec. 2026: Dec. 2026). If the issue falls in a later year, keep the first-online month and year. If the first-online date is not verified, use the issue date and record this in the revision tracker. Label genuine early-access references explicitly and do not manufacture unassigned fields.
5. Protect acronyms (such as `{LEO}`, `{IoT}` and `{SCA}`) in BibTeX article titles. Avoid duplicated entries and inconsistent citation keys.
6. **DOI:** show it only for the authors' own early-access papers, which have no volume or pages yet. Do not invent or duplicate DOI strings.
7. Audit reference author/title/date/venue metadata against a credible publisher or conference record. Prior bibliographies serve as starting points, not unquestionable sources.
8. Cite IEEE publications only. Do not cite arXiv; use the published IEEE version.
9. Print author names in full when consecutive references share the same authors (no dashes): `CTLdash_repeated_names = "no"` in IEEEtran.

### Typical IEEE journal reference format
A. B. Author and C. D. Author, “Article title,” *IEEE Trans. Wireless Commun.*, vol. xx, no. x, pp. xxx–xxx, Mon. YYYY.

### Typical IEEE conference reference format
A. B. Author and C. D. Author, “Article title,” in *Proc. IEEE Global Commun. Conf. (GLOBECOM)*, City, Country, Mon. YYYY, pp. xxx–xxx.

These are formatting placeholders, not actual publications.

## 5. Mathematics and algorithm writing
1. Introduce all symbols, indices, units and relevant assumptions before formal use.
2. Explain the meaning of the objective, constraints, approximation and update mechanism without paraphrasing every equation.
3. Distinguish exogenous measurements and fixed algorithm inputs from decision-dependent quantities.
4. Assert convergence, complexity and optimality properties only with justified derivations, proof or explicitly supported conditions.
5. Punctuate displayed equations as part of the sentence: use a comma, not a period, when the text continues with "where".
6. Preserve internal coherence among the system model, optimization problem, algorithm and evaluation.

## 6. Evaluation and figures
1. Specify the actual compared methods, varied parameters, metrics and assumptions. Describe empirical trends precisely.
2. For each result figure, discuss the independent variable, observed pattern, relevant benchmark and defensible technical explanation.
3. Never insert unverified numerical improvements or unexplained causal claims.
4. Figures, tables and algorithms require meaningful captions, correct references and readable formatting.
5. Verify simulation parameter provenance and metric definitions; identify unresolved details instead of fabricating them.
6. Use a white background and no title inside the drawing; the caption is the title. Place each figure near the text that discusses it.

## 7. Journal preparation
1. Follow the target publication's current official LaTeX class, manuscript structure and submission requirements.
2. Use accepted manuscripts as style references only; do not transfer their technical data or unsupported claims.
3. Review compiled output for equation width, figure path accuracy, labels, bibliography, page count and typography.

## 8. Paper-specific adaptations
Create a distinct file for each paper under a journal folder such as `IoT_Journal/`, `TWC/`, `TCOM/` or `TAES/`. State the exact working title, method, network scenario, reviewer constraints, allowed changes, evidentiary boundaries, page target and journal-specific reference policy. For a new manuscript, review and approve the adapted rules before substantial rewriting.

**Existing paper-specific rulebook:** [Adaptive Block SCA Writing Rules](IoT_Journal/Adaptive_Block_SCA_Writing_Rules.md).


## 9. Sentence-by-sentence editorial and technical review (2026-11-27)
1. Review each sentence for grammatical correctness, subject–verb agreement, tense, technical precision, unnecessary repetition, unambiguous referents and IEEE-appropriate academic tone.
2. Record **original sentence**, **recommended revision**, **reason**, and **technical implication** for each nontrivial change. Do not silently change scientific meaning.
3. Assign every Introduction sentence a purpose: system context, technical limitation, specific gap, problem scope, method motivation, contribution or transition that advances the argument. Remove or relocate material with no defensible role.
4. Test Introduction and Abstract claims against the **exact current manuscript title**, modeled quantities, optimization variables, algorithm and evidence; do not expand the claimed scope to match a generic topic.
5. Review paragraph order for causal and logical continuity. Ensure that each limitation motivates a modeled design choice rather than an unaddressed general challenge.
6. Check that each acronym is defined once in the abstract and once in the main text, with consistent later abbreviations; retain a distinct symbols register to prevent one symbol serving unrelated meanings or redundant symbols for the same quantity.
7. Before accepting edits, inspect local context (preceding and following sentences), citations and cross-references so a grammatical rewrite does not introduce an unsupported claim.
8. Use a review-first workflow: propose and verify modifications before committing; preserve user/Overleaf edits and record the source commit SHA.

## 10. End-to-end mathematical consistency gate (2026-11-27)
1. Build an inventory of sets, indices, constants, inputs, states, decision variables, optimization iterates and evaluation metrics, including definitions, domains and units.
2. Trace each quantity from its initial definition to the channel/SINR model, objective, constraints, surrogate, algorithm pseudocode and evaluation; flag unused, undefined, multiply defined or inconsistently indexed symbols.
3. Verify dimensional consistency, summation domains, active-link masks, time/slot indices, interference contributors, normalization ranges, noise units and link feasibility.
4. Separate exogenous measurements/fixed weights from power-dependent rates and interference; verify that derivatives and optimization variables respect that distinction.
5. Check every transformation or bound algebraically, including inequality direction, equality conditions, convexity/concavity, gradients, constraint feasibility and the domain of approximations.
6. Verify block updates against the original problem, proximal/regularization definitions, algorithm ordering, initialization, termination and the assumptions needed for any monotonicity or convergence claim.
7. Check whether the stated evaluation metric is actually computed by the described model; identify provenance gaps rather than inventing missing equations, data or experiments.
8. Classify issues as editorial, notation-only, derivation correction or scientific/model change; require explicit author review before changing assumptions, mathematics, experimental settings or claims.


## 11. Author rule set PW-01 to PW-38 (updated 2026-12-28)
These rules were merged from a paper-level rulebook and apply to all manuscripts. Their IDs are kept because revision trackers cite them. If they conflict with sections 1-10, these rules apply.

| ID | Rule |
| --- | --- |
| PW-01 | Align title, abstract, research gap, contributions, model, algorithm, results and conclusion around the same actual scope. |
| PW-02 | Write a self-contained abstract covering problem, gap, method and supported findings. Track acronym first use independently in abstract and main text; avoid unused one-off abbreviations. Open the abstract with the core method or problem area of the paper, then link it to the application and its difficulties. Keep it to about 170 words. |
| PW-03 | Distinguish inputs, estimated quantities, decision variables, assumptions and implementation behavior. Use one precise term for each concept across text, equations, tables, captions and algorithms. Avoid vague references such as "both cases", "the second effect", "this combination" or "such errors": repeat the specific noun. Identify who transmits, who receives and who computes, and define each named technique in one phrase at first use. |
| PW-04 | Define symbols, index domains, dimensions, units and timing at first use. Avoid symbol collisions and use dimensionally valid normalization. |
| PW-05 | State the hypotheses and validity domain of every theorem, bound and guarantee. Editorial consistency, conditional mathematical validity and empirical verification are different statuses. |
| PW-06 | Limit performance claims to evaluated conditions. Do not infer unmeasured causal mechanisms from plots or claim universal superiority, robustness, optimality or integrity guarantees without adequate evidence. Describe probabilistic bounds as coverage at the prescribed risk, not as deterministic requirements, and present an untested benefit as an intended role. Search every draft for must, can, cannot, will and shall. |
| PW-07 | Make algorithms, equations, proofs and diagrams describe the same sequence, information availability, approximation and stopping rule. The stated optimization problem matches what the algorithm computes. If a variable is fixed or approximated by the algorithm, fix it in the formulation or state the approximation, and do not imply joint optimality. |
| PW-08 | Define plotted metrics, averaging populations, evaluation horizons, initialization/warm-up, units, thresholds and benchmark settings sufficiently for reproduction. Never invent missing settings or data. |
| PW-09 | Explain fair-comparison limitations, including different information, temporal priors, feasible sets, calibration and computational budgets. If methods use different alert or rejection rules, also report the raw events before those rules are applied. |
| PW-10 | Recheck numerical gains and every affected table, caption, discussion passage, abstract and conclusion whenever evaluation ranges or figures change. Separate illustrative/extrapolated data from actual experiments. |
| PW-11 | Target 30–35 relevant references and at least five relevant author publications, following the author's established preference. Prefer IEEE Transactions/Magazines; exclude MDPI/Elsevier. Do not pad citations. |
| PW-12 | Verify references against primary publication records. Follow the author's first-online date convention, with the same-year issue-month option in Section 4, item 4; distinguish this date from final issue metadata, do not infer it from a DOI year, and avoid duplicate DOI rendering. Use citation keys rather than hard-coded reference numbers. |
| PW-13 | Use normal IEEE template formatting without gratuitous bold emphasis. Preserve approved figure/table locations and mathematical meaning; propose substantive changes for author review. |
| PW-14 | Give every individual revision its own tracker row: source comment or issue, location, before, after, rationale, status and commit. Do not highlight or strike through text in the paper or in review copies; record changes in the tracker only (author decision, 2026-12-22). |
| PW-15 | Respect author section locks and explicitly list deferred issues. An author lock does not certify technical verification. Check current GitHub HEAD before applying approved changes. |
| PW-16 | Verify full compilation and inspect the PDF for equation/table widths, captions, references, numbering and page count. Report exactly which checks ran; a source edit or isolated compile is not a full-document compile. |
| PW-17 | End the Introduction, after the contributions, with a short paper-organization paragraph. Cite every later section through automatic references. |
| PW-18 | Do not print square boxes (QED symbols) at the end of proofs. In IEEEtaes.cls, set `\renewcommand{\IEEEQED}{}` in the preamble. |
| PW-19 | Spread citations to the authors' own papers across the manuscript. Cite each one where it supports a specific statement, not several in one sentence or list, so that they do not appear as a consecutive block in the reference list. Place the last of them 3-4 positions before the final reference (for example, [26] or [27] of 30). Check the compiled list. |
| PW-20 | Do not name authors in the running text when reviewing prior work (no "Surname et al. [x]"). Write "the authors in [x]", "the work in [x]", or "... was proposed in [x]", and vary the form. Names of established methods, such as Gauss-Markov or Kalman, are allowed. |
| PW-21 | Write the Conclusion in the past tense, including subordinate clauses: what was investigated, formulated, derived, developed and observed. The future-work sentence is the only exception (for example, "Future work could consider ..."). |
| PW-22 | Do not put numerical results in the Abstract: no percentages, factors, error values, runtimes or sample sizes. State the findings in words, within the evaluated conditions, and report the numbers in the results section. |
| PW-23 | Do not use one global benchmark subsection. Divide the results into subsections by question (for example, analysis of the proposed method, protection levels, availability), and name the benchmarks used in each one near its beginning. Do not open a subsection with a benchmark list: first state what is measured and in which aspects the benchmarks differ. Refer to benchmarks by name only, without labels such as B1 to B5. Do not announce ablations; state what each one isolates. Give the reason when a benchmark is omitted or only one is shown. Group the figure panels in the same order, and do not mix panels with and without benchmarks unless the caption makes this clear. |
| PW-24 | Give all result plots the same axis size and scale (scale by a common factor, not by total width), align panels in a row, center subcaptions, and include a legend in every plot. Enlarge the panels of a two-panel row to fill the text width. Draw a single-panel figure at the full column width, not at the size of a subfigure, with labels, markers and legend readable at the printed size. Redraw it from the stored results at the final size instead of stretching the image. Keep the white space small: between panels, between a panel and its subcaption, and between a caption and the following text, table or heading (about 8 pt, set once in the preamble for all floats). Avoid stretched gaps before headings (`\raggedbottom`). |
| PW-25 | Write technically. Do not use signposting sentences that only announce what the text will do (for example, "The following subsection reviews ..." or "This subsection uses ..."). End a paragraph with its technical consequence, and link ideas through mechanisms, causes and quantities. Two exceptions are allowed: the paper-organization paragraph (PW-17), and one short opening sentence per main section (for example, "In this section, we present the system model ..."). Name benchmarks (PW-23) inside a technical statement. |
| PW-26 | Organize Related Works in about three themes, in about five linked paragraphs. State what each cited work does technically, checked against its abstract, and end each paragraph with what has not been done (for example, "However, ..."), so that the next paragraph follows from it. Place numerical results that only illustrate an analysis (for example, a bound) in the analysis section, next to the derivation. Vary the words that introduce the limitation (Although, Nevertheless, Despite, None of these works, So far) instead of repeating "However". Do not add a sentence or citation that only lists surveys without supporting the argument. Do not compare a cited work with the paper's own model before that model is described. |
| PW-27 | Avoid long paragraphs. Give each paragraph one topic, aim for at most about 100 words, and split at the change of topic, including after equations and in the results. Write the Introduction background, before Related Works, in three paragraphs. Do not leave very short paragraphs either: merge those on the same topic (about 60-150 words). From the Introduction to the end of Related Works, link every sentence and paragraph to the previous one. State the general problem first, and do not open a paragraph with an isolated conditional ("If ...") or an unexplained term. Let the Introduction background follow the order of the title: application or system, then the problem, then the method. |
| PW-28 | Include a table of main notation, in full papers. Cite it at the end of the first paragraph of the system model, and place the table there. List only symbols that the paper uses, and check each one for collisions and for a definition in the text. Use one or two symbols per row and a readable text size (\footnotesize or larger). Split large parameter tables rather than shrinking the text. Give each quantity its own symbol, and avoid symbols that look alike (for example, $K$, $k$, and $\kappa$, or $v$ and $\nu$) and letters reused with different subscripts for unrelated quantities. Use one letter for all counts, and keep parallel forms for related quantities (for example, a star for true and a bar for assumed values). When a symbol changes, change it in the table, text, equations, figures, algorithms, and parameter tables together. Place general conventions (bold vectors and matrices, sets, transpose, norms, identity matrix, matrix operators, expectation, probability, distributions) in a short paragraph that starts with \textit{Notation:} at the end of the Introduction, after the organization paragraph, and list only conventions that the paper uses. If space is limited, omit the notation table and keep this paragraph, and check that each symbol is then defined at first use. |
| PW-29 | Keep captions as short as possible. State what is shown, and move conditions and explanations to the text. Name formulation sections after the actual problem (for example, "RAIM Problem Formulation") and state the problem as an explicit optimization or estimation problem, with the objective and the constraints after "s.t.", also when it has only one variable. Define in words each quantity that appears in the problem, and link each target or limit to the quantity that it constrains. End the formulation once the problem is stated: explain why it is difficult to solve at the start of the method section, and define the evaluation metrics where the results first use them, both with a reference back to the problem equation. |
| PW-30 | Do not refer to later sections, equations, tables, figures or results. Each section describes only its own content, and statements such as "this is addressed in Section IV" or "evaluated in Section V" are deleted, not reworded. The paper-organization paragraph at the end of the Introduction (PW-17) is the only exception. References back to earlier equations, tables, remarks and sections are allowed. Place each parameter table in the section that first uses it, and split a table whose rows are needed in different sections, without repeating rows. State each modeling assumption in the paragraph that introduces the quantity. |
| PW-31 | List three or four contributions, each non-trivial and distinct. Before finalizing the list, map each contribution to the section, equation, algorithm or result that supports it, and delete any claim that the paper does not carry out. Describe what was done and derived, not intentions. Do not list a component as a benefit unless a result shows that benefit. Link the sentences inside each contribution so that the method, its reason and its outcome read as one argument. |
| PW-32 | Cite the source of every standard model, equation, definition and problem formulation at the place where it is used, including the system model. If no reliable source is found for a non-original equation, derive it or omit it. Write definitions and explanations in the paper's own words, and compare them with the closest prior works before submission. Run a similarity check, and follow the venue's policy on disclosing AI assistance. |
| PW-33 | Keep the model, method and results text compact. Replace a procedure described over several paragraphs with a short algorithm, and keep only its purpose and assumptions in the text. Delete derivations, symbols and remarks that no later step uses. In the results, state the observation, its value and its technical cause once, without retelling the figure. When shortening, keep all definitions, assumptions, validity limits and reported values. |
| PW-34 | In the system-model figure, show the modeled quantities where they act (for example, position and velocity vectors, errors, delays and measurements), and label them with the same symbols as the text. Use a white background without shaded boxes, and keep labels clear of lines. Split a figure that combines the scenario and the method into two figures. |
| PW-35 | Name each section and subsection after what it contains or measures (for example, "Protection-Level Performance"). Avoid headings that are vague or that can be misread outside the field. A heading or method name also has to be accurate for every step it covers. When a heading changes, update the related captions and text. |
| PW-36 | Check every statement about an algorithm, benchmark, parameter or experiment against the code and stored results, not only against earlier text. When a statement and the code differ, correct the statement or rerun the experiment, and record which one was done. |
| PW-37 | Use the GitHub repository linked to Overleaf as the only working copy. Pull before each edit, preserve the author's changes, then compile, inspect the PDF, record the change in the tracker, commit and push. Pull into Overleaf before editing there. Review the paper section by section, and lock each section after approval. Keep one copy of each source package, without duplicate archives or nested copies. |
| PW-38 | Maintain one reusable `Professor_Review.tex` in the same GitHub/Overleaf project as `main.tex`, using the same template and shared bibliography/assets. Include only the sections selected by the author for the current professor-review round, with the supporting references needed for that round; omit other sections. The review copy is a controlled draft for that round, not a second canonical full manuscript. During review, record proposed edits and unresolved comments without silently treating them as approved changes to locked text. When the author explicitly approves and locks the reviewed section(s), reconcile the latest author/professor edits and synchronize the agreed text into both `main.tex` and `Professor_Review.tex`; check affected notation, citations, cross-references and claims, compile both files, and record the lock, source versions and changes in the revision tracker. Do not advance merely because a review was sent or comments were addressed: the author confirms the lock. Only after that synchronization and lock, move to the next author-selected section and replace the review copy's body with just that next section (or explicitly selected group), retaining only the title/context, definitions and references needed to understand and compile that round. Do not automatically carry previous sections into later review copies. Reuse the same review filename rather than accumulating duplicate source packages, and preserve concurrent edits. |
