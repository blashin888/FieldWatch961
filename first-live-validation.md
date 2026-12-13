# First Live Validation

First live validation report.

## Purpose and Scope

On 12 December 2026, FieldWatch961 completed one live validation sequence covering a brief MHF-Z play session, before/after save-metadata checks, and normal shutdown of Erupe and the dedicated PostgreSQL environment.

The purpose was to establish a usable foundation for ordinary play and longer-term observation of the game's operating calendar (the schedule of in-game events). It was not a test of every game feature or a certification of general reliability.

The overall review result was PASS_FIRST_LIVE_SEQUENCE. This means that the recorded stages formed a consistent successful sequence under the tested conditions. It does not imply that every stage produced a JSON result with that name.

See the [project overview](README.md) and [architecture](architecture.md) for the broader goals and component responsibilities.

## Validation Environment

The trial used an Erupe 9.6.1 baseline, an MHF-Z client, and a dedicated PostgreSQL 17 play environment on one local Windows system. Local launch, validation, ownership, and shutdown controls supported the trial. Development and test work were kept separate from the play environment.

An existing PostgreSQL 14 installation was protected as a separate environment. It was not a shutdown target.

PostgreSQL 17 and Erupe had already been started during earlier preparation. They were running before the successful Before check. The 12 December sequence therefore did not demonstrate a new server cold start on that date.

## Validation Sequence

The owner approved the live operations in separate stages. Client exit did not automatically authorize metadata collection or server shutdown.

| Stage | Review result | Meaning |
| --- | --- | --- |
| Before | PASS_METADATA_ONLY | The intended database and character were checked and baseline save metadata was collected |
| Launch / CLI Exit | PASS_LIVE_LAUNCH_AND_CLI_EXIT | Runtime and launch checks completed, the client started, and the client later exited with code zero |
| After | PASS_LIVE_AFTER_METADATA | Post-play save metadata was collected and checked against the baseline and intended identities |
| Erupe Stop | PASS_LIVE_ERUPE_NORMAL_STOP | The owned Erupe process shut down normally and the required output, controller, and listener checks completed |
| PostgreSQL 17 Stop | PASS_LIVE_PG17_NORMAL_STOP | The dedicated cluster stopped normally and PostgreSQL 14 protection checks completed |
| Overall | PASS_FIRST_LIVE_SEQUENCE | The stage results and evidence references were consistent with the completed trial |

The saved Before and After results use PASS_METADATA_ONLY. The normal shutdown result files use PASS. The longer names above distinguish the review conclusions from those individual stored values.

The actual order was:

1. Collect Before metadata from the already-running, identified environment.
2. Verify the fixed Before references and current runtime, then begin the one-time launch.
3. Complete the initial read-only SQL check, API Info and Login, API Health, and the final read-only session/database check.
4. Start the client, log in, and perform brief game interaction.
5. Log out through the game UI and wait for normal client exit.
6. Collect and validate After metadata.
7. Separately authorize and verify Erupe shutdown.
8. Separately authorize and verify PostgreSQL 17 shutdown.

API Login is an authentication operation that can change session state. Read-only validation queries do not make gameplay or the entire session read-only.

## Observed Results

### Owner observations

The owner reported logging in with Lumen, entering Mezeporta, briefly moving and inspecting game information, and logging out through the normal game UI.

These observations establish what the owner saw and did. They are not described as independent automated verification of game rendering, gameplay, or saved-state restoration.

### Saved execution evidence

The execution records showed a single launch attempt, successful initial and final SQL process results, successful API responses, client-start evidence, and a client exit code of zero. No launch STOP or mutex-cleanup failure record was found in the reviewed sequence.

API response bodies and SQL result rows were not retained. HTTP success and process exit codes alone would not prove that the content checks passed. The subsequent client-start evidence and the fixed execution path additionally support passage through those checks.

After metadata validation and the two normal shutdown stages produced their required result records. References, file hashes, and timestamps were checked for consistency. Returning to a command prompt or printing a success message was not used as the sole basis for a successful review.

## Save-State Evidence and Limits

Before and After checked database identity, the selected character's identity and record uniqueness, completion/deletion state, save size, and the stored hash field.

The tested character's save size and stored hash changed after play. Their equality with Before was not required. The validation also compared the total character count and a metadata fingerprint of the other character records.

The trial contained one character. The other-character protection conditions held for that baseline, but this did not demonstrate protection in a populated multi-character environment.

The save body was not read back, and its hash was not recalculated. A stored hash field is not an independent integrity check of the body. Complete restoration and the expected state at the next startup and login remain unverified.

## Shutdown Evidence and Limits

Normal shutdown required the successful After evidence chain and separate owner approval.

For Erupe, the helper checked the recorded owner and child process identities, native creation times, executable identity, liveness, and exclusive console participation before issuing one CTRL_BREAK event. The signal-attempt marker was treated as an attempt record, not as proof of successful delivery.

Completion was supported by the helper result, process exit code zero, end-of-file and output-drain completion, absence of output-reader errors, controller completion, and release of the Erupe listeners.

