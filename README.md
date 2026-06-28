# TS-Spear

**Thinking System anti-cheat intelligence engine for Paper Minecraft.**

TS-Spear reframes anti-cheat from boolean flags into a **state-driven confidence system**. Every action produces evidence; evidence propagates through typed graphs; tension resolves into explainable confidence; staff receive recommendations — never silent autobans by default.

Part of the [BoggersTheFish Thinking System (TS)](https://www.boggersthefish.com/ts-os) ecosystem. Architectural discipline from [BadgersMC/spear-plugin](https://github.com/BadgersMC/spear-plugin) (SPEAR methodology).

## Status

**Phase 5 — ML-Ready** · Paper 1.21+ · Java 21

| Phase | Scope | Status |
|-------|-------|--------|
| 0–1 | Foundation, MVP checks, SQLite, decay, replay | ✅ |
| 2 | Combat checks, GUI suite, JSON export | ✅ |
| 3 | Freeze, JDBC backends, i18n, check management | ✅ |
| 4 | Object pooling, packet checks, JMH benchmarks | ✅ |
| 5 | ML export, annotations, inference SPI | ✅ |
| 6 | Federation, dashboard, marketplace | Planned |

See [Implementation Phases](docs/PHASES.md) for full delivery detail.

## Quick Start

```bash
./gradlew build
# Plugin JAR: plugin/build/libs/TSSpear-0.1.0-SNAPSHOT.jar
```

Copy the JAR to `plugins/`, restart Paper, run `/ts inspect <player>`.

Full guide: [Installation](docs/INSTALLATION.md)

## Documentation

| Document | Description |
|----------|-------------|
| [**Documentation Index**](docs/README.md) | Complete doc map |
| [Installation](docs/INSTALLATION.md) | Deploy on Paper |
| [Configuration](docs/CONFIGURATION.md) | All config keys |
| [Commands](docs/COMMANDS.md) | Staff `/ts` reference |
| [Storage](docs/STORAGE.md) | SQLite, MySQL, PostgreSQL |
| [Development](docs/DEVELOPMENT.md) | Build, modules, testing |
| [ML Hooks](docs/ML-HOOKS.md) | Export format, inference SPI |
| [Architecture Design](docs/architecture/TS-SPEAR-ARCHITECTURE.md) | Full system design (1,300+ lines) |
| [Core Interfaces](docs/architecture/CORE-INTERFACES.md) | Port contracts |
| [GUI Wireframes](docs/wireframes/GUI-WIREFRAMES.md) | Staff interfaces |

## Module Layout

```
api/  core/  storage-sqlite/  storage-jdbc/
checks/movement/  checks/combat/  checks/networking/
benchmarks/  plugin/
```

## Staff Commands (Summary)

| Command | Description |
|---------|-------------|
| `/ts inspect [player]` | Confidence inspector GUI |
| `/ts export [jsonl] [player]` | ML-ready evidence export |
| `/ts annotate <player> <verdict> [notes]` | Training label |
| `/ts infer [player]` | Run inference provider |
| `/ts freeze [player]` | Continuous replay capture |
| `/ts debug profile` | Performance metrics |

Full reference: [Commands](docs/COMMANDS.md)

## Key Principles

- **Nothing is boolean** — confidence is multi-dimensional and continuous
- **Checks emit evidence, not punishments** — staff own enforcement
- **Everything is explainable** — scores decompose into evidence
- **Everything produces receipts** — immutable confidence audit trail
- **Everything is replayable** — tick-by-tick suspicious sequences
- **AI-ready by contract** — stable ML export without architectural churn

## License

[MIT](LICENSE)