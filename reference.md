# The Trail Language Reference

**Version:** 1.0.0 · 2026-07-18
**Status:** Normative. The 1.0 core is implemented and executes: expressions and built-ins (§7), user functions (`def`, §8.8), `universe`/`model`/`score`/`signal`, multi-source resolution with per-cell coalescing and the `@` field-reference qualifiers (§5, §6.3), point-in-time cross-frequency alignment (§4.4-§4.5), the temporal/calendar operators (§7.3), runtime configuration (§10), the data-source contract (§11), and the interactive dialect and discovery meta-commands (§1.3). Constructs that parse but whose *execution* is a post-1.0 extension point are labelled *(post-1.0)*: `strategy`/`backtest`/`learn` execution, cross-model export references, registered functions (§7.6, §11.5), and provider vocabularies such as `bank.*` (§10.2, Appendix B). The `@ asof`/`@ params` qualifiers are a different case: they do not parse - the parser rejects every selector other than `entity(...)` and `align(...)` (Appendix B). The data model is `(entity x time@frequency)`.

This document is the authoritative specification of the Trail language: its lexical structure, data model, expression semantics, built-in functions, declarations, diagnostics, and runtime configuration.

---

## 1. Introduction

Trail is a small, total, declarative language for computing financial indicators, scores, and screening strategies over panels of entities. Trail programs are written by humans and by AI agents; they are data - stored, diffed, validated, generated - not code.

A representative program:

```trail
universe us_main = stocks where meta.exchange in ("NYSE", "NASDAQ") and meta.is_active

model quality on us_main at annual {
    desc "Margin quality with trend confirmation"

    operating_margin = income.operating_income / income.revenue

    score om_score weight 7 {
        2 if operating_margin > 0.12
        1 if operating_margin > 0.05
        else 0
    }

    export composite = weighted_score()
}
```

### 1.1 Design invariants

Every conforming implementation MUST preserve:

- **I1 - Panel model.** Every field and every expression denotes a value per `(entity, time)` cell. There is no scalar context and no per-entity iteration; the two axes are fixed.
- **I2 - Totality.** Every Trail program terminates. The language has no loops and no recursion. User-defined functions (`def`, §8.8) are permitted but are **non-recursive expression macros** - inlined at their call sites before compilation - so they add no computational power that could threaten termination or static analysis.
- **I3 - Static analyzability.** A program's complete data requirements - fields, sources, window lengths, functions - are derivable without executing it.
- **I4 - Point-in-time safety.** No expression can observe data from a later period than the cell it computes. Forward-looking constructs are legal only inside `learn.target`.
- **I5 - Vectorized execution.** Every construct lowers to columnar operations; implementations MUST NOT execute per-row interpreted code for any built-in.

These invariants are what make Trail safe for agent authorship: a program that parses and validates is guaranteed to terminate, to have known data needs, and to be incapable of look-ahead bias.

### 1.2 What 1.0 executes, and what is deferred

The 1.0 core is a complete, executing language. Everything below is normative and implemented unless explicitly marked *(post-1.0)*.

| Status | Constructs |
|---|---|
| **1.0 (normative, executes)** | expressions and built-ins (§7); user-defined functions (`def`, §8.8); `universe`, `model`, `score`, `signal`; the optional `track` prefix and persisted views (§8.9); the frequency ladder and cross-frequency alignment at every context (`annual`/`quarterly`/`monthly`/…, §4.4); the point-in-time known-date model (§4.5); multi-source resolution - precedence chains, per-cell coalescing, and the `@ source` / `@ entity` / `@ align` field-reference qualifiers (§5, §6.3); the temporal/calendar operators (§7.3); `ttm`/`trailing`/`to_*`/`resample`/`asof` frequency transforms (§7.7); runtime config (§10); the data-source contract (§11); the interactive dialect and discovery meta-commands (§1.3); `import` source-level inclusion (§8.1); `strategy`/`backtest`/`learn` **parse** without execution |
| **post-1.0 (extension point)** | `strategy`/`backtest` execution (gates, fallback sleeves, exposure); `learn` execution and weight tables; cross-model export references (`MODEL.export`); registered functions (§7.6, §11.5); the `@ asof` and `@ params(...)` qualifiers and provider vocabularies such as `bank.*` (§10.2, Appendix B); `sply`, `roll_tail_mean`; execution semantics of `on_missing median` (parses; treated as `skip`, `W-MEDIAN-DEFERRED`) |

An implementation MUST reject a construct it cannot execute using the diagnostics of §9 - never by silently ignoring it. Attempting to *execute* a parse-only construct raises `E-PHASE-DEFERRED`; a call to an unimplemented function name is `E-FUNC-UNKNOWN`.

### 1.3 Two dialects: model files and the interactive REPL

Trail has two parse surfaces that share one lexer and one expression grammar but differ at the top level:

- **The file grammar** (`start`, §12) - the language proper. A `.trail` file is a sequence of declarations (§8): pure panel computation, total, statically analyzable, side-effect-free. This is what agents generate, what `deps.extract` plans against, and what gets version-controlled. It contains **no** meta-commands.
- **The interactive dialect** (`repl_line`, §12) - a strict superset for REPLs, notebooks, and other interactive front-ends. A repl line is a **meta-command**, a declaration, or a bare expression. It exists so interactive discovery and evaluation feel native without polluting the file format.

This split is deliberate: discovery is an authoring-time question ("what *can* I write?"), not a computation ("what does this compute?"). Keeping meta-commands in the interactive dialect only means a model file stays a clean computation artifact - a meta-command in a file is a syntax error (mirroring how IPython magics are invalid in a `.py` module).

**Meta-commands** begin with `?` and return a **catalog result** - a titled metadata table (fields, functions, sources), never a `(entity × time)` panel. They are a distinct value domain from expressions; an implementation MUST NOT let a meta-command flow into panel computation.

| Form | Meaning |
|---|---|
| `?` | the full catalog: namespaces and their field counts, plus function/source totals |
| `?<namespace>` | list the fields (and kinds) in a namespace - e.g. `?income` |
| `?<namespace>.<field>` | describe one field (column, kind) - e.g. `?income.revenue` |
| `?<function>` | describe a built-in (axis, arity, summary) - e.g. `?cagr` |
| `?<source>` | describe a configured source (driver, options) - e.g. `?fmp` |
| `?fields` \| `?functions` \| `?sources` | list all fields / all functions / all configured sources |

The resolver disambiguates a single `?<name>` by lookup order: exact field path → namespace → function → source → the `fields`/`functions`/`sources` category words → "unknown".

**Discovery front-ends.** The catalog engine is a single core; meta-commands are one front-end onto it. The same core backs the `trail catalog [target]` CLI command, and - as they land - an MCP discovery tool and Jupyter line/cell magics (`%trail`, `%%trail`). Because discovery is mandatory in the source contract (§11), a configured source additionally reports **per-source** resolution, which doubles as the source coverage probe.

Discovery reads only the registries (schema, built-in functions, configured sources) and never executes a program, so it is always safe and side-effect-free.

---

## 2. Notation and terminology

Grammar excerpts use Lark notation: `"literal"` terminals, `UPPER` token names, `lower` rules, `?rule` inlined-when-single-child, `x*`/`x+`/`x?` repetition. The complete normative grammar is §12.

- **Panel** - a rectangular association from `(entity, time)` to values; the sole evaluation domain.
- **Cell** - one `(entity, time)` position.
- **Broadcast series** - a panel whose value is constant across the entity axis (index levels, macro rates, universe aggregates).
- **Group** - the set of cells a cross-sectional operator computes within: `(time × universe)`, optionally refined by a `by` field.
- **Known-date coordinate** - the instant a cell's value became knowable (a filing or trade date); the coordinate alignment places the value by, distinct from its period-end `time` (§4.5).

---

## 3. Lexical structure

**Encoding** is UTF-8. **Whitespace** separates tokens and is otherwise insignificant; statements are newline-separated by convention but delimited by the grammar, not by newlines.

**Comments** run from `#` to end of line and may appear anywhere whitespace may:

```trail
# a full-line comment
roa = income.net_income / avg2(balance.total_assets)   # trailing comment
```

Comments are not tokens; implementations MAY preserve them for formatting tools.

### 3.1 Tokens

| Token | Pattern | Valid examples | Invalid examples |
|---|---|---|---|
| NUMBER | `/[0-9][0-9_]*(\.[0-9]+)?([eE][+-]?[0-9]+)?/` | `0`, `2.5`, `200e6`, `1_000_000`, `4.5e-2` | `-3` (unary minus is an operator), `.5` (leading digit required), `1.` (trailing digit required) |
| STRING | `/"[^"]*"/` | `"NYSE"`, `"Total Debt"` | `'NYSE'` (single quotes), escapes (none) |
| Boolean | `true` \| `false` | `true` | `True`, `TRUE` |
| NAME | `/[a-zA-Z_][a-zA-Z0-9_]*/`, excluding reserved words | `roa`, `fcf_per_share`, `_tmp` | `3yr_avg` (leading digit), `weight` (reserved) |
| DATE | `/\d{4}-\d{2}(-\d{2})?/` | `2010-01`, `2025-12-31` | `2010/01` |
| DURATION | `/\d+[dmy]/` | `45d`, `3m`, `1y` | `45 days` |

**Operators and punctuation:** `+ - * / % ^ == != > < >= <= ?? @ = . , ( ) { } ..`

### 3.2 Reserved words

The following cannot be used as assignment, score, model, universe, signal, or strategy names:

```
and annual at backtest benchmark by costs daily def desc else equal export
exposure fallback false for from gate hold_band hourly if import in learn
median method minute model monthly not on on_missing or pit_lag quarterly
rebalance report score segment select signal skip strategy target to top track
true universe validate value weekly weight weighting weights where zero
```

Reserved words ARE permitted as trailing components of a dotted field path (`meta.value` is legal; `value = …` is not).

---

## 4. Data model

### 4.1 Panels

The evaluation domain is the **panel**: rows keyed by `(entity, time)`. An **entity** is any subject a data provider reports on - a stock, a country, a currency pair, a commodity, an index (an opaque canonical identifier; see §5.4). **`time`** is a point on a real temporal axis at a declared **frequency** (§4.4), canonicalized to the period-end instant. Writing a field name denotes the entire panel:

`income.revenue` over a 3-entity universe, annual frequency:

| entity \ time | 2021-12-31 | 2022-12-31 | 2023-12-31 | 2024-12-31 |
|---|---|---|---|---|
| AAA | 100 | 110 | 121 | 133.1 |
| BBB | 200 | 210 | 220 | 231 |
| CCC | 300 | 270 | 300 | 330 |

All arithmetic is cell-aligned on `(entity, time)` - never positional. `income.net_income / income.revenue` divides each cell by the matching cell. A scalar literal broadcasts to every cell: `income.revenue * 2` doubles the grid. Fields native to different frequencies are aligned to a common `time` grid before they meet (§4.4).

Broadcast series occupy the same domain with a constant entity axis. `macro.risk_free` at 2024 has one value repeated for every entity; `earnings_yield > macro.risk_free + 0.02` therefore compares each entity's cell against the same hurdle - this is how "floating thresholds" work with no special construct.

### 4.2 Fields, namespaces, kinds

Fields are addressed by dotted path (`<namespace>.<field>`). **The language ships no field vocabulary of its own** beyond the shared `meta.*` coordination namespace: every other field is **declared by a data source**, which owns its namespace and chooses its own field names (§5, §10.2). Installing a source contributes its vocabulary through the `trail.schema` mechanism; contributed fields validate, appear in the catalog, and resample by kind exactly like `meta.*`.

| Namespace | Owner | Content |
|---|---|---|
| `meta.*` | **the language** (shared coordination) | `sector`, `exchange`, `market_cap`, `is_active`, `country` — entity classification/listing that several sources may provide. `meta.country` is the cross-source **bridge key** (§5.4). |
| `<source>.*` | **each data source** | whatever that source declares — e.g. `edgar.revenue`, `fmp.gross_margin`, `gmd.infl`. The namespace is the source's own name; two sources serving the same concept do so under **distinct** paths (`edgar.revenue` vs `fmp.revenue`), addressed and combined explicitly (§5.1). |

There is **no built-in canonical statement schema**. Where the examples in this reference write statement-style names (`income.revenue`, `balance.total_assets`, …) they denote fields provided by *some* configured source, or by a user **canonical library** — a file of zero-arg `def`s that coalesces sources into stable names, imported per §8.1:

```trail
def revenue() = edgar.revenue ?? fmp.revenue    # canonical, user-defined; not a language built-in
```

