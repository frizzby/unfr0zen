# Sensor preservation handoff

Last updated: 2026-12-11. Read [AGENTS.md](AGENTS.md) and
[CONTRIBUTING.md](CONTRIBUTING.md) before continuing.

## Publication boundary

Keep work local or in the owner's public fork, `frizzby/unfr0zen`.
Upstream [PR #245](https://github.com/unfr0zen/unfr0zen/pull/245) was withdrawn
and closed without merging. Do not reopen it or create another PR automatically.
Even when the owner asks for a PR, first prepare a local draft and obtain explicit
approval of that draft. Only after approval may a **draft** PR be created on
GitHub. A push to the fork is not permission to open a PR. Do not create a private
review repository. The owner's human-understanding attestation must remain
unchecked until the owner personally confirms it.

The local PR-description draft is `.work/pr-checks/pr-body.md`. It is ignored
and will not be available in a fresh clone. Recreate it from the current PR
template and the evidence below if necessary; keep Testing focused on this fix.
Public PR history/diffs can remain accessible even after a PR is closed and its
branch deleted.

## Branch and scope

- Branch: `bugfix/preserve-nest-sensors`.
- Validated code commit: `7ff77655f956ba10036e0a6082dcbb7b407599ff`.
- Upstream base: `f868538e36f7eb1ac09d191627012cd0555c344c`.
- The sensor implementation is one commit. This handoff is a separate docs
  commit so a later upstream proposal can exclude project handoff material.
- In the investigation checkout, `origin` points to upstream and `fork` is the owner's public fork. Use explicit
  remote/branch destinations when pushing. Rebase onto upstream rather than
  merging it, and amend the owning code commit for further review fixes.

The project modifies stock firmware. Nest's native `nlclient` still runs the
display and thermostat controls; the added `nestlocal` service stands in for
the cloud and exposes local integrations. Installation from stock Gen 3 6.5-14
with existing official temperature sensors was the reported failure. The
installation used MQTT without Matter, external temperature or Zigbee. No
post-failure hardware runtime logs were available; the reproduction was in QEMU.

## Findings and implementation

Two separate mechanisms were found:

1. Original v0.6.4 advertised service tier `local` while stock settings held
   `production`. Native `OnTierChange` deleted the sensor devices and native
   keys. The saved nestlocal roster still retained the keys; not every copy of
   the pairing data was lost.
2. A partial startup `rcs_settings` PUT omitted `associated_rcs_sensors`. Its
   acknowledgement advanced the bucket's metadata without delivering those
   associations. The subsequent SUB looked synchronized despite the missing
   delivery. One startup replay forces the complete list to reach the client.

Relevant code:

- `cloud/tier.rs` reads the saved tier without rewriting settings, using the
  existing byte-level settings helper. Missing, empty or invalid values use
  `cloud::TIER_NAME`. Non-UTF-8 text elsewhere in settings is supported.
- `main.rs` captures that tier **before** writing `NLCLIENT_MAY_START`. Replay
  is armed only for this thermostat and a nonempty eligible pairing-key set.
- `Cloud::replay_paired` unions missing eligible associations with the latest
  stored list. Other associations, selection, mode and schedule are preserved.
  It uses the existing key ordering and slot/disabled-sensor filtering.
- `Store::edit_and_resend_after` edits values and advances metadata under one
  `inner` lock. Revision advances once beyond the stored/client maximum;
  timestamp advances beyond their maximum even when the wall clock is behind.
  Subscribers receive one final update. Value watchers run once if values
  changed, after releasing the store lock. Plain `resend_after` delegates with
  no value edit and retains its no-value-notification behavior.
- `Cloud::subscribe` releases the display-replay lock before paired replay.
  A newer native copy is accepted first. Watchers therefore legitimately see
  that native update followed by one repair; there is no intermediate repair
  with regressed metadata. The pending replay is consumed once.
- `docs/integrations/index.html` explains recovery from saved keys and the need
  for a normal thermostat restart.

Tests cover exact `7 -> 8` and `ts -> ts + 1` metadata, single subscriber
notification, final watcher values, released locks, one-time delivery, another
thermostat, no enabled keys and tier fallback. IDs ending in `0001`/`0002` and
the all-zero Base64 key are synthetic fixtures, not private device data.

## Upstream overlap

During rebase, upstream merged
[PR #247](https://github.com/unfr0zen/unfr0zen/pull/247), commit `b600962`.
Its `sensor::paired::prepare` writes `cz_tier=local` before native startup when
a roster exists, and its external-sensor preparation preserves associations.
Those changes were retained. The rebase conflict was resolved by keeping our
`/entry` response's saved-tier field and upstream's shared tier constant.

Consequently, a current fresh install with saved pairings normally reads the
**prepared `local` tier**. Earlier QEMU results showing preservation of
`production` describe the pre-#247 implementation. Do not conflate these paths
or claim that current upstream still has the original tier-deletion failure
without a fresh reproduction. Before proposing upstream changes, reassess which
parts remain necessary beyond #247; the startup association delivery and its
atomicity are distinct from tier preparation.

## Validation and limits

On the validated code commit, Linux aarch64 with Rust 1.100.1:

| Check                                                            | Result                                        |
| ---------------------------------------------------------------- | --------------------------------------------- |
| `cargo test --workspace --locked`                                | 1,237 passed, 0 failed, 11 ignored            |
| `cargo clippy --workspace --locked --all-targets -- -D warnings` | Passed                                        |
| `pre-commit run --all-files`                                     | All 27 hooks passed                           |
| `utils/build-firmware.sh`                                        | Passed; 66 artifacts and 144 integrity checks |

The 11 ignored tests require visual/catalog checks, additional private firmware
fixtures, or physical-device/emulator access. Only Gen 3 6.5-14 private firmware
was supplied, with LLVM reference-linker checks enabled. Other fixture-specific
tests may return early. This is not full private-corpus or release-platform
matrix validation. Gen 1/2/E were considered, not verified on physical devices.

Earlier QEMU used `unfr0zen/qemu` at
`fa54f014fbaa8ddf89da521758a5e33c601fec39` and stock Gen 3 6.5-14:

| Experiment                                    | Observation                                      |
| --------------------------------------------- | ------------------------------------------------ |
| Stock baseline                                | Two native keys and two BLE sensor registrations |
| Exact original v0.6.4 installation            | Both native devices/keys deleted                 |
| Fresh install with the original fix           | Both retained; tier stayed production            |
| Failed install upgraded and normally rebooted | Both restored; tier stayed local                 |

Replacing only the running nestlocal service delivered the replay but did not
recreate the native client's already-deleted in-memory devices. Recovery needs
normal startup, which restores saved keys before native software starts.

QEMU used isolated NAND copies, `--no-provision --temperature-sensors`, restricted
networking and no demonstration pairings. The dump's embedded bad-block tables
disagreed with its sidecar; only 55 bytes in two table payloads were normalized
for emulation. Every byte outside those tables was verified unchanged, and the
original backup was untouched. The fixed test bundle changed only nestlocal and
its manifest; the setup engine and 23 other payload files stayed the same.
Its focused service binary omitted optional embedded radio/wake assets.

**The current atomicity/startup-order revision and upstream rebase have not been
rerun in QEMU.** Full firmware builds were validated separately. No physical
BLE temperature reception, HVAC operation or Nest-app synchronization was tested.
QEMU's Settings animation froze, so there was no visual Sensors-menu count;
evidence came from native logs, settings and BLE filters. No physical thermostat
was modified during this investigation.

New official sensor enrollment remains unsupported: the local key endpoint
serves already-saved keys and does not obtain an unknown sensor's cloud key.

## Local evidence and build quirks

These ignored directories exist only on the investigation machine. Never commit
or upload firmware dumps, pairing keys, credentials, raw private logs or the
contents of these directories wholesale.

- `.work/qemu-repro/fix-validation.json`: earlier experiment summary, snapshots
  and native log locations. Private NAND copies are under `.work/qemu-repro`.
- `.work/review-checks/results.json`: latest code validation and provenance;
  adjacent logs hold workspace tests, Clippy, pre-commit and firmware output.
- `.work/full-checks` and `.work/pr-checks`: earlier results and the private
  firmware fixture. Their older counts are historical, not latest results.
- `.work/full-checks/verify-firmware.py`: local, non-repository artifact checker.
  Its 144 checks supplement, rather than replace, project tests.
- `.work/handoff/archive/tier 2.rs`: archived untracked editor copy, verified
  byte-identical to the tier module in `d607577`. It is obsolete and unused;
  the compiled source is `cloud/tier.rs`.

macOS firmware compilation uses the documented Docker path. A dedicated Colima
profile named `unfr0zen` was used (6 CPUs, 12 GiB) and stopped after validation.
Start it with `colima start unfr0zen --activate=false --ssh-config=false` when
needed. Docker client settings are in `.work/docker-config`; its socket is under
the user's `.colima/unfr0zen/` directory. Images `unfr0zen-build` and
`unfr0zen-checks` already exist locally; the latter includes Clippy.

Keep macOS Rust shims in `.work/host-cargo/bin`, with
`CARGO_HOME=$PWD/.work/host-cargo` and `RUSTUP_HOME=$PWD/.work/rustup`.
Linux containers use `.work/cargo` for downloads. Placing macOS shims in
`.work/cargo/bin` caused Linux cargo-zigbuild to select them and fail with
`Exec format error`, despite PATH ordering. The ARM target cache is
`.work/firmware-linux-target`; workspace tests use `.work/workspace-linux-target`.
The runner `.work/review-checks/run-workspace.sh` expects the same environment
as the recorded validation, including rebuilt firmware assets and private
fixture paths. On a fresh machine, follow BUILDING.md rather than assuming these
ignored caches, images, tools or fixtures exist.

## Suggested continuation

1. Read the five-file implementation diff and the #247 overlap before changing
   scope. Preserve unrelated native settings and generation/protocol behavior.
2. Compare upstream `f868538` with `7ff7765` in QEMU using separate copies of
   the same stock image. Test both fresh installation and normal-reboot recovery
   after the original v0.6.4 failure. Record the tier, native keys, BLE filters
   and the first SUB response to isolate what replay adds beyond #247.
3. Report physical hardware verification separately; never infer it from host
   tests or emulated BLE registrations.
4. Keep the implementation one self-contained commit and the public proposal
   concise. Obtain the owner's approval of a local PR draft before publishing.
