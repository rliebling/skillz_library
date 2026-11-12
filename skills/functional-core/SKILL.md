---
name: functional-core
description: This skill should be used when writing, reviewing, or refactoring Elixir code — especially when the user asks to "add a feature", "refactor this module", "clean this up", "where should this go?", "add a context", "review this code", or mentions boundaries, contexts, GenServers, Ecto schemas, side effects, testability, or splitting responsibilities. Enforces functional core / imperative shell as articulated in *Designing Elixir Systems with OTP* (Wilson & Tate).
---

# Functional Core, Imperative Shell

Design method for Elixir systems. Push logic inward to pure functions; push side effects outward to a thin boundary. Processes only where runtime demands them.

## The Iron Law

```
PURE CORE. IMPURE EDGE. PROCESSES LAST.
```

Every module belongs to exactly one layer. Mixing layers is the primary design smell this skill exists to prevent.

## The Four Layers

| Layer     | Job                                     | Contains                          | Never contains                   |
|-----------|-----------------------------------------|-----------------------------------|----------------------------------|
| Core      | Transform data                          | Structs, pure functions, guards   | `Repo`, `IO`, `GenServer`, time  |
| Boundary  | Public API, validate, orchestrate       | `with`, error translation, delegation | Business rules, state         |
| Lifecycle | Hold runtime state, receive messages    | `GenServer`, `Task`, `Agent`      | Business rules (delegate to core)|
| Workers   | Declare restart policy                  | `Supervisor`, child specs         | Anything else                    |

## Module Layout Per Context

For a context `Jobs`:

```
lib/my_app/jobs.ex         # Boundary (public API)
lib/my_app/jobs/job.ex     # Core (data + pure functions)
lib/my_app/jobs/server.ex  # Lifecycle (only if runtime state needed)
lib/my_app/jobs/supervisor.ex  # Workers (only if server exists)
```

**Phoenix contexts *are* the boundary layer.** The context module is the only entry point other contexts may call.

## The Placement Test

Ask in order. First YES wins:

1. Holds state between calls, or receives messages? → **Lifecycle**
2. Talks to callers, validates input, translates errors, orchestrates? → **Boundary**
3. Takes data, returns data, no I/O, no clock, no randomness? → **Core**
4. Decides restart policy? → **Workers**

If a function does two of these, split it.

## Canonical Shape

```elixir
# job.ex — Core. Pure. Property-testable without starting anything.
defmodule MyApp.Jobs.Job do
  defstruct [:id, :tasks]

  def new(attrs), do: {:ok, struct(__MODULE__, attrs)}
  def add_task(%__MODULE__{} = job, task), do: %{job | tasks: [task | job.tasks]}
end

# jobs.ex — Boundary. Thin. Translates.
defmodule MyApp.Jobs do
  alias MyApp.Jobs.{Job, Server}

  def add_task(job_id, attrs) do
    with {:ok, task} <- Task.new(attrs) do          # core
      GenServer.call(Server, {:add, job_id, task})  # lifecycle
    end
  end
end

# server.ex — Lifecycle. One-liners delegating to core.
defmodule MyApp.Jobs.Server do
  use GenServer
  alias MyApp.Jobs.Job

  def handle_call({:add, id, task}, _from, state) do
    {:reply, :ok, Map.update!(state, id, &Job.add_task(&1, task))}
  end
end
```

Notice: `Job.add_task/2` and `Server.handle_call/3` are different functions. Core takes/returns data. Server manages state. **This separation is the point.**

## Where the Database Lives

Ecto splits cleanly along the layer boundary. **Building** database work is pure; **executing** it is a side effect.

| Ecto thing                                    | Layer     | Why                                             |
|-----------------------------------------------|-----------|-------------------------------------------------|
| `schema` block, `defstruct`                   | Core      | Data shape — no I/O                             |
| `changeset/2`, validations, `cast`, `put_change` | Core   | Pure `%Changeset{}` transformation              |
| `Ecto.Query` (`from`, `where`, composable fns)| Core      | Builds a query struct; touches no database      |
| `Repo.insert/update/delete/all/one/transaction` | Boundary | The actual side effect                        |
| `Ecto.Multi` construction                     | Core      | Data structure describing work                  |
| `Repo.transaction(multi)`                     | Boundary  | Executes it                                     |

