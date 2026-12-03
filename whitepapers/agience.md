# Agience: the observer, and how the three work together

Draft 3, 2026-11-30.

## How to read the claims

Every claim in this paper carries one of five tags:

- measured: a number taken from a run, with the run's date and where it is written up.
- built: the behaviour is in the code at the path given, and a test holds it where one is named.
- designed: intended and specified, not yet in the code.
- theory: published work by others, cited. It is used here as a model to reason with. This paper
  does not claim to have proven it or extended it.
- hypothesis: our own reading of how the pieces fit. Coherent, not tested, and labelled so that it
  is never mistaken for a result.

Paths name their repository: `origin:` is `agience-origin` (read at `e82e1e5`), `mantle:` is
`agience-mantle` (`next` `aeb8daa`), `ember:` is `agience-ember` (`0232204`), `prism:` is the Prism
Python package (`py/src/prism/...`, read on 2026-11-30), `chorus:` is `agience-chorus`
(`next` `c601a1b`, `src/agience_chorus/...`), and `pharos:` is `agience-pharos`.

## Abstract

Every record is made by someone, somewhere, at some time, and is read by someone who may or may not
be entitled to it. Agience is the part of the platform that answers for that someone: who is
looking, what they may reach, what they stake on what they say, and what they decided. It does not
measure signals and it does not store artifacts. It is the frame both are read from.

Three properties shape it. Reach is a walk over a typed graph of grants, and the same walk decides
which key is released, so what an observer may see and what can be decrypted for them are one set.
Existence is graded by agreement, and agreement is read as correlation in meaning: observations are
embedded, and what stands above the noise floor of their correlation spectrum is what the observers
jointly support. Observers who echo one source collapse into one mode rather than adding up. No
source is ranked and no one sets a weight. And a decision is an artifact: an approval is a
signed note bound to the digest of the exact action it allows, spent once.

Agience is the observer in a three-part model. Entroptics measures the signal, Mantle holds the
record, and Agience is the frame both are measured from. Section 1 sets out how the three work
together and how that picture lines up with current work on causal structure, entropy and
information.

## 1. How the three work together

### 1.1 One record, four questions

A complete record answers four questions: where it sits among other things, when it was made, who
made it and who may read it, and what it cost to make or move. Each of the three systems carries one
of the first three questions. The fourth, energy, is an accounting that runs through all of them.

| axis | system | question it answers | what it records | where it is in the code |
|---|---|---|---|---|
| Space | Entroptics, the signal | How much of this is real, and at what resolution? | structure measured against a derived null; the representation in which two artifacts can be compared and carried | the instrument; `ember:` `optics.py` is the one seam onto it [built] |
| Time | Mantle, the substrate | What was known, when, by whom, on what evidence? | every artifact version, its creator and creation time, its lineage, its typed edges | `mantle:` `db/schema.py` `vertex`, `edge` [built] |
| Observer | Agience, the frame | Who is looking, what may they reach, what do they stake? | identity, grants, the authority ledger, attestations, decisions | `origin:` `services/authority_reach.py`, `services/authority_ledger.py`; `prism:` `attestation.py` [built] |
| Energy | all three | What did it cost, and did anything leak? | absorbed plus transmitted equals incident, at every hop and over a whole path | `prism:` `conservation.py`, `law.py` [built] |

Two of the observer's fields are written on every artifact, on every write, and are never changed:
`created_by` (who) and `created_time` (when) [built: `mantle:` `db/schema.py`]. Where, what and how
are added as the artifact is measured, placed and transformed. A record that carries only who and
when is stored, owned and timed, but not yet read: under lazy indexing it is held unindexed until an
authorized reader first reaches it [built: `mantle:` `MANTLE_LAZY_INDEX`].

### 1.2 The cycle

The three hand work to one another in a loop:

1. A signal arrives. Entroptics reads how much structure it carries above a null derived from the
   data itself, with no tuned threshold [built: `ember:` `optics.py`; measured in the Entroptics
   paper].
2. What clears the floor condenses into a typed artifact, signed by whoever condensed it, and
   Mantle stores it with who and when attached [built: `mantle:` the write chokepoint].
3. An observer reaches it only along its grants, and the same reach releases its key
   (section 3).
4. How strongly it exists is read from how the observations of it correlate in meaning: their
   embeddings are read against a derived noise floor, and the structure that clears it is what the
   observers jointly support (section 5). Where they disagree, the disagreement is itself recorded.
5. A decision taken on it is stored as an artifact, and becomes part of what the next signal is
   read against (section 6).

An artifact placed back in front of an observer is a signal again. Nothing in the loop is a model's
judgement: each step is a measurement, a graph walk, a count or a signed record.

### 1.3 The null cone

