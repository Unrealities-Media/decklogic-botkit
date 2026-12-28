# What the bot host isolates, and what it does not

A protocol bot is a process the host starts on your machine. Treat third-party
bots as untrusted code. In reviewed-source mode, run code you have reviewed.
Use a throwaway VM or container when you need a stronger isolation boundary.
Hosts that support Linux confinement can apply the controls described below.

## Enforced by the host

| Control | How |
|---|---|
| One process per game | Each game starts fresh process memory. Files and other external state can persist between games |
| Handshake limit (20 s) and decision limit (5 s, `--decision-timeout-ms`) | A reply timeout forfeits the game. Kit releases up to `sim-engine-v281` can block while writing to a bot that stops reading; see below |
| Hidden observation fields | The bot receives its seat's `SeatView` and own deck, without the opposing hand or library contents. This alone does not prevent reconstruction from disclosed seeds; see below |
| Legality | The answer is an index into the offered set; anything else forfeits. A bot cannot construct an illegal move |
| Scrubbed environment | The child inherits only `PATH`, `SystemRoot`, `TEMP`, `TMP`, `HOME`, `USERPROFILE`, `PYTHONUTF8`. Other environment variables are removed; accessible files and services may still contain credentials |
| Working directory | Set to the submission directory |
| No network bots accepted | A manifest with `resources.network = true` is refused |
| Source integrity | `receipt.json` binds the validated source hash; `botkit verify` and the tournament refuse an entry whose files changed since validation |

## Transport and qualification by version

Current hosts include pipe writes in handshake and decision deadlines, cap
reply lines at 64 KiB (including newline), and bound queued replies.

Kit releases up to `sim-engine-v281` derive the wire bot seed reversibly from the deal seed. With
known deck arrays, that can reveal hidden opening hands through replay. The
current `independent-public-policy-v1` scheme makes policy randomness
independent of deal seeds. Public/default deal seeds still permit replay.
Confidential evaluation therefore also requires a held-out high-entropy deal
seed, frozen submissions and reports/secrets unavailable to running bots.
Source review and seat-only JSON do not provide that isolation.

Current registry admission also checks the receipt's qualification policy,
engine/ABI, pack, ordered decks and evaluation settings. Bare `verify --dir`
is an integrity check; add `--pack` and `--decks` for contextual qualification
on a supporting host. See [version-specific intake](registry/README.md).

## Linux confinement

Run `botkit confinement` to check whether the host and kernel support the
`decklogic-bot-confined/1` profile. The host reports the available controls as
JSON and exits with status 1 if a required control is unavailable. Windows and
macOS use reviewed-source mode or external isolation.

`botkit register --confined` records confinement in the qualification receipt.
`botkit tournament --confined` requires a compatible confined receipt for
each external entrant. The Linux profile limits file access to the submission,
required runtime files and per-game scratch space, restricts network sockets
to Unix-domain sockets, and kills the bot's process group at the end of the
game. CPU and writable-memory limits apply per process.

## Reviewed-source mode limits

| Gap | Consequence | Mitigation until fixed |
|---|---|---|
| No memory or CPU cap | A bot can exhaust RAM | Apply resource limits in the VM or container |
| No network denial | A bot can open sockets | Disable network access in the VM or container |
| No filesystem confinement | A bot can read or write any file the host's user can | Run as a restricted user or in a VM; the working directory is a default, not a jail |
| Children of the bot | A bot can spawn processes that outlive the game | Shut down the VM or container after the run |
| No CPU-fairness | Slow bots slow the tournament | The latency check at registration; the decision limit at play |

## Acceptance policy

Accept **reviewed source** only, with a named author and contact. Do not run
binaries submitted without source. A registry entry is the review record: the
manifest, the exact source hash, and the validation receipt.
