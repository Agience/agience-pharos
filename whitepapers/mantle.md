# Mantle: an artifact store where authorization is the encryption

Draft 3, 2026-11-30. Sections 11 and 14 are to be completed before publication.

## How to read the claims

Every claim in this paper carries one of four tags and the code that backs it:

- measured: a number taken from a run, with the run's date and where it is written up.
- built: the behaviour is in the code at the path given, and a test holds it where one is named.
- designed: intended and specified, not yet in the code.
- planned: intended, not yet specified or built.

Paths are relative to the `agience-mantle` repository (`src/mantle/...`, `tests/...`) unless they
start with `pharos:`, which means the `agience-pharos` repository, or `chorus:`, which means the
`agience-chorus` repository (`src/agience_chorus/...`). The Mantle code was read at `next`
`aeb8daa`, the Chorus code at `next` `c601a1b`.

## Abstract

Mantle is a store for artifacts: pieces of content that each carry their own identity, version
history and provenance. It differs from a database with an access-control layer in one way that
shapes everything else. Access is not a check made before a read. Each collection's content is
encrypted under its own key, and that key is issued only to a principal whose grants reach the
collection through a typed graph. Reachability decides which key is issued, so a principal with no
path holds ciphertext and nothing else. Revoking access is one grant edit, with no re-encryption.

The whole store is one SQLite file and a content-addressed object store, run inside one process. It
emits a change event for every write, from one point in the code, so the change feed is complete by
construction. Search runs over an encrypted index of blind tokens and an optional semantic arm, and
neither arm can widen what a principal may see. A document can carry a sealed record of where each
span of its text came from (typed, pasted or written by an operator), against which a claim of
original human work with no AI is checked.

Mantle is the substrate in a three-part model: Entroptics measures the signal and sets how it is
represented for comparison and delivery, Agience is the observer that works with it, and Mantle
holds what both agree on.

## 1. Where Mantle sits

The three systems take three roles in one model (pharos: `vision/artifact-gauge-model.md` §11):

| role | system | what it does |
|---|---|---|
| Signal | Entroptics | measures structure and coherence in data, and sets how information is represented to be compared and to be delivered: communication and transport |
| Observer | Agience | the workspace where people and agents read, write and decide |
| Substrate | Mantle | holds artifacts, their relations, their keys and their history |

In that model each artifact keeps its own frame, and a relation between two artifacts carries how
one reads the other. Entroptics gives that relation its form: the representation in which two
artifacts can be compared, and in which one can be carried to another reader. Mantle's job is to
keep both faithfully: the artifact as its writer stored it,
and each relation as a typed, attributed edge. It runs no model and makes no embedding of its own
[built: `search/embeddings.py`, which takes a writer's vectors and makes none]. What Mantle knows
about meaning, it was given.

Mantle runs alone. Authentication verifies any OIDC issuer directly, and grants and keys live in
Mantle's own store, with no dependency on a platform service [built: `services/auth_service.py`,
`services/oidc.py`, `services/grant_store.py` `LocalBackend`]. The one outbound call to the identity
service, for the operator's id, degrades to a configured value when that service is absent
[built: `clients/origin_client.py`].

## 2. Structure

Everything is an artifact. A collection is an artifact, a context is an artifact, a grant is an
artifact, a subscription is an artifact [built: `entities/collection.py`, `entities/context.py`,
`entities/grant.py`, `entities/subscription.py`]. The store therefore needs two tables, not dozens.

The lattice is one SQLite database in WAL mode [built: `db/schema.py`, `PRAGMA journal_mode=WAL`]:

- `vertex`: one row per artifact version, with its id, content type, a reference to its body in the
  content store, its creator and creation time, its version lineage (`root_id`) and creation
  lineage (`origin_root`), its replication coordinates, and a document of everything else
  [built: `db/schema.py`, `vertex`].
- `edge`: one row per relation, with source, destination, a label, how authority propagates across
  it, an order key for ordered children, and its own replication coordinates
  [built: `db/schema.py`, `edge`].

A small set of support tables keeps the counters, the per-leaf digests for sync, the authority
receipts and the access log [built: `db/schema.py`, `SUPPORT_DDL`].

Bodies live apart from rows, in a content-addressed store: a body's address is its SHA-256, so a
changed body is a new address, a new version and a new replication leaf
[built: `db/vertex.py`, `db/content_tier.py`; designed reading in pharos: `design/substrate-one-field.md` §1].
The content store can be a local directory, an object bucket, or both in tiers
[built: `db/content_tier.py`, `db/s3_content.py`].