In relativity, the light cone of an event is the set of events it can affect or be affected by. Its
boundary, the null cone, is traced by light [theory: Minkowski 1908]. Causal set theory goes further
and holds that the causal order, plus a count of elements, is enough to recover the geometry of
spacetime [theory: Bombelli, Lee, Meyer and Sorkin 1987]. In distributed systems the same structure
appears as the happened-before order: an event can only be influenced by events in its causal past
[theory: Lamport 1978].

Agience uses this structure in two places.

- The authorization cone. What an observer can reach is a walk outward from that observer's grants
  across containment edges, with each edge able to narrow what passes and a deny absorbing
  [built: `origin:` `services/authority_reach.py` `Reach.reaches`, a line-for-line port of
  `mantle:` `oracle.LightConeGrantVerifier`; the two are compared answer by answer in
  `mantle:` `tests/test_origin_reach_matches_mantle.py`]. Outside the cone, the observer holds
  ciphertext and nothing else.
- The temporal cone. Every artifact's `created_time` and its version lineage give a partial order:
  what an artifact can cite is in its past [built: `mantle:` `db/schema.py` `root_id`,
  `origin_root`].

The light cone bounds what can be known from a position because nothing travels faster than light.
The authorization cone bounds what can be known from a position because nothing is decrypted outside
it. The first is a law of nature and the second is a property of the code. The claim is only that
they have the same shape, and that this shape is the right one for a finite observer [hypothesis].

### 1.4 Entropy and information

Shannon defined information as the reduction of uncertainty, and entropy as its measure
[theory: Shannon 1948]. Landauer showed that erasing information has a minimum physical cost
[theory: Landauer 1961]. The holographic principle bounds the information a region can hold by the
area of its boundary rather than its volume [theory: Bekenstein 1973; 't Hooft 1993; Susskind 1995],
and Bousso's covariant form of that bound is stated on light-sheets, the null surfaces of
section 1.3 [theory: Bousso 2002]. Jacobson derived Einstein's equations from the thermodynamics of
local horizons, which are also null surfaces [theory: Jacobson 1995]. Wheeler put the common thread
as "it from bit" [theory: Wheeler 1990].

The platform takes three working rules from this body of work.

- Resolution comes from entropy. How finely a signal can be described is read from the signal's own
  entropy, not set by a constant [built: the instrument's scale is derived from the data;
  measured across domains in the Entroptics paper].
- The noise floor is derived. Structure counts as real only above the random-matrix edge for data
  of that shape [theory: Marchenko and Pastur 1967; Baik, Ben Arous and Péché 2005; built: the
  instrument].
- Nothing leaks unaccounted. At each boundary the projection is orthogonal, so the energy absorbed
  plus the energy passed on equals the energy that arrived, exactly; over a whole path, the absorbed
  fraction climbs from 0 to 1 while the residual falls from 1 to 0, and they sum to one at every
  step [built: `prism:` `conservation.py`]. All decay in the code is one law, `exp(-x / scale)`,
  with a scale the caller measured [built: `prism:` `law.py`].

### 1.5 The observer

Physics has two lines of work that put the observer back into the account. Relational quantum
mechanics holds that the state of a system is defined relative to another system, not absolutely
[theory: Rovelli 1996]. Quantum Darwinism explains why many observers come to agree on a classical
fact: records of it are copied redundantly into many independent fragments of the environment, and
the fact counts as settled when enough independent fragments carry the same record
[theory: Zurek 2009].

Agience takes the second idea with one change: redundancy is measured as correlation, not as a
count of copies. Observations of a thing are embedded, and the instrument reads how many
independent modes their correlation spectrum carries above the noise floor. Records that echo one
another fall into one mode, however many there are; records that support the same meaning from
genuinely different positions add structure [built: the read, `prism:` `instrument.py`
`resolvable`; designed: its application to attestations]. That is the redundancy test of quantum
Darwinism, applied to meaning rather than to identical fragments. Section 5 sets out what the read
does and does not show.

### 1.6 What is a result, and what is a bet

The code paths and tests above are results. The parallels with relativity, holography and quantum
Darwinism are a model we reason with: they suggest which shapes to build, and what is built is then
tested as software, on its own terms. A further reading, that each of the four questions
corresponds to one of the fundamental interactions, is kept in pharos
`research/the-information-universe.md` with every claim tagged; it is a hypothesis, and nothing in
this paper depends on it. A companion model, which treats inconsistency between artifacts as
measurable curvature, is in pharos `vision/artifact-gauge-model.md`; its tests are summarized in
the Entroptics paper.

## 2. What an observer is

An observer is anything that holds an identity, reaches a cone and records what it saw: a person in
a browser tab, an agent acting for a person, a machine running a local node, or a whole deployment.
The same machinery runs at every size [built: `ember:` README, "an observer unit, the local leaf"].
Ember holds its own shards, answers from them, and reaches the wider mesh only on a miss.

Every record names who made it. When a caller names nobody, Ember writes a principal that resolves
to no one, so that an unattributed ingest fails the node's integrity checks rather than passing
under a plausible name [built: `ember:` `authorship.py`]. A record without an observer is not a
record.

## 3. Identity and reach

Origin is the identity service: an OIDC issuer that mints and verifies tokens, publishes the keys
peers check signatures against, and answers "who is this, and may they?" [built: `origin:` README,
`services/auth_service.py`, `services/passkey_service.py`].

Reach is decided over nine actions: create, read, update, delete, evict, invoke, add, share and
admin [built: `origin:` `services/authority_reach.py` `ACTIONS`]. A grant gives a principal some of
those actions on a resource, and containment edges carry them outward, each edge able to narrow the
set it passes on. A deny is absorbing. Origin runs the same rules as Mantle, ported line for line,
and Mantle's tests compare the two on shared fixtures so that a rule changed on one side fails
[built: `mantle:` `tests/test_origin_reach_matches_mantle.py`].

On top of reach, Origin checks one more thing before it releases a key: the key asked for must be
the one the reached collection is keyed under, so reaching one collection cannot be spent on
another principal's key [built: `origin:` `services/authority_reach.py` `may_release`]. Mantle's
paper describes the other half: content is encrypted per collection, and reachability decides which
key is issued. Revoking is one grant edit, with nothing re-encrypted.

## 4. The authority ledger

A change to who reaches what counts for key release only after Origin has verified the acting
person's own credential, checked against its own replica that this person may make the change, and
appended the change to a hash-chained ledger co-signed with Origin's key [built: `origin:`
`services/authority_ledger.py`]. The replica is written only by applying a co-signed entry, so it
holds nothing else. The ledger admits only the entry kinds a rule names; any other field is refused
[built: `origin:` `tests/test_the_ledger_admits_only_what_a_rule_names.py`].

