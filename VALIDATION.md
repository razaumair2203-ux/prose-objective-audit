# Validation scope

## 2 December 2026: evidence status and outcome definitions

The entrypoint traces central claims across document locations, checks individual rows in mixed-status tables, and distinguishes the events that make up a staged outcome. These checks build on the existing criteria for consequential wording changes: effect on the contribution, support for the exact wording, and clarity for the intended reader. The validator implementation is unchanged.

A separate author supplied two synthetic excerpts and their evidence. A fresh reviewer used the frozen skill to distinguish valve opening from instrument-confirmed clearance in a water-system test and to distinguish inconclusive abrasion-life equivalence from supported stiffness equivalence in a materials study. The reviewer corrected both overstatements and retained the accurate results and captions. These targeted checks exercise the revised guidance. They do not establish an improvement in general editorial accuracy. The Python 3.12 validator suite ran 102 tests, with 101 passing and one skipped because Windows symlink privileges were unavailable.

## 30 November 2026: replacement review and token coverage

The entrypoint checks consequential proposals for their effect on the central contribution, support for the exact wording, and clarity for the intended reader. In a separate two-passage test on invented materials-science results, a fresh reviewer received the revised skill, the passages and their evidence. The reviewer recovered the missed protocol threshold, the incorrect table reference and the unsupported resolution claim, and retained the supported measurements and scope. One reader and two passages cannot establish an improvement in recall or prose quality over the earlier skill.

The guard now checks common numbered measurements and the arguments of additional standard LaTeX cross-reference commands. Regression fixtures cover length, pressure, speed, count units, reference targets, and unchanged meaning under different spacing. The local Python 3.12 suite ran 102 tests, with 101 passing and one skipped because Windows symlink privileges were unavailable. The checks exercise token detection and edit integrity. Users still verify resolved reference targets, macro values and the meaning of entire passages.

## 14 November 2026: helper documentation consolidation

The 291-word helper overview and CLI block have been replaced in the entrypoint with a compact routing paragraph. The entrypoint is now 1,811 words, down from 2,047. Commands, rich-format binding, coverage distinctions, unavailable-compiler handling and byte-preservation guidance are maintained in `references/records.md`, with overlapping explanations merged into its existing contract. The accepted-version comparison and the earlier opening-orientation/conversational-provenance safeguards are retained. No helper implementation, record schema, UI metadata or invocation-policy change is included.

Skill-frontmatter validation and all linked local Markdown targets passed. The unchanged helper suite ran 99 tests: 98 passed and one skipped for unavailable Windows symlink privileges. These are structural/compatibility checks, not a fresh semantic benchmark or evidence of better editorial recall. The earlier version-specific validation entries below are preserved.

## 14 November 2026: accepted-version comparison

The entrypoint now compares revised titles, abstract openings and contribution statements with available earlier accepted versions. The purpose is to catch loss of a concrete problem, mechanism or result through accumulated qualifications. Earlier wording is restored only when it remains supported and clearer; necessary qualifications are retained. This publishes the 59-word local addition that followed the earlier targeted reader checks.

This is an instruction-only change: the helper, record schema, UI metadata and invocation policy are unchanged. Frontmatter validation passed. The motivating document comparison is development evidence; no controlled improvement in editorial recall or independent semantic forward-test is claimed. The previous release history below remains applicable to its stated versions.

## 14 November 2026: targeted reader checks

The entrypoint now explicitly checks whether the first Introduction paragraph establishes the setting, actors and task, and whether its transition establishes the research problem. It names conversational drafting residue and private instructions presented as evidence, while preserving relevant registration, amendment, reproducibility and AI-use disclosures. It also warns that candidate phrase matches need contextual review and that extractors may omit captions, tables or back matter. A concrete opening is an option, not a mandatory hook; wording does not establish AI authorship. The standalone-summary instruction now includes the locally installed clarification naming abstracts, highlights and graphical abstracts.

This is a narrow instruction/documentation update. The helper, record schema, UI metadata and invocation policy are unchanged. Local Python 3.12 validation ran 99 helper tests: 98 passed and one was skipped for unavailable Windows symlink privileges. Skill-frontmatter validation passed. These checks establish neither the editorial effect of the added instructions nor performance in other environments. The motivating review is development evidence; no independent forward-test, hidden benchmark or improvement in recall is claimed.

## 8 November 2026: paragraph inventory and staging reservation

The helper now inventories wrapped paragraphs consistently across CR, LF and CRLF, including mixed endings and whitespace-only separator lines (which can also change older plain-LF inventories), without normalizing the source or changing its character-offset convention. A root file or directory named `staged_manifest.json` (case-insensitively) is rejected before staging creates output; harmless nested occurrences remain permitted. The record contract documents those behaviours, re-attestation when an older inventory differs, and the limits of macro/reference token probes. The core editorial instructions, UI metadata and independent-review guidance are unchanged.

