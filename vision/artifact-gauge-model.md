# The Artifact Gauge Model — meaning as the invariant part of a knowledge graph

*One model for Entroptics, Agience and Mantle: artifacts carry frames, relations carry transports between frames,
and meaning is whatever survives a change of frame. Inconsistency becomes measurable as curvature. This is a
draft for the platform paper and the three whitepapers.*

Status: A design draft, not a description of working software. Its one experiment (§9) was run and is
reproducible from the code in Appendix A. Everything else is a proposal, marked in §10 as solid, tested or
speculative.

It builds on [`information-gauge-db.md`](information-gauge-db.md), which derives the storage schema from the
SU(N) mass-gap result. That document fixes the global picture (five forces, valence, the coherence gate). This one
adds the local picture: a frame per artifact, a transport per relation, holonomy as inconsistency, and an action
whose minimum is the most consistent reading of the graph.

---

## 0. The thesis in one paragraph

Every artifact describes the world in its own coordinates: an embedding vector is only defined up to a rotation,
and two models, two authors or two moments name the same thing differently. Treat that freedom as a gauge
symmetry. Give each artifact a frame, give each relation a transport that maps one frame into another, and keep
only quantities that do not change when any frame is rotated on its own. Those quantities are the meaning. The
rest is description. Walk any closed loop of relations and compose the transports: if the loop comes back to the
identity, the loop is consistent; the amount by which it fails is a number, the curvature of that loop, and it
locates contradictions without any model reading the text.

## 1. Why a gauge group, and what kind

The starting premise is that every emergent system closed under its own operations can be written as a group.
Closure gives a group. A gauge symmetry is narrower: a group acting independently at each point, a local freedom to
redescribe that changes nothing physical. Knowledge has exactly that freedom in one place where it is easy to
measure:

- An embedding x in R^d is defined only up to an orthogonal change of basis. Two runs of the same model, or two
  models, give vectors that differ by a rotation (and more, see §8), and no single coordinate means anything.
- What does mean something is a comparison that the rotation cancels from: an inner product taken in a common
  frame, a distance, a loop product.

So the group here is O(d), or a block subgroup of it (§6), acting separately at every artifact. Meaning is the
gauge-invariant part. That sentence is the claim this whole model rests on, and it is checkable: §9 shows that
the pairing and loop curvature stay fixed to machine precision when every frame is rotated at random, while the
raw coordinates move by several units.

## 2. The dictionary

| Geometry | Artifact graph | Platform |
|---|---|---|
| Base point | an artifact | an artifact in a collection |
| Fibre over a point | the artifact's embedding space, R^d in its own frame | the stored vector |
| Gauge transformation | an independent rotation g_i of one artifact's frame | a re-embed, a model change |
| Connection | a transport U_ij on the relation i → j, mapping i's frame into j's | a typed relation |
| Parallel transport | carrying a meaning along a path of relations | a reasoning path, a query plan |
| Holonomy | the product of transports around a closed loop | a cross-check through independent sources |
| Curvature | the distance of that product from the identity | inconsistency, tension |
| Flat connection | every loop returns to the identity | a fully consistent body of knowledge |
| Singlet | a quantity unchanged by every frame | a fact true from every perspective |

Under a gauge change x_i → g_i x_i and U_ij → g_j U_ij g_i^T. The pairing ⟨x_j, U_ij x_i⟩ is unchanged, and a loop
product H based at i becomes g_i H g_i^T, so ‖I − H‖ is unchanged. Note the direction: U_ij maps i's frame into
j's, so the consistency test for an edge is x_j against U_ij x_i, never x_j against U_ij applied the other way.

## 3. Two layers: types and events

The Standard Model sketch gives the right split, and it is the split Agience already uses:

- The type layer always exists. It holds kinds: content types, relation types, schemas, groups. In physics these
  are the particle species and gauge groups; in Agience they are the declared types every write is held to.
- The event layer is created by observation. It holds instances: an artifact written, a fact ingested, a causal
  event. In physics these are detections; in Agience, the artifacts themselves. An instance appears on first
  observation, which is what Mantle's lazy indexing (valence 2 to 5 on first access, `information-gauge-db.md` §3)
  already does.

Two corrections from that sketch carry over directly:

1. An interaction is a vertex, not an edge. Physics couples three or four fields at a point; knowledge relates
   several artifacts in one statement ("A cites B for claim C under grant G"). So an n-ary relation is a node
   joined to its participants (a hyperedge). A binary relation is the special case with two legs.
2. Groups are nodes too. Charge and coupling belong to the link between a particle and its group. In the artifact
   graph, which block of the frame a relation acts on (§6) is a property of the link between a relation type and
   a block, stored on the type layer.