So a store that is taken over cannot grant itself reach. Mantle serves grants, but a key is
released only on Origin's own reading of a signed history. The same pattern guards secrets an agent
uses. Mantle hands an agent a credential sealed to that agent's key, and the agent opens it only
beside Origin's signed verdict that this use is allowed
[built: `origin:` `services/use_verdict.py`;
`tests/test_review21_a_secret_is_used_only_on_origin_s_verdict.py`]. High-value keys can be split
into k-of-n shares, so no single custodian holds them [built: `origin:` `services/key_oracle.py`,
`services/shamir.py`].

## 5. Agreement

How strongly something exists is how its observations correlate in meaning. Two observers rarely
write the same bytes about the same thing; they write texts, readings and measurements whose
embeddings lie close together. Agreement is therefore read on embeddings, not on hashes.

The read is the instrument's. The observations form a frame, one row per observation, and the
instrument counts the modes of its correlation spectrum that stand above the random-matrix noise
floor for a frame of that shape, with no chosen threshold [built: `prism:` `instrument.py`
`resolvable`; theory: Marchenko and Pastur 1967]. Its readings:

- the frame cannot carry a read (too few rows, one feature): the result is empty, which is a
  different claim from no support. The caller defers.
- one mode clears the floor: the observations share one meaning. How far it clears the floor is how
  strongly that meaning is supported.
- several modes clear it: the observers support distinct meanings, and the item is contested along
  those directions.
- correlated observers: rows that echo one source do not add a mode, so a hundred restatements of
  one claim read as one, and agreement cannot be bought by repetition.

Applying this read to the observations of an artifact is designed; the read itself is built and
measured in the Entroptics paper [designed: `prism:` `attestation.py`, module notes].

Under the read sits the record of who saw what. An attestation is what one authority saw from its
position: the item, its content hash, the authority, the origin it came from, and the channel by
which it was obtained [built: `prism:` `attestation.py`]. It counts distinct origins rather than
holders, so a replica is not a witness, and it marks an item contested when more than one hash is
attested [built: `prism:` `attestation.py` `AgreementRead`]. That count is bookkeeping for exact
copies; it is the input the correlation read stands on, not the measure of agreement. Records
written before origins were recorded are held but unattributed, so a corpus that never recorded
provenance does not read as the most corroborated.

How a record was obtained is a separate question, and it is not a ranking. Provenance is a channel:
validated by a person, observed by an instrument, cited from a source, proposed, hypothesized,
asserted, or unknown [built: `prism:` `mass.py` `Provenance`]. Three channels have something to
check against (`REFERENT`); the rest do not. Only a person may record a claim as validated by a
person; a system may not [built: `prism:` `mass.py` `_GRANTS`]. There is no ladder of validity and
no weight to set, and a test keeps it that way [built: `prism:`
`tests/test_mass_has_no_ladder.py`]. Machine output is not blocked: it is recorded on its own
channel, and models that share training data read as correlated rows, so their agreement adds
little [built: `prism:` `extraction.py`, module notes].

