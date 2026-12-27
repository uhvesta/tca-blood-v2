# tca-blood-v2

A Blood-native, zero-allocation evolution of [tca-blood](https://github.com/uhvesta/tca-blood).
A feature is its state, its actions, its requests, and its reducer; `Store` manages the action loop,
debouncing, and cancellation with zero heap allocations on the hot path, and `TestStore`, `Probe`,
and `explore` give exhaustive virtual-time and invariant testing.

```bash
blood pkg add github:uhvesta/tca-blood-v2
```

The package is called `tca` (`version: "0.2.0"`). It needs Blood 0.0.23 and depends only on `std`.

## What's new in v2

- **Zero-allocation `Store.send`:** `Store` reuses its internal `Effect`, `inbox`, and `scratch`
  buffers across sends, and skips queue work completely when an action emits no effects.
- **Typed `Copy` cancel/debounce keys (`K = u64`):** Replace formatted `str` keys (`"sync:$path"`)
  with a `Copy + Eq` enum or integer key so debouncing and cancellation allocate nothing.
- **Direct dispatch (no stored `fn` pointer):** `Store` is pure data — reducers are passed to `send`,
  so LLVM can inline them, reducers can use deterministic Blood services (`needs { std.sys.Clock }`),
  and `Store` lives straight inside `std.hot` for C/Rust FFI with no `park`/`wake` wrapper.
- **In-flight cancellation tracking:** `Store.next_step` emits `Step.Cancel(key)` whenever a newer
  `Cancel`, `run_as`, or `debounce` supersedes an in-flight keyed request.
- **Virtual-time `TestStore` & `Probe`:** `TestStore` enforces `due_ns <= now_ns` (`advance(ns)`),
  in-flight cancellations (`cancelled(key)`), and state invariants (`check`). `Probe` brings the same
  exhaustive effect/time/invariant testing plus projected-slice assertions to large or opaque states
  that cannot derive `Eq` or `Show`.
- **Deterministic state-machine fuzzer (`explore`):** Seeded xorshift64* explorer that drives
  thousands of pseudo-random actions, checks invariants after every step, and prints the exact
  failing action trace.

## Example

```blood
@derive(Copy, Eq, Show) enum Slot { Search }
@derive(Eq, Show) enum Action { Typed(str), Found(Vec<str>) }
@derive(Eq, Show) enum Request { Search(str) }
@derive(Eq, Show) struct Page { query: str = "", hits: Vec<str> = [] }

priv fn reduce(mut s: Page, move a: Action, mut fx: tca.Effect<Action, Request, Slot>) {
    match move a {
        .Typed(q) => { s.query = q.clone(); fx.debounce(.Search, 300_000_000, .Search(move q)) }
        .Found(hits) => s.hits = move hits
    }
}
```

```blood
let store = tca.Store.new<Page, Action, Request, Slot>(Page {})
store.send_at(std.sys.Clock.now(), .Typed("blood"), reduce)
store.settle(std.sys.Clock.now()) { move req =>
    if req is .Search(q) { /* run search */ }
}
```

## Testing

```blood
test "debounced search waits 300ms" {
    let t = tca.TestStore.new<Page, Action, Request, Slot>(Page {})
    t.send(.Typed("bl"), reduce) { mut s => s.query = "bl" }?
    t.advance(100_000_000)
    t.send(.Typed("blood"), reduce) { mut s => s.query = "blood" }?
    t.advance(250_000_000)
    t.assert_none_due()?
    t.advance(50_000_000)
    t.requested(.Search("blood"))?
    t.finish()?
}
```