## 4. New facts and causal events

A new fact is a new artifact with new relations. Each new relation closes some loops that were open before, and
each of those loops now has a curvature. So every arrival has a measurable effect: the change in curvature of the
loops it touches. A fact that fits adds flat loops; a fact that contradicts adds curved ones, and the curved loops
point at exactly the relations in tension.

Causal events give the base graph a direction. A transport along a causal edge runs forward in time only, so
loops that would run against time are not formed, and holonomy is taken over the cycles of the undirected
skeleton whose orientation is consistent with the causal order (cause-to-effect along two independent routes).
This is the WHEN axis of `information-gauge-db.md` (gravity) seen locally.

## 5. The action, and moving toward the answer

Define, over a graph with edges E and a chosen set of loops L (triangles are enough to start):

    S = Σ_(i,j)∈E ‖x_j − U_ij x_i‖²  +  λ Σ_ℓ∈L ‖I − H_ℓ‖²_F

The first term asks each relation to carry its source's meaning to its target's. The second asks the relations to
agree with each other around every loop. Both terms are gauge invariant. S is zero exactly on a flat, fully
consistent graph.

"A path through artifacts toward the answer" then has a precise reading: an answer is a configuration of low S,
and reasoning is relaxation. Concretely, with frames and transports as the unknowns and observed vectors held
fixed, gradient descent on S (on the manifold of orthogonal matrices) moves the graph toward its most consistent
reading, and the loops that stay curved at the minimum are the contradictions the evidence cannot remove. This is
synchronization over a group, a studied problem (rotation and angular synchronization), with known spectral
starting points and known failure modes when too many edges are corrupt.

What S does not do on its own: decide which side of a contradiction is right. Curvature says a loop is
inconsistent and which edges carry the tension; choosing among them needs provenance and trust, which is Origin's
and Seraph's job (§7).

## 6. Block groups

Not every part of a meaning has the same symmetry. The frame can split into blocks, each with its own group:

| Block | Group | Fits |
|---|---|---|
| a phase | U(1), a rotation in a plane | cyclic quantities: time of day, season, angle, periodic events |
| a doublet | SU(2), a unit quaternion | a claim and its counterclaim, a two-state choice that can be mixed |
| an unstructured subspace | SO(k) | the bulk of an embedding, with no structure known in advance |

A relation type then declares which blocks it acts on. Here the group is a modelling choice, not a discovery; it
is kept when it predicts better or compresses more than the plain SO(d) model, and dropped when it does not. The
block layout is the bridge to the five forces of `information-gauge-db.md`: EM there is O(d) on the embedding,
which is this model's unstructured block; the weak sector's two-state lifecycle is a doublet.

## 7. Signal, Observer, Substrate

The three products are three roles in the one model:

| Role | Product | Holds in the model | Workflow |
|---|---|---|---|
| Substrate | Mantle | the base graph and the fibres: artifacts, typed relations, frames, transports, the type and event layers | every write lands as an artifact with its relations; the type layer refuses a write that does not fit; first access raises valence |
| Signal | Entroptics | the reader of invariants: curvature, holonomy, the coherence gap Δ over the floor κ₀ | reads loops and returns a number with its error, never a model's opinion; flags curved loops as tension |
| Observer | Agience | the agent that chooses frames and paths: queries are loops, answers are low-S configurations, approvals settle which side of a tension holds | asks, follows the transport, sees the tension Signal reports, and decides with the person in the loop |

Origin and Seraph supply the trust that decides which edge of a curved loop yields. Astra and Sage are where
transports are computed and paths planned. Lumen and Facet show the result. These map onto the component table of
`information-gauge-db.md` §7 without change.

The workflow that follows from the roles, and that the three whitepapers can share:

1. A fact arrives (Substrate stores the artifact and its relations, in its own frame).
2. Signal reads the loops the new relations close and posts their curvature.
3. Flat: the fact is coherent and joins the answer set. Curved: Observer raises the tension as a question with the
   edges named, and the decision is recorded as an artifact of its own, with provenance.
4. Relaxing S over the affected neighbourhood updates the transports; the decision artifact is a new edge, so the
   history of the change is itself in the graph.

## 8. Prior art, and what is new here

- RotatE (Sun et al., 2019) models each relation as a rotation in the complex plane, U(1)^d, and scores a triple by
  ‖h ∘ r − t‖. It is the phase block of §6, with one shared frame for all entities.
- QuatE (Zhang et al., 2019) uses unit quaternions, a product of SU(2) factors: the doublet block, again with one
  global frame.