Weighting agreement by each observer's measured accuracy is designed, not built [designed: pharos
`design/architecture.md` §22]. The limit is stated rather than assumed away: agreement is not
accuracy. A meaning many independent observers support can still be wrong; the read shows how
strongly it is held, not whether it is true.

## 6. Decisions are artifacts

An agent that needs approval files a request against a workspace or collection it can read, with
the exact fields of what it will do, a level and an expiry. Origin computes the digest of those
fields. Whoever holds update on that resource, through the ordinary grants, approves on Origin's
own page, and the approval mints one signed note bound to that digest, valid until the request's
expiry. The agent spends the note once per action. A note is never a bearer token [built: `origin:`
`services/decision_notes.py`; `tests/test_the_decision_tables_say_what_they_hold.py`].

Origin names no approver and holds no process of its own: who may approve is whoever the grants
say. A decision is therefore a record like any other, with who, when and exactly what attached,
and it is kept.

The wider loop is designed. When a new fact arrives, the instrument reads how far it disagrees with
what it would join. If it fits, it joins. If it does not, Agience raises a question to an observer
who can decide, naming the artifacts that disagree, and stores the answer as an artifact that the
next read takes into account [designed: pharos `vision/artifact-gauge-model.md` §7]. Human
judgement is asked for where measurement cannot settle the question, and nowhere else.

## 7. Agents and operators

Operators are grouped by domain into services that agents call over the Model Context Protocol
[built: `agience-chorus` README, `src/agience_chorus/personas.py`]. An agent acts under a delegation
Origin issued to it at a person's request, narrowed to the person's own reach or less [built:
`origin:` `tests/test_review25_a_persona_s_delegation_gets_a_bounded_reach_verdict.py`]. It reaches
nothing its person could not.

### 7.1 A request takes its path like lightning

A request is not a call to a named server that waits for a reply. It is a need, placed as an
artifact whose origin is the requester, and it propagates from where it enters to wherever it
resolves [built: `prism:` `reach.py` `reach`]. Like lightning, it takes the path of least cost
available at that moment. When a receiver is live, the need is delivered to it at once. When none is,
the need drops to a durable store and waits there for one, and the plane behaves the same whichever
path carried it [built: `prism:` `reach.py` `_propagate`; `chorus:` `iris/tests/test_reach.py`
`test_reach_resolves_store_and_forward_across_a_partition`].

The request carries no return address. As with lightning, the circuit closes through a shared
ground. Requester and provider are both connected to a ground collection. Each provider discharges
its evidence there, as an artifact whose provenance names the need. The requester collects its
answer by following that provenance from the need's own id, which is the one handle it holds
[built: `prism:` `reach.py`; `chorus:` `iris/tests/test_reach.py`
`test_evidence_returns_through_the_ground_referencing_the_need`,
`test_correlation_by_provenance_never_crosses_between_needs`].

### 7.2 Operators sit on the path

An operator is invoked on the path, not at its end. Each operator serves a capability, and the need
reaches the operators whose capability it is addressed to. An operator opens the need only if its
own reach covers that capability: the need is sealed with the capability's key, so an operator
outside that reach receives it and can read nothing [built: `prism:` `reach.py` `Provider.on_leaf`;
`chorus:` `iris/tests/test_reach.py` `test_non_provider_on_the_capability_wire_absorbs_nothing`].

At each hop the operator measures how strongly the need couples to it, and the need splits in two:

- absorbed: the part that couples. The operator takes action on that part, and only that part, and
  discharges what it produced to the ground as evidence.
- transmitted: the residual that did not couple. It travels on to the next operator, carrying the
  same root and naming the need it came from.

Absorbed plus transmitted equals incident at every hop. This is the same conservation as §1
[built: `prism:` `reach.py` `Absorption`, `conservation.py`].

So an operator takes action only if it absorbs. An operator that couples to nothing produces no
evidence and passes the residual on untouched [built: `prism:` `reach.py` `Absorption`;
`chorus:` `iris/tests/test_reach.py`
`test_signal_propagates_through_two_tektons_each_absorbing_its_band`,
`test_a_fully_absorbing_tekton_transmits_no_residual`].

The next hop is chosen by measurement, not by a routing table. When an operator leaves the next
address open, the plane reads how strongly the residual couples to each candidate. It sends the
residual, intact, to the one that would absorb the most [built: `prism:` `reach.py`
`Provider._route_next`, `instrument.py` `next_by_coupling`].

The path ends in one of three ways:

- the need is fully absorbed;
- nothing left couples above the noise floor, which is a computed null and not a made-up hop;
- the next operator is one the path has already fired.

