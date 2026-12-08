Robots MUST have hiril-v1.md in active context before reading, interpreting, or modifying the robot-owned projection.

## Specifications from Human Intent

- Human Intent File — `specs/dors-pas.md`
- Latest source commit seen — `a4e1fecb6e9978fa99a1207ea919169ea618370b`

### Purpose

`dors-pas` is an interactive shell command for the M5 MacBook Air. It offers stronger sleep prevention than `caffeinate` alone and logs changes in machine state in the terminal.

Charging inhibition lets a power bank power the Mac while holding the internal battery near its current charge, for example around 50%. Starting the day with both batteries full, the preferred sequence is to run from the power bank until it is depleted, then run from the Mac's battery. Using the Mac's battery down to around 5% and then recharging it from the power bank would incur energy losses from transferring stored charge between batteries.

### Controls and mode behavior

| Key | Action |
| --- | --- |
| Left arrow | Disable awake mode |
| Right arrow | Enable awake mode |
| Up arrow | Request charging inhibition |
| Down arrow | Disable charging inhibition |

A graceful exit disables both modes if active.

- **Awake mode.** Keep a `caffeinate` process running and set the OS sleep-disable option to `1`. Every two seconds, check whether the lid has closed and lock the session to restore the usual lid-close locking behavior while sleep is disabled.
- **Charging inhibition.** Enable only with external power connected and at least 10% battery. An enable request while unplugged has no effect, and a request below 10% is refused. Disable automatically on unplug or if the battery ever drops below 10% while inhibition is active. Reconnecting external power after an unplug leaves inhibition off until the user enables it again.

### Terminal output

Append lines consisting of a table header or a status entry, without termcap handling or screen clearing. Print the header first and repeat the same header every ten lines. Calculate each column's maximum width at startup and keep it fixed for the run. Use ` | ` within groups and ` || ` at group boundaries.

| Group | Column | Display |
| --- | --- | --- |
| Timing | `time` | Local time as `HH:MM:SS` |
| | `elapsed` | Whole seconds since the previous status entry, grouped with underscores and suffixed with `s`. Use `-` for the first entry. |
| A · Machine state | `plugged` | `PLUGGED` or `UNPLUGGED` |
| | `sys-power` | `FROM_BAT` or `FROM_PLUG`, according to what is powering the system |
| | `bat-status` | `CHARGING` while external power is actively charging the battery. Otherwise, `DISCHARGING` when the battery supplies system power, or `IDLE` when it does not. |
| | `bat-level` | Battery percentage with zero decimal places |
| | `lid` | `OPEN` or `CLOSED` |
| | `session` | `LOCKED` or `UNLOCKED` |
| | `thermal` | Thermal state such as `NOMINAL` or `FAIR` |
| B · Awake mode | `dors-pas` | `TRUE` or `FALSE` |
| | `caffeinate` | `-` or `pid:` followed by the decimal process ID |
| | `disablesleep` | `CAN_SLEEP` or `NO_SLEEP` |
| | `repair-lid-lock` | `DISABLED` or `ACTIVE` |
| C · Charging inhibition | `charging-inhibition` | `TRUE` or `FALSE` |

Read group A from system telemetry independently of groups B and C. Highlight changed values in bold yellow relative to the preceding status entry. Exclude both timing columns, the first status entry, and the header from highlighting.

### iTerm tab title

Show two indicators in fixed order, awake mode followed by charging inhibition. Each indicator is green when its mode is disabled and red when enabled. Use short, meaningful markers of constant length. The marker choice is open and may include other emoji.

### Implementation constraints

Use a typed model of the expected system state and fail with verbose diagnostics when the system behaves unexpectedly. Include a command for viewing the specifications and the last-seen source commit SHA in the Python script's opening docstring so revisions can be compared later. Maintain this lens in English and record the last-seen source commit SHA.

## Interpretation Ledger

- **Type** — `UNDERSPECIFICATION`, `⚠️`
  - **Issue** — [!HIF] “This command, to allow the implementer to see the specs” has no command to refer to in the current file. [!REPOSITORY] The opening docstring in `dors_pas.py` points outside the project and has an older SHA.
  - **Status** — `ASSUMED`
  - **Current interpretation** — Point the docstring command to the local lens and record the full source SHA in both places. The lens supplies the readable specification in this checkout and the SHA identifies the source revision for later comparison.
- **Type** — `AMBIGUITY`, `UNDERSPECIFICATION`
  - **Issue** — [!HIF] “plugged on power” governs inhibition, while `plugged` and `sys-power` are separate columns. The response to a refused enable request and the time allowed for automatic release are unspecified.
  - **Status** — `ASSUMED`
  - **Current interpretation** — Gate inhibition on detected external attachment and the reported percentage, including exactly 10%. Unplugged and low-battery requests leave the mode off without a dedicated status message. Act on unplug or low battery at the next observation. [!REPOSITORY] `PowerStatus.can_inhibit`, `ChargeInhibition.sync`, and the monitor implement this policy.