There is one write path. Every write goes through one chokepoint that applies the content envelope
and emits the change event in the same place [built: `db/doc_boundary.py`]. This is the design
choice the rest of the paper leans on: encryption and events are complete because nothing can write
around them.

## 3. Types

A new kind of thing in Mantle is a new `content_type`, not a new table or route
[built: README "The surfaces"; `routers/` are type-agnostic]. A secret is an artifact of type
`vnd.agience.credential+json` whose value is its content, so it gets the same envelope and the same
authorization as every other artifact, with no separate vault [built: README "The surfaces";
pharos: `vision/sovereign-stack-and-standalone-mantle.md` §4].

Types that carry structure for the store itself are declared in code and their fields are held to
their schema at the write boundary: grants, contexts, subscriptions, anchors, collections
[built: `entities/`]. Which fields are sealed and which are structural is one list, not a rule
spread through the code [built: `db/doc_boundary.STRUCTURAL_CONTEXT_KEYS`] (see §6).

Mantle also serves as an OCI registry: an image is a collection and a blob is content, so container
images get the same keys, grants and history as documents [built: `oci/`].

Open item: user-declared types with their own validated schemas are not yet a first-class surface.
[designed]

## 4. Identity, versions and provenance

Identity. An artifact's id can be a function of what it is rather than of the write that made it.
The caller names the thing (a file path, a session) and the id is derived from that name and the
principal, so two writes of one thing are one artifact even if the first reply was lost
[built: `services/artifact_identity.py`, `tests/test_artifact_identity.py`]. The same derivation is
used wherever two parties must compute an id independently: users from issuer and subject, anchors
from label, model and embedding [built: `services/oidc.py`, `search/anchors/anchorset.py`].
Measured on a working node before this identity scheme was in place: one README stored as two artifacts three minutes
apart, and one session as five [measured: `services/artifact_identity.py` docstring].

Versions. A write to an artifact makes a new vertex in the same lineage (`root_id`), so every
earlier version stays readable, as its grants allow [built: `db/schema.py` `ix_v_root_id`;
`tests/test_earlier_versions_are_read_as_their_grants_allow.py`].

Order. Each write gets `(_origin, _seq)`: the authoring node and that node's own counter, allocated
in the same transaction as the write. The counter has no gaps, so `live_rows + vacated == last_seq`
holds exactly and a row lost outside the write path can be detected. A wall clock is never
used as a cursor [built: `db/seq.py`].

Provenance of authority. Every change to who can reach what is journalled before it is written, and
can be sent to the identity service to be co-signed; the receipt is kept beside the row in the same
transaction [built: `services/authority_ledger.py`, `db/reach_journal.py`, `authority_receipt`
table]. Under threshold custody the ledger is enforced and a change that is not co-signed is not
written; by default it is recorded and not enforced [built: `services/authority_ledger.py`, modes
`enforce`, `record`, `off`].

Provenance of content. Mantle serves and verifies, and never asserts on its own behalf. It signs
one thing: a short-lived service token saying "Mantle is calling", on its one outbound call
[built: `services/peer_signing.py`]. Mesh shards are signed with Ed25519 so any reader can verify a
region, whoever served it [built: `mesh/`].

Provenance of authorship. A document can also carry where each span of its text came from. Astra,
the Agience server that writes documents, keeps the record and Mantle stores it in the artifact's
context, so it is sealed under the collection's key like the text and kept with each version
[built: `chorus:astra/authorship.py`, `chorus:astra/server.py` `write_document`; `authorship` is not
in `db/doc_boundary.STRUCTURAL_CONTEXT_KEYS`, so it is sealed (§6)]. Each span has one of four
origins: typed in the app by the author, pasted (with its source), written or changed by an
operator (with the operator, model and prompt), or unrecorded, meaning it was there before the
record began [built: `chorus:astra/authorship.py`].

- Per span, not per document. Each write is compared with the text before it. The characters it
  inserted take its origin and every other character keeps its own, so an AI rewrite of typed text
  makes that text operator, and a typed fix inside an AI span leaves the rest of the span operator
  [built: `apply_write`; `chorus:astra/tests/test_authorship_is_kept_per_span.py`].