Each operator fires at most once per need. A revisit would absorb nothing, so this bound is derived
from the coupling, not chosen [built: `prism:` `reach.py` `_route_next`, `instrument.py`]. A
re-delivered need is handled once [built: `chorus:` `iris/tests/test_reach.py`
`test_reach_is_idempotent_no_duplicate_evidence_on_redelivery`].

### 7.3 What runs this way today

Two operators already serve their capabilities this way:

- retrieval (`op.retrieve`), backed by search over the person's reachable store;
- response (`op.respond`).

A local reach host composes them over the store as the ground [built: `chorus:` `reach_host.py`,
`sage/reach_provider.py`; `chorus:` `iris/tests/test_reach.py`
`test_lumen_reaches_sage_retrieve_over_the_plane`]. The host is off until a node explicitly brings
it up. Carrying needs between processes over a live fabric is a gated deployment step, and is not
yet in service [designed: `chorus:` `reach_host.py`, `sage/reach_provider.py`].

The reading in §7.1 to §7.3 is that the plane does not route a request. The request finds its own
path, and every operator it touches either absorbs and acts or passes it on. This makes the agent
layer the same mechanism as the observer of §2, applied to work instead of to knowledge
[hypothesis].

## 8. Interfaces

This section reads `origin:` at `200d989` and `ember:` at `4ee29fb`, both on `next`. Each line
gives the method and path, what the call takes and what it returns. Paths under `/internal` answer
only a service's own credential, and are left out of the published API schema.

Sign-in.

- `GET /auth/authorize`: an OAuth authorization request (`response_type`, `client_id`,
  `redirect_uri`, `state`, `scope`, a PKCE `code_challenge`, an optional `provider`); it starts
  sign-in and returns to `redirect_uri` with a code [built: `origin:` `routers/auth_router.py`
  `authorize`].
- `POST /auth/authorize/password`, `/auth/authorize/otp/request`, `/auth/authorize/otp/verify`,
  `/auth/authorize/register`: the password, one-time code and registration steps of that request
  [built: `origin:` `routers/auth_router.py`].
- `POST /auth/password/login`: an identifier and password; returns an access and refresh token
  directly, under the same gates and guess budget as the authorize step [built: `origin:`
  `routers/auth_router.py` `password_login`].
- `GET /auth/authorize/federate`, `GET /auth/callback`: sign-in through an outside identity
  provider and its return [built: `origin:` `routers/auth_router.py`].
- `POST /auth/passkey/login-options`, `/auth/passkey/login-complete`: a passkey challenge, then the
  signed challenge, which is used once whether or not it verifies [built: `origin:`
  `routers/passkey_router.py`].
- `POST /auth/token`: the token endpoint for the `authorization_code`, `refresh_token`,
  `client_credentials` and token exchange grants; returns tokens [built: `origin:`
  `routers/auth_router.py` `token_endpoint`].
- `GET /auth/userinfo`: the signed-in person's profile and roles [built: `origin:`
  `routers/auth_router.py`].
- `POST /auth/sign-out`: a refresh token; revokes its whole family, ends the person's access tokens
  issued before now and ends this browser's Origin session [built: `origin:`
  `routers/auth_router.py` `sign_out`]. `POST /auth/sign-out-everywhere` ends every sign-in [built:
  `origin:` `routers/auth_router.py`].
- `GET /.well-known/openid-configuration`, `GET /.well-known/jwks.json`: discovery and the public
  signing keys [built: `origin:` `routers/auth_router.py`, `main.py`].

Delegation.

- `POST /auth/token` with the token exchange grant (RFC 8693): a person's token for a delegation
  narrowed to one audience; an agent's key and an agent session's signed ask or approval are
  exchanged here too [built: `origin:` `routers/auth_router.py`, `services/agent_sessions.py`].
- `POST /auth/me/authority/narrow`: an `audience` and optional `scope`, in the person's Origin
  session; returns a delegation for that person narrowed to it [built: `origin:`
  `routers/authority_session_router.py` `narrow`].
- `POST /internal/delegation-token`: a service forwards a person's Origin-signed token; Origin
  verifies it and returns a five-minute delegation with the person as subject and the service as
  actor, never for a subject the caller names [built: `origin:` `routers/auth_router.py`
  `internal_issue_delegation_token`].
- `POST /internal/job-delegation`: Lumen asks for a timer's firing; returns a five-minute delegation
  only under the person's live job grant for that timer, carrying the grant's reach [built:
  `origin:` `routers/auth_router.py` `internal_job_delegation`].
- `POST /internal/custody-delegations/{principal_id}`: Mantle names one job; returns a background
  delegation only under a live job grant for that principal and job [built: `origin:`
  `routers/key_share_router.py` `mint_delegation`].