Every field carries a **kind** — declared by its source (or, for `meta.*`, by the language) — that identifies its measure and - crucially - **how it aggregates when its frequency changes** (§4.4). Common kinds and their default downsample rule: `flow` (summable across periods -> **sum**), `stock`/`level`/`price` (point-in-time snapshots -> **last**), `rate`/`ratio` (-> **mean**), `index` (CPI, REER -> **last**), `return` (period returns -> **compound**), `per_share` (-> **sum**), `meta` (categorical -> **last**), plus `days`, `count`. Kinds also drive `ttm`/`avg2` behavior and lint diagnostics; kind violations are warnings, not errors - the canonical example:

```trail
inventory_turnover = income.cogs / balance.inventory          # W-KIND-STOCK-FLOW
inventory_turnover = income.cogs / avg2(balance.inventory)    # clean: flow over averaged stock
```

Kinds are **freeform strings** — a source declares whatever kind each field carries — and only `flow`/`stock` carry the stock-flow lint.

### 4.3 Null semantics

Missing data is **null** (not NaN). Null is an ordinary value that flows through computation; nothing in the language raises a runtime error. Normative rules, each with its consequence:

1. **Arithmetic and comparison propagate null.** `null + 5 → null`; `null > 0.12 → null` (not `false`). A boolean flag can therefore be null.
2. **Division by zero is null**, never ±∞: `x / 0 → null`, `x % 0 → null`.
3. **Domain violations are null**: `sqrt(-4) → null`, `log(0) → null`, `(-8) ^ 0.5 → null`.
4. **Null conditions do not match.** In score blocks and ternaries, a null condition falls through to the next case / `else`:
   ```trail
   # x present but ≤ 0.12  →  condition false  →  falls through  →  result 0
   score s weight 1 { 2 if x > 0.12; else 0 }
   ```
   Note the asymmetry with rule 1: a *bare* comparison stored in a flag stays null; only *match positions* treat null as non-matching.
   **Exception - the all-null case:** a score whose *every* case condition is null (all its inputs are missing) is itself **null**, not the `else` value. This is what makes `on_missing skip` meaningful - a metric a company simply cannot compute (e.g. a bank with no inventory) drops out and renormalizes, rather than silently scoring `else`. If at least one condition is evaluable (true or false), normal first-match-wins applies.
5. **Coalesce:** `x ?? y` yields `x` where `x` is non-null, else `y`. Left-associative chains: `a ?? b ?? 0`.
6. **Boolean connectives** follow three-valued logic: `true or null → true`, `false and null → false`, `true and null → null`, `not null → null`. In match positions, rule 4 then governs the residual null.
7. **Windowed operators require full windows.** `roll_*(x, n)` yields null until `n` consecutive periods are available (`min_samples = n`). Partial windows would silently change 3-vs-5-year comparisons, so they are forbidden. Cross-sectional operators (`zscore`, `rank`, …) skip null cells: the group is the non-null members.

Practical consequence for checklists: `count(f1, f2, f3)` propagates null if any flag is null (rule 1). Guard field-dependent flags explicitly:

```trail
f_noissue = (cash.stock_issued ?? 0) == 0    # null issuance data counts as "no issuance"
```

### 4.4 Frequency, contexts, and alignment

Different providers publish at different resolutions - GMD macro series are annual, SEC 10-Q statements quarterly, prices daily or intraday. Every source declares a native **frequency** on the ladder

```
annual < quarterly < monthly < weekly < daily < hourly < minute        (coarse -> fine)
```

A `model`/`signal` computes on one **target frequency**, declared `at <freq>`. When omitted, the target defaults to the **finest** frequency among the fields the block references (least lossy: coarser series are carried onto the finer grid, nothing is aggregated away). The target defines what one step means for every time-series operator in the block: `lag(x, 1)` is one target period, `roll_mean(x, 3)` three target periods.

**Frequency-qualified references.** A field reference may carry an optional **frequency prefix** naming the native frequency to pull it at: `annual.income.revenue`, `quarterly.income.revenue`, `daily.price.adj_close`. A source that publishes the same field at several frequencies (e.g. annual and quarterly statements) then serves each variant distinctly, and a single block may use more than one - `quarterly.income.revenue / annual.balance.total_assets` - each aligned independently from its native frequency to the target. A **bare** field (`income.revenue`, no prefix) means the providing source's default frequency; existing models are unaffected. The prefix binds looser than nothing - it is part of the field path, so `annual.income.revenue @ fmp` pins the source too. Requesting a frequency no configured source serves is `E-FREQ-UNAVAILABLE`.

**Automatic alignment.** Any field whose native frequency differs from the target is aligned before it meets other fields, using its `kind`:

- **coarser than target -> upsample by as-of**: carry the last known value forward (the value in effect at each finer `time`). This is exactly "the annual policy rate that applied on this trading day". Safe for `stock`/`level`/`price`/`rate`/`ratio`/`index`/`meta`. For `flow`/`return`/`per_share` it emits **`W-UPSAMPLE-FLOW`** (repeating a total mis-scales it) and should be handled with an explicit resample.
- **finer than target -> downsample by aggregation**, chosen by kind (§4.2): `flow` -> sum, `stock`/`level`/`index` -> last, `rate`/`ratio` -> mean, `return` -> compound (`prod(1+r)-1`), `meta` -> last.

**Explicit transforms** override the automatic rule:

- `resample(x, freq, agg)` - force a frequency and aggregation.
- `to_annual(x)`, `to_quarterly(x)`, `to_monthly(x)`, `to_daily(x)` - sugar; aggregation by kind unless a second argument overrides.
- `asof(x)` - force as-of (last-known) alignment onto the target grid.
- `ttm(x)` / `trailing(x, "1y")` - trailing-window transform: kind-aware (rolling 4-quarter **sum** for a `flow`, **last** for a `stock`).
- Duration-window rolling: `roll_sum(x, "1y")`, `roll_mean(x, "90d")` - the `roll_*` reducers accept a duration string as the window in addition to an integer count.

The `agg` in `resample`/`to_*` is any reduction from the **aggregation library** (§7.7): `sum`, `mean`, `last`, `first`, `min`, `max`, `count`, `median`, `std`, `var`, `quantile(q)`, `range`, `prod`, `compound`, `geomean`, `change`. Downsampling a target bucket is a reduction over a list of values, so any of these applies; `kind` only supplies the default.

**Worked examples.**

```trail
# daily stock return vs annual country rate: the annual rate (kind=rate) as-of-broadcasts onto each day
model carry at daily {
  export excess = price.return - macro.risk_free
  export ann_vol = resample(price.return, "annual", "std")   # explicit: realized annual volatility
}

# trailing-twelve-months from 10-Q flows (kind-aware)
model ttm at quarterly {
  export revenue_ttm = ttm(income.revenue)      # rolling 4-quarter sum (flow)
  export assets_now  = ttm(balance.total_assets) # last (stock), not summed
}
```

**Point-in-time.** `time` is the **period-end** instant (the label of the period a value describes), but a field may also carry a separate **known-date coordinate** - when the value became knowable (a filing or trade date). Alignment places each value by its coordinate, not by its period-end, so a value is visible only from the moment it is known and next year's actual figure is inexpressible. `price.adj_close / income.eps_diluted` at a daily target uses each day's close against the most recent *known* EPS. This placement is engine-enforced and cannot be written incorrectly; the full model - coordinates, row-shift, and the `panel.pit` switch - is §4.5.

### 4.5 Point-in-time model

`time` carries two roles that Trail keeps separate. As a **period-end** it is the label of the economic period a value describes (FY2023 -> 2023-12-31). As a placement, a value belongs on the grid at the moment it became **knowable**, which for filed data is later than the period-end. Trail models the second with a per-field **known-date coordinate** and places every value by it.

**Known-date coordinate.** A source may emit, alongside its field columns, one or more reserved **date columns** (filing date, trade date, …; §11.3). A field declares which one is its alignment coordinate through the data-source contract (`describe_field(f).aligns_on`, §11.4). A field that declares none - and every core-only source - is **naive**: its coordinate is `time` itself, which reduces every operator to its pre-PIT behaviour exactly. Because the coordinate is *per field*, one source can serve filing-dated statements and trade-dated prices in the same panel; the engine groups fields by their resolved coordinate and aligns each group independently, so cross-source figures each land by their own date.

**Placement by knowability (row-shift).** A value is placed on the target grid by the target-bucket its coordinate falls in, not the bucket its period-end falls in. Consequences, for FY2023 (period-end 2023-12-31) filed 2024-02-15:

- **daily / finer grid** - visible from 2024-02-15 forward (backward as-of on the coordinate);
- **quarterly grid** - lands in Q1-2024;
- **annual grid - the row shifts.** The 2023-12-31 row shows the value latest *known* by end-2023 (FY2022); FY2023 moves to the annual-2024 row. It is **not** nulled in place: a coarse grid has no finer instant at which to re-reveal it, so nulling would lose it. Row-shift is the only coherent choice and is exactly what removes the systematic one-period lookahead.

Under a normal filing lag the shift is **systematic**, not an edge case: in an `at annual` model every flow's row is labelled by its decision year. This is the point of PIT, not a surprise.

**Downsample under PIT = fiscal-bucket + shift-label.** Downsampling a finer source to a coarser target first groups a field's rows by their **economic** period-end and reduces each bucket by `kind` (§4.4) - so a fiscal year's four quarters still sum to one figure, never split by coordinate. It then **relabels** that bucket's row to the period-end of the *latest coordinate* in the bucket (the instant the whole bucket became known). When coordinate = `time` (naive) the relabel is a no-op and the result is byte-identical to pre-PIT downsampling.

**Restatements.** Row uniqueness relaxes from `(entity, period)` to `(entity, period, coordinate)`: a re-filed period is a second row at a later coordinate. The as-of path naturally reads the latest coordinate as of each instant; the downsample path pre-deduplicates keep-latest-coordinate per period, so a restatement **replaces** rather than double-counts.

**Null coordinates.** A row whose known-date is missing falls back to its period-end for that row (naive placement) and the run emits **`W-PIT-PARTIAL`**.

**The switch.** `panel.pit: auto` (the default) places by coordinate wherever a source supplies one; `panel.pit: naive` ignores all coordinates and places every value at its period-end (fiscal-year labels; pure fundamental analysis). A single source may also opt out with the source option `options.pit: naive` (§10.2). `Capabilities.pit` is advisory only - catalog/validate may warn that a naive source can look ahead; the engine keys off the actual date columns, never the flag.

**Decision-window semantics.** Because the grid is decision-time under `panel.pit: auto`, `panel.periods: [lo, hi]` filters the **decision** calendar. A window ending 2023 therefore excludes FY2023 filed in 2024 (you could not have known it by end-2023); a user who wants that figure inside the window extends the bound or sets `panel.pit: naive`.

**Invariants.**

- `lag(x, n)` requires a literal `n >= 0`. There is no `lead`.
- `fwd_return(horizon)` is grammatically an ordinary call but is legal only as the `target` of a `learn` declaration; anywhere else it is `E-FWD-CONTEXT`.
- `estimates.*` fields are **not** future references: an analyst's FY-ahead EPS estimate is an opinion knowable at time t, PIT-stamped like any other field. Using `estimates.eps_fwd` in a valuation model is legal; using next year's *actual* EPS is inexpressible.

### 4.6 Universe scoping

Cross-sectional operators and universe aggregates compute within `(time × universe)` - the universe the enclosing `model`/`signal` is bound to via `on`. The same expression yields different values under different universes:

```trail
universe all  = stocks where meta.is_active
universe tech = all where meta.sector == "Tech"

model a on all  at annual { export z = zscore(income.revenue) }  # z vs the whole market
model b on tech at annual { export z = zscore(income.revenue) }  # z vs tech only
```

Universe membership is itself point-in-time: a entity delisted in 2019 is a member for periods before 2019 and absent after. Survivorship-free membership is an engine guarantee, not an author obligation.

### 4.7 Cross-entity reference (entity pins)

A field reference may pin a specific **entity** whose series to read, with the selector `@ entity("<id>")`:

```trail
export excess = price.return - price.return @ entity("SPY")
```

The engine takes that entity's series for the field, aligns it onto the block's target grid by time alone - backward as-of, point-in-time-safe, aggregated by the field's `kind` exactly as in §4.4 - and broadcasts it across every entity, so it meets each cell as a constant-over-entities series. An entity pin is the language-level selector for the broadcast mechanism of §5.4: it names a specific entity's rows where a `*`-keyed broadcast source names the global series; both replicate onto the grid identically.

