# PartialBindReceipt 1.0

[配布ZIPをダウンロード](./PartialBindReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Check a callback or wrapper refactor against actual Python argument binding and advertised signatures.** A partial's stored keyword can be overridden by a later call; writing a closure that locks it or changes positional concatenation can alter the eventual parameter values. Even a signature that accepts a call can disagree with the actual invocation. This offline CLI replays explicit wrapper policies around fixed harmless functions, exposes actual slot values and inspection diagnostics, and chooses the smallest permitted step edits satisfying declared views.

日本語（配布ZIP内: `README.ja.md`） · Sources and validation（配布ZIP内: `VALIDATION.md`） · [MIT](LICENSE)

## Try

Python 3.10+ intended; CPython 3.12.16 verified (especially version-sensitive inspect behavior). Standard-library only, no install, external API, account or network. Extract the full ZIP and run from the project directory. On Windows, use py -3 if necessary.

```sh
python3 -B partial_bind.py plan examples/01-keyword-override.json --out receipt.json --export replay
python3 -B partial_bind.py check examples/01-keyword-override.json receipt.json
python3 -B replay/replay.py replay/recipe.json > actual.json
```

actual.json matches replay/trace.json. The export runs independently of the planner. Choose new paths; existing output is never overwritten. The example uses a regular function f(a,b="B",c="C"), frozen positional a=1 and keyword b=2. Later b=9 overrides b=2 in a genuine partial; the candidate locking closure uses b=2 instead. The selected one-step edit returns to partial and keeps declared actual binding. Signature is a separate soft observation. See walkthrough/ for this checked-in generated result and examples/index.json for 35 synthetic cases.

## Input contract

Exactly version (integer 1), steps, fixtures and views.

```json
{
  "version":1,
  "steps":[{"old":{"op":"partial"},"choices":[{"op":"closure_lock"},{"op":"partial"}]}],
  "fixtures":{"Main":{
    "shape":"regular",
    "presets":[{"args":[1],"kwargs":[["b",2]]}],
    "calls":{"Override":{"args":[],"kwargs":[["b",9]]},"Empty":{"args":[],"kwargs":[]}}
  }},
  "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"actual","call":"Override","target":"old"}]
}
```

steps has 1–48 entries each exactly old and choices. A policy has exactly op. Choices has 1–5 distinct policies, index zero initial candidate; old is not implicitly a choice. Fixture count 1–6. Each fixture has exactly shape (see catalog), presets (one args/kwargs object per step, even if ignored), calls (1–8 named argument objects).

Each argument object has args (0–8 scalar values), kwargs (0–8 ordered [key,value] pairs). Keyword key must start with ASCII letter or underscore, followed by up to 31 ASCII letters/digits/underscores. Repeated key in one pair list is rejected; cross-layer overlaps are intentionally modeled. Values: null, integer -10000..10000 (boolean excluded), or printable ASCII string ≤32 characters. Fixture, call and view IDs start with an ASCII letter and have up to 31 more ASCII letters/digits/underscore/hyphen. Duplicate JSON object names, oversized JSON >6,000,000 bytes, unknown fields, invalid bounds rejected.

### Fixed callable catalog

These are genuine local Python functions with the following parameter signatures, returning only their bound local parameter values. No user-provided code, dynamic import/callable names, or arbitrary signatures are executed. Choose a shape that approximates your wrapper concern.

| shape | parameters |
|---|---|
| positional | (a,b="B",/) |
| regular | (a,b="B",c="C") |
| mixed | (a,/,b="B",*items,c,d="D",**extra) |
| optional | (a="A",/,b="B",*items,c="C",**extra) |
| strict | (a,/,b,*,c="C") |
| kwonly | (*,a,b="B") |
| variadic | (*items,**extra) |
| poextras | (a,/,**extra) |
| pdefault | (a="A",/,**extra) |
| bare | () |

### Policy op

Every step constructs a new callable around the preceding one, or retains/resets it. Presets are literal frozen arguments. Calls are independent probes at each stage (they do not modify the wrapper). No call results feed later steps. Positional and keyword argument order is preserved.

| op | operation |
|---|---|
| partial | actual functools.partial(parent,*preset args,**preset kwargs) |
| partial_pos | actual partial with only preset args, ignore preset kwargs |
| partial_kw | actual partial with only preset kwargs, ignore preset args |
| closure_prepend | fixed generic closure prepends stored args; stored kwargs merged with later kwargs (later wins) |
| closure_append | fixed generic closure appends stored args after later args; later kwargs wins |
| closure_lock | fixed generic closure prepends stored args, but stored kwargs wins (runtime mapping then stored mapping) |
| closure_strict | fixed generic closure prepends stored args, calls parent with separate stored and later keyword unpacking; overlap can be TypeError |
| reset | reset to original fixture function, discarding all accumulated wrappers |
| noop | keep current callable |

A genuine partial may be constructed with arguments that are not yet valid for its function. Native call and inspection outcomes are recorded separately. Closures do not set __wrapped__ or a custom __signature__: their generic exposed parameters are *args, **kwargs. Without custom state, adjacent genuine partial objects can be flattened by CPython, keeping inner frozen positional values first and later keyword overrides. A closure boundary remains an independent wrapper call. Keyword argument ordering (including collected **extra) can change with different merge directions even when mapping values match. A duplicate at separate unpacking or at original parameter binding produces native TypeError. We normalize all TypeError for these benign functions to one status; we do not parse changing error texts or guess user-level exception reasons.

### Trace semantics

Each stage records signature and calls. stage 0 is the original callable. For each named probe (up to 8), the tool executes current callable and invokes inspect.signature(...).bind and bind_partial independently on the **exposed** signature. Returned records:

- signature: status ok with ordered parameters [name,kind,has_default,default], or unavailable if inspect raises TypeError/ValueError. PO positional-only, PK positional-or-keyword, VP variadic positional, KO keyword-only, VK variadic keyword. has_default differentiates a real null default from no default.
- calls: map of probe ID to actual, bind, bind_partial, agreement.
- actual status ok with bound list of [name,value] in original function parameter order (defaults included); otherwise type_error.
- bind/bind_partial: status ok with explicit (only supplied bindings) and with_defaults (apply_defaults), each list [name,value] in exposed signature parameter order; type_error on binding failure; unavailable if no signature.
- Values for VP are lists, and VK ordered [key,value] arrays, rather than unstructured JSON maps, to retain keyword order. Defaults are included for actual calls; partial inspection bindings do not include already removed slots, and are not directly the same value record.
- agreement true/false compares only acceptance (actual succeeds vs full bind succeeds); null when no signature. It does not compare value payload or guarantee validity for new arguments.

Important version-specific examples: partial(PO-required function with **kwargs, a=7) can have unavailable signature yet succeed with later positional a; partial(optional,1,2) can have a signature accepting keyword b via **extra although actual call reports duplicate positional/keyword b. In CPython 3.12.16, bind_partial for a two-PO signature can accept a keyword for a later PO slot when an earlier required slot is omitted, despite actual call not accepting it. These are measured diagnostics, not language guarantees. Always evaluate actual outcomes as the ground truth for the restricted scenarios. Merely having inspect.bind success or bind_partial success is not a proof a real invocation succeeds.

### Observation contract

views: 1–60 named observations, unique id, at least one hard target. Each has id, fixture, stage, metric, target. Stage 0 initial, n after step n. target old preserves old observation, candidate preserves choice-zero observation; soft affects secondary rank only. Metrics:
- state: complete signature and all calls at stage
- signature: exposed signature status/metadata
- calls: all named actual+diagnostic results
- actual, bind, bind_partial, agreement, call: also require call = probe ID; call gives the entire record, the others one field.

No extra keys except call for call-specific views. Exact equality on scalar values and ordered lists. Inputs with null are explicit arguments, not missing values. If only signature is targeted, actual outcomes can drift; if only actual is targeted, diagnostics may differ. Full traces remain visible regardless. You can set simultaneous hard old and candidate views (if achievable).

## Search and output

Native actual calls + inspect supply observations. Start with old and choice-zero traces; form hard targets. Search increasing edited step count, complete entire first feasible depth, rank by edited site count, number of declared observations differing from base (all targets including soft), then entire choice-index vector lexicographically. Minimum is confined to permitted choices and declared fixtures/observations, not source-code size or all possible calls. --cap 1..10,000 candidate evaluations, default 10,000; choice zero counts, old doesn't. If the cap interrupts the current depth, no repair even if a possible solution was found. Full exhaustion without feasible vector yields hold_infeasible. Nominal product is not materialized. Large profiles can take time; cap is not a time guarantee. Receipt above JSON bound fails closed.

Exit 0 match/repair, 3 hold_cap/hold_infeasible, 2 invalid input/I/O/limit/check mismatch. Receipt includes canonical contract digest, runtime, all reference traces/targets, candidate evaluation counts, and on success selected steps/trace/observations, edits, score. check regenerates the whole receipt with recorded cap and current runtime; runtime mismatch may fail (not a signature or proof for arbitrary inputs). Valid holds also verify. Export on success writes replay.py, recipe.json, trace.json, observations.json. No mutation of user code, software projects, live callbacks or external resources. Returned values include all literal values; don't put secrets or personal data in shared receipts.

## Limits and verification

Only fixed synthetic callable shapes, scalar values and declared wrapper policies. No arbitrary functions, decorators, partialmethod/descriptors, custom signature, custom object/keyword behavior, Python 3.14 Placeholder, mutable default objects, async/concurrency, dynamic code generation, security or type checking. Real application return values and side effects are intentionally not invoked. Version-specific inspect behavior verified only on CPython 3.12.16. New Python may differ. No market demand, novel mechanism or universal correctness claim. Independent slot binder and inspection-shape model, exhaustive objective and actual native dense tests documented in VALIDATION.md.

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```