- The origin comes from the credential, not from the caller. A write counts as typed only when it
  comes on a person's own delegation with no agent marker. A grant key, a job, an agent or a declared
  operator makes it operator, and so does a write whose maker is unknown. A caller can move a write
  towards operator, never away from it [built: `origin_from_claims`; same test file].
- Pastes are pasted, never typed. The editor sends the ranges it saw pasted with each save, and an
  operator's write is never counted as pasted [built: `chorus:astra/web/src/utils/pasteRanges.ts`;
  same test file]. In the web editor today every paste is recorded with the source "clipboard"
  [built: `pasteRanges.ts`].
- A write made outside Astra does not inherit the record. The record is bound to the text by its
  SHA-256, and when the text no longer matches, the whole text counts as unrecorded rather than as
  anyone's [built: `chorus:astra/server.py` `_stored_record`].
- The summary gives each origin's share of the text at the same weight, the pasted share by
  source, and the operators that wrote any of it, so a small AI share shows as plainly as the rest
  [built: `summary`].

The claim check tests the claim "original human content, no AI" against the record
[built: `claim_check`, tool `check_authorship_claim`]. It passes only if no span is operator or
unrecorded and every pasted span comes from an artifact the author created; one operator character
fails it. The result is bound to the checked text by its hash, and its assertions are shaped like
C2PA actions, with an AI disclosure (the IPTC "trained algorithmic media" source type) for each
operator region. Given a workspace, the result is kept there as an artifact of its own; an export
carries the text, its summary and its check together, so the claim travels with the text
[built: tools `check_authorship_claim`, `export_document`;
`chorus:astra/tests/test_the_claim_result_is_kept_as_an_artifact.py`,
`chorus:astra/tests/test_an_export_carries_the_summary_and_the_check.py`].

The check proves only what the record shows, and the record covers only what happened inside
Agience. It cannot rule out AI output retyped by hand, and every result says so
[built: `authorship.LIMIT`]. Because the web editor records every paste as from the clipboard, a
paste of the author's own work there fails the claim today.

Planned: the web editor naming the artifact a paste came from, so the author's own work passes
[planned]; a view of the spans in the editor, where today the record is read through the tools and
the export [planned]; the assertions signed and embedded as a C2PA manifest, where today they are
shaped like one and unsigned [planned].

## 5. Grants

Default deny. No principal reaches anything without a grant, and the creator of an artifact holds
an explicit, revocable grant like anyone else [built: README "Security invariants" 2;
`tests/test_deny_grants_deny_everywhere.py`].

A grant names a principal, a resource and a set of actions from nine: create, read, update, delete,
evict, invoke, add, share, admin [built: `attenuation.py` `ACTIONS`; `entities/grant.py`]. A grant
can be held by a person, by an agent acting for a person, or by a grant key (`agk_`) used as a
credential [built: `services/auth_service.py` `verify_api_key`; `services/acting_principal.py`].

Reach is a walk. What a principal may reach is computed by walking the typed graph from its grants:
containment edges carry authority downward, and each edge can narrow what passes
[built: `search/mantle/lightcone.py`, the light cone]. Composition along a path is one operator, a
meet over the nine actions with an absorbing deny, so a path can only narrow and never amplify
[built: `attenuation.py`; `tests/test_attenuation_algebra.py`, 21 tests over the laws].
There is exactly one implementation of it, and a test sweeps the source tree to keep it that way
[built: `tests/test_attenuation_is_single_sourced.py`].

Two tighter properties hold inside that [built: README "Security invariants" 2]:

- The resolve cannot exceed the read gate: `resolve(principal, action) ⊆ grants-alone(principal,
  action)`, because the context walk is confined to the grant-derived set
  [built: `services/context_service.py`, which takes a required authority ceiling].
- A grant on one artifact means one artifact. An empty authorized set returns nothing, never the
  whole scope [built: `tests/test_lightcone_resolver.py`].

Revocation is one grant edit. Removing the grant removes the path, and with it the key
[built: README "Security invariants" 4]. A key already held in a process's cache is dropped
within the cache's lifetime, 30 seconds at most and configurable down to zero
[built: `search/mantle/oracle.py` `MASTER_KEY_CACHE_TTL_MAX`; `tests/test_a_cached_master_key_expires.py`].
Events honour revocation too: a live subscriber stops receiving what it can no longer reach
[built: `tests/test_the_event_path_honours_revocation.py`].

## 6. Authorization is the encryption

