# Data dictionary

Blank CSV fields represent missing or inapplicable values. Trial slugs, review IDs, RoB 2 question IDs, evidence IDs, and source IDs are join keys. Ratings use Low, Some concerns, and High. ARBITER decision projections use the corresponding stored values low, some_concerns, and high. D1–D5 are randomization, deviations from intended interventions, missing outcome data, outcome measurement, and selection of the reported result. Overall is the recorded result-level rating where available. Pooled signaling output uses Overall as a group key for answers across the five domains.

## Benchmark

| File or sheet | Fields |
| --- | --- |
| trial-summary.csv | slug identifies the trial, meta_id the review, field the original specialty category, nct the ClinicalTrials.gov identifier, and assess_vs_label the recorded relationship between the assessed and published-label results. |
| label-targets.csv | slug, meta_id, nct as above. assess_outcome is the assessed outcome, assess_time_point its follow-up, assess_values_as_printed the recorded numerical result, label_contrast the published-label comparison, assess_vs_label the result relationship, assess the trial-primary or review-outcome selection flag, and binding the scope of the published rating. |
| meta-analyses.csv | meta_id is the review key, specialty and topic describe scope, and journal, year, and doi identify the publication. |
| assessed-comparisons.csv | slug identifies the trial, assessed_comparison is the approved alternate contrast, approved_by is the study-team role, approved_date is the approval date, and reason states the recorded reason. |
| source-availability.csv | slug, document_type (protocol, sap, registry, or supplement), and available (TRUE if the original ARBITER assessment recorded that source role). |
| trial-selection.xlsx, Trials (102) | Trial and Trial ID are the bibliographic label and slug. NCT is the registry ID. Review, Review field, and Review DOI identify the review. Position in the review's risk-of-bias table and How selected document placement and selection. Label comparison is the published contrast. Assessed result is the trial's primary or the review's outcome identifies the provenance of the assessed result. Assessed result, Assessed time point, and Assessed result as printed record the outcome, time and numerical finding. Same result as the published label? records match status and qualifiers. |
| trial-selection.xlsx, Not in the 102 | Review is the review ID, Trial is the citation label, and Reason describes exclusion or replacement. |

## Human reviews

The filenames identify Human Review 1 and Human Review 2. Each workbook contains 510 domain judgments and 2,244 independent question rows.

| Sheet | Fields |
| --- | --- |
| Adjudications | Trial is the slug, Domain is D1–D5, Published is the review rating, ARBITER and Direct prompting are the original arm ratings, Independent is the human reviewer's pre-comparison rating, and Chosen label is the reviewer's later blinded-label choice recorded as a rating. |
| Independent answers | Trial is the slug, Domain is D1–D5, Question is the official numbered question, Answer holds the recorded code or explicit component codes, and Archived row is the original spreadsheet row before the comparison-phase rows were removed. |

Answer codes are Y, PY, PN, N, NI, and NA for yes, probably yes, probably no, no, no information, and not applicable. A cell can contain several named components. A missing or unresolvable component is ineligible for the corresponding agreement calculation.

## Runs

The folder determines the arm and run. Original runs supply the main evaluation. Repeat 1 and Repeat 2 are the two later runs on the same trials.

| File | Fields |
| --- | --- |
| domain-labels.csv | slug is the trial key. In original files, meta_id is the review key and published_D1 through published_D5 and published_Overall give the reference ratings. rating_D1 through rating_D5 give arm ratings. rating_Overall is present in original runs. |
| signaling-answers.csv | slug is the trial key, domain is D1–D5, question_id is the stored question ID (ARBITER) or number (Direct prompting), answer is the recorded answer, and active indicates whether the question was on the applicable path. The original ARBITER run’s justification is the model's explanation. |
| decisions.csv | slug and domain (including Overall) identify the judgment. proposed and adopted are the initial and final ratings, authority identifies the decision authority, rule is the recorded rule or trace, rationale is the recorded reason for a discretionary decision, and override identifies a changed proposal, including permitted Overall escalation. |
| source-roles.csv | slug and source_id locate the source record. role is the archived role, source_label is the short source label, source_sha256 is the original source digest, and archive_sha256 is the original assessment archive digest. |
| evidence-links.csv | slug and domain identify the assessment, question_id identifies the answer and is blank for evidence linked to a domain override. evidence_id joins to evidence.csv, and relation gives its role in the answer or override. |
| evidence.csv | slug and evidence_id identify the citation. source_id joins to source-roles.csv, role gives the source role, kind distinguishes text and visual records, page is the archived page number (1-based), start and end are original text-projection offsets (zero-based start and exclusive end), and region is the normalized image box when present. excerpt contains at most 500 characters. excerpt_status identifies complete short citations, truncated passages, model image transcriptions, or absent or redacted text. page_image_sha256 and source_version are archived image and text projection digests. Locators describe the full original citation, including when the excerpt was shortened. |

Archived digests identify withheld files. SHA256SUMS identifies the files distributed here.

## Ledgers

| File | Fields |
| --- | --- |
| arbiter-run-metrics.csv and direct-prompting-run-metrics.csv | arm and slug identify the original assessment. input_tokens, cache_creation_tokens, cache_read_tokens, output_tokens and thinking_tokens are aggregate token counts. turns, agent_steps and continues are recorded activity counts. In arbiter-run-metrics.csv, approved is the recorded approval flag, verification_passed is the archived verifier flag, and active_answers and evidenced_active_answers count applicable answers and applicable answers that cite evidence. domain_decisions_json is the archived array of domain, proposed, adopted, algorithm, override, recorded, rationale, and evidence IDs. |
| api-cost-trials.csv | arm and slug identify the trial run. point, lower and upper are reconstructed list-price point and bounds in USD. harness is the recorded harness estimate. side_5m_point, side_5m_lower and side_5m_upper use the five-minute cache-write sensitivity rate for side calls. |
| api-token-reconciliation.csv | arm identifies the original study arm. request_, result_, side_, and gap_ fields give arm totals from captured requests, terminal turn summaries, side calls and signed reconciliation gaps. Suffixes input, write1, write5, read and output distinguish uncached input, one-hour and five-minute cache writes, cache reads and output. requests and high_requests count observed requests and those above the tier threshold. compaction_events counts compaction events. turns_with_side_calls counts turns with side-call tokens, turns_with_request_excess counts turns with a negative reconciliation gap, and side_without_compaction counts turns with side calls but no reported compaction. |
| bundle-binding-counts.csv | arm and slug identify the trial. cited_records and bound_records count cited and structurally bound evidence records. text_records and text_bound give their text subset, visual_records and visual_bound their image subset, other_records other evidence kinds, and visual_trial indicates the presence of visual evidence. |
| bundle-path-checks.csv | arm, slug and domain identify the assessment. final marks the adopted record, active_questions and active_answered count applicable and answered questions, and invalid_path and invalid_active_answer flag rule-path failures. |
| bundle-reverification.csv | slug and arm identify the record. result is the frozen rerun outcome, population identifies included trials and design exclusions, archived_result is the original verifier status, and receipt_agreement indicates agreement between the two checks. |
| harness-resources.csv | arm, run and slug identify the run. harness_seconds is the sum of model-turn durations. cost_usd is the repeat-run estimate in USD. Original-run USD values come from api-cost-trials.csv. |
| repeat-overrides.csv | run, slug and domain identify the observed repeat override. recorded indicates whether the decision record contains the override. |