PostgreSQL 17 shutdown was approved separately after Erupe completion. The controls reidentified the cluster, checked for established TCP clients and remaining Erupe listeners, requested standard fast shutdown, and checked the result, process and PID-file absence, listener release, shutdown state, and shutdown-related log evidence. The separate PostgreSQL 14 identity remained consistent.

These were bounded checks at the recorded times. They do not prove that arbitrary external activity could never occur or that the same state persists now.

The exception-stop path was prepared and tested with non-live inputs. It was not executed in this live sequence. Normal-shutdown success is not evidence of live exception-stop success.

## Earlier Stops, Revisions, and Lessons

The following issues belong to earlier preparation, diagnosis, or non-live review. They are not failures that occurred during the successful 12 December live sequence.

### Recorded issues and responses

| Earlier stage | Recorded issue | Response and remaining scope |
| --- | --- | --- |
| Environment restructuring, November 2026 | Historical records describe growing management complexity and a reconsideration of the environment | Preserve earlier assets, separate Play from Test, and establish a dedicated PostgreSQL 17 environment alongside PostgreSQL 14. This was a design direction, not a claim that all operating procedures were finished |
| Launch attempt, 9 December | The earlier launch stopped during final proof before client startup; the second SQL check's outcome was not established | Keep that STOP and its evidence separate. The later successful final proof does not establish every detail of the earlier failure |
| Before check, 10 December | The database client returned exit code two; raw error text was suppressed, and metadata parsing was not reached | Preserve the failed attempt and prepare a new independently recorded recovery attempt. Later metadata success did not determine whether the earlier cause was an incorrect password, connectivity, or another connection failure |
| Runtime identity diagnosis, 10 December | A diagnostic record showed matching process and image identifiers but unequal creation-time values derived through different APIs | Prepare and validate strict native-to-native comparison rather than introduce a time tolerance or remove the creation-time check. The internal provider conversion rule remained unconfirmed |
| Native type diagnosis, 11 December | An inner existing-type collision was captured in a later identity diagnostic | Use an explicitly prepared, run-specific fixed type in a separately approved candidate. Do not silently reuse an unknown loaded type. This diagnosis was not retroactively assigned to every earlier identity failure |
| Recovery generation, 10-11 December | A line-ending-dependent replacement stopped; a later final-report step stopped on a variable-boundary error | Repair the generation anchor and then the report-only expression in isolated work. Preserve prior STOP records and successful checks instead of treating report generation as live database success |
| Exception-stop preparation, 12 December | A late conflict guard rejected its own newly created authorization records; earlier isolated tests had missed that order | Validate the authorization transaction and test the actual record-generation order with a safe helper stub. Preserve the initial test-harness scope failure as well. The repaired candidate remained non-live only |

The successful identity check on 11 December established an observation-time runtime identity result. It did not authorize or prove the later Before, Launch, After, or shutdown stages. The recovery work fixed references to the original evidence instead of overwriting an older STOP with a copied PASS.

### Interpretation and lasting lessons

The points below are present-day interpretations of those records, not additional measurements or claims that every lesson was explicitly stated at the time:

- A running process or matching identifier alone is insufficient evidence of the intended ownership relationship.
- Compare identity values using compatible representations and preserve strict rejection of genuine differences.
- Separate evidence trust failures from temporary inability to obtain a current value.
- Test record creation and authorization in their real order; isolated passing predicates can miss an integration defect.
- Keep machine-specific evidence local while describing reusable behavior and dependencies separately.
- Preserve unknown causes as unknown. A later success does not repair the historical record.
- Use validation to return to the play objective rather than make the validation machinery an end in itself.

Some uncertainties remain: the exact cause of the earlier Before connection failure, the full details of the earlier final-proof failure, and live behavior of the exception-stop path. The local listener patch/source match also does not constitute complete source-to-binary build provenance.

## What the Result Does Not Prove

This one successful sequence does not establish:

- Save-body integrity, complete recovery, or the expected character state at the next login.
- Long-session stability or resuming successfully after a long break.
- Quest progression or natural operating-calendar transitions.
- Live operation of the exception-stop path.
- A complete everyday startup/shutdown workflow or double-click operation.
- Portability to another PC or general reliability across environments.

The trial is a foundation for further play and development, not completion of FieldWatch961 or validation of the entire game.

## Next Validation Milestones

The next proposed milestone is another startup and login to examine the saved state. Further candidates include continued ordinary play, quest progression, observation of natural calendar transitions, and simplification of everyday startup and shutdown.

Experimental launch controls and the future routine play workflow should remain distinct. Preserving the baseline and evidence supports targeted changes as these milestones are considered.

These are planning candidates. This document grants no approval to execute them.

## Evidence and Publication Boundaries

Original experiment records, source references, and execution evidence remain in local archives. This document summarizes their bounded results and the reasons for selected decisions. Personal configuration, credentials, raw logs, save bodies, and machine-specific identifiers are excluded.

The internal Japanese Continuity Record provides the current-state index, while the Historical Record supplies earlier context. Earlier history is not treated as a substitute for the December execution evidence. Erupe's upstream and inherited work are distinguished from FieldWatch961's local changes and validation integration.

No client files or game assets are included. Code distribution, deployment, and third-party redistribution permissions require separate review.
