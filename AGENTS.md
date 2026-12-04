# ExAutoresearch

Autonomous ML experiments using Phoenix/LiveView, Nx/Axon/EXLA and AshSqlite.
Campaigns are research sessions; trials store individual experiments and their
results. LLM backends are interchangeable. Use the existing Req client for HTTP.

## Persistence

- Ash resources are in `lib/ex_autoresearch/research/`, under the
  `ExAutoresearch.Research` domain. Keep `primary? true` on the main create action.
- After resource attributes, actions, relationships or identities change, run
  `mix ash.codegen <description> --yes`, review the generated migrations and
  resource snapshots, then run `mix ash_sqlite.migrate` before restarting.
  Do not hand-write Ecto migrations for Ash-managed tables.
  The SQLite generator does not declare `--yes`; do not rely on that flag to
  suppress migration questions or authorize destructive changes.
- For an intentionally managed live-node migration, the existing alternative
  is `Ecto.Migrator.run(ExAutoresearch.Repo, :up, all: true)` through RPC.
  Pending codegen/migration errors are not a reason to recreate the database.
- Preserve campaigns, trial source/configuration, loss histories, GPU metadata
  and checkpoints. `mix ecto.reset` drops the database; never use it as routine
  experiment cleanup.

## Experiment isolation

- Research prompts live in [priv/prompts](priv/prompts/), particularly
  [constraints.md](priv/prompts/constraints.md) and
  [strategy.md](priv/prompts/strategy.md). These describe generated experiments,
  not permission for a maintenance agent to start an endless research loop.
- Each candidate is a self-contained `ExAutoresearch.Experiments.V_<version_id>`
  module with `config/0`, `build/0` and `optimizer/0`; `loss_fn/2` is optional.
  The model accepts `"input_ids"` shaped `{batch, seq_len}` and returns
  `{batch, seq_len, vocab_size}`. Preserve this contract and version isolation.
- Experiment generation returns source text for the loader, not tool-driven
  edits to repository files. Keep experimental variants separate from the
  runner, orchestration and data/evaluation infrastructure.
- Make one meaningful change per comparison, respect step/time budgets, and
  retain the evidence for improvements, regressions and crashes. Do not change
  the evaluation setup merely to make a candidate appear better.
- The current prompt contract uses synthetic next-token data; do not describe
  those results as validation on a real corpus.
- The [loader](lib/ex_autoresearch/experiments/loader.ex) compiles source in the
  running BEAM. Namespace/callback checks are not a security sandbox. Treat
  generated code and RPC as code execution, and keep credentials/private data
  out of prompts and persisted experiment source.
- Never use `String.to_atom/1` on untrusted input.

## GPU and lifecycle commands

Use the [justfile](justfile) and [node helper](scripts/dev_node.sh) from the
repository root. [mix.exs](mix.exs) controls build dependencies and XLA selection;
[multi-GPU notes](docs/multi-gpu-setup.md) explain the native-library separation.

- `just start` starts the app in the background and writes `run.log`;
  `just start-fg` stays in the foreground. `just open` may start the app.
  Do not launch research or consume GPU/LLM capacity merely to inspect docs.
- `just status` checks local nodes; `just rpc '<expression>'` and
  `scripts/dev_node.sh eval_file <script.exs>` evaluate on the main node.
  The helper's `start` command starts a standalone node, not the Phoenix server.
- `just stop` halts the local `<directory>_cuda` worker and then the main
  `<directory>` node. It is not a checkpoint-preserving graceful shutdown;
  coordinate stopping active trials rather than treating it as harmless cleanup.
- The main HTTP port comes from `PORT` or `phx-port`; do not copy the README's
  illustrative port number. The development cookie is `devcookie`; keep
  distributed Erlang/RPC access restricted to trusted development hosts.
- `just compile` builds the default ROCm variant; `just compile-cuda` uses
  `XLA_TARGET=cuda GPU_TARGET=cuda MIX_BUILD_PATH=_build/cuda`.
  The manifest normalizes `cuda` to `cuda12` and otherwise defaults to ROCm.
- ROCm and CUDA require separate BEAM processes/build variants. Preserve the
  justfile's XLA snapshots: the variants otherwise share symlinked native
  libraries through `deps/exla/cache/` and can clobber each other.
- `XLA_TARGET` selects the native build; `GPU_TARGET` selects runtime use.
  CUDA workers use `WORKER_ONLY=1` and their separate build/runtime libraries.
  Do not casually rebuild XLA or replace working GPU libraries.

## Change checks

- `mix setup` installs dependencies/assets and creates, migrates and seeds the
  database. The manifest has native compiler/GPU prerequisites; it is not a
  lightweight verification command.
- For code changes, use targeted `mix test` checks and `mix precommit` as
  appropriate. The latter runs in the test environment and performs
  warnings-as-errors compilation, unused-dependency unlocking, formatting and
  tests. The test alias also runs Ash setup/seeds.
- Documentation-only edits need static link/command and diff checks, not GPU
  builds, migrations, training, paid LLM calls or running services.

## Beads (`br`) tracker commits

- Whenever you mutate `br` state (`create`, `update`, `close`, `dep`), run
  `br sync --flush-only` and commit `.beads/issues.jsonl` with your task commit
  (or in an immediate follow-up tracker commit if `br close` runs after the
  code commit to reference its hash).
- Stage explicit files rather than `git add -A` when unrelated work exists, and
  do not leave `.beads/issues.jsonl` uncommitted at handoff or end of turn.
