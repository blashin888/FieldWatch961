# FieldWatch961 Architecture

Architecture and validation boundaries.

This document describes the local validation architecture and the scope of one successful live sequence completed on 12 December 2026. See the [project overview](README.md) for the goals and current status.

## Architecture Overview

FieldWatch961 uses an Erupe 9.6.1 baseline with a dedicated PostgreSQL 17 environment and an MHF-Z client. Local controls support deliberate launch, save-metadata checks, and shutdown. These controls are validation tools; an everyday launch workflow is still being developed.

The purpose of this foundation is sustained ordinary play, observation of the game's operating calendar (the schedule of in-game events), and further targeted development.

```text
Play environment
  MHF-Z client <---- game services ----> Erupe <----> PostgreSQL 17
                                            ^
                                            |
                                Local owner controller
                                  (process and output)

  Launch and validation controls
    - identify the intended runtime
    - check save metadata before and after play
    - authorize and verify each shutdown stage

Separate environments
  Development / testing: source, patches, synthetic tests, review copies
  PostgreSQL 14: existing installation protected from play operations
```

The diagram shows responsibilities and dependencies, not network addresses or an unattended orchestration service.

## Component Responsibilities

| Component | Responsibility |
| --- | --- |
| Erupe 9.6.1 | Provide the inherited game-server emulation and database-backed services |
| PostgreSQL 17 | Store the dedicated play environment's game state |
| MHF-Z client | Present the game and accept player interaction |
| Local owner controller | Retain the owned Erupe process handle, collect output, and record process exit and output completion |
| Launch controls | Check fixed references and the current runtime, perform bounded API and read-only SQL checks, and launch the client once |
| Save validation | Compare character and database identity and before/after save metadata |
| Shutdown controls | Reidentify the intended targets, request shutdown, and check completion |
| PostgreSQL 14 | Remain independent of the play environment and outside its shutdown target |

The controller and the validation controls have different roles. A server process being present does not, by itself, establish that the intended controller owns it.

## Environment Separation

The play environment has its own PostgreSQL cluster, database, runtime configuration, and Erupe instance. Development and testing use separate work areas and explicitly selected candidates.

This separation limits accidental changes to play data and keeps experimental patches from becoming deployed changes without review. Previous assets, failed experiments, and original evidence are retained rather than overwritten by a later success.

The existing PostgreSQL 14 installation is checked separately. The validated shutdown sequence targeted only the dedicated PostgreSQL 17 cluster. The recorded PostgreSQL 14 identity remained consistent across that sequence; this is a result at the observed time, not a guarantee of its present state.

## Runtime Lifecycle

The startup dependency is PostgreSQL readiness, followed by Erupe startup and identification, followed by before-play validation and client launch.

For the 12 December sequence, PostgreSQL 17 and Erupe had already been started during earlier preparation. They were running before the successful Before check. The sequence therefore does not establish a new server cold-start test on 12 December.

The observed order was:

1. Establish and identify the dedicated PostgreSQL and owned Erupe runtime during preparation.
2. Collect Before save metadata and verify the intended database and character.
3. Validate the fixed Before references, recheck the runtime, and begin the one-time client launch.
4. Complete the read-only database checks and bounded API Info, Login, and Health operations. A second database check binds the authenticated session to the intended database context before client startup.
5. Log in and briefly interact in Mezeporta, as reported by the owner.
6. Log out through the game UI and wait for the client to exit.
7. Collect After metadata and compare it with the Before baseline.
8. Separately authorize and verify Erupe shutdown, controller completion, and listener release.
9. Separately authorize and verify PostgreSQL 17 shutdown while checking PostgreSQL 14 protection.

API Login performs authentication and can change session state. The read-only validation queries do not make the entire play session read-only; gameplay can update the character's saved state.

The owner approved the stages separately. Client exit did not automatically trigger After validation or server shutdown. A failed or incomplete stage required review without automatic retry.

This is the validated sequence for one local trial, not a finished installation guide or everyday operating procedure.

## Save-State Validation

Before and After use read-only database transactions to inspect the selected character and database identity. The metadata includes record uniqueness, character ownership and completion state, save size, and the stored hash field.

After validation permits the tested character's save size and stored hash to change during play. It checks the total character count and a metadata fingerprint of the other character records against Before. The observed trial contained one character, so this did not exercise a populated multi-character environment.