The local Windows Python 3.12.4 suite ran **99 tests: 98 passed and one skipped** for unavailable symlink privileges. The 12 new test methods exercise paragraph grouping, mixed endings, exact offsets, BOM/byte preservation, old-inventory rejection, evidence line ranges, reserved paths and the actual CLI. The original public suite ran 87 tests successfully with the same one skip before the change. Running the new regressions against the unchanged helper reproduces CR/mixed-ending failures and the late manifest-collision failure; the positive controls do not all fail. A separate 59-probe replay preserved all expected accept/refuse outcomes, and its previously failing CR paragraph invariant now passes. Deliberately accepted false semantic attestations remain documented limits, not correctness guarantees.

The unchanged skill also received a source-assisted development check of configuration-equivalence, fitted-statistic and aggregate-inference passages with sound controls. It identified the supported scope issues and retained the controls, so no additional universal editorial rule was added. Separately, a fresh-context author created six synthetic prose/evidence cases without seeing the skill, paper, repairs or candidate. Baseline and frozen-candidate readers received the same packet without the author notes or sibling reports; both proposed supported corrections in B/D/E and retained A/C/F. The baseline opened the entrypoint only; the candidate also read its references. Computation and actual reading were not matched. This small comparison supports no causal skill-improvement or recall/superiority claim.

Those generic passages and separately authored notes are now public maintenance fixtures under `tests/fixtures/`, not a hidden benchmark. The unit suite does not judge their semantics. No manuscript text, original media, private review packet or local path log is included in this release. The scope-development cases generalize failure patterns from earlier work using invented domains and data; only the separately authored six-case packet was created without that context. No native rich-document build or replay of the historical 177-unit record was performed for this update; changed unit groupings require new snapshots and real attestations.

CI remains configured for Windows/Linux and Python 3.12/3.13; local results do not establish those other environments. Refer to the exact commit's Actions results. Independent Claude Opus 5.5 review at high effort completed successfully with an approved verdict, no blocking implementation findings, and an unchanged candidate snapshot. Builder-verified documentation cleanup then restored this file's original LF endings, made plain-LF compatibility and fixture provenance explicit, and relabelled the now-public author notes. No second review of those documentation-only changes is claimed. Full test logs and the source-assisted diagnostic were inspected in the local adjudication; a reviewer verdict is not proof of semantic truth or broad skill quality.

## Earlier contextual-token revision (6 November 2026)

The following evidence is historical and is not a new integration replay of this paragraph revision.

This package preserves the established editorial instructions and makes a focused correction to the edit-integrity helper. Minimal edit spans now retain their surrounding context during token checks. Strength-token comparisons ignore capitalization and apostrophe typography; order changes still require a reader's scope assessment. The existing record format remains usable.

The regression suite includes both rejected unsafe changes and accepted legitimate edits. It covers minimal unit and contraction edits, partial numbers and citation keys, adjoining edits that create monitored tokens, capitalization, negation/quantifier scope, evidence requirements, the real command-line check/stage path, and byte preservation. Earlier integrity tests remain, with their import path adapted to this repository. One earlier missing-support case now declares the additional unit alert discovered by contextual checking so it continues to isolate the support requirement.

On 6 November 2026, the initial local Python 3.12 suite ran **86 tests: 85 passed and one skipped** because the Windows sandbox did not have symlink-creation privileges. The earlier helper failed the targeted regression cases before the correction; the sound controls did not all fail. The candidate also passed skill-frontmatter validation.

The revised helper replayed an existing 177-unit real-document record in an isolated working copy. Check and stage both exited 0; all 15 staged input/output file pairs matched the historical expected bytes, and the frozen inputs were unchanged. This establishes backward compatibility for that record, not a new semantic audit or proof of every reader attestation.

Independent Claude Opus 5.5 review at high effort completed successfully with a **revise** verdict. It found one medium correctness issue: the order-only evidence exemption also applied to edits with identical monitored token lists. The finding was reproduced, the exemption was restricted to an actual order change, and a new regression test covers declared strength changes outside the detector's vocabulary. This is a builder-verified correction following the review; no post-fix reviewer approval is claimed.

After that correction, the final local suite ran **87 tests: 86 passed and one skipped** for the same symlink privilege limit. The 177-unit integration replay again passed check, stage, input-preservation and all 15 expected-output comparisons. The correction did not change the established editorial instructions, UI metadata or independent-review guidance.

The configured CI matrix covers Windows and Linux with Python 3.12 and 3.13. Check the repository's Actions results for the exact commit and platform outcomes; the local results above do not establish those other environments. Raw review packets and local document history are not part of this public package.

The helper's maturity is limited to the mechanics exercised by these checks and the recorded integration replay. It cannot validate the truth of a reader's assessment. Tests deliberately show that a false preserved-meaning or support attestation can still pass. Known regex coverage gaps, untested document formats and platform-specific skips must remain visible.

Historical small editorial comparisons did not establish broad superiority or optimality. The correction has not been evaluated as a new full-document editorial method, and no such claim is made.
