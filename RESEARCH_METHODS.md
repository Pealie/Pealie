# AI-assisted research methods

Accepting only changes that improved the score in isolation would have ruled out both main revisions in [Sharp Dyads VI](https://github.com/Pealie/sharp-dyads-vi). Together they raised the bound on the lower limiting proportion of distinct zeros of the Riemann zeta function on the critical line.

## Research direction and AI assistance

Neil Thomson directed the Prime-Pair research programme, set its priorities and authorised submissions as **N Thomson (@Pealie)**. The [preprint](https://github.com/Pealie/sharp-dyads-vi/blob/f245485d53e6bdc57e2212cd62c00a3eeb9aa7d7/Sharp_Dyads_VI.tex#L377-L378) credits ChatGPT and Codex with assistance in the mathematics, numerical search, Lean formalisation, arithmetic checks and writing.

Thomson allowed a 30-minute margin within the verifier’s three-hour limit, setting a target of 9,000 seconds. The [recorded stages](https://github.com/Pealie/sharp-dyads-vi/blob/f245485d53e6bdc57e2212cd62c00a3eeb9aa7d7/Sharp_Dyads_VI.tex#L345-L356) on the successful runs totalled 9,071 seconds for simple zeros and 9,377 for distinct zeros. These totals exclude queueing and earlier attempts. Both proofs passed, although each used part of the intended margin.

## Sharp Dyads VI · choosing the comparison

Could the bound improve while keeping Kristian Muri Knausgård’s 237 coordinates and 25 detectors fixed?

A mismatch between the coefficients for double zeros and those for higher multiplicities incurs a penalty. [Lemma 2](https://github.com/Pealie/sharp-dyads-vi/blob/f245485d53e6bdc57e2212cd62c00a3eeb9aa7d7/Sharp_Dyads_VI.tex#L163-L179) explains why reducing that mismatch could help. The [numerical search](https://github.com/Pealie/sharp-dyads-vi/blob/f245485d53e6bdc57e2212cd62c00a3eeb9aa7d7/Reproducibility.md#2-optional-spectral-refit) used floating-point arithmetic. Because the correction changes other terms too, the test used the full score calculated from the rounded coefficients stored in the proof.

Each of four matrix factors had an original and a revised version. Comparing all 16 combinations without refitting the factors revealed an interaction. The five cases below show why a change that worked in one combination failed in another.

| Factors replaced | Change in score (percentage points) |
|---|---:|
| Original construction | 0.0000000 |
| `Y1M` alone | −0.6318955 |
| `m2` alone | −0.6318884 |
| `Y1M` and `m2` together | +0.0000852 |
| Both plus `Z2` and `Z3` | +0.0001059 |

Using all four revised factors gave the best result of the 16. The score before deductions fell slightly, but the [residual penalty fell by **85.04%**](https://github.com/Pealie/sharp-dyads-vi/blob/f245485d53e6bdc57e2212cd62c00a3eeb9aa7d7/arithmetic/observed.txt#L6-L40). The net gain was **0.0001059 percentage points**.

The [offline calculation](https://github.com/Pealie/sharp-dyads-vi/blob/f245485d53e6bdc57e2212cd62c00a3eeb9aa7d7/Reproducibility.md#1-offline-checks) uses exact fractions to compare the alternatives. On 30 December 2026, Lean and nanoda [verified the final bounds](https://github.com/Pealie/sharp-dyads-vi/blob/f245485d53e6bdc57e2212cd62c00a3eeb9aa7d7/Reproducibility.md#3-public-evidence) for distinct and simple zeros. The [intermediate comparisons](https://github.com/Pealie/sharp-dyads-vi/blob/f245485d53e6bdc57e2212cd62c00a3eeb9aa7d7/Sharp_Dyads_VI.tex#L358-L361) are arithmetic tests. A better fit may still exist.

## DE10-Nano · choosing the control

Does enabling the controller reduce a tone near 200 Hz at the feedback microphone?

The [24 November 2026 trials](https://github.com/Pealie/de10-nano-anc-overview/blob/23652ca8d3d9a2411a3b9ce525ce96dd47034f49/docs/results.md#phase-ramped-source-24-november-2026) used three separate boots of the same board. Each trial began with a minute of source playback alone. The same programme then ran for a minute with adaptive cancellation enabled. The [operator checked](https://github.com/Pealie/de10-nano-anc-overview/blob/23652ca8d3d9a2411a3b9ce525ce96dd47034f49/docs/provenance.md#24-november-phase-ramped-matched-pairs) playback level, geometry and amplifier setting. Each run required at least 3 dB attenuation overall and in at least 54 of its 60 seconds.

For this note, Codex recalculated attenuation from [3,000 paired measurement windows per trial](https://github.com/Pealie/de10-nano-anc-overview/blob/23652ca8d3d9a2411a3b9ce525ce96dd47034f49/evidence/README.md). The results were **7.55, 9.03 and 10.14 dB**. All 180 one-second intervals exceeded 3 dB. This checks the scoring at one microphone position. Independent physical replication remains open.

**Would a fixed cancelling signal have worked as well?** The [source-only comparison](https://github.com/Pealie/de10-nano-anc-overview/blob/23652ca8d3d9a2411a3b9ce525ce96dd47034f49/docs/results.md#limits-on-interpretation) cannot answer that question. A follow-up trial could replay the same source with fixed and adaptive commands, alternating their order across runs to reduce the influence of drift.

---

*Codex drafted this note from the linked research records on 31 December 2026.*
