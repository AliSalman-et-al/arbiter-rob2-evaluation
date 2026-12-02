# ARBITER risk-of-bias evaluation data

This dataset supports *ARBITER: agentic risk-of-bias assessment of randomized trials*. The study compares ARBITER with direct prompting on 102 randomized trials selected from 16 systematic reviews. It measures agreement with published ratings and two independent human reviews, checks conformance with RoB 2 rules, and describes evidence records, computational resources, and repeatability over three runs per arm.

| Folder | Contents |
| --- | --- |
| data/benchmark | Trial selection, assessed outcomes and comparisons, source availability, and review identifiers. |
| data/human-reviews | Independent ratings and signaling answers, plus blinded label choices. |
| data/runs | Published ratings in the original-run label files, ratings and signaling answers for both arms, and ARBITER’s original justifications, decisions, overrides and evidence locators with short excerpts. |
| data/ledgers | Trial-level resource and cost inputs, structural audit results, repeat-run overrides, and arm-level token reconciliation. |

Join trial records by `slug` (`Trial ID` in the selection workbook, `Trial` in the human-review workbooks). Join trials to systematic reviews by `meta_id`. Join ratings by trial and domain, and answers by trial, domain and question. Within the original ARBITER run, join evidence links by `slug` and `evidence_id`, then join source records by `slug` and `source_id`. The original AVATAR trial is indexed as `banovic26-avatar-2024`.

Trial reports and publisher supplements are withheld for copyright reasons. Full document captures, transcripts, assessment archives, and analysis code are also withheld. The files contain the frozen study data, with evidence locators for use against independently obtained reports.

See [DATA-DICTIONARY.md](DATA-DICTIONARY.md) for field definitions and [SHA256SUMS](SHA256SUMS) for file integrity. Cite the manuscript and the dataset revision used. BeaconLab-owned data and documentation are available under CC BY 4.0. See [LICENSE-DATA.md](LICENSE-DATA.md) for scope.
