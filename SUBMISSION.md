# Portal Submission Draft

## Title

Text Equivalence Verifier: consensus-safe per-aspect comparison

## Category

Builder / Intelligent Contracts

## Short Description

An Intelligent Contract that compares two texts without asking validators for a
holistic similarity score. The parties countersign 1-12 atomic comparison
aspects first, one party submits an immutable text pair, the other countersigns
the pair's hashes, then the contract asks for one equivalence bit per aspect,
compares only the two text hashes plus the fixed-length bit vector, and
aggregates deterministically.

## What To Lead With

Similarity does not converge; per-aspect equivalence does. If validators are
asked "how similar are these texts", they return incompatible numbers. If they
are asked "do these texts agree on aspect K", the answer can be reduced to a
single bit and compared.

This is not an "AI decides X" wrapper:

1. Aspects are countersigned before texts are judged.
2. The submitted text pair is immutable and countersigned by the non-submitting
   party before evaluation.
3. All-whitespace aspect sets are rejected before hashing.
4. The only nondeterministic output is a fixed-length bit vector.
5. Prose is never compared by consensus.
6. `UNDETERMINED` is a real verdict, not silently treated as divergent.
7. The verdict is bound to hashes of both judged texts.

## Review Notes

- Written for hosted Studio's observed schema runner on 2026-07-30: `v0.2.16`
  with pinned `py-genlayer`, because Studio rejects `py-genlayer:test` during
  schema loading.
- Uses a compatibility wrapper for structured/text JSON prompt output, plus
  `gl.eq_principle.prompt_comparative`.
- Initial Studio deployment verified:
  `0x752A55682616CdffA6C8dE74453551A089E61a1D`.
- Deploy tx finalized:
  `0x2dbe100a68c38408cb8348db31ead3d26a98f322a4fa236f558a49d5ee778314`.
- `open_comparison` smoke tx accepted:
  `0xa9899e369b2b9bc10f72623382b12a539a9b6db2b273c6d1705c68db4ec2499a`.
- Full LLM evaluation against live text pairs was not simulated.

## Review Response

Revision for the Jul 31 review request:

- `submit_texts` is now one-shot; a submitted pair cannot be replaced before
  evaluation.
- The non-submitting party must call `countersign_texts(id, hash_a, hash_b)`
  before `evaluate`, so one party cannot unilaterally choose the judged pair.
- `open_comparison` explicitly rejects an all-whitespace aspect set.
- README test plan updated to cover pre-evaluation text replacement,
  uncountersigned texts, and whitespace-only aspects.
- Updated Studio deployment:
  `0xF29c3c7f738aA4e0339067704E11DbfCf012A066`.
- Updated Explorer:
  `https://explorer-studio.genlayer.com/address/0xF29c3c7f738aA4e0339067704E11DbfCf012A066`.
- Updated deploy tx:
  `0x3b317e4fd1d17ebdd14accc97844be1f10fbfac466f9af677084a1687f8ead40`.