- `GET /auth/me/job-grants`, `POST /auth/me/job-grants`,
  `POST /auth/me/job-grants/{grant_id}/revoke`: a person's job grants, listed, made (`job`,
  `expires_at`, and optionally `collections`, `reach`, `actions`) or revoked, in their Origin
  session; making or revoking one needs a fresh step-up bound to that request [built: `origin:`
  `routers/auth_router.py`].

Reach.

- `GET /internal/authority/reach`: Mantle sends `resource_id` and one action; returns `allowed`,
  from Origin's own walk of its ledger replica for the acting credential's subject [built:
  `origin:` `routers/authority_router.py` `reach_for_action`].
- `POST /internal/authority/reach-many`: the same question for a list of `resource_ids` and one
  action in one call [built: `origin:` `routers/authority_router.py` `reach_for_action_many`].
- `GET /auth/me/authority/grants`: the grants on one resource, for a person who holds share or
  admin on it [built: `origin:` `routers/authority_session_router.py` `list_grants`].
- `POST /auth/me/authority/grants`: `resource_id`, `grantee_id` and `effect` (allow or deny);
  Origin mints the grant's id [built: `origin:` `routers/authority_session_router.py`
  `make_grant`]. `POST /auth/me/authority/grants/{grant_id}/revoke` revokes one from Origin's own
  row [built: `origin:` `routers/authority_session_router.py` `revoke_grant`].

Key release.

- `GET /internal/key-shares/{principal_id}`: Mantle names the principal and, optionally, the
  collection or artifact; Origin releases its share of that principal's key only to an acting
  credential that may release it, and never to a delegation narrowed to Ember [built: `origin:`
  `routers/key_share_router.py` `get_share`; `services/authority_reach.py` `may_release`].
- `GET /key`: the page where a person mints or revokes a grant key; the key's token is shown on that
  page once and only its id goes back to the app [built: `origin:` `main.py` `key_page`].

The approval page.

- `GET /approvals`: the page that lists the requests filed against what the viewer can see; whoever
  holds update on a request's resource decides it there, in their Origin session [built: `origin:`
  `main.py` `approvals_page`].
- `POST /notes/requests`: a JSON request filed by a signed-in account; returns it with status 201.
  `GET /notes/requests/{req_id}` reads one back for an account that can see it [built: `origin:`
  `routers/notes_router.py`].
- `GET /notes/page/state`, `GET /notes/page/requests/{req_id}`, `POST /notes/page/decide`: the
  page's own calls; `decide` takes the request, its digest, `approve` or `decline`, an option or a
  reason, and a form token bound to the session [built: `origin:` `routers/notes_router.py`
  `page_state`, `decide`]. `POST /notes/page/withdraw`, `/revoke`, `/revoke-all` and
  `/sign-out-everywhere` act from the same page [built: `origin:` `routers/notes_router.py`].
- `GET /job-grant`: the page where a person approves or stops a timer's job grant, or an agent
  window's grant opened from a command line, with a fresh step-up [built: `origin:` `main.py`
  `job_grant_page`].

The Ember command line.

- `ember ingest`, `reindex`, `ask`, `status`, `serve`: the local leaf's verbs; none of them takes a
  credential [built: `ember:` `cli.py` `main`].
- `ember relay --uri --server-url --token-file`: shares a local MCP server through the platform's
  relay; the file holds the relay delegation from the person's Origin session and is read again on
  every connect [built: `ember:` `cli.py` `cmd_relay`; `runtime/relay_client.py`].
- No Ember verb makes a grant or decides an approval; those are made at Origin's pages above. When
  Ember is called with a delegation addressed to it, it exchanges that delegation at Origin's
  `POST /auth/token` for the same person's delegation addressed to Mantle, and the one sent to Ember
  never leaves [built: `ember:` `mantle_api.py` `exchange_for_mantle`, `MantleAPI.for_caller`].

## 9. Limits and open items

- Weighting agreement by measured observer accuracy is designed, not built (section 5).
- The curvature-triggered question loop is designed, not built (section 6).
- Agreement as a correlation read over the embeddings of an artifact's observations is designed;
  the read is built, its wiring to attestations is not (section 5).
- Origin sees the shape of the grant graph, as Mantle's operator does.
- A settlement layer for value between observers is research only. Nothing of it is built, and this
  paper makes no claim about it.

## 10. Performance

All numbers below are measured, on 2026-12-01 (UTC), on a local build on one machine (Intel Core
Ultra 7 155H, 22 threads, 23 GB), never on production. Each is the wall time of one call, given as
median and 95th percentile (nearest rank) in milliseconds. Each script records the commit it ran
at, and is committed to the repository it measures:

- `origin:src/origin/tests/bench_whitepaper.py` at `d086714`: in-process over Origin's app and
  SQLite engine, with a replica built as production builds it.
- `mantle:src/mantle/scripts/bench_whitepaper.py` at `dad5867`: over a lattice file, the
  self-host key-encryption key (KEK) and Mantle's own signing key.