- Knowledge sheaves (Gebhart, Hansen and Schrater, 2023) give each entity and relation its own stalk and each
  incidence a restriction map, and score consistency with the sheaf Laplacian. This is the closest prior work: a
  sheaf with orthogonal restriction maps is an O(d) connection, and the sheaf Laplacian's energy is the first term
  of S.
- Connection Laplacians and group synchronization (Singer, 2011, and later work) recover frames from noisy relative
  rotations and detect corrupted edges through cycle consistency, which is the test of §9.

What this draft adds is not the mathematics. It is the reading of a whole platform through it: a per-artifact
frame as the true unit of description, curvature as the product's inconsistency signal, the second (loop) term of
S tied to Entroptics' gap measurement, the two-layer type/event split tied to Mantle's lazy indexing, and the
three-role workflow. Two gaps to the prior work must stay visible: real embeddings differ by more than a rotation
(scale, nonlinear drift, different dimensions), so O(d) is an idealization to be measured, not assumed; and the
methods above learn transports from many labelled triples, which the platform must do from its own relations.

## 9. The seeded-contradiction test

Before any claim, the question was whether high-curvature loops find known contradictions. The test (Appendix A):

- 24 artifacts, d = 8, each with a random frame R_i in SO(8) and a meaning z_i; stored vectors x_i = R_i z_i.
- Each pair joined with probability 0.5; each relation's transport is R_j R_i^T times a small random rotation of at
  most 0.02 rad (noise).
- 6 edges seeded as contradictions by an extra random rotation of 0.6 rad.
- Each triangle's curvature is ‖I − H‖_F with H = T_ki T_jk T_ij. Each edge is scored by the median curvature of
  the triangles through it. The top 6 edges are compared with the seeded 6. Ten seeds.

Results, run 11-30 at idle priority:

| Measure | Result |
|---|---|
| Graph size per seed | 127 to 162 edges, 214 to 409 triangles |
| precision@6, mean over 10 seeds | 0.950 (seven seeds 1.00, three 0.83) |
| AUC, mean over 10 seeds | 0.999 |
| Pairing drift after a random re-frame of every artifact | 1.3e-14 |
| Loop curvature drift after the same re-frame | 4.4e-16 |
| Raw coordinate drift after the same re-frame | 7.75 |

Sweep of the contradiction size against noise 0.02 (mean precision@6, ten seeds): 0.05 rad → 0.983, 0.1 → 0.950,
0.2 → 0.950, 0.4 → 0.950. A contradiction only 2.5 times the noise is still found. The misses that hold precision
at 0.95 are not missed contradictions (the AUC stays near 1); they are clean edges with few triangles, where one
triangle through a seeded edge pulls the median up. Scoring by more than triangles (longer loops) or relaxing S
first and then reading the residual curvature should remove them; that is the next test.

The run also confirms the bug in the pasted sketch: `special_ortho_group.rvs(d) ** 0` is an elementwise power and
gives a matrix of ones (not orthogonal), not a rotation. The sketch's `xB @ U_AB @ xA` uses U_AB in the wrong
direction for a map from A's frame to B's. Appendix A uses ⟨x_j, U_ij x_i⟩ throughout.

What the test does not show: that real embeddings from real models behave this way. The frames here are exact
rotations and the noise is small and isotropic. The next tests, in order: two embedding models over one corpus
(fit the per-artifact transport, measure the residual); a real collection with planted contradictory artifacts;
then longer loops and relaxation on S.

## 10. What is solid and what is speculative

| Claim | State |
|---|---|
| Embeddings carry an O(d) freedom, so single coordinates are not meaning | solid (standard linear algebra; confirmed in §9) |
| Pairing in a common frame and loop curvature are gauge invariant | solid (proved in §2, checked to 1e-14 in §9) |
| High-curvature loops locate seeded contradictions on a synthetic graph | tested (§9: precision 0.95, AUC 0.999) |
| The same on real embeddings from different models | open; the next test |
| Type and event layers, n-ary relations as nodes | design; matches what Mantle already does |
| The action S, and reasoning as relaxing it | design; standard synchronization, not yet run on the platform |
| Block groups (U(1), SU(2), SO(k)) per relation type | speculative; kept only if it predicts or compresses better |
| "Every emergent system is a gauge group"; "meaning is quantified" | speculative as stated. The narrower claim, that the frame-free part of a description is measurable and its loop inconsistency is a number, is what this draft supports |
| Curvature tied to the Entroptics gap Δ over κ₀ | speculative; needs a measurement linking the two |

## 11. What this feeds

- The Mantle whitepaper (Substrate): §3, §4 and the Substrate row of §7.
- The Entroptics whitepaper (Signal): §5, §9 and the curvature-as-signal reading.
- The Agience whitepaper (Observer): §7's workflow and the decision-as-artifact step.
- The one-page circle overview: the three-role table of §7.

