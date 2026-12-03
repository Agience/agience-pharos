# Entroptics: the signal, and how the three work together

Draft 4, 2026-11-30.

## How to read the claims

Every claim in this paper carries one of five tags:

- measured: a number taken from a run, with the paper or file where it is written up.
- built: the behaviour is in the code at the path given, and a test holds it where one is named.
- designed: intended and specified, not yet in the code.
- theory: published work by others, cited. It is used here as a model to reason with. This paper
  does not claim to have proven it or extended it.
- hypothesis: our own reading of how the pieces fit. Coherent, not tested, and labelled so that it
  is never mistaken for a result.

Paths name their repository: `entroptics:` is the core library (read at `1f30c24`), and the core
paper is `entroptics:` `research/PAPER.md` [E1]. Each domain package is cited by its
DOI in section 11. `prism:` is the Prism Python package (`py/src/prism/...`, read on 2026-11-30),
`mantle:` is `agience-mantle` and `pharos:` is `agience-pharos`. This paper adds no new results:
every number in it is taken from a paper or file it names.

## Abstract

A signal arrives as an array: something ordered, such as time or depth, against a set of channels.
Entroptics reads that array as a finite optical aperture whose resolution the signal's own entropy
sets. From the entropy of the power marginals it reads a matched scale; from the singular and
correlation spectra, the standard optical quantities; and against a noise floor derived from
random-matrix theory for data of that shape, it counts how many modes are real. Nothing is fitted to
the data. The caller supplies a false-alarm level and the null it is taken against, and nothing else.

The same read runs unchanged on fast radio bursts, radio waveforms, transformer weights, causal
diamonds, quantum Monte Carlo weights and language-model context. Across them, the result that
carries over is the count: how many independent directions a frame holds above its own noise. That
count is also how the platform reads agreement. Observations of one thing are embedded, and the
structure their correlation carries above the floor is what they jointly support; echoes of one
source fold into one mode.

Entroptics is the signal in a three-part model. Mantle holds the record, Agience is the observer it
is read from, and Entroptics measures what is there. Section 1 sets out how the three work together
and how that picture lines up with current work on causal structure, entropy and information.

## 1. How the three work together

### 1.1 One record, four questions

A complete record answers four questions: where it sits among other things, when it was made, who
made it and who may read it, and what it cost to make or move. Each of the three systems carries one
of the first three questions. The fourth, energy, is an accounting that runs through all of them.

| axis | system | question it answers | what it records | where it is in the code |
|---|---|---|---|---|
| Space | Entroptics, the signal | How much of this is real, and at what resolution? | structure measured against a derived null; the representation in which two artifacts can be compared | `entroptics:` the instrument [built] |
| Time | Mantle, the substrate | What was known, when, by whom, on what evidence? | every artifact version, its creator and creation time, its lineage | `mantle:` `db/schema.py` [built] |
| Observer | Agience, the frame | Who is looking, what may they reach, what do they stake? | identity, grants, the authority ledger, decisions | the Agience whitepaper [built] |
| Energy | all three | What did it cost, and did anything leak? | absorbed plus transmitted equals incident, at every hop | `prism:` `conservation.py`, `law.py` [built] |

Space here means the space a signal is laid out in: its channels, its modes and the distances
between them. Entroptics is where two artifacts become comparable, because each is read into modes
on a common footing and the overlap of their modes is a number.

### 1.2 The cycle

1. A signal arrives. Entroptics reads how much structure it carries above a null derived from the
   data itself, with no tuned threshold [built: `entroptics:` §8 of the core paper].
2. What clears the floor is kept as the orthogonal projection onto the resolved modes. The rest goes
   to a residual, and the two sum to the recorded field [built; measured to 10⁻¹² in the core
   paper, §12].
3. The kept part condenses into a typed artifact, and Mantle stores it with who and when attached.
4. An observer reaches it only along its grants (the Agience whitepaper, section 3).
5. How strongly it exists is read from how the observations of it correlate in meaning: their
   embeddings form a frame, and this paper's read counts the modes of that frame above the floor
   (section 6).
6. A decision taken on it is stored as an artifact, and is part of what the next signal is read
   against.

Nothing in the loop is a model's judgement: each step is a measurement, a graph walk, a count or a
signed record.

### 1.3 The null cone