Keys. Each collection has its own random 256-bit content key, minted on its first write
[built: `search/mantle/oracle.py` `get_or_create_collection_key`]. Search cells are encrypted with
AES-256-GCM under `HKDF(collection_key, collection_id ‖ 0x00 ‖ cluster_id)`, derived on demand and
never stored [built: `search/mantle/oracle.py` `derive_cell_key`]. Master and collection keys are
wrapped at rest and held in memory only for the cache lifetime in §5 [built: `search/mantle/oracle.py`].

Issue follows reach. Every key-issuing call takes a key request and checks it against the light
cone before any key material is read or derived [built: `search/mantle/oracle.py`
`OracleService`, "Authorization" section]. A principal outside the light cone is not refused a
read; it is never given the key, so what it can see is ciphertext.

Threshold custody. A collection key can be split two of three, so that no single party, the store
included, holds it alone. The identity service releases its share only to a caller whose own walk
reaches the collection for read [built: `search/mantle/threshold_custody.py`;
`search/mantle/oracle.py` `get_or_create_collection_key`]. Default custody is local.

Binding. Every cell is AEAD-encrypted with associated data bound to its collection and cluster, so a
blob moved to the wrong slot or presented under the wrong key fails authentication before it is
parsed [built: README "Security invariants" 3; `tests/test_cell_crypto.py`,
`tests/test_content_crypto_integrity.py`].

Sealed and structural. A store must read some fields to work at all. Mantle draws the line in one
place [built: `db/doc_boundary.STRUCTURAL_CONTEXT_KEYS`]:

| sealed, readable only with the key | structural, readable by the store |
|---|---|
| content, title, name, description, tags, filename, custom fields, the body's SHA-256 and length | ids, content type, creator, timestamps, storage addresses, graph edges, grants, the access log, the ids beside blind tokens |

A grant's name, notes and invite address, and link names, are sealed under a node key
[built: `db/node_seal.py`]. Moving those to keys held by principals rather than the node is open
[designed].

What the store operator can learn. The structural column is what a store operator sees: who made
what and when, how artifacts relate, and who may reach them. They cannot read content, titles or
tags without a key. This is a smaller exposure than a store that encrypts at the disk only, and a
larger one than a store that hides its graph. The paper states it plainly so a reader can judge it.

The four invariants. Four properties are held by tests and must survive every change
[built: README "Security invariants"]:

1. Geometry never authorizes: embeddings and routing rank only within an already-authorized set,
   and the routing path receives no key material.
2. Authorization comes only from the light cone and grants.
3. Ciphertext is bound to its identity.
4. Revocation needs no re-encryption.

## 7. Events

Every write emits a change event at the one write chokepoint, so the feed covers every create,
update and delete by construction; a test holds that claim against the whole source tree
[built: `db/doc_boundary.py` `emit_artifact_change`;
`tests/test_change_feed_is_complete_by_construction.py`].

There are two subscriber classes, chosen by which call a subscriber makes
[built: `events/event_bus.py`]:

- Live: best effort, at most once, an in-memory bounded queue. A slow subscriber loses the overflow
  and is told how much. This suits a screen, where a missed intermediate state does not matter and
  a stalled browser tab must never stall the writer.
- Durable: at least once, from an append-only log ordered by `(origin, seq)`. A subscriber reads
  forward from a cursor and moves it only once it has taken responsibility, so a disconnect resumes
  exactly where it stopped. Consumers must be idempotent on the event id. Exactly once is not
  offered, because it cannot be offered across a process boundary Mantle does not control.

A subscription is itself an artifact carrying a filter and a cursor, created and shared like
anything else [built: `entities/subscription.py`]. Across processes, events can ride Redis or MQTT;
without one, the app refuses to start more than one worker rather than drop events quietly. Every
receiving process re-runs the access filter, so the back-plane carries signal and never authority
[built: `events/event_backplane.py`].

## 8. Search

Search has two arms, and neither can widen what a principal may see [built: README invariant 1].

- Lexical: an encrypted index of blind tokens (searchable symmetric encryption). Terms are blinded
  under a key derived from the collection's key, so the index holds no readable term, and a query
  opens only the collection keys the caller reaches [built: `search/mantle/sse/`;
  `tests/test_search_is_per_collection.py`].
