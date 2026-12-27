# Why Belugas Chooses Polars Over Pandas

**Belugas** is a technical-indicator library built exclusively around **Polars**
(`polars==2.2.0`, Python 3.11+) with zero runtime dependency on Pandas, NumPy,
or TA-Lib. This document explains that architectural choice.

---

## Side-by-Side Comparison

| Criterion | Pandas | Polars (Chosen for Belugas) |
| :--- | :--- | :--- |
| **Core Engine** | Python / C (NumPy-oriented) | Rust (Apache Arrow columnar memory) |
| **Execution Model** | Eager only (step-by-step) | Eager and Lazy (query optimization) |
| **API Style** | Imperative, mutates or reassigns Series/DataFrames | Declarative, composable `pl.Expr` |
| **Parallelism** | Primarily single-threaded (GIL-bound) | Multi-threaded across all CPU cores |
| **Row Indexing** | Explicit `Index` (implicit alignment traps) | No row index (positional only) |
| **Multi-line Outputs** | Returns separate DataFrames / tuples to concat | Native `pl.struct` expanded with `.unnest()` |
| **Streaming / Scale** | In-memory; can hit OOM on long histories | Built-in streaming for larger-than-RAM data |
| **Missing Values** | Mixed `NaN` / `None` / `NaT` rules | Explicit `null` distinct from `NaN` |
| **Ecosystem** | Broadest legacy Python integration | Fast Arrow interop (`to_pandas()` at boundaries) |

---

## Why Polars Fits a Technical-Indicator Library

### 1. Expression-First Composability
In Belugas, every indicator accepts a column name (`str`) or a `pl.Expr` and
returns a `pl.Expr` — it never materializes data on its own:

```python
import polars as pl
from belugas import bbands, ema, rsi, sma

out = df.with_columns(
    sma("close", 3).alias("sma_3"),
    ema("close", 3).alias("ema_3"),
    sma(rsi("close", 14), 5).alias("smoothed_rsi"),
    bbands("close", 20).alias("bb"),
).unnest("bb")
```

With Pandas, composing indicators typically means juggling eager `Series`
objects, index alignment checks, and intermediate copies. With Polars, every
indicator stays inside a single expression tree.

### 2. One API for Eager and Lazy Execution
Because indicators return `pl.Expr`, the exact same call works unchanged on
both `pl.DataFrame` and `pl.LazyFrame`:

```python
result = (
    pl.scan_parquet("ohlcv.parquet")
    .with_columns(
        sma("close", 20).alias("sma_20"),
        ema("close", 50).alias("ema_50"),
    )
    .filter(pl.col("sma_20") > pl.col("ema_50"))
    .collect()
)
```

Polars inspects the whole query plan before running it — pruning unused columns
and pushing filters down automatically — without requiring separate eager and
lazy implementations of 110 indicators and 61 candlestick patterns.

### 3. Performance & Memory Efficiency
* **Multi-threaded execution:** Rolling windows, shifts, and EWM calculations
  execute in Rust across available CPU cores rather than on a single core under
  Python's GIL.
* **Columnar Arrow layout:** Avoids Python object overhead and garbage-collection
  pauses, reducing peak memory on long or multi-symbol OHLCV histories.
* **Streaming support:** Larger-than-RAM scans stay practical via Polars'
  streaming engine.

### 4. Positional Safety (No Hidden `Index`)
Technical indicators depend strictly on bar ordering. Pandas' explicit `Index`
can silently misalign rows or introduce unexpected `NaN` values when combining
Series with mismatched indices. Polars is strictly positional and effectively
immutable, making warm-up lengths and rolling windows predictable.

### 5. Native Struct Outputs
Multi-line indicators (`bbands`, `macd`, `stoch`, `adx`, `ichimoku`, `aroon`,
`keltner`, `donchian`, `supertrend`, and others) return a single `pl.struct`
expression. Callers keep each indicator as one column expression and expand it
only when needed via `.unnest()`.

### 6. Explicit `null` Semantics
Belugas uses `null` consistently for warm-up rows, windows containing a null
input, and unavailable results. Polars separates `null` (missing) from
floating-point `NaN`, avoiding the implicit type coercions and `NaN`/`None`
ambiguity common in NumPy-backed DataFrames.

### 7. Lean Dependency Footprint
Depending solely on `polars==2.2.0` keeps installation fast and predictable —
no Pandas, no NumPy, and no C compiler or TA-Lib binary required.

---

## Trade-Offs & Interoperability

* **Hybrid workflows:** Users who rely on Scikit-learn, Statsmodels, GeoPandas,
  or Matplotlib can run ingestion and indicator calculation in Polars/Belugas
  and convert once at the workflow boundary via `df.to_pandas()`.
* **Sequential recursions:** Polars has native expressions for almost every
  indicator, though genuinely stateful recursions (such as `kama`, `vidya`,
  `mama`, `sar`, `sarext`, `supertrend`, `fisher`, `kvo`, and the `ht_*` cycle
  indicators) still run a Python scan inside `map_batches`. They still return
  `pl.Expr` and work lazily, just without full Rust vectorization.
* **Small ad-hoc EDA:** On tiny interactive notebooks (~10k rows or fewer),
  Pandas' speed difference is negligible and its ecosystem integration may be
  more convenient for exploratory plotting — though Belugas keeps its core
  strictly Polars-only so the library stays small, consistent, and fast at
  scale.