In relativity, the light cone of an event is the set of events it can affect or be affected by. Its
boundary, the null cone, is traced by light [theory: Minkowski 1908]. Causal set theory holds that
the causal order, plus a count of elements, is enough to recover the geometry of spacetime
[theory: Bombelli, Lee, Meyer and Sorkin 1987]. In distributed systems the same structure is the
happened-before order [theory: Lamport 1978].

Entroptics meets this structure in two ways.

- The ordered axis. Every read declares which axis is ordered, and the reads that depend on order
  (coherence, decay, the dynamical operator) are lag statistics along it. Order is tested, not
  assumed: a permutation of the rows is the null, so a read that survives the shuffle is carried by
  the ordering itself [built: core paper §5; measured, §12].
- The causal diamond. A causal diamond is the region between two events that both can see. Recent
  work bounds the dimension of its Hilbert space by its area [theory: Chandrasekaran 2026]. The bound
  caps the dimension. It does not say how many dimensions a computed state occupies.
  entroptics-diamond counts that from numerical states on a cut, as the number of correlation modes
  above the derived floor, with no cutoff and a stated false-alarm rate [built: E8]. It is the same
  count this paper uses everywhere else, read on a region bounded by null surfaces.

The claim is only that the same count applies on both sides: on a signal's ordered axis and on a
bounded region of spacetime [hypothesis for anything beyond the computed states].

### 1.4 Entropy and information

