## Independent research

[AI-assisted research methods](https://github.com/Pealie/Pealie/blob/main/RESEARCH_METHODS.md) · How candidate proofs were tested and what the acoustic trials established.

### Sharp Dyads · zeros of the Riemann zeta function

[Sharp Dyads VI](https://pealie.github.io/sharp-dyads-vi/) uses a single certificate for two results. The lower limiting proportions are at least **85.7632%** for distinct zeros on the critical line and **71.5265%** for simple zeros. Both proportions count all non-trivial zeros with multiplicity in the denominator.

Lean and nanoda [verified both proofs](https://github.com/Pealie/sharp-dyads-vi/blob/main/Reproducibility.md#3-public-evidence) on 30 December 2026.

**Use in subsequent proofs**

[Bei Yi](https://github.com/josusanmartin/riemann/blob/a4819ffc3b0de3001cc3b5a9baa02ea72d55c66e/submissions/beiyi-k24-shared-midpoint-t069-fast/proof/Solution.lean#L1-L6) used Neil Thomson’s midpoint argument from *Sharp Dyads II* to [improve the distinct-zero bound](https://github.com/josusanmartin/riemann/blob/a4819ffc3b0de3001cc3b5a9baa02ea72d55c66e/submissions/beiyi-k24-shared-midpoint-t069-fast/verification/attestation.json#L15-L30). [Sofia de la Cerda](https://github.com/josusanmartin/riemann/blob/0dca5b66c86afd541ddf8fe59a2cfdde49710a9d/submissions/distinct-k30-dual-gram-midpoint-v2/proof/Solution.lean#L4-L12) credited Thomson’s estimates in [six verified submissions across four tracks](https://github.com/Pealie/Pealie/blob/main/PRIME_PAIR_CHRONOLOGY.md#subsequent-proofs).

[Rafał Wiktorowicz](https://github.com/josusanmartin/riemann/blob/8d5eb5d776e352d016598d1630fdf4b3bedb53fd/submissions/novarax-z4265-simple-zeros-v2/proof/Solution.lean#L1-L8) adapted the simple-zero targets from *Sharp Dyads II*. [Murray Batchelor](https://github.com/josusanmartin/riemann/blob/bb0ea2905800969565c179947869c7ea44aad84a/submissions/batchelor-ig-227-simple-v1/submission.json#L19) retained a matrix factor from *Sharp Dyads V* and improved the simple-zero bound.

[**Prime-Pair chronology, August–December 2026**](https://github.com/Pealie/Pealie/blob/main/PRIME_PAIR_CHRONOLOGY.md)

**Earlier preprints** · [Sharp Dyads](https://pealie.github.io/sharp-dyads/) · [Sharp Dyads II](https://pealie.github.io/sharp-dyads-ii/) · [Sharp Dyads III](https://pealie.github.io/sharp-dyads-iii/)

### Active noise cancellation on the DE10-Nano

The [DE10-Nano](https://github.com/Pealie/de10-nano-anc-overview) uses its FPGA to track a tone near 200 Hz and generate the cancelling signal. A C program running under Linux adjusts the signal using feedback from one microphone. In [three 60-second bench trials](https://github.com/Pealie/de10-nano-anc-overview/blob/main/evidence/README.md), attenuation at that microphone was **7.55, 9.03 and 10.14 dB**.

### Thin-Pod · open hardware for vibration sensing

Thin-Pod is an experimental platform for monitoring vibration in rotating machinery. The Open Source Hardware Association certified the two rev 0.1 carrier boards separately.

- [ADXL1005 vibration sensor node](https://github.com/Pealie/Thin-Pod-rev0.1) · [OSHWA UK000091](https://certification.oshwa.org/uk000091.html)
- [Ultra-wideband telemetry gateway](https://github.com/Pealie/Thin-Pod-Gateway-rev-0.1) · [OSHWA UK000092](https://certification.oshwa.org/uk000092.html)
