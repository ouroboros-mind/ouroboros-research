# Ouroboros in one page

*For journalists, analysts and anyone who wants the short version. Free to quote with attribution.*

## Summary

Ouroboros asks whether an AI can develop like an individual instead of being replaced like software. The project is designed to separate the persistent mind from the underlying language model, so that memories, skills, self-knowledge and eventually learned capabilities could survive upgrades to the AI's neural cortex. EXP-0048 found that a cache regrown from the new model's own verified passes beat that new model alone. EXP-0050 found that a re-presented frame helped on familiar families, but the combined artifact regressed on unseen ones. EXP-0059 found that when a mind could keep only half of what it was told, keeping what it had used beat keeping the newest or a random half, and the kept records, found by exact key, were still read correctly about 41 hours later on two models, on a workload built so that past use predicts future use. Transfer of learned capability and general model independence remain unproven.

In its most recent growth experiment, EXP-0044, three seeded skill lineages on one model each went through two rounds of gated training, where a new version was kept only if it beat the current one on held-out tasks and passed a forgetting check. All three finished higher on a 600-task held-out test, by 8.2, 6.8 and 6.5 percentage points, with no regression on the whole task territory beyond base noise and measured forgetting below 0.01. Two difficulty levels dipped inside those gains. The experiment did not identify which part of the process caused the gain, and it did not measure transfer to other kinds of tasks. Whether the gains transfer, and whether improved generations become better at improving, are the next questions.

## Key facts

| | |
|---|---|
| What it is | A research program on lifelong, model-independent AI |
| Central idea | The mind is durable. The cortex is replaceable |
| Demonstrated so far | Narrow skill gains over two gated rounds, on one model, in one task territory; first-form continuity across two model families (EXP-0045); a one-model neural-skill gain with the kernel and non-cache records unchanged (EXP-0046); continuity and rollback through one mature-mind migration (EXP-0047); one skill regrown from the new model's verified passes that beat that model alone (EXP-0048); a trained artifact combining a re-presented frame with its regrown skill that beat raw on familiar task families but regressed on unseen ones (EXP-0050). The presentation-contribution gate did not pass. Under a 64-record bound, a frozen use-based keep rule beat keep-the-newest and a random half, and the kept records, found by exact key, were still read correctly about 41 hours later on two models, on a workload built so that past use predicts future use (EXP-0059) |
| Not yet demonstrated | General model independence; lossless memory growth or a bounded total memory footprint; a keep rule that adapts when demand shifts (EXP-0061 was not supported); a regrown skill accepted in quarantine that helps on unseen task families; transfer beyond the registered families and this model; lifelong operation; recursive improvement |
| Evidence standard | Every experiment pre-registered in a private, author-maintained ledger; negative results published |
| Experiments to date | 53 written up with their outcomes. EXP-0052 to EXP-0058 are not yet written up: EXP-0052, which had a public pre-registration commitment and four public amendments, closed with a negative pre-registered decision; EXP-0053 to EXP-0057 were aborted before registration; EXP-0058 was supported ([outcomes](../EXPERIMENTS.md#exp-0052-to-exp-0058)) |
| Latest result | [EXP-0061](../results/EXP-0061.md): a keep rule that adapts when demand shifts, not supported. In a simulation with no model, it gained 3.57 percentage points of the keys later asked for, against a bar of 8.0. The result before it, [EXP-0059](../results/EXP-0059.md), choosing what to keep under a fixed memory bound, was supported |
| Next question | EXP-0060 is planned and not yet registered: memory inside the Cognitive Kernel, found by description when several stored facts compete, across a model swap. For bounded memory, proposed and owner decision pending: a second, slower memory tier that can recover keys the main memory evicted |
| Hardware | A GX10-class (NVIDIA GB10) research workstation; gaming-class GPUs are a long-term direction |
| Code and data | Private. This public repository holds the research record |

## What Ouroboros does not claim

Not AGI. We have no evidence that Ouroboros is sentient, and we make no such claim. Not unrestricted or indefinite self-improvement. No novelty claimed for the established mechanisms it builds on; see [PRIOR_ART.md](../PRIOR_ART.md).

## Suggested language

Accurate: "lifelong AI research", "persistent artificial mind", "model-independent cognitive architecture (in development)", "verified self-improvement research", "continual capability growth", "replaceable neural cortex".

Inaccurate for this project: "sentient AI", "self-aware AI", "superintelligence", "AGI achieved", "recursively self-improving without limit".
