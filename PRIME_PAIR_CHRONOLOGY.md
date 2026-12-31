# Prime-Pair · August to December 2026

**Could sharper estimates for pairs of primes improve the lower bound on the proportion of simple zeros of the Riemann zeta function?** Neil Thomson’s investigation turned on how proofs count repeated zeros. A double zero, for example, counts twice in the total, once among distinct zeros and never among simple zeros.

## August and September · using the gaps between zeros

**11–12 August.** Thomson reproduced [Anthropic’s Zeta23 bound](https://github.com/anthropics/formal-math/blob/3635e74826a4c1fcece7d1cd2b6fa75e43a00510/README.md#L19-L34) of **67.250070…%** for the lower limiting proportion of zeros that are simple and on the critical line. He then calculated how much cancellation the prime-pair sums would need to supply. The estimates he tested fell short.

**11–12 September.** Thomson kept the analytic range fixed and studied the spacing of nine neighbouring zeros. The eight gaps between them determine all 36 pairwise distances. Using Arb interval arithmetic, he certified the required inequality over every admissible configuration. Lean checked the deduction from this numerical certificate. A fresh calculation reproduced **67.307145…%**.

## October and November · reopening the 71% claim

**30 September–1 October.** A separate attempt to extend the range yielded a candidate bound of **71.0%**. An audit found that summing over one variable removed the oscillation needed for a later estimate. Lean had checked the deduction on the assumption that this estimate held. Thomson retained the narrower result and reopened the full claim.

**24–25 November.** A calculation over 200 fixed even shifts isolated a promising term. Restoring the other contributions in that range cancelled it to the required precision. The wider sum still lacked the required bound. Thomson kept the 71% claim conditional.

## December · sharing the error across cases

**13 December.** [Sharp Dyads](https://github.com/Pealie/sharp-dyads/blob/693da8f8c9645ac00e4d10fa45a7ba0cc82e3329/README.md#L9-L31) used a Dirichlet polynomial supported on primes and its square to study zeros between heights *T* and *2T*. The proposed bound of **71.073844…%** assumed the Riemann hypothesis (RH). Two further analytic estimates remained hypotheses in Lean.

**20–21 December.** Each zero is simple, double or of higher multiplicity. Thomson’s [midpoint argument](https://github.com/Pealie/sharp-dyads-ii/blob/9ed7207ded3a3801f9ff928093cde9cd714588d5/companion/Sharp_Dyads_II_Distinct.tex#L81-L100) bounded the error once across these mutually exclusive cases. Keeping Yi Liu’s 24 detectors, [Sharp Dyads II](https://github.com/Pealie/sharp-dyads-ii/blob/9ed7207ded3a3801f9ff928093cde9cd714588d5/Verification.md#L5-L18) gave verified bounds for both simple and distinct zeros.

**22–25 December.** [Bei Yi](https://github.com/josusanmartin/riemann/blob/a4819ffc3b0de3001cc3b5a9baa02ea72d55c66e/submissions/beiyi-k24-shared-midpoint-t069-fast/proof/Solution.lean#L1-L6) combined Thomson’s argument with Sofia de la Cerda’s matrix update and [improved the distinct-zero bound](https://github.com/josusanmartin/riemann/blob/a4819ffc3b0de3001cc3b5a9baa02ea72d55c66e/submissions/beiyi-k24-shared-midpoint-t069-fast/verification/attestation.json#L15-L30). [Rafał Wiktorowicz](https://github.com/josusanmartin/riemann/blob/8d5eb5d776e352d016598d1630fdf4b3bedb53fd/submissions/novarax-z4265-simple-zeros-v2/proof/Solution.lean#L1-L8) adapted Thomson’s simple-zero targets for his own proof.

**25–26 December.** Thomson [adapted Bei Yi’s implementation techniques](https://github.com/Pealie/sharp-dyads-iii/blob/0ab6686dde8fa05a64d108cc8175baf8b5d854c1/proof/Solution.lean#L14-L21) in [Sharp Dyads III](https://github.com/Pealie/sharp-dyads-iii/blob/0ab6686dde8fa05a64d108cc8175baf8b5d854c1/README.md#L15-L26). Testing all eight combinations of three updates revealed that only the full set improved on the original score.

## Subsequent proofs

**27 December.** Sofia de la Cerda combined Kristian Muri Knausgård’s 217-coordinate certificate with Thomson’s shared error estimate from *Sharp Dyads III* in her proofs for [distinct zeros](https://github.com/josusanmartin/riemann/blob/0dca5b66c86afd541ddf8fe59a2cfdde49710a9d/submissions/distinct-k30-dual-gram-midpoint-v2/proof/Solution.lean#L4-L12) and [simple zeros](https://github.com/josusanmartin/riemann/blob/300bbc8f4feca0a523649e65632b5a9af3031507/submissions/simple-k30-dual-gram-midpoint-v2/proof/Solution.lean#L4-L12).

**28–29 December.** In her 227-coordinate submissions, de la Cerda used Thomson’s midpoint argument for [distinct zeros](https://github.com/josusanmartin/riemann/blob/853bda9fe8f7868d7af126c6551ed7f3a80e35c9/submissions/distinct-moment-227-v1/submission.json#L19), [simple zeros](https://github.com/josusanmartin/riemann/blob/7ec1d41a114ebdccf237e03cf183d5b0fd6ab435/submissions/simple-moment-227-v1/submission.json#L19) and [zeros of multiplicity at most two](https://github.com/josusanmartin/riemann/blob/9af7eee7657450e0f3ccf95bb81981655cc6cadf/submissions/low-moment-227-v2/proof/Solution.lean#L4-L9). She also used the estimate in the [search for a second-moment bound](https://github.com/josusanmartin/riemann/blob/08465b173c61c3d451fa6af6e447f1dac7f0e734/submissions/moment-moment-227-v1/proof/Solution.lean#L4-L9).

Thomson in turn adapted de la Cerda’s two constructions, jointly refitting pairs of matrix factors in [Sharp Dyads IV](https://github.com/josusanmartin/riemann/blob/3109645006892cd4e19b771c5f1fecc91be7754a/submissions/sharp-dyads-iv-k30-gram-refit-distinct-v4/proof/Solution.lean#L4-L12) and [V](https://github.com/josusanmartin/riemann/blob/a17d2f95b820a1520f84bf689305e40134a7376f/submissions/sharp-dyads-v-227-joint-distinct-v1/proof/Solution.lean#L4-L10). On 29 December [Murray Batchelor](https://github.com/josusanmartin/riemann/blob/bb0ea2905800969565c179947869c7ea44aad84a/submissions/batchelor-ig-227-simple-v1/submission.json#L19) retained the coupled conjugate factor from *Sharp Dyads V* and refitted 9,363 integer entries of the simple Gram factor, [improving the simple-zero bound](https://github.com/josusanmartin/riemann/blob/bb0ea2905800969565c179947869c7ea44aad84a/submissions/batchelor-ig-227-simple-v1/verification/attestation.json#L15-L30).

**30–31 December.** With Kristian Muri Knausgård’s 237 coordinates fixed, [Sharp Dyads VI](https://github.com/Pealie/sharp-dyads-vi/blob/f245485d53e6bdc57e2212cd62c00a3eeb9aa7d7/README.md#L3-L27) reduced the residual penalty by 85.04%. On 30 December Lean and nanoda verified lower bounds of **71.5265% for simple zeros** and **85.7632% for distinct zeros on the critical line**. The preprint appeared on 31 December. That day Bei Yi adjusted three correction weights and one matrix entry in the *Sharp Dyads VI* certificate to improve the bounds for [distinct zeros](https://github.com/josusanmartin/riemann/blob/37274b3405c9dd53a2954b5875207970ff1174c9/submissions/beiyi-spectral-237-t074/submission.json#L19) and [simple zeros](https://github.com/josusanmartin/riemann/blob/f520064cc1d802006984b606588e5fed52949411/submissions/beiyi-spectral-237-t074-simple/submission.json#L19).

For *Sharp Dyads II* and *VI*, the verifier included a [separate proof of RH](https://github.com/Pealie/sharp-dyads-vi/blob/f245485d53e6bdc57e2212cd62c00a3eeb9aa7d7/README.md#L25-L27) when checking the ranked submissions. The original prime-pair estimate remained open.

---

The entries through November summarise Thomson’s research records from those months. [Research methods and AI assistance](https://github.com/Pealie/Pealie/blob/main/RESEARCH_METHODS.md#research-direction-and-ai-assistance)
