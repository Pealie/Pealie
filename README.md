## Independent research

[AI-assisted research methods](https://github.com/Pealie/Pealie/blob/main/RESEARCH_METHODS.md) · How candidate proofs were tested and what the acoustic trials established.

### Sharp Dyads · zeros of the Riemann zeta function

[Sharp Dyads VI](https://pealie.github.io/sharp-dyads-vi/) uses a single certificate for two results. The lower limiting proportions are at least **85.7632%** for distinct zeros on the critical line and **71.5265%** for simple zeros. Both proportions count all non-trivial zeros with multiplicity in the denominator.

Lean and nanoda [verified both proofs](https://github.com/Pealie/sharp-dyads-vi/blob/main/Reproducibility.md#3-public-evidence) on 30 December 2026.

Bei Yi [credited and reused Neil Thomson’s midpoint argument](https://github.com/josusanmartin/riemann/blob/a4819ffc3b0de3001cc3b5a9baa02ea72d55c66e/submissions/beiyi-k24-shared-midpoint-t069-fast/proof/Solution.lean#L1-L6) from *Sharp Dyads II* in a [verified improvement to the distinct-zero bound](https://github.com/josusanmartin/riemann/blob/a4819ffc3b0de3001cc3b5a9baa02ea72d55c66e/submissions/beiyi-k24-shared-midpoint-t069-fast/verification/attestation.json#L15-L30) on 22 December 2026.

[**Prime-Pair chronology, August–December 2026**](https://github.com/Pealie/Pealie/blob/main/PRIME_PAIR_CHRONOLOGY.md)

**Earlier preprints** · [Sharp Dyads](https://pealie.github.io/sharp-dyads/) · [Sharp Dyads II](https://pealie.github.io/sharp-dyads-ii/) · [Sharp Dyads III](https://pealie.github.io/sharp-dyads-iii/)

### Active noise cancellation on the DE10-Nano

The [DE10-Nano](https://github.com/Pealie/de10-nano-anc-overview) uses its FPGA to track a tone near 200 Hz and generate the cancelling signal. A C program running under Linux adjusts the signal using feedback from one microphone. In [three 60-second bench trials](https://github.com/Pealie/de10-nano-anc-overview/blob/main/evidence/README.md), attenuation at that microphone was **7.55, 9.03 and 10.14 dB**.

### Thin-Pod · open hardware for vibration sensing

Thin-Pod is an experimental platform for monitoring vibration in rotating machinery. The Open Source Hardware Association certified the two rev 0.1 carrier boards separately.

- [ADXL1005 vibration sensor node](https://github.com/Pealie/Thin-Pod-rev0.1) · [OSHWA UK000091](https://certification.oshwa.org/uk000091.html)
- [Ultra-wideband telemetry gateway](https://github.com/Pealie/Thin-Pod-Gateway-rev-0.1) · [OSHWA UK000092](https://certification.oshwa.org/uk000092.html)