Shannon defined entropy as the measure of uncertainty [theory: Shannon 1948]. Landauer showed that
erasing information has a minimum physical cost [theory: Landauer 1961]. The holographic principle
bounds the information a region can hold by the area of its boundary [theory: Bekenstein 1973;
't Hooft 1993; Susskind 1995], and Bousso's covariant bound is stated on light-sheets, the null
surfaces of section 1.3 [theory: Bousso 2002]. Jacobson derived Einstein's equations from the
thermodynamics of local horizons [theory: Jacobson 1995]. Wheeler's phrase for the thread is "it from
bit" [theory: Wheeler 1990].

Entroptics is where the platform takes these ideas literally, as three working rules.

- Resolution comes from entropy. The exponential of an entropy counts effective modes [theory:
  Campbell 1960, 1966], and Entroptics sets each axis's scale from it: a signal whose power sits in
  2^H of L cells is read at L / 2^H [built: core paper Definition 2.1].
- A finite aperture holds a finite count. On a time window of T sites and a band of W modes, the
  number of degrees of freedom is TW/N up to a logarithmic edge term [theory: Slepian and Pollak
  1961; Landau and Pollak 1961; Landau and Widom 1980; built: certified in Lean with the constants
  computed, core paper §13]. This is the finite, discrete form of a bound by boundary.
- The noise floor is derived. Structure counts as real only above the random-matrix edge for data of
  that shape [theory: Marchenko and Pastur 1967; Tracy and Widom 1994; Baik, Ben Arous and Péché
  2005; built: core paper §8].

Energy is kept in the same terms. The projection onto the resolved modes is orthogonal, so what is
kept plus what is left equals what arrived, exactly [built: core paper Definition 8.4]. Where two
screens meet, the partition closes and radiance never rises [built: core paper Appendix A; measured,
12 of 12 crossings].

### 1.5 The observer

Relational quantum mechanics holds that the state of a system is defined relative to another system
[theory: Rovelli 1996]. Quantum Darwinism explains why many observers come to agree on a classical
fact: records of it are copied redundantly into many independent fragments of the environment
[theory: Zurek 2009].

Entroptics supplies the measure the platform uses for that redundancy, with one change: it is read
as correlation, not as a count of copies. Observations of a thing are embedded, and the instrument
counts how many independent modes their correlation spectrum carries above the noise floor. Records
that echo one another fall into one mode however many there are; records that support the same
meaning from genuinely different positions add structure [built: the read, `prism:` `instrument.py`
`resolvable`; designed: its application to attestations]. Section 6 sets out what is measured.

### 1.6 What is a result, and what is a bet

The definitions, proofs, Lean certificates and measured numbers below are results. The parallels
with relativity, holography and quantum Darwinism are a model we reason with: they suggest which
reads to build, and what is built is then tested on its own terms. A further reading, that each of
the four questions corresponds to one of the fundamental interactions, is kept in pharos
`research/the-information-universe.md`; it is a hypothesis, and nothing here depends on it.

## 2. The read

Given an array W with T rows along an ordered axis and F feature channels, Entroptics reads:

- a matched scale per axis, from the entropy of its power marginal [built: core paper §2];
- the aperture's fill fraction, étendue and Strehl ratio, from the singular and correlation spectra
  [built: §3];
- the optical transfer function and a diffraction limit, from the signal's own autocorrelation
  [built: §4];
- a coherence score against the exact permutation null of the rows, in closed form [built: §5];
- the resolved count, the number of modes above the derived floor [built: §8];
- per-mode decay rates, from a streaming dynamic mode decomposition [built: §9].

Each is defined from W alone. No constant is fitted to data or calibrated to a substrate; the
provenance of every constant is tabulated in the core paper, §11.1 [built]. The caller declares
which axis is ordered, that the channels share units, and a false-alarm level. The level cannot be
derived from data: it states the cost of a false alarm against a miss.

The library is deterministic and runs on numpy or torch [built: `entroptics:` `src/`]. Ninety of the
governing lemmas compile in Lean 4 with Mathlib and no `sorry` [built: core paper §13]. The paper is
plain about what Lean does not certify: the variance behind every z-score rests on a cited result
and on simulation, and the naming of the reads as optical quantities is a dictionary, not a theorem.

## 3. The resolved count

The count is the number of singular values of the frame above a floor at the Marchenko-Pastur edge
for its shape, plus a Tracy-Widom margin set by the false-alarm level [built: core paper §8]. It is
read after each channel is scaled to a common noise level, and the scale is drawn from the record's
own values.

Measured on planted signals [core paper §12]:

- With 0, 1, 3 or 5 modes planted at or above the edge, across four shapes, the count is exact in
  every cell. Below the edge it declines to certify modes, which is the floor working.
- Against three standard selectors run untuned on the same records, exact-count accuracy is 1.000
  for the count, 0.946 for AIC, 0.935 for Gavish-Donoho and 0.889 for MDL. The margin is modest.
  What is new is that no constant is fitted and no noise level is supplied.
- Rescaled across 42 orders of magnitude, every read holds to 5 × 10⁻¹⁵. A fixed absolute floor
  breaks at 7 of 8 scales.

## 4. Order and the permutation null

Order is what a shuffle destroys. The coherence statistic compares adjacent rows against every
reordering of them, with a closed-form mean and variance [built: core paper §5, Theorem 5.2
certified]. Measured: a smooth ordered signal reads z = 27.3, and its own shuffle reads −0.11; over
2000 noise draws the null has mean 0.018 and standard deviation 1.005 [core paper §12].

The same null decides whether two sides share a carrier, with an exact variance checked against
100 000 brute-force re-pairings to within 2% [measured: core paper §12]. It also decides whether a
feature axis is continuous enough to average across, which is what licenses a fold to coarser
resolution [built: Definition 2.2].

## 5. Projection: keeping what is real

The read-side filter keeps the orthogonal projection onto the resolved modes and returns the rest as
a residual. The two sum to the input to 10⁻¹² [measured: core paper §12]. A geometric cut moves
persistent narrowband structure to the residual. On a planted burst, the kept part is closer to the
truth than the raw field at every noise level tested; with channels dropped, a mode is still found
down to three surviving channels of 256 [measured: core paper §12, Figure 1].

The filter adds no direction the data does not carry. That is the property the platform relies on
when a signal condenses into an artifact: what is stored is a subspace of what was measured, and
the remainder is kept rather than thrown away.

## 6. Agreement as correlation

The platform reads agreement with the same count. A set of observations of one thing (statements,
readings, answers) is embedded, one row per observation. The correlation matrix of that frame is
read against the floor, and the modes above it are the structure the observations jointly support
[built: `prism:` `instrument.py` `resolvable`, the count of modes above the Marchenko-Pastur floor
of the unit-diagonal correlation matrix]. Three consequences follow.

- Echoes do not add up. Ten copies of one source are one direction, and read as one mode.
- Independent support adds structure, if it is in the meaning. Two observers who say the same thing
  in different words correlate in embedding space even where their bytes differ.
- Not enough observations means no read. A frame too small to separate a mode from the bulk returns
  no read rather than a weak one.

Measured where it applies today, on language-model context: entroptics-context reads each source as
the directions it resolves above its own floor. Where relevance spreads over several facets, the
derived cut holds F1 at 1.000 through four facets, and at 0.915 and 0.711 at five and six, where a
cosine cut falls to 0.000; in locating a planted prompt injection it leads centroid and
nearest-neighbour detectors at every source count measured [E7].

The application of the count to attestations on the Board and in Agience is designed, not built.
The record of who saw what, kept by `prism:` `attestation.py`, is bookkeeping: it says which
observers contributed, and the correlation read says how much they agree. Models are not
independent witnesses: three models trained on overlapping data are nearer one witness than three,
and the correlation read is what shows it [built: `prism:` `extraction.py` notes; measured value
not yet published].

## 7. Domains

Each domain package applies the plain library, untuned, and reports what it finds. Each is a paper
with its own DOI (section 11).

| domain | what is read | headline [measured unless marked] | ref |
|---|---|---|---|
| fast radio bursts | waterfalls from the first CHIME/FRB catalogue | correlation with CHIME's forward model 0.470 mean on four bright events, against 0.198 for the raw waterfall and 0.214 for smoothing alone | [E2] |
| radio | a keyed aperture as a waveform | the receiver measures width, offset, carrier and alphabet from the capture; a radiometer out-detects the decoder by about 20–28 dB | [E3] |
| mesh | a reply-free multi-hop network on that waveform | over about 424 000 keyed frames, no frame named in the wrong mode | [E4] |
| transformer lenses | layer Jacobians of models above 1B parameters | the identity share raises the floor computed from it more than 2× on 8 of 10 models, up to 4.8× | [E5] |
| quantum Monte Carlo | determinant weights a run already holds | a lattice built with the wrong boundary is flagged while no negative weight has appeared | [E6] |
| language-model context | retrieved and agent context | see section 6 | [E7] |
| causal diamonds | numerical states on a cut | effective dimension counted against a derived floor [built; computed tests in the paper] | [E8] |
| inference | a store of statements, read at question time | names 36.8% of 68 held-out facts, 23.8× a draw; a tuned TransE does better at 53.4% | [E9] |

The last row is kept in because a better baseline beats it. Every domain paper states its limits in
full, and the numbers here are not to be read without them.

## 8. Interfaces

The library is one Python package that needs only numpy. scipy and torch are optional, and the same
reads run on CPU (numpy) or GPU (torch) [built; `entroptics:` `src/entroptics/__init__.py`]. Every
read has one public way to reach it, through one of four entry points:

| Entry point | What it reads | Tag |
|---|---|---|
| `Aperture(W)` | one signal, the optics about it: fill, étendue, the decay and its limit, per-mode rates; whole or streaming | built |
| `Projection(W)` | one signal, the structure within it: its modes, the count above the floor, their footprints; the kernel the others use | built |
| `Screen()` | two or more signals on a shared basis: coupling, and what crosses from one to another | built |
| `resolved_batch(X)`, `ResolvedScreen(F)`, `sweep(W)` | a stack of signals read at once, a screen revisited over time, and one wide field read patch by patch; each reads what a per-frame `Projection` reads | built |

`W` is a frame of shape (T, F), real or complex. The frame-level functions behind these
(`entroptics.reads`, `entroptics.entropy`) are the implementation, not a second API.

The platform reaches the instrument through one seam, `ember:` `src/ember/optics.py`, and no other
call site [built]. The seam exists because three faults are silent at a call site that reaches the
library directly: a guard that folds a sparse frame to one channel, a floor whose scale moves with
the frame, and an independent-noise null applied to correlated rows. The seam reads the count on
the unit-diagonal correlation spectrum, where per-channel scale cancels, and takes a permutation
null for ordered rows. Its main reads are:

- `read_ordered(rows)`: the full read of an ordered frame [built].
- `resolvable(rows)`: the number of modes above the floor [built].
- `principal_directions(rows)` and `absorb_transmit(rows)`: the resolved directions, and what a
  basis takes in against what it passes on [built].
- `position_coherence(rows, position)` and `belonging(rows, position)`: how one row holds with its
  neighbours, and how strongly it belongs to the resolved structure [built].

## 9. Limits

From the core paper, §§12 and 14:

- The floor is calibrated against an independent bulk. Noise correlated across channels or along
  the ordered axis is counted as signal. On rows with a correlation length of 2 to 32 and no planted
  signal, every method tested over-reads; the count over-reads least (10.3 spurious modes on average,
  against 19.0 to 44.7 for the others), but it is still wrong there.
- The count over-reads at extreme aspect ratio.
- The geometric cut discards persistent structure whether or not it is interference.
- The decay rates assume a linear one-step map on a stationary record, and the delay depth of the
  lift is a stated input.
- The channels must share units. This cannot be detected from one frame and is declared.
- Agreement read over embeddings inherits the embedding: two observations the embedding cannot tell
  apart are one observation to the read [hypothesis on its size; not yet measured].

## 10. Performance

The streaming operator keeps a fixed F × F statistic over a stream of any length T, and every
operator read is a function of that statistic alone. Its costs are proved in the core paper [E1, §9]
[built: the operator, `entroptics:` `src/entroptics/`, with the bounds proved in E1 §9]:

| Operation | Time | Note |
|---|---|---|
| accumulate, per frame | O(F²) | one rank-one update |
| accumulate, whole stream | O(T F²) | linear in T |
| read: rates, margin, spectrum, decay | O(F³) | one symmetric eigendecomposition, independent of T |
| read, top k modes only | O(F² k) | randomized range-finder [Halko et al. 2011] |
| frame-level ordered read | O(w²) | w is the coherence window, at least F + 1 frames |
| memory | O(F² + w F) | independent of T |

The window w is set by the signal: it grows while a resolved mode stays coherent and falls back to
its minimum on structureless noise. Missing cells add nothing to the statistic, so a coherent signal
on the cells that remain is still resolved.

Wall-clock time and peak memory against frame shape follow, for entroptics 0.2.12 at commit
`4ebae77` [measured: `entroptics:` `tools/bench/read_timings.py`, run 2026-11-30 on CPU with numpy
2.4.4, Python 3.12.10, 8 BLAS threads on a 22-thread x86_64 machine, load average 3.8 at the start
and 9.5 at the end; no GPU was available, so torch on CUDA is not measured]. The frame is seeded
Gaussian noise plus one sinusoid across the features. Each batch cell is the median and 95th
percentile of 7 timed runs after one warm-up; peak memory is from one more run under tracemalloc.
Each cell ran in its own process under a 6 GiB address-space cap.

`Aperture(W).geometry`, the batch front door and its frame read [measured, as above]:

| T | F = 16 | F = 64 | F = 256 |
|---|---|---|---|
| 1,000 | 0.50 ms (p95 0.64 ms), 0.5 MiB | 1.78 ms (1.92 ms), 2.0 MiB | 2.75 ms (3.10 ms), 8.1 MiB |
| 10,000 | 3.29 ms (4.38 ms), 5.0 MiB | 7.31 ms (11.7 ms), 20.1 MiB | 29.1 ms (37.0 ms), 80.6 MiB |
| 100,000 | 22.7 ms (31.7 ms), 50.4 MiB | 100 ms (117 ms), 201 MiB | 383 ms (417 ms), 806 MiB |

`Projection(W).read()`, the full projection record [measured, as above]:

| T | F = 16 | F = 64 | F = 256 |
|---|---|---|---|
| 1,000 | 20.1 ms (22.4 ms), 23.3 MiB | 39.4 ms (43.9 ms), 24.4 MiB | 188 ms (199 ms), 28.8 MiB |
| 10,000 | 75.8 ms (84.8 ms), 8.2 MiB | 1.23 s (1.25 s), 2,304 MiB | 2.48 s (2.77 s), 2,347 MiB |
| 100,000 | 780 ms (806 ms), 79.4 MiB | over the cap | over the cap |

At F = 64 and above, the projection record's lag-one coherence takes the T × T row Gram, which costs
less time than the feature-side form at that width but holds T² values: 74.5 GiB at T = 100,000, so
those two cells stop at the cap [measured, as above]. The aperture read holds memory linear in T.

`Aperture()` with `update(frame)`, the streaming accumulate, timed per frame over 2,000 frames
after 1,000 [measured, as above]:

| F | Per frame | Peak memory | Frames kept |
|---|---|---|---|
| 16 | 22.8 µs (p95 1.05 ms) | 0.1 MiB | 17 |
| 64 | 89.3 µs (140 µs) | 0.7 MiB | 65 |
| 256 | 364 µs (798 µs) | 9.2 MiB | 257 |

## 11. References

Our papers:

- [E1] Entroptics. doi:10.5281/zenodo.21273400.
- [E2] An untuned rank-selection and reconstruction procedure recovers CHIME/FRB burst
  morphology. doi:10.5281/zenodo.24068209.
- [E3] Entroptics-RF: a parameter-free physical layer on a keyed optical aperture.
  doi:10.5281/zenodo.24068189.
- [E4] Entroptics-Mesh: a reply-free radio mesh over a keyed-aperture physical layer.
  doi:10.5281/zenodo.24068201.
- [E5] The identity component of a Jacobian lens inflates the noise floor computed from
  it. doi:10.5281/zenodo.22293929.
- [E6] Reading positivity from the weights alone. doi:10.5281/zenodo.22803898.
- [E7] Selection for language-model context, read from the data.
  doi:10.5281/zenodo.22313961.
- [E8] Counting the effective dimension of finite causal diamonds against a null.
  doi:10.5281/zenodo.24620298.
- [E9] Inference without trained weights. doi:10.5281/zenodo.24143174.

Others:

- Baik, J., Ben Arous, G. and Péché, S. (2005). Phase transition of the largest eigenvalue for
  nonnull complex sample covariance matrices. Annals of Probability 33(5), 1643–1697.
- Bekenstein, J. D. (1973). Black holes and entropy. Physical Review D 7, 2333.
- Bombelli, L., Lee, J., Meyer, D. and Sorkin, R. D. (1987). Space-time as a causal set. Physical
  Review Letters 59, 521.
- Bousso, R. (2002). The holographic principle. Reviews of Modern Physics 74, 825.
- Campbell, L. L. (1960). Minimum coefficient rate for stationary random processes. Information and
  Control 3, 360–371.
- Campbell, L. L. (1966). Exponential entropy as a measure of extent of a distribution. Zeitschrift
  für Wahrscheinlichkeitstheorie 5, 217–225.
- Chandrasekaran, V. (2026). An algebraic quantization of gravity from the null cone.
  arXiv:2611.34924.
- Halko, N., Martinsson, P. G. and Tropp, J. A. (2011). Finding structure with randomness:
  probabilistic algorithms for constructing approximate matrix decompositions. SIAM Review 53(2),
  217–288.
- Jacobson, T. (1995). Thermodynamics of spacetime: the Einstein equation of state. Physical Review
  Letters 75, 1260.
- Lamport, L. (1978). Time, clocks, and the ordering of events in a distributed system.
  Communications of the ACM 21(7), 558–565.
- Landau, H. J. and Pollak, H. O. (1961). Prolate spheroidal wave functions, Fourier analysis and
  uncertainty II. Bell System Technical Journal 40, 65–84.
- Landau, H. J. and Widom, H. (1980). Eigenvalue distribution of time and frequency limiting.
  Journal of Mathematical Analysis and Applications 77, 469–481.
- Landauer, R. (1961). Irreversibility and heat generation in the computing process. IBM Journal of
  Research and Development 5(3), 183–191.
- Marchenko, V. A. and Pastur, L. A. (1967). Distribution of eigenvalues for some sets of random
  matrices. Mathematics of the USSR-Sbornik 1(4), 457–483.
- Minkowski, H. (1908). Raum und Zeit. Lecture, 80th Assembly of German Natural Scientists and
  Physicians, Cologne.
- Rovelli, C. (1996). Relational quantum mechanics. International Journal of Theoretical Physics
  35, 1637–1678.
- Shannon, C. E. (1948). A mathematical theory of communication. Bell System Technical Journal 27,
  379–423 and 623–656.
- Slepian, D. and Pollak, H. O. (1961). Prolate spheroidal wave functions, Fourier analysis and
  uncertainty I. Bell System Technical Journal 40, 43–63.
- Susskind, L. (1995). The world as a hologram. Journal of Mathematical Physics 36, 6377.
- 't Hooft, G. (1993). Dimensional reduction in quantum gravity. arXiv:gr-qc/9310026.
- Tracy, C. A. and Widom, H. (1994). Level-spacing distributions and the Airy kernel.
  Communications in Mathematical Physics 159, 151–174.
- Wheeler, J. A. (1990). Information, physics, quantum: the search for links. In Complexity,
  Entropy, and the Physics of Information, ed. W. H. Zurek. Addison-Wesley.
- Zurek, W. H. (2009). Quantum Darwinism. Nature Physics 5, 181–188.

## Declaration of generative AI use

The authors used Anthropic's Claude Opus (versions 4.8, 5 and 5.5) in the preparation of this work.
Its contribution was to write code, and to generate and validate content. The ideas, the
construction and the claims are the authors'. No other generative AI tool was used. The authors
reviewed and edited all output and take full responsibility for the content of this publication.