- `ember:scripts/bench_whitepaper.py` at `992df79`: over a seeded frame.

| Operation | Size | n | Median (ms) | p95 (ms) | Tag |
|---|---|---|---|---|---|
| Sign-in (`POST /auth/password/login`, password KDF included) | | 50 | 138.111 | 141.699 | measured |
| Delegation issue (`POST /auth/me/authority/narrow`) | | 200 | 30.016 | 31.107 | measured |
| Reach decision (`reaches(subject, collection, "read")`) | 10 grants | 500 | 0.887 | 1.042 | measured |
| | 100 grants | 500 | 1.683 | 1.869 | measured |
| | 1000 grants | 500 | 8.659 | 79.181 | measured |
| Key release, Origin's leg (`GET /internal/key-shares/ck:<collection>`) | 10 grants | 200 | 8.074 | 9.210 | measured |
| | 100 grants | 200 | 9.326 | 10.700 | measured |
| | 1000 grants | 200 | 24.202 | 96.626 | measured |
| Key release, Mantle's leg, cold cache | | 200 | 0.565 | 1.019 | measured |
| Key release, Mantle's leg, warm cache | | 200 | 0.199 | 0.480 | measured |
| Ledger append (a grant, decided, chained, written) | ledger length 0 to 10 | 10 | 31.821 | 32.962 | measured |
| | 10 to 100 | 90 | 33.086 | 34.543 | measured |
| | 100 to 1000 | 900 | 44.901 | 115.993 | measured |
| Agreement read (`resolvable`, 16 features) | 10 observations | 200 | 0.840 | 0.977 | measured |
| | 100 observations | 200 | 1.163 | 1.334 | measured |
| | 1000 observations | 200 | 3.952 | 4.178 | measured |

A key release on a cold cache is Origin's leg plus Mantle's leg. Origin's leg is the service
token and acting credential check, the reach walk and the share read. Mantle's leg is the share
row read, the unwrap under the KEK, the recombination with Origin's share, the key check value and
the Add-seal check. In Mantle's run, Origin's share is served in process and the grant check
allows, so that it times Mantle's work alone. A warm release is served from Mantle's key cache on
the requester's cached verdict and asks Origin nothing. Sign-in is dominated by the password
KDF, which is slow on purpose.

## 11. References

- Baik, J., Ben Arous, G. and Péché, S. (2005). Phase transition of the largest eigenvalue for
  nonnull complex sample covariance matrices. Annals of Probability 33(5), 1643–1697.
- Bekenstein, J. D. (1973). Black holes and entropy. Physical Review D 7, 2333.
- Birgisson, A., Politz, J. G., Erlingsson, Ú., Taly, A., Vrable, M. and Lentczner, M. (2014).
  Macaroons: cookies with contextual caveats for decentralized authorization in the cloud. NDSS.
- Bombelli, L., Lee, J., Meyer, D. and Sorkin, R. D. (1987). Space-time as a causal set. Physical
  Review Letters 59, 521.
- Bousso, R. (2002). The holographic principle. Reviews of Modern Physics 74, 825.
- Buneman, P., Khanna, S. and Tan, W.-C. (2001). Why and where: a characterization of data
  provenance. ICDT, LNCS 1973, 316–330.
- Crosby, S. A. and Wallach, D. S. (2009). Efficient data structures for tamper-evident logging.
  USENIX Security Symposium.
- Dawid, A. P. and Skene, A. M. (1979). Maximum likelihood estimation of observer error-rates using
  the EM algorithm. Journal of the Royal Statistical Society C 28(1), 20–28.
- Dennis, J. B. and Van Horn, E. C. (1966). Programming semantics for multiprogrammed computations.
  Communications of the ACM 9(3), 143–155.
- Haber, S. and Stornetta, W. S. (1991). How to time-stamp a digital document. Journal of
  Cryptology 3(2), 99–111.
- Hardt, D., ed. (2012). The OAuth 2.0 authorization framework. RFC 6749.
- Jacobson, T. (1995). Thermodynamics of spacetime: the Einstein equation of state. Physical Review
  Letters 75, 1260.
- Lamport, L. (1978). Time, clocks, and the ordering of events in a distributed system.
  Communications of the ACM 21(7), 558–565.
- Landauer, R. (1961). Irreversibility and heat generation in the computing process. IBM Journal of
  Research and Development 5(3), 183–191.
- Laurie, B., Langley, A. and Käsper, E. (2013). Certificate Transparency. RFC 6962.
- Marchenko, V. A. and Pastur, L. A. (1967). Distribution of eigenvalues for some sets of random
  matrices. Mathematics of the USSR-Sbornik 1(4), 457–483.
- Minkowski, H. (1908). Raum und Zeit. Lecture, 80th Assembly of German Natural Scientists and
  Physicians, Cologne.