The pin is **generic**: any field, at any frequency qualifier (`daily.price.adj_close @ entity("SPY")`, `annual.gmd.infl @ entity("USA")`), for any entity in any dimension - a stock, an index, a country - that the configured sources can serve. The `"<id>"` is a **canonical entity id** (§5.4), never a provider symbol; the referenced entity is added to the fetch scope even when it lies outside the model's universe. Like source pins (§5.2), an entity pin applies only to a schema field reference and binds tighter than every binary operator; it does not combine with a source pin in one clause. A pin whose entity has no rows after fetch is **`E-ENTITY-UNKNOWN`**; carrying a `flow`/`return`/`per_share` field onto a finer grid emits `W-UPSAMPLE-FLOW` (§4.4); a block referencing only pinned fields has no grid to broadcast onto (`E-NO-ENTITY`).

---

## 5. Source resolution

Trail separates *addressing* a field (a dotted path) from *providing* it (a data source). There is **no built-in canonical schema**: each source **declares its own namespace, field names, and kinds** (§4.2, §10.2). A source implements the **data-source contract** (§11): it declares the fields it serves (`available_fields`), describes itself (`capabilities`), and turns a request into an `(entity × time)` panel (`load`). Discovery is mandatory - a source cannot participate without saying what it provides - which is what makes the routing and coalescing below well-defined.

Because domain fields are **source-owned** (`edgar.revenue`, `fmp.revenue` are distinct paths), combining the same concept across sources is **explicit** — the `??` coalescing operator (§4.3), a `@ source` pin (§5.2), or a canonical library of `def`s (§4.2). The **precedence + per-cell coalescing** described next applies to fields that *several sources publish under the same path* — chiefly the shared `meta.*` coordination namespace.

### 5.1 Unqualified fields: namespace precedence and per-cell coalescing

An unqualified field routes through the runtime **precedence configuration** (§10). Precedence maps a **namespace** - a field's *first dotted segment* (`meta.sector` -> `meta`, `edgar.revenue` -> `edgar`) - to an ordered chain of source names, falling back to the required `default` chain when the namespace has no entry of its own.

Every source in the field's chain that actually serves the field contributes, and the field **coalesces per `(entity, period)` cell**: the value is the first non-null down the chain, in chain order. A field that only one chain source serves - the usual case for a **source-owned** path like `edgar.revenue`, which only `edgar` publishes - is that source's column unchanged. A field no chain source serves is `E-FIELD-UNSERVED`. Per-cell coalescing therefore bites only where **several sources publish the same path**, chiefly the shared `meta.*`.

Example with `precedence: { default: [edgar, fmp] }`, where both sources publish `meta.sector`:

| cell | EDGAR | FMP | `meta.sector` resolves to |
|---|---|---|---|
| (AAA, 2023) | "Tech" | "Technology" | "Tech" (EDGAR first) |
| (AAA, 2024) | null | "Technology" | "Technology" (falls through to FMP) |
| (BBB, 2023) | null | null | null (neither source has it) |

To coalesce a concept sources publish under **different** paths (`edgar.revenue` vs `fmp.revenue`), do it **explicitly** with `??` or a canonical `def` (§4.2): `edgar.revenue ?? fmp.revenue`.

Coalescing composes with point-in-time (§4.5): each source's cell is filled only once its own known-date makes the value visible, so an EDGAR cell still blank because the value is not yet knowable there falls through to FMP under FMP's own coordinate. Coalescing across sources of **different entity dimensions** (§5.4) is illegal - `E-COALESCE-DIM-MIXED`; pin one source or split the chain by dimension. Entity pins and dimension bridges are always first-provider, never coalesced.

### 5.2 Pinned fields (`@ source`)

A **source pin** reads exactly one configured source and **skips coalescing**. It is written as a bare source name after `@`: `meta.sector @ fmp` reads `meta.sector` from exactly the source named `fmp`; cells that source lacks are null. Its purpose is **shared** paths (`meta.*`) that several sources publish - a source-owned path like `edgar.revenue` already names its source, so no pin is needed. Pins bind tighter than every binary operator and apply only to a schema field reference:

```trail
rev_gap = abs(fmp.revenue - edgar.revenue)
        / (edgar.revenue ?? fmp.revenue)      # source-disagreement forensics (address each source's path)
```

`(a + b) @ fmp` is a syntax error - pin the fields, not the arithmetic. A source pin is one of the mutually-exclusive `@` qualifiers (§6.3): a field reference carries at most one `@` qualifier, and a source pin does not combine with an entity pin. The frequency prefix composes with it (`annual.income.revenue @ edgar`).

Physically, a source pin tags the field's column `#source` in the column-name codec - the same encoding a coalescing intermediate uses - so a pin and a coalesce candidate are the same aligned column; only the routing differs. `#source` is a data-plane convention, never syntax the author writes.

To read a specific *entity's* series rather than a specific source's, use the entity pin `@ entity("<id>")` (§4.7).

### 5.3 Source names

Source names are the keys of the configuration's `sources` map (§10). A source name is used verbatim as the `#source` column tag, so it MUST match `^[A-Za-z0-9_-]+$` (no `.`, `@`, or `#`, which are codec delimiters); a name that does not is `E-SOURCE-NAME`. A **precedence** chain naming an undeclared source is `E-SOURCE-UNKNOWN` (config load); an **`@ source` pin** naming an undeclared source is `E-PIN-SOURCE-UNKNOWN`; an `@ source` pin naming a configured source that does not actually serve the field (or not at the requested frequency) is `E-PIN-UNSERVED`.

### 5.4 Identity and alignment (engine contract)

Panels from different sources align on a **canonical entity identity** (mapped per source from ticker/CIK/ISIN/FIGI) and **canonical fiscal periods**. Known-dates are a per-field property of the resolving source (§4.5, `describe_field(f).aligns_on`), so the same FY2023 figure may become knowable on different dates from different sources and each aligns by its own coordinate. This identity layer is a data-plane obligation; the language never manipulates raw source symbols.

**Broadcast (global) series.** A value with no entity axis - a market-wide risk-free rate, a single macro series - is delivered by a source as a panel keyed by the reserved entity `*`. The engine replicates it across every entity on the target grid by time alignment alone (the value in effect at each instant), so `price.return - macro.risk_free` is well defined for every stock. A broadcast series contributes no rows of its own to the grid, and the language sees an ordinary field; the `*` sentinel is a data-plane convention, not a symbol the author writes. A panel that mixes `*` with real entities is `E-BROADCAST-MIXED`; a model whose every source is a global broadcast has no entity axis to compute on (`E-NO-ENTITY`).

**Foreign-dimension (coarser-entity) series.** A source may be keyed by a coarser entity **dimension** than the model's entities - a macro source keyed by ISO3 country, meeting a per-stock panel. The remap is **source-declared, not engine-hardcoded**: the source's `capabilities` set `entity_dim` (e.g. `"country"`) and `bridge_field` - the meta field an entity-keyed source supplies that maps each entity to that dimension's key (e.g. `"meta.country"`). The engine reads `bridge_field` to map each entity to its key, then carries the coarser row onto the entity, time-aligned as-of, so `income.net_income / gmd.gdp` is each stock's earnings over its country's GDP. The stock->country map is a per-`(entity, time)` fact owned by the data plane (a company can redomicile); the author writes only canonical fields. Diagnostics: a foreign-dimension source that declares no `bridge_field` is `E-DIM-NOBRIDGE`; one configured but with no entity source supplying its bridge field is `E-DIM-UNMAPPED`; multiple foreign dimensions with no entity-bearing source is `E-DIM-AMBIGUOUS`. With a single foreign dimension and no entity-bearing source, that dimension is itself the entity axis (a country-level model). Broadcast is the degenerate one-member case of this mechanism.

The full request/response shape - `LoadRequest`, the panel-out contract including the reserved `__date:*` known-date columns, `Capabilities`, and `FieldInfo` - is specified in §11.

---

## 6. Expressions

### 6.1 Precedence

Loosest to tightest; parenthesize to override.

| Level | Construct | Associativity | Example parse |
|---|---|---|---|
| 1 | `v if c else e` | right | `2 if a else 1 if b else 0` = `2 if a else (1 if b else 0)` |
| 2 | `or` | left | |
| 3 | `and` | left | `a or b and c` = `a or (b and c)` |
| 4 | `not` | prefix | `not a > 1` = `not (a > 1)` |
| 5 | `== != > < >= <=`, `in (…)` | non-chaining | `a < b < c` is a syntax error |
| 6 | `??` | left | `a ?? b + c` = `a ?? (b + c)` |
| 7 | `+ -` | left | |
| 8 | `* / %` | left | `a + b * c` = `a + (b * c)` |
| 9 | `^` | right | `2 ^ 3 ^ 2` = `2 ^ (3 ^ 2)` = 512 |
| 10 | unary `-` | prefix | `-a ^ 2` = `-(a ^ 2)` … see note |
| 11 | `@` qualifier (`@ source`, `@ entity(…)`, `@ align(…)`) | postfix | `x @ fmp ?? y` = `(x @ fmp) ?? y` |
| 12 | call, ref, literal, `( )` | - | |

Note on unary minus and `^`: `-x ^ 2` parses as `-(x ^ 2)` (power binds tighter). Write `(-x) ^ 2` when that is meant. The `@` qualifier binds tighter than unary minus, so `-price.return @ entity("SPY")` is `-(price.return @ entity("SPY"))`.

### 6.2 Operator semantics

- **Arithmetic** `+ - * / % ^` - cell-wise; null per §4.3 rules 1-3. `^` accepts real exponents (`x ^ (1/3)` is a cube root).
- **Comparisons** - produce boolean panels. Comparing a string field to a string literal is legal (`meta.sector == "Tech"`); ordering comparisons on strings are `E-TYPE-ORDER` *(reserved; not checked)*.
- **`in`** - membership against a parenthesized literal list: `meta.exchange in ("NYSE", "NASDAQ")`. The list contains literals only, not expressions.
- **`??`** - coalesce (§4.3 rule 5).
- **Ternary** `v if c else e` - cell-wise selection; both branches are (conceptually) evaluated everywhere, which is unobservable since expressions have no effects. Chains right-associate, giving first-match-wins reading order:
  ```trail
  size_bucket = 3 if meta.market_cap > 10e9 else 2 if meta.market_cap > 2e9 else 1
  ```