**Rule of thumb:** if the word `Repo` appears, you are in the boundary. Schemas, changesets, and query builders never call `Repo` themselves.

```elixir
# job.ex — Core. Schema + changeset + composable query. No Repo.
defmodule MyApp.Jobs.Job do
  use Ecto.Schema
  import Ecto.Changeset
  import Ecto.Query

  schema "jobs" do
    field :title, :string
    field :status, :string
    timestamps()
  end

  def changeset(job, attrs) do
    job |> cast(attrs, [:title, :status]) |> validate_required([:title])
  end

  def active(query \\ __MODULE__), do: from(j in query, where: j.status == "active")
  def for_user(query, user_id), do: from(j in query, where: j.user_id == ^user_id)
end

# jobs.ex — Boundary. This is the only place Repo appears.
defmodule MyApp.Jobs do
  alias MyApp.{Repo, Jobs.Job}

  def create(attrs), do: %Job{} |> Job.changeset(attrs) |> Repo.insert()

  def list_active_for(user_id) do
    Job.active() |> Job.for_user(user_id) |> Repo.all()
  end
end
```

The core defines *what* the query is; the boundary decides *when to run it*. Query composition stays testable without a database — you can assert against the `%Ecto.Query{}` struct or run it against a sandboxed repo from the boundary tests.

## Error Handling: Expected vs Unexpected

| Kind                            | Where handled  | How                              |
|---------------------------------|----------------|----------------------------------|
| Bad user input, missing record  | Boundary       | `{:ok, _} \| {:error, reason}`   |
| Programmer bug, corrupted state | Nowhere — crash| Supervisor restarts to known-good|

"Let it crash" means *don't defend against bugs in your own code* — not "don't handle errors". The boundary decides which is which.

## When Reviewing / Refactoring

Scan for these red flags:

- `Repo.` call inside a struct's own module → move to boundary
- `GenServer.call` inside a schema/data module → move to boundary
- `handle_call` that isn't ~2 lines → extract logic to core module
- Context module that constructs structs by hand or applies business rules → push into core
- Module with both `defstruct` and `use GenServer` → split into `foo.ex` + `foo/server.ex`
- New `GenServer` without a runtime justification (state / concurrency / isolation) → delete it, use functions
- Test that must `start_supervised!` to test a transformation → the logic belongs in core

## When Writing New Code

Build inside-out:

1. **Data** — define the struct(s). What flows through the system?
2. **Functions** — pure transformations on that data. No processes.
3. **Tests** — unit + property tests against the core. Fast, no setup.
4. **Boundary** — public API. Validate at the edge; call into core.
5. **Lifecycle** — introduce a GenServer *only if* step 4 revealed a genuine need for runtime state, concurrency, or isolation.
6. **Supervision** — wire lifecycle processes into a tree with a deliberate strategy.

Do not skip ahead. Most features stop at step 4.

## Red Flags — STOP and Reconsider

- Reaching for `GenServer` before writing any pure functions
- `Repo` calls inside a data/schema module
- Business logic inside `handle_call`/`handle_cast`
- Context module that is a pass-through with no validation or orchestration
- Core function that reads the clock, generates a UUID, or calls `Repo`
- Test suite requires processes to test pure transformations
- "I'll put it here for now" — layers erode by accretion

**Any of these? Re-read The Iron Law and run The Placement Test.**

## Related

- [[elixir-thinking]] — the paradigm shifts this skill builds on
- [[otp-thinking]] — when lifecycle *is* justified, how to shape it
- [[ecto-thinking]] — where schemas + changesets sit (core), where `Repo` sits (boundary)
- [[phoenix-thinking]] — contexts as boundaries
