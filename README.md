# BenchForge

**A database benchmark lab for repeatable experiments.** Change the database, driver, load profile, or resource budget, then compare throughput, tail latency, failures and resource use with the experiment settings in view.

![BenchForge configures a SQLite experiment and explores its measured results](docs/media/demo.gif)

*Desktop screens from a SQLite smoke experiment. Its numbers describe one local run.*

## Run your first experiment

Install the .NET 10 SDK. On Windows, open `start.cmd`. On macOS or Linux, run `bash start.sh`. In the desktop wizard, keep **SQLite** and the quick-check profile selected, proceed to validation, and start the experiment. SQLite runs without Docker.

The same starting point is available from the terminal.

```bash
dotnet run --project src/BenchForge.Cli -c Release -- --smoke
dotnet build BenchForge.slnx -c Release
dotnet test tests/BenchForge.Tests/BenchForge.Tests.csproj -c Release
```

For a local server database, install Docker with Linux containers. The desktop app can start Docker Desktop and wait for the engine. Other environments include clean Linux VMs through Multipass and remote execution on Linux over SSH.

## What makes an experiment reproducible

- **Measure one variable at a time.** Standard scenarios cover 14 database targets and six worker languages. Compare workers against one target or compare targets using one worker.
- **Make the load explicit.** Run constant concurrency, ramp, spike, endurance, scheduled rate, or a custom curve. Save experiment settings as JSON and replay them through the CLI.
- **Keep measurement boundaries visible.** The reporter distinguishes load-generator CPU and memory from container resource samples. Scheduled-rate reports also track skipped work and latency from the intended start.
- **Capture experimental conditions.** The report records runtimes, drivers, database versions, settings and resource limits alongside results. Resource series run separate environments for CPU and RAM combinations where supported.
- **Benchmark your own workload.** Model tables, data generation, SQL, transactions, and checks. Share the workload as a `.bfworkload` package.

```mermaid
flowchart LR
    A["Avalonia desktop / CLI"] --> B["Coordinator"]
    B --> C["Worker process"]
    C --> D["Database + driver"]
    B --> E["Report and experiment metadata"]
    D --> E
```

SQLite and DuckDB can run embedded. Network SQL, document, cache, analytical and search workloads have different execution and durability characteristics. Compare results within the conditions recorded in each report. Short runs and a single repeat offer a starting observation for further investigation.

## Explore the engineering

| Topic | Where to start |
| --- | --- |
| Solution and protocol | [Project structure](docs/structure.md) · [Worker protocol](docs/protocol-v1.md) · [Worker setup](workers/README.md) |
| Experiment design | [Load profiles](docs/load-profiles.md) · [Custom SQL workloads](docs/custom-workloads.md) · [Resource series config](configs/resource-series.json) |
| Deployment options | [Clean VMs](docs/virtual-machines.md) · [Remote Linux server](docs/remote-server.md) |
| Result interpretation | [Reading results](docs/reading-results.md) · [Validation record](VALIDATION.md) |
| Full reference in Russian | [Original technical guide](docs/reference-ru.md) |

[License](LICENSE)