---

## Appendix A. The test code

Run with `python -I artifact_gauge_test.py` (numpy, scipy). It prints the per-seed table, the gauge check, the
sweep and the bug check in §9.

```python
import itertools
import numpy as np
from scipy.linalg import expm
from scipy.stats import special_ortho_group


def small_rotation(d, angle, rng):
    a = rng.standard_normal((d, d))
    a = a - a.T
    a *= angle / np.linalg.norm(a, 2)          # largest rotation angle = `angle` radians
    return expm(a)


def run(n=24, d=8, p_edge=0.5, n_bad=6, noise=0.02, bad_angle=0.6, seed=0):
    rng = np.random.default_rng(seed)
    frames = [special_ortho_group.rvs(d, random_state=rng) for _ in range(n)]
    z = rng.standard_normal((n, d))
    x = np.array([frames[i] @ z[i] for i in range(n)])

    edges = [(i, j) for i, j in itertools.combinations(range(n), 2) if rng.random() < p_edge]
    U = {(i, j): small_rotation(d, noise, rng) @ frames[j] @ frames[i].T for i, j in edges}
    bad = {edges[k] for k in rng.choice(len(edges), n_bad, replace=False)}
    for e in bad:
        U[e] = small_rotation(d, bad_angle, rng) @ U[e]

    def T(i, j):                                # transport i -> j
        return U[(i, j)] if (i, j) in U else U[(j, i)].T

    adj = {i: set() for i in range(n)}
    for i, j in edges:
        adj[i].add(j); adj[j].add(i)
    tris = [t for t in itertools.combinations(range(n), 3)
            if t[1] in adj[t[0]] and t[2] in adj[t[1]] and t[2] in adj[t[0]]]

    def curvature(t, T=T):
        i, j, k = t
        return np.linalg.norm(np.eye(d) - T(k, i) @ T(j, k) @ T(i, j))

    curv = {t: curvature(t) for t in tris}
    per_edge = {e: [] for e in edges}
    for (i, j, k), c in curv.items():
        for e in ((i, j), (j, k), (i, k)):
            per_edge[e].append(c)
    score = {e: (np.median(v) if v else 0.0) for e, v in per_edge.items()}

    top = set(sorted(edges, key=lambda e: -score[e])[:n_bad])
    precision = len(top & bad) / n_bad
    pos = [score[e] for e in bad]
    neg = [score[e] for e in edges if e not in bad]
    auc = np.mean([[1.0 if p > q else 0.5 if p == q else 0.0 for q in neg] for p in pos])

    # Gauge check: re-frame every artifact independently.
    g = [special_ortho_group.rvs(d, random_state=rng) for _ in range(n)]
    x2 = np.array([g[i] @ x[i] for i in range(n)])
    U2 = {(i, j): g[j] @ U[(i, j)] @ g[i].T for i, j in edges}
    T2 = lambda i, j: U2[(i, j)] if (i, j) in U2 else U2[(j, i)].T
    pair_drift = max(abs(x[j] @ U[(i, j)] @ x[i] - x2[j] @ U2[(i, j)] @ x2[i]) for i, j in edges)
    curv_drift = max(abs(curv[t] - curvature(t, T2)) for t in tris)
    coord_drift = max(np.linalg.norm(x[i] - x2[i]) for i in range(n))
    return dict(edges=len(edges), triangles=len(tris), precision_at_k=precision, auc=auc,
                pair_drift=pair_drift, curv_drift=curv_drift, coord_drift=coord_drift)


if __name__ == "__main__":
    rs = [run(seed=s) for s in range(10)]
    for s, r in enumerate(rs):
        print(s, f'{r["precision_at_k"]:.2f}', f'{r["auc"]:.3f}', r["edges"], r["triangles"])
    print(f'mean precision@k {np.mean([r["precision_at_k"] for r in rs]):.3f}  '
          f'mean AUC {np.mean([r["auc"] for r in rs]):.3f}')
    r = rs[0]
    print(f'gauge check: pairing drift {r["pair_drift"]:.2e}, curvature drift {r["curv_drift"]:.2e}, '
          f'raw coordinate drift {r["coord_drift"]:.2f}')
    for a in (0.05, 0.1, 0.2, 0.4):
        print(a, f'{np.mean([run(seed=s, bad_angle=a)["precision_at_k"] for s in range(10)]):.3f}')
    m = special_ortho_group.rvs(4, random_state=1) ** 0
    print("rvs(d)**0 is all ones:", bool(np.all(m == 1)),
          "| orthogonal:", bool(np.allclose(m @ m.T, np.eye(4))))
```
