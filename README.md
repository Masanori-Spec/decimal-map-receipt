# DecimalMapReceipt

[配布ZIPをダウンロード](./DecimalMapReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`）

Free offline CLI for reviewing a migration between Java 21 TreeMap and
HashMap when the keys are BigDecimal. It compares the operation trace,
reports presence, returned value, retained-key representation and insertion
binding, and proposes a minimum number of authorized exact-scale edits.
No rounding, reflection into private JDK internals, account, network or
production data is used.

## Why

BigDecimal distinguishes numerical equivalence from representation equality.
For example, the keys represented by ["10",1] and ["100",2] both mean one.
TreeMap with natural ordering treats them as one key. HashMap with standard
BigDecimal equality treats them as different keys.

With a TreeMap, put(1.0,null) followed by putIfAbsent(1.00,"a") updates
the existing null mapping while retaining the first key's representation.
With a HashMap, the same operations create separate mappings. A get returning
null does not reveal whether the key is present. Deletion and reinsertion
can change which representation must be preserved. Merely stripping all zeroes
can be too coarse: it changes observable keys, and cannot reproduce a HashMap
trace that needs two simultaneous representations.

This tool checks all operations in the supplied trace and allows only the
explicit exact rescalings. It does not choose a business equality policy for
you.

## Quick start

Requires Python 3.10+ standard library. The core CLI needs no Java.
Native verification needs a trusted, locally installed full JDK 21, including
the jdk.compiler module. Nothing is installed or downloaded by this project.

From the extracted ZIP directory:

    python decimal_map.py plan examples/null-put-replace/contract.json --output proposal.json
    python decimal_map.py check examples/null-put-replace/contract.json proposal.json
    python native_check.py examples/null-put-replace/contract.json proposal.json

plan prints a receipt and optionally creates a new proposal if feasible.
check recomputes the optimum and compares the exact canonical proposal to
the supplied file. native_check compiles the bundled, self-authored Java
witness in a temporary directory, runs actual JDK TreeMap/HashMap operations
and exact BigDecimal.setScale(..., UNNECESSARY), and compares the entire
native observation (including fields not selected by the contract).
Omit the proposal for old/candidate verification only, including a hold case.

Exit codes: 0 ready/checked/native match; 1 invalid input, I/O or native
failure; 2 no authorized solution (plan only). Proposal output is exclusive
creation; never overwrites existing files or symlinks.

## Contract

See the complete, synthetic JSON files under examples/. Set:

- profile: jdk21-bigdecimal-map-v1.
- old_mode and candidate_mode: tree (TreeMap natural order) or hash
  (HashMap standard equality).
- observe: values, representation, or binding (defined below).
- operations: a single ordered array, 1–60 elements. Every operation has
  id, op, old_key, candidate_key, value, allowed_scales.

For example, an operation can be:

    {
      "id": "o1",
      "op": "put",
      "old_key": {"unscaled":"100","scale":2},
      "candidate_key":{"unscaled":"10","scale":1},
      "value":"sample",
      "allowed_scales":[0,1,2]
    }

A key is the exact integer coefficient times ten to the power of minus its
scale. It uses a canonical signed decimal integer string (up to 24 digits,
zero spelled "0") and an integer scale in -12..12. No binary floating point
or rounding. Old and candidate keys for each operation must represent the
same mathematical value. The candidate may be repaired only to listed
scales whose rescaling is exact within the digit bound; 1–5 unique scales
including the current candidate scale.

Allowed ops are put, put_if_absent, replace, remove, get, contains.
put_if_absent is Map.putIfAbsent; replace is the one-value Map.replace(K,V).
The first three accept a string token or null; all other operations require
value=null. IDs and nonnull values are ASCII tokens beginning with an English
letter, followed by letters, digits, underscore or hyphen, length 1–32.
IDs must be unique. Both maps start empty; seed data may be expressed as put
operations. There are no callbacks or arbitrary code.

Contract and proposal JSON must be UTF-8, at most 256,000 bytes; exact fields,
no duplicate keys, no nonfinite values. The local grid for each numerical class
is capped at 4096 and the sum of local grids at 32768.

## Observation

Every operation's receipt shows:

- had: whether the key was present before the operation, independently of
  whether its value was null
- result: actual return value (contains has a Boolean; others return the
  previous, removed or retrieved value, as applicable)
- route: ID of the earlier insertion that supplied the matching existing
  key, or null
- entries: full bucket of representations of that numeric value after the
  operation; each entry contains its exact key, value and retained insertion
  ID. Sorted by scale, then integer coefficient purely for reporting.

A successful overwrite retains the first insertion's key object/representation
while updating its value. A deletion followed by insertion gives a new origin.
The native witness explicitly uses a new BigDecimal object for each synthetic
operation **after** exact native rescaling; this avoids confusing cached
zero/other shared BigDecimal objects with insertion provenance. An
IdentityHashMap tags actual retained keys without changing the tested Map.
This is an insertion-event witness for this controlled replay, not a general
object-identity promise for applications that reuse objects.

Three nested observation policies:

| Policy | Equality required at every operation |
|---|---|
| values | Presence, return value, cardinality and multiset of values within the affected numeric class |
| representation | values plus exact key representation associated with each value |
| binding | representation plus routed insertion ID and representative insertion IDs |

Unselected differences remain visible in the full old/new records. The values
policy may permit routing to a different same-valued entry or changing the
representative scale. Choose representation or binding if the application
consumes those properties. HashMap iteration order is never compared.

## Exact bounded optimization

Each allowed operation scale differs from its candidate scale at cost one,
regardless of the magnitude of the scale change. Old keys, operation kinds,
IDs, order and values, the mathematical key values and the candidate map
implementation cannot change. Candidate constraints must hold at every
operation, including intermediate states.

Operations on different numerical values cannot address the same mapping in
either supported map. All observations examine the affected numeric cohort
only. Therefore, local subsequences for distinct numeric classes are
independent: feasible choices form a Cartesian product, minimum total cost
is the sum of local minima, and counts multiply. Enumerate every authorized
local scale tuple and compare the full local trace; choose minimum cost and
lexicographically smallest signed scale tuple in operation order. Combining
local choices gives the global lexicographically smallest minimum-cost
scale vector. The 60-operation, 20-class example has 27^20 global combinations
but 540 local configurations. It requires 20 edits under values policy;
3^20 global feasible choices and one optimum.

The receipt exposes each class's local count, feasible count, optimum count,
status, and selected scales (the diagnostic normalized numeric-class scale
can lie outside the input-scale bound), plus exact global counts represented as decimal
strings and total cost on ready results. A class's hold means no proposal
for the entire contract. Local options in a hold receipt are diagnostic, not
partial permission to apply. The proposal lists the candidate mode and exact
key for every operation; SHA-256 binds canonical content, not identity or
authorization. Recompute before using it.

To use in migration review, transcribe an explicitly bounded trace including
null mapped values (keys themselves may never be null), query/remove
paths, reinsertions, and alternate scales. Include all meaningful
representation-sensitive checks; supply permitted exact rescalings. Review
all changes and test your own application before applying them.

## Scope

Single-threaded ordinary unspecialized TreeMap<BigDecimal,String> (natural
ordering) and HashMap<BigDecimal,String> only, empty starting maps,
non-null literal bounded BigDecimal keys, short tokens or null values, six
operations. No custom comparator, subclass, arbitrary code, null keys,
mutable key, putAll, compute/merge callbacks, range/nearest-key query,
iteration/serialization order, concurrent access, global-size-only
observation, identity comparisons outside the controlled witness, application
arithmetic, real prices or data sets. No guarantee beyond the supplied trace,
allowed finite grid, key bound or Java 21 profile. Production compatibility,
other JDK versions/platforms, performance on real workloads, demand and
patentability are untested/unclaimed.

## Official sources and differentiation

- [Java SE 21 BigDecimal API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html):
  compareTo compares numerical value; equals requires value and scale;
  setScale with UNNECESSARY rejects inexact conversion.
- [TreeMap API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeMap.html):
  equality by ordering, even where inconsistent with equals.
- [HashMap API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html):
  null values are permitted, no encounter-order guarantee.
- [Map API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html):
  presence, return values and putIfAbsent/replace behavior.
- [OpenJDK 21u TreeMap source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/TreeMap.java)
  and [HashMap source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/HashMap.java):
  implementations of key lookup and mutation were the comparison target.
  The retained representation and null/reinsert outcomes were verified with
  the installed 21.0.13.1 runtime, rather than relying on unspecified object
  identity across implementations.

Existing options include explicit normalized key objects, BigDecimal
stripTrailingZeros, natural/comparator-based TreeMap and HashMap, and ordinary
unit tests. This tool adds operation-by-operation cohort evidence, selectable
representative/binding contracts, and exact factorized scale-only repair;
it is not a new Map implementation. The existing portfolio's
[DecimalScaleReceipt](https://github.com/Masanori-Spec/decimal-scale-receipt)
checks Parquet DECIMAL precision/rounding/casting; KeyQuay addresses YAML keys
and JoinPolarity SQLite equality. This project instead addresses Java map
mutation and lookup traces, including null values and retained-key origin.
No OpenJDK source is bundled or copied. This project uses the MIT license.

## Verification

Independent rational oracle uses fractions.Fraction, a list of entries
and direct search rather than the application's integer canonical cohort
and dictionary model. Full Cartesian enumeration checks the app's local
factorization on 153 contracts, all ready/hold, optimum count/cost and
tie decisions. Dense two/three-operation traces cover two modes, three
key representations and all six operations with null/non-null writes.
Actual JDK21.0.13.1 verifies every small full-grid trace, all two-operation
dense cases, exact rescaling and the large factored contract.
36 public CLI example packs contain checked native observations.

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py

On a fresh extracted copy, regenerate the examples:

    mv examples examples-original
    python -B tests/fixtures.py
    diff -r examples-original examples

Verification reports in verification/ are reproducible. Python 3.12 and
3.13, OpenJDK 21.0.13.1 on Linux tested. No dependencies outside the standard
library and existing JDK; every example is synthetic.
