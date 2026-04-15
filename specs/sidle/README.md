# sidle specs

Normative specifications for [sidle](https://github.com/Unguibus/sidle) — the Claude Code session management CLI.

---

## Index

- **[cli.md](./cli.md)** — command-line interface: session resolution, storage discovery, all commands, exit codes, flags, liveness check algorithm

---

## Relationship to design

The design doc ([`designs/sidle/DESIGN.md`](../../designs/sidle/DESIGN.md)) covers *why* sidle exists and *what* it does at an architectural level — purpose, session model, key decisions and their rationale.

This directory holds the normative contract: *exactly what an implementation must do*, expressed as MUST/SHOULD/MAY statements that tests can verify against.
