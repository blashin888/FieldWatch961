# FieldWatch961

Project overview and documentation.

## Project Overview

FieldWatch961 is a personal development and preservation project based on Erupe 9.6.1. It aims to make MHF-Z suitable for sustained, ordinary play on a current PC environment, including returning to existing characters after extended breaks.

A central purpose is to observe how the game world changes over time: Hunting Festivals, the Diva Defense event, official hunting competitions, and other scheduled events. Playing, observing, and making targeted improvements to Erupe are ongoing parts of the project.

Reliable startup and shutdown are foundations for this work. They are milestones toward long-term observation and further FieldWatch961 development.

## Goals

The following are development goals, rather than a list of completed features:

- Establish stable everyday play, character saving, and repeatable login.
- Support resuming play after long periods of inactivity.
- Observe the natural progression of the operating calendar (the schedule of in-game events) during ordinary play.
- Keep the play environment separate from development and testing.
- Preserve previous experiments, failures, and the reasons behind design decisions.
- Evaluate and implement Erupe fixes when they address demonstrated needs.
- Simplify routine startup and shutdown without making manual diagnostic checks a permanent requirement.

## Technical Foundation

The current baseline is Erupe 9.6.1 from the Houmgaor/Erupe lineage, with a dedicated PostgreSQL 17 environment. The local play environment is isolated from development and test work and from a separate PostgreSQL 14 installation.

Erupe provides the underlying server emulator. FieldWatch961 builds on that upstream and inherited work; it does not claim authorship of the emulator or all features in the baseline. Project-specific work includes local listener binding, launch checks, save-metadata validation, and controlled shutdown procedures.

Validation has been performed in one local Windows environment. This is not yet a portable installation package.

## Current Status

As of 12 December 2026, one complete live validation sequence succeeded:

| Stage | Confirmed scope |
| --- | --- |
| Before play | Character and database identity checks and save-metadata collection |
| Launch and play | Client startup, owner-observed login with Lumen, entry into Mezeporta, and brief movement and inspection |
| Logout and client exit | Owner-observed logout through the game UI and a client exit code of zero |
| After play | Save-metadata collection and comparison with the earlier baseline |
| Erupe shutdown | Normal shutdown, output collection completion, controller completion, and release of the game-service listeners |
| PostgreSQL shutdown | Normal shutdown of the dedicated PostgreSQL 17 environment while the separate PostgreSQL 14 environment was maintained |

The game observations were reported by the owner. Saved execution records separately support the launch, client exit, metadata checks, and shutdown results.

The before/after checks examined save metadata and the stored hash field. They did not read back the save body or recalculate its hash. Changes to the tested character's save size and stored hash after play were permitted; the checks also protected the other-character metadata baseline.

This result establishes one successful sequence under the tested conditions. It does not establish general reliability or completion of the everyday play environment.

## Limitations and Work in Progress

The following remain unverified or unfinished:

- Save-body integrity and complete restoration of saved state.
- Recovery of the expected character state at the next startup and login.
- Long play sessions and extended periods between sessions.
- Quest progression.
- Natural transitions of the operating calendar.
- Live operation of the exception-stop path; it has only been reviewed and tested with non-live inputs.
- A finished everyday startup and shutdown workflow.
- Simple double-click startup and shutdown.

The next practical milestone is another startup and login to check the saved state. Routine launch simplification and broader play stability follow from that work.

## Development Approach

Erupe 9.6.1 remains the baseline for now. A wholesale migration to a newer Erupe release has not been decided. Relevant upstream fixes will be evaluated individually against the project's needs and existing work.

Generic Erupe fixes and FieldWatch961-specific tooling and documentation are treated separately. Changes to the play environment require a deliberate decision; experimental work is kept outside it.

The intended publication model is to retain original evidence locally and publish selected, reviewed documentation. Reusable emulator changes can be managed in the appropriate Erupe fork lineage. Raw runtime records and personal configuration are not publication artifacts.

## Project Documentation

Project documentation:

- [architecture.md](architecture.md) — component responsibilities, environment separation, and runtime lifecycle.
- [first-live-validation.md](first-live-validation.md) — the December 2026 validation sequence, evidence scope, and limitations.

No installation or operational commands are provided here.

Public-facing documentation is intended to be in English. The local Continuity Record and Historical Record remain in Japanese and serve as internal sources for reviewed public summaries.

## Project Scope and Disclaimer

FieldWatch961 is an unofficial personal preservation, observation, and development project. It is not presented as an official MHF-Z service, the official Erupe upstream, or a designated successor to Erupe.

This documentation does not include game clients, game assets, save data, credentials, or private runtime logs. Erupe's existing license and copyright notices remain applicable to its code. This README does not grant redistribution rights for separate third-party materials; any future distribution requires its own scope and license review.

The initial live success is a foundation for continued work, not a claim that the complete game experience has been preserved or validated.

## Documentation License

Copyright © 2026 void-nul.

The original FieldWatch961 documentation in README.md, architecture.md, and first-live-validation.md is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). See LICENSE.txt for the license text.

SPDX-License-Identifier: CC-BY-NC-SA-4.0

This license applies only to the original documentation identified above. It does not license Erupe or other third-party code, game clients or assets, personal save data, private execution evidence, configuration, credentials, or future software. Third-party materials remain subject to their own terms.

Future documents will identify their applicable license when published.
