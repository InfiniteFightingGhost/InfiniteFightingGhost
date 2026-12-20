<p align="center">
  <img src="./banner-backend.svg" alt="C#/.NET backend development" width="850">
</p>

<p align="center">
  <a href="https://github.com/InfiniteFightingGhost"><img src="https://img.shields.io/badge/GitHub-InfiniteFightingGhost-0d1420?style=flat-square&logo=github&logoColor=6ce3c8" alt="GitHub"></a>
  &nbsp;
  <a href="https://www.nuget.org/packages/Raptor.VM"><img src="https://img.shields.io/badge/NuGet-Raptor.VM-0d1420?style=flat-square&logo=nuget&logoColor=6ce3c8" alt="NuGet"></a>
</p>

# Andrean Bashkehayov — C# / .NET backend developer

I am finishing 12th grade in Kazanlak, Bulgaria, and I am looking for paid
backend work I can do remotely. I start a degree in Sofia in 2027. Until then I
can give 20–30 hours a week alongside school; from summer 2027, full time.

I have no commercial experience yet, so every claim below is something you can
check by reading or running the code.

## Raptor — register-based VM and scripting language

[Raptor](https://github.com/InfiniteFightingGhost/Raptor) is a public,
MIT-licensed virtual machine and scripting pipeline written from scratch in
unsafe C#. 136 commits over six months: compiler, assembler, bytecode verifier,
FFI host binding, CLI, tests, benchmarks, CI.

- Register-based VM with 256 registers pinned via `GCHandle`, raw pointers, a
  custom heap, and RISC-V-style sliding register windows.
- RaptorScript compiler: lexer, parser, AST, code generation, source maps.
- Bytecode verifier, disassembler, hot reload, debug and profile run modes.
- 159 xUnit test methods, cross-platform CI, NativeAOT smoke test, NuGet preview.

What it does not prove: the benchmark numbers come from my hardware and are
sensitive to allocation layout, so I do not present them as independent
results. The sliding-window call model has a known recursion-depth limit. This
is an R&D preview, not production-proven software.

[Source](https://github.com/InfiniteFightingGhost/Raptor) ·
[NuGet](https://www.nuget.org/packages/Raptor.VM) ·
[Architecture docs](https://github.com/InfiniteFightingGhost/Raptor/blob/main/docs/architecture.md)

## WorkoutTracker — multi-user strength-training API (private)

I designed the database schema and data models and wrote most of the service
layer.

- EF Core + SQL Server: 17-entity schema, 29 migrations, check constraints,
  filtered indexes, paging with `AsNoTracking` / `AsSplitQuery`.
- Workout, template, exercise, personal-record and measurement workflows,
  including e1RM, INOL and PR upsert logic.

Controllers, DTOs, Identity wiring, the React frontend, the Python analytics
service, the later analytics integration, and the test suite were built with AI
agents under my direction. I can read and explain all of it.

The repository is private. I can re-read the code and walk you through the
domain model and request flow, or send a small scoped sample.

## SK Hercules — campaign site for a real club

Pro bono delivery for the SK Hercules weightlifting club in Bulgaria: a real
stakeholder and a real deadline. The closest thing I have to client work.

## How I work

- **Small scope first.** A bug fix or one API slice is easier to verify than a
  vague "build my backend".
- **Written acceptance criteria** before starting: what is included, what is
  not, and what counts as done.
- **Honest labels.** Personal projects are called personal projects. Work built
  with AI agents is labelled as such.

## Technical focus

| Area | What I actually use |
| :--- | :--- |
| **Backend (hand-built)** | C#, ASP.NET Core, EF Core, SQL Server, DTOs, xUnit, Git, GitHub Actions |
| **Design** | Database schemas with read/write and peak-load in mind: indexes, constraints, paging |
| **Systems (hand-built)** | Unsafe C#, pointers, `GCHandle`, `stackalloc`, bytecode VMs, compilers and assemblers, bytecode verification, FFI, BenchmarkDotNet, NativeAOT |
| **Learning** | C: pointers, memory layout, manual allocation |
| **Touched, not owned** | Docker, PostgreSQL, OpenTelemetry, React/TypeScript, Python/FastAPI — only through AI-assisted projects. I do not claim these as skills and do not sell myself as a frontend or ML developer |

## Other work, built with AI agents under my direction

Delivery and orchestration examples, not claims of hand-coded depth in those
stacks:

- **ArchGraphCraft** — ASP.NET Core + Roslyn + Semantic Kernel + graph database.
- **ApiWarden** — OpenAPI-driven API testing runner with PostgreSQL and OpenTelemetry.
- **Noctis** — FastAPI sleep-analytics backend.
- **Unturned Planner** — React/Three.js base planner.
- **WorkoutTracker analytics engine** — FastAPI athlete-performance prediction
  and MPC service for weightlifting and hypertrophy.

## What I am looking for

- A junior or part-time backend role I can do remotely from Bulgaria: 20–30
  hours a week now, full time from summer 2027.
- Or one well-defined piece of contract work: a bug fix, an API slice, a
  performance audit. €25/hour, minimum €150, quoted only after the scope and
  acceptance criteria are clear.
- If you want to test me before hiring me, give me a paid trial task or a bug
  from your backlog. I would rather be judged on that than on a CV.

## Contact

**andreanbashkehayov@gmail.com**

GitHub: [**github.com/InfiniteFightingGhost**](https://github.com/InfiniteFightingGhost).
Tell me what is broken or what you need built, and I will tell you whether I
can do it, how long it will take, and what it costs.