- **Name references** - a bare NAME resolves to an earlier assignment in the same model (§8.3), never to a field, with two reserved exceptions: **`time`** (the period-end instant of each cell) and **`entity`** (the cell's canonical entity id) are the panel's own index columns and may be referenced directly - e.g. `year(time)` for a calendar factor, or `entity == "SPY"`. **Field references** are always dotted. This rule is what makes `roa > lag(roa, 1)` unambiguous.
- **Cross-model references** *(post-1.0)* - `quality.composite` (a model name dotted with an export) reads another model's export as a field. Until implemented, such a reference is `E-FIELD-UNKNOWN`.

### 6.3 Field-reference qualifiers (`@`)

`@` is a single postfix operator that qualifies a **schema field reference** (never an expression - `(a + b) @ fmp` is a syntax error). A field reference carries **at most one** `@` qualifier; the three are mutually exclusive. The frequency prefix (§4.4) is a *prefix*, not an `@` qualifier, and composes with whichever `@` qualifier is present.

| Qualifier | Form | Meaning | Reference |
|---|---|---|---|
| `@ source` | bare source name | pin to exactly one configured source, skipping coalescing | §5.2 |
| `@ entity("<id>")` | quoted canonical entity id | read a specific entity's series and broadcast it across the grid | §4.7 |
| `@ align(<temporal-expr>)` | temporal expression over the source's date columns | override the field's alignment coordinate (§4.5) | below |

These three are the **only** accepted forms of the `@` qualifier: the selector set is **closed** at `entity` and `align`. A parenthesised selector with any other name is rejected at parse time - `x @ asof(d)` and `x @ params(…)` are syntax errors, not deferred constructs (§1.2, Appendix B). `entity` and `align` are not reserved words (§3.2): they are recognised only in the selector position, so a bare `x @ entity` is an ordinary source pin to a source named `entity`.

**Mutual exclusivity and stacking.** Source and entity are exclusive (a reference pins one axis, never both). A second `@` qualifier of any kind is rejected at parse time - chaining would silently drop the first. So `income.revenue @ edgar`, `income.revenue @ entity("SPY")`, and `income.revenue @ align(...)` are each legal, but `income.revenue @ edgar @ align(...)` is not.

**`@ align(<expr>)`** overrides a field's known-date coordinate (§4.5) with a temporal expression whose only free names are the resolving source's exposed date columns (given without the `__date:` prefix). It composes the temporal operators of §7.3:

```trail
income.revenue @ align(year(filing_date))     # align on filing-year rather than the provider default
price.adj_close @ align(trade_date)           # the provider default, written explicitly
```

The expression is validated statically and at load. It may reference only date-column names and temporal functions - referencing a schema field, or any non-temporal construct, is `E-ALIGN-EXPR`; naming a date column the source does not provide is `E-ALIGN-UNKNOWN`; an expression that does not evaluate to a datetime is `E-ALIGN-DTYPE`. Referencing one field with **conflicting** coordinates within a single model (a plain reference and an overridden one, or two different overrides) is `E-ALIGN-CONFLICT` - a field resolves to one coordinate per model.

---

## 7. Built-in functions

Trail's functionality lives in functions, not operators - the grammar carries only arithmetic, comparison, boolean, ternary, `??`, and call syntax (§6). Functions come in three layers:

- **Primitives** - irreducible operations that introduce the windowing or cross-sectional machinery itself (`lag`, `cummax`, the `roll_*` reducers, the `xs_*` reducers, `rank`, and scalar math like `sqrt`/`log`/`exp`). These cannot be expressed by composition and are implemented directly on the columnar engine. This section catalogs them.
- **Derived functions** - pure compositions of primitives (`yoy = x/lag(x,1)-1`, `avg2`, `beta = roll_cov/roll_var`, most financial ratios, most published factors). These are written **in Trail itself** as a standard library (§8.8), not hand-coded on the engine.
- **Registered functions** - the escape hatch for math that is neither a primitive nor a composition - multivariate regression, matrix/state-space methods (§7.6).

A `def` (§8.8) may compose primitives and other derived functions; it can never define a new primitive. Discovery (§1.3) reports which layer each function belongs to.

Axis legend: **T** = time-series (within each entity, along periods), **X** = cross-sectional (within each period, across the enclosing universe; accepts trailing `by <field>`), **E** = elementwise, **M** = model-context.

Windows, quantiles, and periods (`n`, `q`, `p`) MUST be numeric literals (invariant I3 - static data requirements). `cagr(x, n)` with a computed `n` is `E-ARG-STATIC` *(reserved; enforced structurally by literal-only compilation of these arguments)*.

### 7.1 Time-series functions (T)

All operate within each entity along the time axis and require the panel sorted by time (an engine guarantee).

**`lag(x, n)`** - value `n` periods earlier; the first `n` periods are null.

```
x        : 100  110  121  133.1
lag(x,1) : null 100  110  121
```

**`roll_mean(x, n)`, `roll_sum`, `roll_std`, `roll_var`, `roll_max`, `roll_min`** - rolling window of exactly `n` periods; null until the window is full. `roll_std`/`roll_var` use **sample** statistics (ddof = 1).

```
x            : 10   20   30
roll_mean(x,2): null 15   25
roll_std(x,3) : null null 10        # sample std of {10,20,30}
```

The workbook's dominant idiom composes directly:

```trail
improving = roll_mean(fcf_per_share, 3) > roll_mean(fcf_per_share, 5)
```

**`roll_quantile(x, n, q)`** - rolling `q`-quantile over the window. Historical VaR at 95%: `roll_quantile(price.return, 60, 0.05)`. Quantile interpolation is implementation-defined *(standardization pending)*.

**`roll_tail_mean(x, n, q)`** *(post-1.0)* - mean of window values ≤ the `q`-quantile: historical CVaR / expected shortfall.

**`roll_cov(x, y, n)` / `roll_corr(x, y, n)`** - rolling covariance / Pearson correlation of two panels.

**`beta(x, bench, n)`** - `roll_cov(x, bench, n) / roll_var(bench, n)`. With a broadcast benchmark:

```trail
beta_36m   = beta(price.return, index.spx.return, 36)     # monthly context
beta_blume = 0.67 * beta_36m + 0.33
```

**`cummax(x)` / `cumsum(x)` / `cumprod(x)` / `cummin(x)`** - expanding max/sum/product/min from each entity's first period (causal; the building blocks for discrete integrals and compounding).

**`ts_mean(x)` / `ts_std(x)` / `ts_min(x)`** - **whole-series** reducers: collapse each entity's entire time axis to one value (mean / sample std, ddof = 1 / minimum) and broadcast it back to every row of that entity. Distinct from the windowed `roll_*` (a trailing window of `n` periods) and the expanding `cum*` (a causal prefix): these see the *whole* per-entity series at once, so they are **not point-in-time causal** and are meant for retrospective per-entity summaries (e.g. the annualized-Sharpe / drawdown risk defs of the standard library, §8.8), not for look-ahead-safe features inside a live decision.

**`roll_median(x, n)` / `roll_skew(x, n)`** - rolling median and skewness over a trailing window.

**`ewm_mean(x, span)` / `ewm_std(x, span)`** - exponentially-weighted moving mean / std (decay recurrence; the standard EWMA volatility estimator).

**`decay_linear(x, n)`** - linearly-decayed weighted mean over a trailing window (most recent period weighted highest); a common alpha-factor primitive.

**`drawdown(x)`** - `x / cummax(x) - 1`.

```
x           : 10    8     12
cummax(x)   : 10    10    12
drawdown(x) : 0.0  -0.2   0.0
```

Per-entity max drawdown over 5 years (monthly context): `roll_min(drawdown(price.adj_close), 60)`.

> **Now derived (stdlib).** `yoy`, `avg2`, `drawdown`, `cagr`, `increase`, `roll_cov`, `roll_corr`, `beta`, and `pctile` are **not** primitives - they are `def` macros in `stdlib/timeseries.trail` (compositions of `lag`/`roll_*`/`cummax`/`rank`/`xs_count`). They are documented here for reference; the engine no longer implements them. Discovery (§1.3) tags them `derived`.

**`yoy(x)`** - `x / lag(x, 1) - 1`.

**`increase(x, n)`** - `(end' − start') / start'` after the negative-value shift rule (§7.4).

**`cagr(x, n)`** - `(end'/start')^(1/n) − 1` after the shift rule.

```
x (n=3)          : 100 … 133.1     → cagr = (133.1/100)^(1/3) − 1 = 0.10
x (n=3, signed)  : −10 … 60        → start′=10, end′=80 → (80/10)^(1/3) − 1 = 1.00
```

**`avg2(x)`** - `(x + lag(x,1)) / 2`: start/end balance-sheet averaging for turnover and days ratios.

```trail
dso = (avg2(balance.accounts_receivable) / income.revenue) * 365
```

**`ttm(x)`** - trailing twelve months, kind-aware; live (a desugar, see §4.4 and §7.7). **`sply(x)`** *(post-1.0)* - same period last year.

### 7.2 Cross-sectional functions (X)

All compute within the **group**: `(time × universe)`, refined to `(time × universe × field value)` by a trailing `by <field>`. Null cells are excluded from the group.

**`zscore(x)`** - `(x − mean(group)) / std(group)`, sample std (ddof = 1); null if the group std is null or zero.

```
group values {1, 3, 10, 30}: mean 11, std ≈ 13.24
zscore → {−0.76, −0.60, −0.08, +1.44}
```

Sector-neutral form - each entity standardized against its own sector:

```trail
z = zscore(gross_profitability) by meta.sector
```

**`rank(x)`** - ascending, 1-based, average ties: `{5, 5, 7} → {1.5, 1.5, 3}`.

**`pctile(x)`** - `(rank − 1) / (count − 1)` ∈ [0, 1]: `{1, 3, 10, 30} → {0, ⅓, ⅔, 1}`.

**`winsorize(x, p)`** - clip to the group's `[p, 1−p]` quantiles; standard pre-processing before z-scoring heavy-tailed ratios:

```trail
z_clean = zscore(winsorize(accruals_ratio, 0.01))
```

**`xs_mean(x)`, `xs_median(x)`, `xs_sum(x)`** - reduce the group to one value and **broadcast it back** to every member cell.

**`xs_std(x)` / `xs_var(x)` / `xs_min(x)` / `xs_max(x)` / `xs_count(x)` / `xs_quantile(x, q)`** - group standard deviation / variance / min / max / non-null count / q-quantile, each broadcast back to every member (the reducers behind `demean`, `robust_zscore`, `minmax`, … in §8.8).

**`xs_frac(cond)`** - fraction of the group where `cond` is true, broadcast back. Market breadth:

```
cond: {AAA: true, BBB: false, CCC: true, DDD: false} → xs_frac = 0.5 for every entity
```

```trail
signal breadth on us_main at monthly =
    xs_frac(price.adj_close > roll_mean(price.adj_close, 10))
```

Because `xs_*` values depend on the entire group, changing universe membership changes every dependent cell - implementations may not cache them across universe edits.

### 7.3 Elementwise functions (E)

| Function | Semantics | Example |
|---|---|---|
| `sqrt(x)` | null for `x < 0` | `graham = sqrt(22.5 * eps * bvps)` |
| `abs(x)` | absolute value | |
| `log(x)` | natural log; null for `x <= 0` | |
| `exp(x)` | eˣ | `o_prob = exp(o) / (1 + exp(o))` |
| `clamp(x, lo, hi)` | clip to `[lo, hi]`; `lo`/`hi` literals | `exposure clamp(0.15 / vol, 0, 1)` |
| `min(a, b)` / `max(a, b)` | cell-wise pair min/max | `min(r - target, 0)` (downside leg) |
| `sin`/`cos`/`tan`, `asin`/`acos`/`atan(x)` | trigonometry (radians) - transcendental primitives | |
| `floor`/`ceil`/`round(x)` | round to integer | |
| `erf(x)` | Gauss error function (rational Abramowitz-Stegun 7.1.26 approximation, \|err\| ≤ 1.5e-7); odd, `erf(0) = 0` | the primitive behind the derived `normal_cdf` (§8.8) |
| `norm_ppf(p)` | inverse standard-normal CDF / probit (Acklam approximation, rel err ≈ 1e-9 in the central region); `p ≤ 0 → −inf`, `p ≥ 1 → +inf` | `z_target = norm_ppf(pctile)` |
| `count(b1, …, bk)` | sum of boolean panels as integers (k = 1..99); **null-propagating** - any null flag nulls the whole count (§4.3 rule 1) | Piotroski: `count(f1, …, f9)` |
| `count_true(b1, …, bk)` | count of true flags treating null as false (k = 1..99); the **null-tolerant** complement of `count` | `count_true(f1, …, f9)` scores present flags |

Bare-literal arguments to these scalar functions are lifted to constants (`log(10)` is valid). Non-transcendental scalar helpers (`log10`, `sigmoid`, `sign`, `hypot`, `signed_log`, `pow`, `normal_cdf`, …) are **derived** functions in the standard library (§8.8), not primitives.

`count` and `count_true` differ only in how they treat a missing flag: `count` follows the arithmetic null rule (a single null nulls the result), so a checklist over a field a company simply lacks becomes null unless each flag is guarded (`(cash.stock_issued ?? 0) == 0`); `count_true` folds null to false instead, so present evidence still accumulates. Choose `count` when a missing input should invalidate the tally, `count_true` when it should count as "not met".

**Temporal (calendar) functions.** These primitives operate on a **datetime** value - the panel atom `time` (§6.2), a source date column inside an `@ align(…)` override (§6.3), or any datetime-typed field. They serve double duty: general calendar factors in a model (seasonality, "is Q4", fiscal-vs-calendar offsets) and the reduction inside an alignment-coordinate override.

| Function | Arity | Semantics | Example |
|---|---|---|---|
| `year(t)` | 1 | calendar year of a datetime | `is_q4 = quarter(time) == 4` |
| `month(t)` | 1 | calendar month (1-12) | |
| `quarter(t)` | 1 | calendar quarter (1-4) | |
| `day(t)` | 1 | day of month (1-31) | |
| `truncate(t, unit)` | 2 | truncate to a duration bucket; `unit` a duration string (`"1y"`, `"1mo"`, `"1d"`, …) | `truncate(time, "1y")` |
| `datediff(a, b [, unit])` | 2-3 | whole units between two datetimes; `unit` ∈ `days` \| `hours` \| `minutes` \| `seconds` (default `days`) | `datediff(time, ipo_date)` |

### 7.4 The negative-value shift rule

For `cagr`/`increase` with `start = lag(x, n)` and `end = x`:

- if `start < 0 < end`: `start' = −start`, `end' = end + 2·(−start)`
- if `start > 0 > end`: `end' = −end`, `start' = start + 2·(−end)`
- otherwise unchanged.

Rationale: preserves growth-direction semantics across sign changes instead of yielding nonsense from negative bases. Example: earnings going −10 → 60 over 3 periods reads as +100 %/yr growth, not as an undefined root of a negative ratio.

### 7.5 Model-context functions (M)

**`weighted_score()`** - legal only as the complete right-hand side of a model statement. Over the model's `score` declarations `(sᵢ, wᵢ)`, with `maxᵢ` = the maximum of scoreᵢ's literal case/else values:

```
numerator   = Σ coalesce(sᵢ · wᵢ, 0)
denominator = Σ dᵢ      where dᵢ = wᵢ·maxᵢ  if sᵢ non-null   (on_missing skip)
                               dᵢ = wᵢ·maxᵢ  always           (on_missing zero)
result      = numerator / denominator      (null if denominator = 0)
```

**Worked example.** Scores: `s1` (cases 2/1/`else 0`, weight 3, max 2) and `s2` (case 1/`else 0`, weight 1, max 1):

| cell | s1 | s2 | skip | zero |
|---|---|---|---|---|
| best | 2 | 1 | (6+1)/(6+1) = **1.00** | 1.00 |
| mid | 1 | 0 | (3+0)/7 ≈ **0.43** | 0.43 |
| s2 unavailable | 2 | null | 6/6 = **1.00** | 6/7 ≈ 0.86 |

`skip` renormalizes so data gaps don't penalize; `zero` treats absence as failure. Choose per model with `on_missing`.

### 7.6 Registered functions *(post-1.0)*

Deployment-whitelisted, kind-typed, vectorized host functions - the escape hatch for math outside panel algebra (multivariate regression residuals, DCF table models). Calls are grammatically ordinary; §11 specifies the ABI. Standard packs: statistical (`ols_residual`, `ff3_residual`) and valuation (`dcf_two_stage`, `gurufocus_projected_fcf`, `peter_lynch_fair_value`, `growth_factor`).

```trail
export ivol = roll_std(ff3_residual(price.return, 36), 36)
```

### 7.7 Frequency alignment and the aggregation library

Cross-frequency transforms (§4.4) are ordinary calls that align a field from its native frequency onto the block's target grid:

- **`resample(x, freq, agg)`** - re-bucket `x` to `freq`, reducing each target bucket with `agg` (downsampling; `freq`/`agg` are literals).
- **`to_annual(x)`, `to_quarterly(x)`, `to_monthly(x)`, `to_daily(x)`** - sugar for `resample`, `agg` defaulting to the field's kind rule (§4.2) unless a second argument overrides.
- **`asof(x)`** - upsample by carrying the last known value forward (backward as-of join): the safe coarse-to-fine rule.
- **`ttm(x)` / `trailing(x, "1y")`** - trailing-window transform, kind-aware (rolling `flow` **sum**, `stock` **last**). `sply(x)` (same-period-last-year) is *(post-1.0)*.
- **Duration windows** - every `roll_*` reducer accepts a duration string (`"1y"`, `"90d"`, `"4q"`) as its window in addition to an integer count.

The **aggregation library** supplies the `agg` argument (the reduction applied to a downsample bucket, a list of values):

| group | reductions |
|---|---|
| basic | `sum`, `mean`, `last`, `first`, `min`, `max`, `count` |
| distribution | `median`, `std`, `var`, `skew`, `kurtosis`, `quantile(q)`, `range` |
| multiplicative | `prod`, `compound` (`prod(1+x)-1`), `geomean` |
| change | `change` (last-first) |

`kind` selects the default; any library reduction overrides it - e.g. `resample(price.adj_close, "monthly", "max")` for a monthly high, `resample(price.return, "annual", "std")` for realized annual volatility. New reductions are named aggregations, not new syntax.

---

## 8. Declarations

A program is one or more declarations. Universe/model/signal/strategy names share one program-level namespace; redeclaring a name is `E-NAME-REBOUND`. Declaration order does not matter for cross-declaration references; assignment order matters *within* a model.

A `model` or `signal` may carry the optional **`track`** prefix (§8.9), which persists its result frame in a view store. It is a prefix on the declaration, not a declaration of its own, and it does not change the declaration's name, binding or meaning.

### 8.1 `import`

```trail
import "metrics/base.trail"
```

**Source-level inclusion.** An `import` pulls the **reusable, non-executing** top-level declarations of another file - its `def`s and `universe`s - into the importing program as if written in place, before macro-expansion (so imported `def`s are inlinable and imported universes are referenceable). A file's **execution units** - `model`, `signal`, `strategy`, `backtest`, `learn` - are *not* imported: they are the file's own outputs, skipped on import so a file can be both directly runnable and importable as a library. This is how the bundled standard library and user libraries (§8.8) reach a program.

- **Path resolution.** The string is a filesystem path resolved **relative to the importing file's directory** (raw source with no path falls back to the working directory). Nested imports resolve relative to the file that wrote them.
- **Transitive.** An imported file may itself import; the full graph is gathered, transitive imports first.
- **Deduped.** The same file reached along more than one path is included **once** (idempotent diamond imports); resolution is by canonical path.

Diagnostics: an import path that resolves to no file is `E-IMPORT-NOT-FOUND`; an import cycle is `E-IMPORT-CYCLE`; an imported `def`/`universe` whose name collides with a standard-library definition, a definition in the importing file, or a definition from another imported file is `E-IMPORT-DUP` (deduped re-inclusion of the *same* file is not a collision). Because inclusion is resolved in the front-door pipeline before validation, these surface from `trail validate` as well as `trail run`.

### 8.2 `universe`

```
universe NAME = root [where expr]
```

`root` is `stocks` (the merged canonical listing), a pinned listing (`fmp.stocks`), or **another universe's name** - universes compose:

```trail
universe us_main = stocks where meta.exchange in ("NYSE", "NASDAQ") and meta.is_active
universe nonfin  = us_main where meta.sector != "Financials"
universe liquid  = nonfin where meta.market_cap > 200e6
```

The `where` expression is an ordinary boolean expression over schema fields (and, post-1.0, cross-model exports - `sharia.compliant`). Membership is evaluated per period (§4.6).

### 8.3 `model`

```
[track] model NAME [on UNIVERSE] [at FREQ] {
    [desc STRING]
    [on_missing skip|zero|median]
    (assignment | score | export)+
}
```

Defaults: `at annual`; `on_missing skip`. `on` may be omitted when the program declares **at most one** universe: with exactly one, that universe is bound; with none, the model runs over the full panel (useful for scratch scripts and fixtures). Omitting `on` while multiple universes are declared is `E-UNIVERSE-UNKNOWN`.

**Assignments** - `name = expr` binds a panel visible to *later* statements in the same model. Top-to-bottom scoping; forward references are `E-NAME-UNDEFINED`; rebinding is `E-NAME-REBOUND`.

**`export name = expr`** - an assignment that is also materialized: it appears in the model's output and (post-1.0) is addressable program-wide as `MODEL.name`. Exports are the model's only externally visible effect.

**`export name`** (bare, no RHS) - surfaces an **already-defined local** as a same-named export, without recomputing or renaming it. It is the "promote this intermediate to output" form, letting a model compute with plain assignments and choose its output surface at the end:

```trail
roa = income.net_income / avg2(balance.total_assets)
export roa                                   # promote the existing local to an export
```

A bare `export` references a name; it does **not** bind one. Naming a local not defined earlier in the model is `E-EXPORT-UNDEFINED`; because it introduces no new binding, it does **not** trip `E-NAME-REBOUND` (that rule governs re-*assignment*, §8.3). `export name = expr` is unchanged and still both binds and materializes.

**`score name weight N { … }`** - ordered, first-match-wins cases ending in a mandatory `else`:

```trail
score revenue_growth_score weight 7 {
    2 if revenue_cagr > 0.15
    1 if revenue_cagr > 0.05
    else 0
}
```

Per cell: cases are tested top to bottom; the first true condition's value is the result; null conditions do not match (§4.3 rule 4); if none match, the `else` value; and if *every* condition is null the score is null (§4.3 rule 4, all-null case). Case values and the `else` value MUST be non-negative numeric literals - enforced at parse time (a non-literal there is a syntax error, not a deferred diagnostic). Numeric-literal values are what let `weighted_score()` compute each score's maximum statically. Conditions are arbitrary boolean expressions, including references to other scores or macro series (floating hurdles, §4.1). `weight` is metadata: it does not affect the score panel itself, only `weighted_score()` and post-1.0 weight learning, where declared weights are **priors** that a learned weight table may override without touching source.

A score declaration binds its name like an assignment: later statements may reference it.

**Complete model example** (annual, with intermediate names, flags, checklist, z-composite, and weighted rollup):

```trail
model fundamentals on nonfin at annual {
    desc "Growth + quality with checklist and composite"
    on_missing skip

    revenue_cagr = cagr(income.revenue, 4)
    score growth_score weight 7 { 2 if revenue_cagr > 0.15; 1 if revenue_cagr > 0.05; else 0 }

    roa       = income.net_income / avg2(balance.total_assets)
    f_roa_pos = roa > 0
    f_cfo_pos = cash.cfo > 0
    f_accrual = cash.cfo > income.net_income
    export checklist = count(f_roa_pos, f_cfo_pos, f_accrual)

    gross_profitability = (income.revenue - income.cogs) / balance.total_assets
    export quality_z = ( zscore(gross_profitability) by meta.sector
                       + zscore(roa) by meta.sector ) / 2

    export composite = weighted_score()
}
```

Output panel columns: `entity`, `period`, `checklist`, `quality_z`, `composite`.

### 8.4 `signal`

```
[track] signal NAME [on UNIVERSE] [at FREQ] = expr
```

Sugar for a model with a single export of the same name:

```trail
signal value_composite on nonfin at annual =
    ( zscore(-pe) + zscore(-pb) + zscore(-ev_ebitda) ) / 3
```

is equivalent to `model value_composite on nonfin at annual { export value_composite = … }`.

A `signal` is **executable**: it compiles (via the engine's `compile_signal`) to a one-export, score-free model and runs to a per-`(entity, time)` series. The CLI runs one directly with `trail signal PATH --name NAME` (§10.2).

### 8.5 `strategy` *(execution: post-1.0)*

```
strategy NAME {
    universe NAME
    signal expr
    rebalance annual|quarterly|monthly
    select top N [where expr]
    weighting equal|value|signal
    [hold_band LO .. HI]
    [gate expr]
    [fallback cash|tbills|NAME]
    [exposure expr]
    [costs NAME]
}
```

Field semantics:

| Field | Meaning | Default |
|---|---|---|
| `universe` | selection pool, point-in-time membership | required |
| `signal` | ranking expression (higher = better); may reference model exports | required |
| `rebalance` | evaluation schedule | required |
| `select top N [where c]` | take best N by signal after filtering by `c` | required |
| `weighting` | `equal` \| `value` (by `meta.market_cap`) \| `signal` (proportional) | `equal` |
| `hold_band LO .. HI` | hysteresis: a current holding is kept while its rank stays within `HI × N`; a new name enters only if ranked within `LO × N` - cuts churn at the boundary | none |
| `gate` | broadcast boolean; when false the entire book moves to `fallback` | always-on |
| `fallback` | `cash` (0 return) \| `tbills` (accrues `macro.risk_free`) \| a declared index | `cash` |
| `exposure` | per-period equity fraction, clamped to [0,1]; remainder in `fallback` | `1` |
| `costs` | named engine cost model | engine default |

**Execution timeline** (normative). At each rebalance date `t`:

1. Reconstruct `universe` membership as of `t` (PIT, delisted names included for their live periods).
2. Evaluate `gate` at `t`; if false → the entire book is `fallback`; done.
3. Evaluate `signal` at `t`; apply `select`'s `where`; take `top N` with `hold_band` hysteresis against current holdings.
4. Weight per `weighting`, scale by `exposure(t)`, book `costs`.

**Example - trend-gated momentum (Faber filter + vol scaling):**

```trail
strategy trend_momentum {
    universe  us_main
    signal    momentum.mom_12_1
    rebalance monthly
    select    top 50 where price.adj_close > 5
    weighting equal
    hold_band 0.8 .. 1.2
    gate      index.spx.close > roll_mean(index.spx.close, 10)
    fallback  tbills
    exposure  clamp(0.15 / roll_std(index.spx.return, 12), 0, 1)
}
```

### 8.6 `backtest` *(execution: post-1.0)*

```
backtest STRATEGY from DATE to DATE {
    benchmark dotted
    pit_lag DURATION
    report NAME ("," NAME)*
}
```

```trail
backtest trend_momentum from 2010-01 to 2025-12 {
    benchmark index.spx
    pit_lag   45d
    report    cagr, sharpe, sortino, max_drawdown, calmar, var_95, cvar_95, turnover, deflated_sharpe
}
```

`pit_lag` sets the filing-date lag used for all PIT alignment (§4.4) in this run. Report metrics are engine-computed over the simulated return stream - portfolio-level risk metrics live here, while §7.1's operators build per-entity *features*.

### 8.7 `learn` *(execution: post-1.0)*

```
learn weights for MODEL {
    segment by dotted ("," dotted)*
    target expr
    method NAME
    validate call
}
```

```trail
learn weights for fundamentals {
    segment  by meta.country, meta.industry_group
    target   fwd_return(12m)              # the ONLY context where fwd_return is legal
    method   shrink_to_equal
    validate purged_kfold(5, embargo = 3m)
}
```

Semantics: per segment, estimate score weights against the forward-return target under the named method, validated as declared; output is a **weight table** (data, not code) the runtime may bind in place of the model's `weight` priors. Method and validation vocabularies are engine-defined *(finalized post-1.0)*.

### 8.8 `def` - user and standard-library functions

```
def NAME "(" [NAME ("," NAME)*] ")" "=" expr
```

```trail
def gross_margin(gross_profit, revenue) = gross_profit / revenue
def sharpe(r, n)                        = roll_mean(r, n) / roll_std(r, n)
```

A `def` binds a **non-recursive expression macro**. It is not a runtime function: at every call site the argument expressions are substituted for the parameters in the body, and the resulting expression is compiled inline (§10). Normative rules:

1. **Body is a single expression** over the parameters, schema fields, primitives, and other functions. No statements, no local bindings, no side effects.
2. **Non-recursive.** A function that calls itself directly or transitively is a compile error (`E-FUNC-RECURSION`); the call graph MUST be acyclic. This is what preserves totality (I2).
3. **Composition only.** A `def` may compose primitives and other functions; it cannot introduce a new primitive (a windowing or cross-sectional operation not already available). Such needs are registered functions (§7.6), not `def`s.
4. **Arity is exact** (`E-FUNC-ARITY`); no keyword arguments, no defaults, no overloading.
5. **Hygiene.** Substitution replaces only parameter references; a function body does not capture names from the caller's model scope.
6. **Static-argument propagation (I3).** A parameter that flows into a window/quantile position must receive a numeric literal at the call site, so the inlined expression still has static windows.
7. **Definition sites.** `def`s are top-level declarations valid in a model file or a library file; they are removed from the program once inlined. The bundled standard library and user libraries are `.trail` files of `def`s brought in by `import` (§8.1).
8. **Call-site `by` propagates into the body.** A `by <field>` on a `def` **call** (the same trailing `by` any call may carry, §7.2) is threaded into **every cross-sectional op inside the inlined body that has no `by` of its own**; an inner op that already names its own group keeps it, and time-series/elementwise ops ignore grouping. The group scopes to the def's own reducers only - it does **not** leak into the caller's argument expressions (mirroring how a `by` on a built-in binds to that op, not to its operands). So `robust_zscore(x) by meta.sector` groups the `xs_median`/`xs_mad` reducers *inside* `robust_zscore` by sector, while any cross-sectional op appearing in `x` is left ungrouped.

Because the derived layer is expressible this way, most of the function catalog - financial ratios, `beta`/`yoy`/`avg2`, hyperbolics, `sigmoid`/`signed_log`, finite-difference calculus, robust/rolling statistics, published factors, per-entity risk metrics - is Trail source in the standard library rather than engine code; the engine carries only the primitives (§7) and registered functions (§7.6). The bundled library ships as `stdlib/{math,stats,transform,calculus,geometry,factor,timeseries,risk,core}.trail` and is **implicitly loaded** by the pipeline (the CLI `--no-stdlib` opts out); `docs/function-catalog.md` classifies the full surface (primitive / derived / registered). The `timeseries` module holds the derived operators migrated out of the engine (`yoy`, `avg2`, `cagr`, `beta`, `pctile`, …); `factor` holds the cross-sectional factor toolkit (`ntile`, `scale`, `neutralize`, `xs_corr`, …); the `risk` module holds per-entity return-series metrics (`max_drawdown`, `ann_sharpe`, `sortino`, `calmar`) built on the whole-series reducers (§7.1). Discovery (§1.3) tags each function `primitive` or `derived`.

### 8.9 `track` — persisted views

A `model` or `signal` prefixed with **`track`** is a **persisted view**: its result frame is written to a **view store** (a writeable provider, §10.2 rule 12) on first run and served back on later runs instead of being recomputed - until the program, the panel configuration, or the underlying source data changes, when it is recomputed. `track` is **semantically transparent**: referencing a tracked view always yields exactly the frame a fresh evaluation would - it is a memoization, not a new value - so adding or removing `track` never changes a program's meaning. With no view store reachable a tracked declaration still computes correctly, only without persisting.

```trail
track model scores at annual {
    on_missing skip
    export value = value_z() by meta.sector
}
```

Recompute is **lazy and pull-based**: nothing runs until the next reference materializes the view. Staleness is the declaration's own AST hash plus a fingerprint of the panel configuration plus one freshness token per dependency source. If every dependency source reports no change since the view was built, the stored frame is served unchanged; if a source reports which input cells changed (the optional `changed_since` capability, §11.1), only the output cells that depend on them are recomputed and merged - the result identical to a full recompute. A source offering no change signal forces a whole-view recompute on any change. A stored view is itself a dependency: when a referenced view is rebuilt or deleted, its dependents are stale too.

The runtime exposes three lifecycle operations over the store - list the stored views with their kind, columns, build time and sources; delete one stored view (which forces a full recompute on its next reference); and drop-then-eagerly-rebuild one. A view name must match `^[A-Za-z0-9_-]+$`, since it becomes a filename under the store directory; anything else is `E-VIEW-NAME` (§9).

---

## 9. Diagnostics

Validators and the runtime MUST report at minimum the following. Errors block compilation/execution; warnings do not. `trail validate` exits 0 iff no errors. The **stage** column names where a diagnostic is raised: `static` (AST validation, config-free), `config` (`trail.yaml` load), `load` (source loading + alignment), or `run` (execution). This list is the authoritative set emitted by the reference implementation.

| Code | Severity | Stage | Condition | Trigger example |
|---|---|---|---|---|
| `E-FIELD-UNKNOWN` | error | static | a field or `by` target not in the active schema | `income.bogus` |
| `E-FUNC-UNKNOWN` | error | static | a function name not in the registry (also inside `@ align`) | `frobnicate(x)` |
| `E-FUNC-ARITY` | error | static | wrong positional-argument count (built-in, `@ align`, or a `def` macro; a `def` also rejects keyword args) | `lag(x)` |
| `E-NAME-UNDEFINED` | error | static | a bare name used before assignment in its model (and not `time`/`entity`) | `a = b + 1` with no `b` |
| `E-NAME-REBOUND` | error | static | a name reused within a model, or a duplicate top-level declaration | two `model quality` decls |
| `E-EXPORT-UNDEFINED` | error | static | a bare `export NAME` (no RHS) names no local defined earlier in the model | `export roa` with no `roa` |
| `E-FWD-CONTEXT` | error | static | `fwd_return` outside `learn.target` | `a = fwd_return(12m)` |
| `E-MODEL-CONTEXT` | error | static | `weighted_score()` anywhere but as the complete RHS of a model assignment | `weighted_score() + 1` |
| `E-UNIVERSE-UNKNOWN` | error | static | `on` names an undeclared universe (or is omitted with ≠1 universe), or a universe root is unknown | `model m on nowhere` |
| `E-UNIVERSE-CYCLE` | error | static | universe root chains form a cycle | `a = b where …; b = a where …` |
| `E-AGG-UNKNOWN` | error | static | a literal aggregation name the engine does not know | `resample(x, "annual", "avg")` |
| `E-FREQ-UNKNOWN` | error | static | a literal frequency name outside the ladder | `resample(x, "yearly", "sum")` |
| `E-ALIGN-EXPR` | error | static / load | an `@ align(…)` references a schema field, or uses a non-temporal construct | `@ align(income.revenue)` |
| `E-ALIGN-CONFLICT` | error | static | one field referenced with conflicting `@ align` coordinates in a model (plain vs overridden, or two overrides) | `x` and `x @ align(…)` together |
| `E-ALIGN-UNKNOWN` | error | load | an `@ align(…)` names a date column the source does not provide | `@ align(no_such_date)` |
| `E-ALIGN-DTYPE` | error | load | an `@ align(…)` expression does not evaluate to a datetime coordinate | `@ align(year(filing_date))` |
| `E-FUNC-RECURSION` | error | static | a `def` calls itself directly or transitively | `def f(x) = f(x)` |
| `E-FUNC-DUP` | error | static | two `def`s share a name | - |
| `E-IMPORT-NOT-FOUND` | error | static | an `import` path resolves to no file (relative to the importing file) | `import "nope.trail"` |
| `E-IMPORT-CYCLE` | error | static | `import`s form a cycle | `a.trail` imports `b.trail` imports `a.trail` |
| `E-IMPORT-DUP` | error | static | an imported `def`/`universe` name collides with a stdlib, importing-file, or other-import definition | two imports each defining `def f` |
| `E-SOURCE-NAME` | error | config | a source name not matching `^[A-Za-z0-9_-]+$` (would break the `#source` codec tag) | `sources: { a.b: … }` |
| `E-SOURCE-UNKNOWN` | error | config | a `precedence` chain names an undeclared source | `precedence.default: [nosuch]` |
| `E-SOURCE-DRIVER` | error | config | a `driver` neither a registered `trail.sources` name nor a resolvable dotted path | `driver: nosuch` |
| `E-PROVIDER-NAME` | error | config | a `providers` name not matching `^[A-Za-z0-9_-]+$` (§10.2 rule 12) | `providers: { a.b: … }` |
| `E-PROVIDER-DRIVER` | error | config | a view-store `driver` neither a registered `trail.providers` name nor a resolvable dotted path | `driver: nosuch` |
| `E-PROVIDER-OPTIONS` | error | config | a view-store provider missing a required option (e.g. local-disk `dir`) | |
| `E-EDGAR-IDENTITY` | error | config | an `edgar` source configured with neither `options.identity` nor the `EDGAR_IDENTITY` environment fallback (SEC fair-access requires one) | a `trail.yaml` with `driver: edgar` and no `identity:` |
| `E-VIEW-NAME` | error | run | a `drop`/`refresh` view name not matching `^[A-Za-z0-9_-]+$` (path-traversal guard) | `drop("../x")` |
| `E-SOURCE-PANEL` | error | load | a source panel lacks `entity`/`time`, or (under `panel.strict`) any contract deviation | |
| `E-SOURCE-EMPTY` | error | load | no configured source provides any requested field | |
| `E-PIN-SOURCE-UNKNOWN` | error | load | an `@ source` pin names an undeclared source | `x @ nosuch` |
| `E-PIN-UNSERVED` | error | load | an `@ source` pin names a configured source that does not provide the field (at that frequency) | `price.adj_close @ edgar` |
| `E-FIELD-UNSERVED` | error | load | a referenced bare field no configured source provides | `price.adj_close` on an edgar-only config |
| `E-FREQ-UNAVAILABLE` | error | load | no configured source provides the field at the requested frequency | `quarterly.income.revenue` on an annual-only source |
| `E-COALESCE-DIM-MIXED` | error | load | a field coalesces across sources of different entity dimensions | `income.*` chain mixing an entity- and a country-keyed source |
| `E-DIM-NOBRIDGE` | error | load | a foreign-dimension source declares no `Capabilities.bridge_field` | |
| `E-DIM-UNMAPPED` | error | load | a foreign-dimension source is configured but no entity source provides its bridge field | `gmd.*` without `meta.country` |
| `E-DIM-AMBIGUOUS` | error | load | multiple foreign dimensions with no entity-bearing source | |
| `E-BROADCAST-MIXED` | error | load | a source panel mixes the `*` sentinel with real entities | |
| `E-NO-ENTITY` | error | load | every source is a global broadcast series; nothing to compute on | |
| `E-ENTITY-UNKNOWN` | error | load | an entity pin references an entity with no rows after fetch (§4.7) | `x @ entity("NOSUCH")` |
| `E-PHASE-DEFERRED` | error | run | executing a construct whose execution is a post-1.0 extension point | `run --model <strategy>` |
| `W-KIND-STOCK-FLOW` | warning | static | a bare `flow`/`stock` division without `avg2`/`lag` | `income.cogs / balance.inventory` |
| `W-MEDIAN-DEFERRED` | warning | static | `on_missing median` parses but is treated as `skip` | |
| `W-NULL-COND` | warning | static | one condition drives both a positive and a negated ternary; a null takes the `else` branch in both, so the two results disagree on exactly those rows (make it definite, e.g. `count_true(g) == 1`) | `score = raw if g else -1` with `grade = "OK" if not g else "BAD"` |
| `W-UPSAMPLE-FLOW` | warning | load | a `flow`/`return`/`per_share` field upsampled by as-of (repeating a total mis-scales it; resample explicitly) | `income.revenue` at `daily` |
| `W-SOURCE-PANEL` | warning | load | non-strict: a source panel deviated from the contract and was coerced | |
| `W-GRID-COARSER` | warning | load | no source natively populates the target frequency; the grid keeps coarser resolution | `at daily` over annual-only sources |
| `W-PIT-PARTIAL` | warning | load | some rows carry no known-date coordinate; those are placed at period-end (naive) | |
| `W-COVERAGE-UNCHECKED` | warning | run | a tool that checks source coverage could not perform the check (config load or field extraction raised); the coverage result is unknown, not clean | an MCP `validate`/`run` call whose `config` cannot be loaded |

A **score** case/else value that is not a numeric literal is a plain **syntax error** (the grammar requires `NUMBER`, §12); no diagnostic code is emitted for it. Reserved for future standardization and not currently emitted: `E-TYPE-ORDER` (ordered comparison on strings) and `E-ARG-STATIC` (non-literal window arguments). Codes present in pre-1.0 drafts and now **removed**: `E-PIN-UNSUPPORTED` (source pins execute), `E-DIM-UNKNOWN` (the dimension bridge is source-declared, §5.4), and `E-FREQ-UNWIRED`.

---

## 10. Runtime configuration (`trail.yaml`)

The CLI binds programs to data through a YAML file. Resolution order: `--config PATH` flag → `./trail.yaml` → built-in default (bundled fixture source). A missing config file is **not** an error - `trail run` works out of the box and in CI.

### 10.1 Schema

```yaml
# trail.yaml
panel:
  periods: [2015, 2025]          # optional decision-time bounds (fiscal years or ISO dates)
  strict: false                  # true = a non-conforming source panel is a hard error
  pit: auto                      # auto (default) = place by known-date; naive = place at period-end

sources:                         # name -> driver binding; keys are the language-visible
  fixture:                       # source names (used by '@ source' pins); must match [A-Za-z0-9_-]+
    driver: fixture              # a registered trail.sources name, or a dotted path
  fmp:
    driver: trail.sources.aiofmp_cache
    options:
      cache_path: ~/aiofmp-cache
      api_key_env: FMP_API_KEY              # env var NAME - never the secret itself
  edgar:
    driver: edgar                           # registered by `pip install trail-edgar`
    options:
      identity: "name contact@example.com"  # SEC fair-access User-Agent
      tickers: [AAPL, MSFT]
      pit: naive                            # optional per-source override of panel.pit

precedence:                      # namespace (a field's first dotted segment) -> ordered source chain
  default: [fmp]                 # required fallback chain
  income: [edgar, fmp]           # per-namespace chains; a field served by >1 coalesces per cell
  price: [fmp]

providers:                       # optional writeable view stores for `track`ed views (§8.9)
  views:                         # provider name = the namespace its views are addressed under
    driver: views_local          # a registered trail.providers name, or a dotted path
    options: { dir: /var/trail/views }
```

The **target frequency** is not a config key: it comes from each `model`/`signal`'s `at <freq>` (else the finest frequency referenced, §4.4).

### 10.2 Normative rules

1. **Driver contract.** A driver resolves to a `factory(options: dict) -> DataSource`, either by a registered name (Python entry-point group `trail.sources`, so `pip install trail-<name>` exposes `driver: <name>`) or by a dotted import path; registered names take precedence. A `DataSource` implements the three mandatory methods of the data-source contract (§11) - `load(LoadRequest) -> panel`, `available_fields(frequency=None)`, and `capabilities()` - and MAY implement the optional refinements (`describe_field`, `entities`, `close`). Discovery is core, not an optional protocol: a source that does not declare what it serves cannot participate in routing. An unresolvable driver is a startup configuration error (`E-SOURCE-DRIVER`), not a query-time error.
2. **Source names.** Each key of `sources` is used verbatim as a `#source` column tag, so it MUST match `^[A-Za-z0-9_-]+$` (no `.`, `@`, `#`); a name that does not is `E-SOURCE-NAME`.
3. **Precedence and coalescing.** `precedence` maps a **namespace** - a field's first dotted segment - to an ordered source chain. `precedence.default` is required (inferred as "all declared sources, declaration order" only when `precedence` is entirely absent, e.g. the built-in default config). A namespace with no chain of its own falls back to `default`. Every source named in any chain MUST exist under `sources` (`E-SOURCE-UNKNOWN`). A field served by more than one source in its chain **coalesces per `(entity, period)` cell** - first non-null in chain order (§5.1); a field no chain source serves is `E-FIELD-UNSERVED`. Coalescing across sources of different entity dimensions is `E-COALESCE-DIM-MIXED`.
4. **Secrets** are referenced by environment-variable name (`api_key_env`); configurations containing literal secrets SHOULD be rejected by tooling.
5. **Panel conformance.** A returned panel MUST carry `entity` and `time` columns; their absence is always `E-SOURCE-PANEL` (nothing can be coerced). Other deviations - a missing requested field, a `time` not typed as a timestamp, a reserved `__date:*` date column with a non-temporal dtype, or a column outside the active schema - are `E-SOURCE-PANEL` under `panel.strict: true`, otherwise `W-SOURCE-PANEL` with coercion: unknown columns are dropped, `time` (and any `__date:*` coordinate) is cast to the canonical period-end `Datetime`, and missing requested fields are added as all-null columns. Reserved `__date:*` columns (§11.3) pass through conformance. `panel.strict` defaults to `false`; production configurations SHOULD set it `true`.
6. **Pluggable schema.** The active field vocabulary is **supplied by sources**, not the language: a source package contributes fields under the `trail.schema` entry-point group; each entry point resolves to a mapping of dotted column to kind (e.g. `{"gmd.rGDP": "level", "gmd.infl": "rate"}`). Contributions merge with the language's only built-in namespace - the shared `meta.*` coordination fields - into the *active schema* (built-in `meta.*` wins on a path collision) that validation, `trail catalog`, and panel conformance use. Field kinds are freeform strings identifying the measure (`level`, `rate`, `index`, `ratio`, ...); only `flow` and `stock` carry special meaning (the `W-KIND-STOCK-FLOW` lint). Contributing the vocabulary is independent of a source instance advertising which of those fields it actually serves (the discovery capability). This is the mechanism by which a provider package adds a domain vocabulary (§10 note; Appendix B).
7. **Pins ↔ config.** An `@ source` pin resolves against `sources` keys - configuration is what gives pin names meaning (`E-PIN-SOURCE-UNKNOWN` for an undeclared source, `E-PIN-UNSERVED` when the pinned source does not serve the field). Dependency extraction (I3) reports pinned fields per source so the runtime can prefetch exactly what a program needs.
8. **Frequency alignment.** Each source declares its native frequency and any additional `frequencies` (its `Capabilities`). The runtime aligns every source panel to the model's target frequency (§4.4) - downsample by kind or upsample by as-of, placing by each field's known-date coordinate (§4.5) - and merges the aligned panels on `(entity, time)`.
9. **Point-in-time.** `panel.pit` is `auto` (default) or `naive` (a value outside that set is a config error). `auto` places each value by its known-date coordinate where a source supplies one; `naive` ignores all coordinates and places every value at its period-end. A single source may override globally-`auto` placement with the source option `options.pit: naive`. (`options.pit_lag`, where present, is an adapter-level convention: the adapter synthesizes a known-date = period-end + lag for a source that has none; it is not interpreted by the core config.)
10. **`panel.periods`** bounds the `time` axis after loading (years or ISO dates); under `panel.pit: auto` this is the **decision** calendar (§4.5). It does not change PIT semantics.
11. **CLI verbs.** `trail validate PATH` is config-free (pure static analysis) and `trail catalog [target]` reads only the registries (§1.3); the data-binding verbs read the config: `trail run PATH --model M [--config C] [--out …]` runs a model, `trail signal PATH --name N [--config C] [--out …]` runs a `signal` to its `(entity, time, N)` series (§8.4), and `trail describe PATH [--config C] [--model M] [--field F]` is a **discoverability** tool - it loads the configured sources and reports the available fields grouped by namespace and, for **low-cardinality categorical** fields, their distinct observed values with row counts (verbatim, unnormalized), answering "which `sector`/`exchange` strings does this source actually emit?" so an author can write a correct provider-specific expression. `--model` scopes `describe`'s panel to a model and its bound universe; `--field` narrows to one field. All data-binding verbs accept `--no-stdlib`. (`backtest` execution is post-1.0.)
12. **View stores (providers)**. The optional `providers` map binds names to **writeable view stores** that persist `track`ed views (§8.9), parallel to `sources`: a `driver` resolves by a registered `trail.providers` entry-point name or a dotted path (`E-PROVIDER-DRIVER` if neither), and `options` configure it (`E-PROVIDER-OPTIONS` for a missing required option). When none is configured the runtime provides a local-disk default beside the config. A provider name is the namespace under which its views are addressed and MUST match `^[A-Za-z0-9_-]+$` (`E-PROVIDER-NAME`).

---

## 11. The data-source contract

A data source turns a request into an `(entity × time)` panel and declares what it serves. The contract is one tier: `load`, `available_fields`, and `capabilities` are mandatory; `describe_field`, `entities`, and `close` are optional refinements with safe defaults. Discovery is mandatory - a source cannot participate without declaring what it provides, which is what makes multi-source routing (§5) and per-cell coalescing well-defined. Providers register under the `trail.sources` entry-point group, so `pip install trail-<name>` makes `driver: <name>` usable by name.

### 11.1 The `DataSource` interface

```python
class DataSource(ABC):
    name: str                                                # stable short name (= entry-point name)

    def load(self, request: LoadRequest) -> pl.DataFrame: ...          # mandatory
    def available_fields(self, frequency: str | None = None) -> set[str]: ...  # mandatory
    def capabilities(self) -> Capabilities: ...                        # mandatory

    def describe_field(self, field: str) -> FieldInfo | None: ...      # optional (default None)
    def entities(self, universe: str | None = None) -> list[str]: ...  # optional (default [])
    def freshness_token(self) -> str | None: ...                       # optional (default None)
    def changed_since(self, cursor: str | None) -> set[tuple] | None: ...  # optional (default None)
    def close(self) -> None: ...                                       # optional (idempotent no-op)
```

A source is constructed with its `trail.yaml` `options` dict. `available_fields(frequency)` returns the canonical fields the source can serve at that frequency (`None` = its default); a source that serves different fields per frequency branches on it.

The two optional **changefeed** refinements support incremental recompute of persisted views (§8.9), both defaulting to `None` (no changefeed): `freshness_token()` returns a cheap opaque token summarizing the source's current state - a tracked view records it at build and a later value that differs means the view may be stale; `changed_since(cursor)` returns the exact `(entity, period-end)` input cells whose values changed since a prior token (or `None` when the source cannot say, in which case a dependent view recomputes wholly on any change). A source implementing `changed_since` enables footprint-scoped recompute; the served result is identical either way.

### 11.2 `LoadRequest`

The load seam grows by adding fields to this object - versioned and explicit - rather than by feature-detected keyword accretion.

| Field | Type | Meaning |
|---|---|---|
| `fields` | `frozenset[str]` | canonical fields to serve (no frequency prefix, no `@` qualifier); the source MAY return a superset |
| `frequency` | `str \| None` | native frequency to fetch at; `None` = the source's default |
| `periods` | `tuple[int, int] \| None` | inclusive `(lo, hi)` year bounds - a fetch hint; the runtime re-filters |
| `entities` | `tuple[str, ...] \| None` | candidate entity universe to scope the fetch to; `None` = the source's own set (populated only for entity-keyed sources) |
| `params` | `Mapping[str, str]` | `@ params(...)` fetch parameters *(post-1.0)* |
| `asof` | `bool` | `@ asof` requested a historical series rather than a current snapshot *(post-1.0)* |

### 11.3 The panel-out contract

`load` returns a long-format panel with columns `entity` (Utf8), `time` (Datetime, the economic period-end), and one column per provided field (named by its canonical dotted path). It may return a superset of the requested fields and may ignore `periods` (the runtime re-filters).

A panel MAY also carry one or more reserved **date columns** under the `__date:` namespace (Datetime) - `__date:filing_date`, `__date:trade_date`, … - the per-field **known-date coordinates** of §4.5. These are not schema fields: they stay out of the field vocabulary and out of the `entity`/`time` index, pass through conformance, and are consumed and dropped during alignment before the compiler sees them. A source that emits none is treated as naive (period-end = knowable instantly). Rows must be unique on `(entity, period)` - or, once a source carries a coordinate for restatements, on `(entity, period, coordinate)`. The sentinel entity `*` marks a broadcast series (§5.4).

### 11.4 `Capabilities` and `FieldInfo`

`capabilities()` is the source's self-description:

| `Capabilities` field | Meaning |
|---|---|
| `frequency` | the default/native frequency |
| `frequencies` | every frequency the source can serve (empty = single-frequency) |
| `period_range` | `(lo, hi)` year coverage, if known |
| `forms`, `provides_meta`, `provenance` | descriptive metadata |
| `entity_dim` | the dimension the source's `entity` column denotes; `"entity"` (default) = the canonical grid entity, a coarser value (e.g. `"country"`) is remapped at align time (§5.4) |
| `bridge_field` | for a foreign dimension, the meta field an entity-keyed source provides that maps each entity to this dimension's key (e.g. `"meta.country"`); read by the engine so no dimension is hardcoded |
| `pit` | advisory: whether the source supplies real known-dates (emits `__date:*`). Catalog/validate may warn when a source is naive; the engine keys off the actual columns |

`describe_field(field)` optionally returns per-field detail:

| `FieldInfo` field | Meaning |
|---|---|
| `field` | the canonical field |
| `available` | whether the source serves it |
| `strategy` | `direct` \| `derived` \| `raw` \| `meta` \| `unavailable` \| `unknown` - how the source obtains the field. `meta` is an entity attribute rather than a statement line; `unknown` is a field the source has no mapping for. Descriptive only: the engine does not branch on it |
| `note` | free text |
| `aligns_on` | the name of the source date column this field aligns on (a `__date:<name>` coordinate, given WITHOUT the prefix, e.g. `"filing_date"`); `None` = naive (§4.5) |

### 11.5 Registered-function ABI *(post-1.0)*

*(Extension point; not implemented in 1.0. A call to a name the registry does not know is `E-FUNC-UNKNOWN`.)* A registered function declares a **name**, positional **parameter kinds**, a **return kind**, and a vectorized host implementation. Registration is deployment configuration (an allow-list), not program text; agents may propose functions, humans review the host code.

```python
@trail_function(returns="ratio")
def ff3_residual(returns: Kind.ratio, window: Kind.count) -> Kind.ratio:
    """Rolling Fama-French 3-factor regression residual, per entity."""
    ...  # columnar implementation; per-row Python is a conformance violation (I5)
```

When implemented, the validator MUST treat registered names exactly like built-ins (arity, kind lints, I3 static-window rules) and reject a function whose declared and host signatures disagree.

---

## 12. Grammar (normative)

This is the reference grammar, mirroring `grammar/trail.lark` (the file that drives the reference parser). It is left-recursive for LALR(1) with correct associativity. The `?pinned` rule carries the `@` field-reference qualifiers (§6.3): `selector_pinned` (`atom "@" NAME "(" expr ")"`) is the general selector form - the transformer accepts `entity("<string>")` and `align(<temporal-expr>)` and rejects any other selector; `pinned` (`atom "@" NAME`) is the bare `@ source` pin. A field reference takes at most one `@` qualifier (enforced post-parse).

```lark
// ===== Trail grammar (expression layer; declarations appended in Task 3) =====

// ----- expressions: left-recursive for LALR, correct associativity -----
?expr: ternary
?ternary: or_e "if" or_e "else" ternary        -> ternary
        | or_e
?or_e: or_e "or" and_e                          -> bool_or
     | and_e
?and_e: and_e "and" not_e                       -> bool_and
      | not_e
?not_e: "not" not_e                             -> not_
      | cmp
?cmp: coal CMP_OP coal                          -> compare
    | coal "in" "(" literal ("," literal)* ")"  -> in_
    | coal
?coal: coal "??" sum                            -> coalesce
     | sum
?sum: sum SUM_OP prod                           -> arith
    | prod
?prod: prod MUL_OP pow_                         -> arith
     | pow_
?pow_: unary "^" pow_                           -> power
     | unary
?unary: "-" unary                               -> neg
      | pinned
?pinned: atom "@" NAME "(" expr ")"             -> selector_pinned
       | atom "@" NAME                          -> pinned
       | atom
?atom: call
     | ref
     | literal
     | "(" expr ")"
call: NAME "(" [arg ("," arg)*] ")" ("by" dotted)?
?arg: NAME "=" expr                             -> kwarg
    | expr
ref: NAME ("." NAME)*
dotted: NAME ("." NAME)*
?literal: NUMBER                                -> number
        | STRING                               -> string
        | "true"                               -> true
        | "false"                              -> false

CMP_OP: "==" | "!=" | ">=" | "<=" | ">" | "<"
SUM_OP: "+" | "-"
MUL_OP: "*" | "/" | "%"
NUMBER: /[0-9][0-9_]*(\.[0-9]+)?([eE][+-]?[0-9]+)?/
STRING: /"[^"]*"/
NAME: /[a-zA-Z_][a-zA-Z0-9_]*/

%import common.WS
%ignore WS
%ignore /#[^\n]*/

// ===== declarations =====
start: decl+
?decl: universe_decl | model_decl | signal_decl | func_def
     | strategy_decl | backtest_decl | learn_decl | import_decl

func_def: "def" NAME "(" [NAME ("," NAME)*] ")" "=" expr
import_decl: "import" STRING
universe_decl: "universe" NAME "=" dotted ("where" expr)?
model_decl: "model" NAME ("on" NAME)? ("at" FREQ)? "{" model_stmt+ "}"
?model_stmt: "desc" STRING                  -> desc_stmt
           | "on_missing" POLICY            -> policy_stmt
           | "export" NAME ("=" expr)?      -> export_stmt   // bare `export NAME` surfaces an existing local (§8.3)
           | "score" NAME "weight" NUMBER "{" score_case+ "else" NUMBER "}" -> score_stmt
           | NAME "=" expr                  -> assign_stmt
score_case: NUMBER "if" expr
signal_decl: "signal" NAME ("on" NAME)? ("at" FREQ)? "=" expr

strategy_decl: "strategy" NAME "{" strat_field+ "}"
strat_field: "universe" NAME | "signal" expr | "rebalance" FREQ
           | "select" "top" NUMBER ("where" expr)? | "weighting" WEIGHTING
           | "hold_band" NUMBER ".." NUMBER | "costs" NAME
           | "gate" expr | "fallback" NAME | "exposure" expr
backtest_decl: "backtest" NAME "from" DATE "to" DATE "{" bt_field+ "}"
bt_field: "benchmark" dotted | "pit_lag" DURATION | "report" NAME ("," NAME)*
learn_decl: "learn" "weights" "for" NAME "{" learn_field+ "}"
learn_field: "segment" "by" dotted ("," dotted)* | "target" expr
           | "method" NAME | "validate" expr

FREQ: "annual" | "quarterly" | "monthly" | "weekly" | "daily" | "hourly" | "minute"
POLICY: "skip" | "zero" | "median"
WEIGHTING: "equal" | "value" | "signal"
DATE: /\d{4}-\d{2}(-\d{2})?/
DURATION: /\d+[dmy]/

// ===== REPL dialect (interactive only; NOT valid in a model file) =====
// A repl line is a superset of the file grammar: a meta-command, a declaration,
// or a bare expression. Meta-commands return a catalog result, never a panel.
repl_line: meta_command | decl | expr
meta_command: "?"            -> meta_catalog
            | "?" dotted     -> meta_describe
```

Implementations MUST parse with a deterministic algorithm (LALR(1) or equivalent); grammar ambiguity is an implementation defect, not a program error.

---

## Appendix A - Reserved words

See §3.2. Machine-readable list:

```
and annual at backtest benchmark by costs daily def desc else equal export
exposure fallback false for from gate hold_band hourly if import in learn
median method minute model monthly not on on_missing or pit_lag quarterly
rebalance report score segment select signal skip strategy target to top track
true universe validate value weekly weight weighting weights where zero
```

## Appendix B - Extension points and deferred-construct behavior

**Live in 1.0.** Source pins (`@ source`), `@ entity(...)`, and `@ align(...)` execute (§6.3); `ttm`/`trailing`/`to_*`/`resample`/`asof` and the temporal operators (§7.3) execute; multi-source precedence chains, per-cell coalescing, and the point-in-time known-date model execute; `import` source-level inclusion executes (§8.1 - imported `def`s/`universe`s are brought in; execution units are skipped).

**Post-1.0 extension points** (specified, not yet implemented). An implementation MUST behave as follows until each lands:

- **`@ asof` and `@ params(...)` qualifiers.** Reserved selectors; the parser rejects them (only `entity(...)` and `align(...)` are accepted selector forms). `LoadRequest` already carries `asof`/`params` fields as the plumbing seam. When added, they attach to a field reference like the other `@` qualifiers.
- **Provider vocabularies (e.g. `bank.*`).** A provider package adds a domain namespace through the `trail.schema` entry-point group and serves it through a `trail.sources` driver (§10.2). The mechanism exists in 1.0 - a contributed vocabulary validates, appears in the catalog, and resamples by kind like any built-in field - so a `bank.*`/`gmd.*`-style vocabulary is packaging, not a language change. No `bank.*` fields ship in the core schema.
- **`sply`, `roll_tail_mean`, registered functions** → `E-FUNC-UNKNOWN`.
- **`on_missing median`** → parses; `W-MEDIAN-DEFERRED` (treated `skip`).
- **Cross-model export references** (`MODEL.export`) → `E-FIELD-UNKNOWN`.
- **`strategy`/`backtest`/`learn` execution** → parse; attempting to *execute* them exits with `E-PHASE-DEFERRED`.
- **Editorial polish** (does not affect conforming programs): splitting a field's `kind` from its physical `dtype`, and publishing the diagnostic set of §9 as a machine-readable error-code registry.

## Appendix C - Complete annotated example

```trail
# ---------- universes ----------
universe us_main = stocks
    where meta.exchange in ("NYSE", "NASDAQ") and meta.is_active and meta.market_cap > 200e6
universe nonfin = us_main where meta.sector != "Financials"

# ---------- Piotroski F-Score ----------
model piotroski on nonfin at annual {
    desc "Piotroski F-Score: nine binary fundamental-strength signals"

    roa        = income.net_income / avg2(balance.total_assets)
    cfo_assets = cash.cfo / avg2(balance.total_assets)
    ltd_ratio  = balance.long_term_debt / avg2(balance.total_assets)
    cur_ratio  = balance.current_assets / balance.current_liabilities
    gm         = income.gross_profit / income.revenue
    turnover   = income.revenue / avg2(balance.total_assets)

    f_roa_pos  = roa > 0                                # profitable
    f_cfo_pos  = cash.cfo > 0                           # cash-generative
    f_droa     = roa > lag(roa, 1)                      # improving returns
    f_accrual  = cfo_assets > roa                       # earnings backed by cash
    f_leverage = ltd_ratio < lag(ltd_ratio, 1)          # deleveraging
    f_liquid   = cur_ratio > lag(cur_ratio, 1)          # improving liquidity
    f_noissue  = (cash.stock_issued ?? 0) == 0          # no dilution (null-safe)
    f_margin   = gm > lag(gm, 1)                        # improving margins
    f_turnover = turnover > lag(turnover, 1)            # improving efficiency

    export fscore = count(f_roa_pos, f_cfo_pos, f_droa, f_accrual, f_leverage,
                          f_liquid, f_noissue, f_margin, f_turnover)   # 0..9
}

# ---------- value signal (post-1.0 cross-model refs shown for completeness) ----------
signal cheap on nonfin at annual =
    zscore(-(price.adj_close / income.eps_diluted))     # cheaper = higher

# ---------- strategy + backtest (execution: post-1.0) ----------
strategy quality_value {
    universe  nonfin
    signal    cheap + zscore(piotroski.fscore)
    rebalance annual
    select    top 25 where price.adj_close > 5
    weighting equal
    hold_band 0.8 .. 1.2
    gate      index.spx.close > roll_mean(index.spx.close, 10)
    fallback  tbills
}

backtest quality_value from 2010-01 to 2025-12 {
    benchmark index.spx
    pit_lag   45d
    report    cagr, sharpe, max_drawdown, turnover, deflated_sharpe
}
```