- Semantic: routed by an anchor set. An anchor's id is `uuid5(sha256(label ‖ model_id ‖
  embedding))`, and that one id is the cluster id, the key-derivation input, the AEAD associated
  data and the mesh region [built: `search/anchors/anchorset.py`]. The writer supplies vectors with
  a named space; two vectors compare only within one space [built: `api/vectors.py`].

Filters resolve to a set of ids and are intersected with the light cone before retrieval, so a
filter naming an unreadable artifact looks the same as one matching nothing [built: README "Query
syntax"; `search/field_filters.py`].

## 9. Mesh and sync

Nodes peer through content-addressed, Ed25519-signed shards grouped into anchor-keyed regions, and
reconcile with an incremental Merkle sync over per-leaf digests [built: `mesh/`, `mesh/sync.py`,
`leaf_digest` table]. Every stored object is ciphertext, so the medium in between can be untrusted
[built: `mesh/`; reasoning in pharos: `design/substrate-one-field.md` §5].

A tree whose depth is derived from where nodes differ, in place of a fixed leaf count, is
planned [designed: pharos `design/substrate-one-field.md` §7 item 4].

## 10. Interfaces

Five HTTP routers: artifacts, grants, events, system and MCP [built: `routers/`]. The MCP surface
exposes seven tools (create, update, delete, list, get, get children, recall), and each dispatches
into the same REST handler with the caller's own principal, so an agent gets exactly the behaviour
and errors a direct client gets [built: `routers/mcp_router.py` and README "The surfaces"]. The OpenAPI schema
is always served [built: README].

## 11. Performance

The figures below were measured on 2026-08-14 and 2026-08-15 on a working store
[measured: pharos `design/retrieval.md` §7, §11, §12]. Since 2026-11-08 the lexical index is keyed
per collection rather than per owner [built: `tests/test_search_is_per_collection.py`], which
changes the cost model those runs found. They are kept here as the baseline. Current figures will
replace this section before publication.

| measure (warm medians, server side) | value |
|---|---|
| query matching nothing (fixed overhead) | 103 ms |
| vector arm only | 201 ms |
| text arm only | 355 ms |
| text and vector, in series | 498 ms |
| 1, 5, 20 results returned | 376, 346, 368 ms |
| 100 results returned | 2,362 ms |
| one query term, after a 15–20% fix | 35.3 ms |
| ten query terms, after that fix | 184.2 ms |

Retrieval quality on seven held-out questions: text alone hit@3 2/7, vector alone 6/7, the union of
both arms 7/7, with no fusion constant [measured: pharos `design/retrieval.md` §8].

What the August runs found [measured: pharos `design/retrieval.md` §12]: lexical cost was linear in
the number of separately keyed owners, about 20 ms per query term, because one term was probed once
per owner; and returning results is linear in how many are returned. The first is what per-collection
keys were built to change. Whether they did is the first thing the next runs must measure.

Still to measure for this paper [designed]: write latency through the chokepoint,
key issue with a cold and a warm cache, light-cone resolve against grant count, revocation to
effect, event fan-out, and the size of the store per artifact.

## 12. Operating a node

A node is four things, and a backup missing any one does not restore: the lattice file, the key
material, the content tiers, and the derived search indexes [built: README "Backing a node up"].
The lattice is copied with `VACUUM INTO`, which gives one consistent file without downtime; a plain
copy of a WAL database while it runs can silently miss recent writes. Key material is kept apart
from the lattice and under different custody, because the two together surrender the whole store.

## 13. Limits and open items

- The graph is visible to the store operator (§6). Hiding it is not attempted.
- Node-sealed fields are held under a node key, not principals' keys [designed].
- Under default custody the ledger of authority changes is recorded, not enforced (§4).
- Live events are at most once by design; consumers that need every event use the durable class.
- A principal who has already read plaintext keeps it. Revocation stops future access, as in every
  system of this kind.
- The derived index rebuild is slow under write contention, so indexes are backed up as data.
- Current performance figures are still to be measured (§11).
- The authorship record covers only what happened inside Agience, and cannot rule out AI output
  retyped by hand (§4).

## 14. Relation to other work

This section is still to be written. It will cover encrypted databases and searchable encryption, capability systems and attenuation,
content-addressed stores, and event-sourced stores. Each comparison will name what Mantle does
differently and cite the work.

## Declaration of generative AI use

The authors used Anthropic's Claude Opus (versions 4.8, 5 and 5.5) in the preparation of this work.
Its contribution was to write code, and to generate and validate content. The ideas, the
construction and the claims are the authors'. No other generative AI tool was used. The authors
reviewed and edited all output and take full responsibility for the content of this publication.
