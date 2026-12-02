# jjq vs Jackson 3 A/B benchmark (Quarkus 4)

A qdup-packaged Hyperfoil + async-profiler A/B driver that builds four
`rest-heroes` variants, runs the fixed-rate `get-all-heroes` benchmark against
each, captures a steady-phase JFR per variant, and produces `jfrconv --norm
--diff` differential flamegraphs in both directions plus a CPU-sample summary.

## Variants

| Name | Stack | Notes |
|---|---|---|
| `jackson-default` | `quarkus-rest-jackson` (Jackson 3) | Quarkus 4 defaults |
| `jackson-rfree` | Jackson 3 + `quarkus.rest.jackson.optimization.enable-reflection-free-serializers=true` | Quarkus-generated serializers |
| `jjq-scalar` | `jjq-quarkus` | Plain (no vector module) |
| `jjq-vector` | `jjq-quarkus` + `jjq-vector` | JDK 27+ (`--add-modules jdk.incubator.vector`); enable with `JJQ_AB_VECTOR=true` |

Default `JJQ_AB_VARIANTS` is `jackson-default jackson-rfree jjq-scalar`;
set `JJQ_AB_VECTOR=true` (or pass `-PJJQ_AB_VARIANTS="..."`) to include or
narrow the set.

All variants run with `MockHeroService` (`heroes.mock-db=true`: 100 in-memory
heroes, no DB in the request path), the `io.quarkus.sample.superheroes` log
category at `INFO`, and `QUARKUS_OTEL_SDK_DISABLED=true`, so profiles measure
REST + JSON rather than logging/telemetry.

## Prerequisites

1. **Branches** — the `quarkus-super-heroes` checkout on the SUT host
   (`JJQ_AB_SUPERHEROES_DIR`, default `$JJQ_AB_SUPERHEROES_DIR` env var) must
   contain:
   - `jjq-ab-jjq` — rest-heroes on `jjq-quarkus` (Quarkus 4 + jjq 0.2.5-SNAPSHOT)
   - `jjq-ab-jackson` — rest-heroes on `quarkus-rest-jackson` (Quarkus 4 baseline)

   The driver builds both via git worktrees, so the checkout just needs the
   branches fetched.
2. **jjq 0.2.5-SNAPSHOT in `~/.m2`** on the SUT host — or set `JJQ_AB_JJQ_DIR`
   to a jjq checkout and the plan runs
   `mvn install -DskipTests` on the needed modules first.
3. **JDK 21+** on the SUT host (JDK 27+ for `jjq-vector`).
4. **Heroes DB container** — Quarkus 4 still opens the datasource at startup
   even with the mock service; the standard `superheroes.yaml` heroes DB
   satisfies this.
5. **async-profiler 4.x** — downloaded automatically by `asprof-setup`
   (`ASPROF_VERSION` default `4.6`).

## Usage

From the repo root:

```bash
# all default variants, local
./run.sh jvm jjq-ab

# include jjq-vector (JDK 27+)
JJQ_AB_VECTOR=true ./run.sh jvm jjq-ab

# subset + remote
./run.sh jvm jjq-ab hyperfoil remote -PJJQ_AB_VARIANTS="jackson-default jjq-scalar"

# reuse previously built app images
JJQ_AB_SKIP_BUILD=true ./run.sh jvm jjq-ab

# lower fixed rate on smaller machines (must be sustainable by ALL variants)
JJQ_AB_FIXED_TPS=10000 ./run.sh jvm jjq-ab
```

## Output

Everything lands in `/tmp/jjq-ab` on the SUT host (override with
`JJQ_AB_OUT_DIR`) and is queued for download:

| File | Content |
|---|---|
| `hf-<variant>.html` | Hyperfoil run report (latency percentiles, blocked time) |
| `<variant>.jfr` / `.collapsed` | 1 ms CPU JFR + collapsed stacks from the steady phase |
| `diff-jackson-to-jjq[-vector].html` | Differential flamegraph, `jackson -> jjq` |
| `diff-jjq[-vector]-to-jackson.html` | Differential flamegraph, `jjq -> jackson` (reverse) |
| `diff-jackson-rfree-to-jjq-vector.html` | Jackson 3 (reflection-free) vs `jjq + jjq-vector` |

## Reading the `--diff` flamegraphs

`jfrconv --diff BEFORE.jfr AFTER.jfr` draws **only the AFTER stack tree**,
colored by `AFTER − BEFORE` per frame:

- **Blue** — less CPU in `AFTER` (CPU saved)
- **Red** — more CPU in `AFTER`
- **Yellow** — stack path that exists only in `AFTER` (no matching frame in `BEFORE`)
- **Gray** — identical CPU

So `diff-jackson-to-jjq.html` (blue = saved) shows jjq's tree with Jackson's
overhead subtracted, while `diff-jjq-to-jackson.html` (red/yellow = Jackson
overhead) shows Jackson's tree — open both to see each stack's own frames.
All diffs are generated with `--norm` so lambda/hidden-class names match
across the two JVM runs.

## Choosing a safe fixed rate

`JJQ_AB_FIXED_TPS` must be sustainable by **every** variant with `0` errors
and `0` timeouts — otherwise the profiles compare different request counts.
Check each `hf-<variant>.html` after a run and lower the rate if any variant
reports errors, timeouts, or a big `BLOCKED` column. On a 2-CPU-pinned
container, 30,000 req/s worked for all four variants of `GET /api/heroes`
(100 heroes, ~16 KB responses).