The validation did not read back the save body or recalculate its hash. A stored hash value is metadata returned by the database, not independent proof that the save body is intact.

Client exit, metadata validation, complete state restoration, and successful login on a later startup are distinct claims. Only the first two were established in this sequence; full restoration and the next login remain unverified.

## Listener Binding and Network Boundaries

The local Step9 change separates the advertised Host setting from the address used to bind Erupe listeners. An explicit loopback binding keeps the tested API, entrance, sign, and channel services local to the machine.

The new ListenAddress setting preserves wildcard binding when omitted or empty. Loopback-only behavior therefore depends on explicit configuration; it is not a newly imposed default for every installation. Configuration validation rejects invalid address values and ambiguous duplicate settings.

Earlier Step9 records include configuration tests, a successful build, and live observations of the four intended IPv4 loopback listeners and their release after shutdown.

A subsequent read-only comparison found the v3 patch and the eight changed or added source files equivalent apart from line endings. This confirms source/patch correspondence, not a complete source-to-binary build provenance chain. Existing build records and binary identity checks provide supporting evidence, but fully reproducible build provenance has not been established.

Local testing and an applied patch do not imply that the change has been committed, published, or accepted upstream. Loopback binding is a network boundary, not a replacement for authentication or database isolation.

## Controlled Shutdown

Normal Erupe shutdown requires the successful After evidence chain and explicit owner approval. Before sending a console control event, a separate helper checks the recorded owner and child process identities, native creation times, executable identity, liveness, and exclusive console participation.

The helper permits only the target Erupe process and itself in the target console. It then creates a one-time signal-attempt marker and requests Erupe's normal shutdown with a single CTRL_BREAK event.

A marker records an attempt or reservation. It does not prove that the event was delivered or that shutdown completed. Successful completion additionally requires helper results, the owned process exit, both output streams reaching end-of-file, output-reader completion without errors, controller completion, and release of the Erupe listeners.

The normal path uses its local marker. A separately prepared exception path also reserves a shared marker in the original ownership area. The shared marker is not a universal concurrency lock. Serial owner operation and the prohibition on concurrent shutdown attempts remain required.

PostgreSQL shutdown is a separate stage. The controls reidentify the dedicated cluster using its process, data directory, PID file, cluster identifier, and listener. They check for established TCP clients and remaining Erupe listeners before requesting PostgreSQL's standard fast shutdown.

Completion checks cover the stop result, PID-file and main-process absence, listener release, cluster shutdown state, shutdown-related log evidence, and PostgreSQL 14 identity continuity. Connection checks are bounded observations, not proof that arbitrary external activity could never occur.

Normal Erupe and PostgreSQL shutdown succeeded in the observed live sequence. The exception-stop path has only non-live validation and review evidence. It rejects active or uncertain After work and incomplete launch evidence; it is not guaranteed to handle every failure state. Unknown signal or shutdown results are preserved for review without automatic resend.

## Validation Boundaries

The first complete live sequence established client launch and exit, owner-observed login and brief play, Before/After metadata checks, and normal Erupe and PostgreSQL shutdown in one local environment.

The following remain unverified or unfinished:

- Save-body integrity, complete restoration, and the saved state at the next login.
- Long sessions and resuming after an extended break.
- Quest progression and natural transitions of the operating calendar.
- Live execution of the exception-stop path.
- A finished everyday launch workflow and simple double-click startup and shutdown.

Runtime identity checks are observations at specific times. A past successful check cannot substitute for the current checks required by a later operation. Stored execution records, code-path evidence, and owner observations are distinguished where they provide different levels of support.

## Development and Publication Boundaries

Erupe supplies the upstream emulator and inherited functionality. FieldWatch961 uses the [Houmgaor/Erupe](https://github.com/Houmgaor/Erupe) 9.6.1 lineage as its current baseline; it is not presented as the official upstream or a designated successor.

Local listener changes, validation controls, and shutdown integration are distinguished from upstream and inherited work. Relevant upstream improvements can be evaluated individually without assuming a wholesale version migration.

Original runtime evidence and personal configuration remain local. Public-facing English documentation describes structure, design decisions, and bounded results. The Japanese Continuity Record and Historical Record remain internal reference sources.

This document includes no credentials, private database identifiers, process-instance identifiers, save bodies, game assets, or operational command sequences. Code distribution, deployment to the play environment, and redistribution of third-party materials require separate review and approval.

The successful local trial does not grant redistribution permission for third-party materials.