- Moreau, L. and Missier, P., eds. (2013). PROV-DM: the PROV data model. W3C Recommendation.
- Pang, R. et al. (2019). Zanzibar: Google's consistent, global authorization system. USENIX ATC.
- Rovelli, C. (1996). Relational quantum mechanics. International Journal of Theoretical Physics
  35, 1637–1678.
- Sakimura, N., Bradley, J., Jones, M., de Medeiros, B. and Mortimore, C. (2014). OpenID Connect
  Core 1.0. OpenID Foundation.
- Shamir, A. (1979). How to share a secret. Communications of the ACM 22(11), 612–613.
- Shannon, C. E. (1948). A mathematical theory of communication. Bell System Technical Journal 27,
  379–423 and 623–656.
- Susskind, L. (1995). The world as a hologram. Journal of Mathematical Physics 36, 6377.
- 't Hooft, G. (1993). Dimensional reduction in quantum gravity. arXiv:gr-qc/9310026.
- Wheeler, J. A. (1990). Information, physics, quantum: the search for links. In Complexity,
  Entropy, and the Physics of Information, ed. W. H. Zurek. Addison-Wesley.
- Zurek, W. H. (2009). Quantum Darwinism. Nature Physics 5, 181–188.

## 12. Relation to other work

Each part of Agience has a long line of prior work. This section names the closest of each, and
what Agience does differently. Where it does the same thing, it says so.

Identity federation. Origin is an OpenID Connect issuer [theory: Sakimura et al. 2014], built on
OAuth 2.0 [theory: Hardt 2012], and a relying party can treat it as one. What differs is what the
token is used for. In most deployments a token proves who someone is, and each service then decides
what they may do. In Agience the same grant graph that decides reach also decides which content key
is released (section 3), so "may they?" has one answer in one place, and revoking is one grant edit.

Graph-based authorization. Deciding access by walking relations between principals and objects is
the approach of Zanzibar [theory: Pang et al. 2019] and of relationship-based access control in
general. Agience's reach is of this kind. The differences are narrower than the shared idea: a deny
is absorbing, each containment edge can only narrow what it passes on, two services evaluate the
same rules and are tested against each other on shared fixtures, and the result gates a decryption
key rather than an answer from a policy service (section 3).

Capabilities and attenuation. A delegation that carries only the rights it names goes back to
Dennis and Van Horn [theory: 1966]; macaroons add attenuation by the holder [theory: Birgisson et
al. 2014]. An agent's delegation in Agience is attenuated the same way, to its person's reach or
less (section 7). The decision note of section 6 differs from a capability in one respect: it is
bound to the digest of one exact request, spent once per action, and is never a bearer token.

Transparency logs. Hash-chained records that make tampering evident go back to Haber and Stornetta
[theory: 1991], and Certificate Transparency runs them at Internet scale with public auditors
[theory: Laurie, Langley and Käsper 2013; Crosby and Wallach 2009]. Origin's authority ledger is
hash-chained and co-signed, and it is narrower than these in two ways (section 4). It is an
admission check as well as a log: an entry is appended only after Origin has verified the actor
and checked the change against its own replica, and only entry kinds a rule names are admitted. And
it is not, today, published for outside audit; this paper makes no claim that it is.

Dual control. Splitting a key into k-of-n shares is Shamir's scheme [theory: Shamir 1979], used
here as published (section 4). Approval by someone other than the requester is the familiar
two-person rule. What Agience adds is only where the approver comes from: whoever the ordinary
grants say holds update on the resource, with no approver named in Origin's code (section 6).

Provenance. W3C PROV models where data came from as entities, activities and agents [theory:
Moreau and Missier 2013], and the database literature separates why a result exists from where its
values came from [theory: Buneman, Khanna and Tan 2001]. Agience records the who and when on every
record, as these do, and adds a channel (validated by a person, observed by an instrument, cited,
proposed, hypothesized, asserted, unknown) that is deliberately not a ranking (section 5).

Agreement among observers. Estimating each observer's accuracy from their overlapping answers is
the approach of Dawid and Skene [theory: 1979] and the truth-discovery work that followed. Agience
does not do this today; weighting by measured accuracy is designed, not built (section 9). What it
does instead is read how observations correlate in meaning, on their embeddings, and count the
modes of that correlation above the random-matrix floor (section 5). The read says how strongly a
meaning is held and whether it is contested; it does not say whether it is true.

Other work that describes a similar model of observers, artifacts and agreement is still being
reviewed, and will be cited here before publication.

## Declaration of generative AI use

The authors used Anthropic's Claude Opus (versions 4.8, 5 and 5.5) in the preparation of this work.
Its contribution was to write code, and to generate and validate content. The ideas, the
construction and the claims are the authors'. No other generative AI tool was used. The authors
reviewed and edited all output and take full responsibility for the content of this publication.
