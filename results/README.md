# Results

Detailed write-ups of selected experiments. Every experiment, including the negative ones, has an entry in the [public ledger](../EXPERIMENTS.md), except EXP-0052 to EXP-0058, whose entries are not yet written. Their outcomes are listed in the [ledger](../EXPERIMENTS.md#exp-0052-to-exp-0058) until then: EXP-0052, which had a public pre-registration commitment, closed with a negative pre-registered decision; EXP-0053 to EXP-0057 were aborted before registration; EXP-0058 was supported. A result gets its own page here when it changes what the program believes or does next.

| Result | Date | Outcome | One line |
|---|---|---|---|
| [EXP-0061](EXP-0061.md) | 2026-12-22 | NOT SUPPORTED | In a simulation with no model, a fading-memory version of EXP-0059's keep rule led the frozen rule by 3.57 points on shifting demand, against a bar of 8.0. It was ahead on 66.25% of shifted streams against a bar of 75%, and 8 of 16 gates missed |
| [EXP-0059](EXP-0059.md) | 2026-12-21 | SUPPORTED | Under a 64-record bound, a frozen use-based keep rule held 57 of 96 keys asked for later, against 45 for keep-the-newest and 48 for a random half. It answered 50 and 55 of 96 correctly on two models, and its kept records, found by exact key, were still read correctly about 21 and 41 hours later; first form |
| [EXP-0051](EXP-0051.md) | 2026-11-01 | INCONCLUSIVE | Stopped before training by its own pre-registered rule: equal example counts did not yield matched token counts. No adapter was trained, no final-test item was scored and the stored mind is unchanged |
| [EXP-0050](EXP-0050.md) | 2026-10-28 | NOT SUPPORTED | A frozen rule chose one presentation of the stored mind before the test. It scored 734 against a raw reference of 670.5 on 800 fresh tasks, and its regrown skill reached 744. Both regrown skills were refused in quarantine. On 200 unseen tasks, the combined artifact scored 141 against raw's 156; the familiar-family gain did not transfer |
| [EXP-0049](EXP-0049.md) | 2026-10-24 | NOT SUPPORTED | A frozen selection rule removed two frame parts, but the validated frame scored 311 against raw's 340 of 400. Its regrown cache reached 344. In post hoc, ungated comparisons against raw, that was a tie and the old full frame with the same cache reached 359; first form |
| [EXP-0048](EXP-0048.md) | 2026-10-23 | PARTIAL | The regrown cache, trained only from verified passes on the new model, raised the mind's frame from 293 to 351 of 400 and beat the raw model's 326. The frame-cost gate failed at 8.25 points; first form |
| [EXP-0047](EXP-0047.md) | 2026-10-22 | NOT SUPPORTED | The pre-registered migration decision was negative: identity continuity passed (12 of 12 on both models, 0 of 12 without the mind), but capability did not. The harmful regrown cache was refused after its check and never registered; rollback passed; first form |
| [EXP-0046](EXP-0046.md) | 2026-10-22 | SUPPORTED | The mind's own verified experience became a neural adapter on one model: 246 against 221 of 400 held-out tasks (+6.25 points; the plain model's repeat scored 230), with its kernel and its other records unchanged; the second-model check was weak (84 of 100 answers truncated); first form |
| [EXP-0045](EXP-0045.md) | 2026-10-21 | SUPPORTED | One mind kept its identity, memory, procedures and calibration when moved from a Qwen-derived model to GLM-4.7-Flash: battery 15 of 15 on both, against 1 (newborn) and 4 (different genome); first form, no weights moved |
| [EXP-0044](EXP-0044.md) | 2026-10-20 | SUPPORTED | Three seeded lineages each finished two gated generations above their start: +8.2, +6.8 and +6.5 points on 600 held-out tasks, with no regression on the whole territory beyond base noise and measured forgetting below 0.01 |

## How a result page is structured

1. Header table: ID, outcome, dates, model, lineages, task counts.
2. An auditability note: what a reader can and cannot verify.
3. Question and hypothesis, as pre-registered.
4. Protocol at a conceptual level, with what is withheld stated plainly.
5. Results with significance, noise, regression and forgetting.
6. Relation to the previous experiment, interpretation, then limitations.
7. Next experiments.

Numbers on these pages are copied from the author-maintained private ledger. The ledger, raw results, task sets and training procedure are private and cannot be audited from this repository.