- **Type** — `UNDERSPECIFICATION`
  - **Issue** — [!HIF] The example says “let the MAC's battery at 50%”. It sets no transition time or tolerance and gives no charging control mechanism. [!RUNTIME_BEHAVIOR] `charging-experiments.md` records firmware-dependent control and delayed transitions, including a one-point overshoot on the native path. [!REPOSITORY] The native path requires a configured limit.
  - **Status** — `ASSUMED`
  - **Current interpretation** — Retain direct SMC control where available and the existing native charge-limit fallback when the script detects the supported cases of unavailable SMC control. The fallback uses the current level bounded by an 11% floor and the user's configured ceiling, then restores the previous limit on release. The mode indicator reports an active control setting. The telemetry can still report charging while the firmware applies it.
- **Type** — `UNDERSPECIFICATION`
  - **Issue** — [!HIF] “let the MAC's battery at 50%” describes the intended effect and leaves the response to an OS override open. [!RUNTIME_BEHAVIOR] On December 8, 2026, the battery charged from 50% to 89% with inhibition active. The system journal confirmed that macOS requested a full charge for battery gauging and ignored the native limit. [!REPOSITORY] The old check verified the saved preference alone. See `charging-experiments.md`.
  - **Status** — `ASSUMED`
  - **Current interpretation** — Read the macOS full-charge override before writing a native hold and on each active check. If macOS reports an override or its state cannot be verified, refuse a new native hold or release an active one, report the reason, and leave awake mode operating independently. A new Up request is required to try again.
- **Type** — `AMBIGUITY`, `UNDERSPECIFICATION`
  - **Issue** — [!HIF] “read directly off the system” establishes the source of group A values and leaves the macOS fields and classification rules open. The thermal state list is illustrative.
  - **Status** — `ASSUMED`
  - **Current interpretation** — Derive attachment, actual power source, and battery status from external connection, input power, and signed battery current, respectively. Use the system's lid, session, and thermal readings. Accept the thermal states currently modeled by the script (`NOMINAL`, `FAIR`, `SERIOUS`, and `CRITICAL`). [!REPOSITORY] These choices are implemented in the state readers.
- **Type** — `AMBIGUITY`, `UNDERSPECIFICATION`
  - **Issue** — [!HIF] “check every 2 seconds if the lid has been closed” leaves open whether to require an open-to-closed transition and how to restore a sleep setting that was already disabled at startup.
  - **Status** — `ASSUMED`
  - **Current interpretation** — While awake mode is active, lock whenever a sample finds a closed lid and an unlocked session, including when awake mode is enabled with the lid already closed. Leave the sleep setting alone until awake mode takes control. On release, stop `caffeinate` and set `disablesleep` to `0` even if it was already `1` before activation. [!REPOSITORY] This is the existing behavior in `refresh` and `AwakeMode`.
- **Type** — `AMBIGUITY`, `UNDERSPECIFICATION`
  - **Issue** — [!HIF] “logs on screen the changes” and “every 10 lines” leave the initial entry and the header's place in the count implicit. The elapsed format specifies units and grouping but leaves the clock source open.
  - **Status** — `ASSUMED`
  - **Current interpretation** — Print an initial state entry and append further entries only when the reported state changes. Count ten status entries between copies of the header. Preserve the current wall-clock elapsed calculation, which clamps negative deltas to zero if the clock moves backwards. [!REPOSITORY] `Table.log` implements these choices.
- **Type** — `AMBIGUITY`, `UNDERSPECIFICATION`
  - **Issue** — [!HIF] “Just printing new lines” appears alongside required color styling and an iTerm title. The disposition of the title at exit and the output behavior when redirected are unspecified.
  - **Status** — `ASSUMED`
  - **Current interpretation** — Allow terminal escape sequences for the requested styling and tab title while keeping the table append-only. Retain the existing `WAKE` and `HOLD` labels, title restoration on exit, and plain output when stdout is redirected. [!REPOSITORY] `Table` uses stdout's terminal status to decide whether to emit those sequences.
- **Type** — `UNDERSPECIFICATION`
  - **Issue** — [!HIF] “gracefully leaving program” defines the cleanup outcome and leaves exit paths and cleanup failure behavior open.
  - **Status** — `ASSUMED`
  - **Current interpretation** — Restore both modes on end of input, Ctrl-C, SIGTERM, and SIGHUP. Attempt both restorations when either one fails and report cleanup failures. [!REPOSITORY] `main` and `restore_settings` implement this policy.
