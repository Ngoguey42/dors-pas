# Charge-inhibit experiments on the M5 MacBook Air

## 2026-11-24 · Direct SMC control

**The Mac paused charging, kept running from the power bank, and resumed charging when the pause was released.** The first timed trial verified the SMC write and restore. A subsequent run of `dors_pas.py` verified the full behavior while the bank was already charging the Mac.

### Setup

| Item | Tested value |
| --- | --- |
| Hardware | MacBook Air with Apple M5 (`Mac17,3`) |
| macOS | 26.5.2 (`25F84`) |
| Firmware | `18000.121.3` |
| Normal charge limit | 80%, as configured in System Settings |
| Diagnostic | `/tmp/dors-pas-charge-diagnostic.py`, run with `sudo` for SMC access |

### Results

| Experiment | Observation | Conclusion |
| --- | --- | --- |
| SMC access | The unprivileged probe could not open either SMC interface. With `sudo`, both interfaces read `CHTE` as a four-byte `ui32` with value `0x00000000`. | The host exposes the direct charge-inhibit key. The privileged probe can read it. |
| External power at 80% | macOS reported AC power, charging off, and battery current of 0 mA. Reported input power matched system load. | The adapter was powering the Mac while the internal battery was idle. |
| Initial trials at 77% | macOS reported AC attached and charging off. Input power was zero and battery current was negative. The trial required active charging and exited before writing anything. | An attached adapter can register as AC power while the internal battery supplies the load. |
| Timed trial at 77% | The script wrote `0x01000000` to `CHTE` and read it back. During the roughly 12-second hold and subsequent recovery, the reported input stayed at zero and battery current stayed around −583 mA, equivalent to about 7.2 W supplied by the battery. | The inhibit value is writable on this firmware. The trial started with charging already off and showed no change in the reported power flow. |
| Restoration | The script restored `CHTE` to `0x00000000` and verified the value by reading it back. | The timed change was reversible on this Mac. |
| Live hold at 73% | The Mac was charging from the bank at 73%. After inhibition was enabled, the table reported `FROM_PLUG` and `IDLE` 54 seconds later. The battery stayed at 73% for over 14 minutes before the pause was released. | The bank powered the Mac while the internal battery was idle. |
| Live resume | After release, the table reported `FROM_PLUG` and `CHARGING` 44 seconds later. The battery reached 74% on the next recorded row. | Charging resumed after releasing the pause. |
| Reconnect at 71% | The Mac detected the bank at 12:49:49 while the internal battery supplied the load. At 12:50:43, macOS reported zero external input and −341 mA battery current. The table reported external power and charging at 12:50:49 with both modes off. | Attachment and actual power delivery can be about a minute apart. The table picked up the change without a mode toggle. |
| Unplug with HOLD on | At 80%, unplugging cleared HOLD. Reconnecting left HOLD off, and pressing Up enabled it again. The bank later powered the Mac with the internal battery idle. | The live run verified automatic release on unplug and manual reactivation after reconnecting. |

The SMC probes also found `CHIE`, the separate adapter-power control. The trials did not write it. The older `CH0B` and `CH0C` controls were unavailable, as were two of the three firmware limit keys. The privileged `pmset -g battlimit` output could not be parsed by the diagnostic, so the trials did not independently verify the configured 80% ceiling through that command. [SMC control reference](https://amperebattery.app/tech.html) · [Firmware compatibility notes](https://charlie0129.github.io/batt/compatibility/)

With awake mode off, the power log showed sleep at 13:26:03, periodic maintenance wakes with the lid closed, and a wake on opening the lid at 14:40:56. The maintenance wakes explain the battery readings printed during that period.

## 2026-11-27 · Native macOS charge limit

The same M5 MacBook Air was updated to **macOS 26.7.3** (build `25G342`, firmware `20457.41.3`). The usual macOS limit was still 80%.

| Experiment | Observation | Conclusion |
| --- | --- | --- |
| SMC probe after update | A `CHTE` metadata request (operation 9) returned SMC error `0x84`. The key was readable and writable before the update on this same Mac. | The upgraded setup no longer exposes the direct inhibit key. The script detects this and uses the native limit. |
| Timed native limit at 57% | The diagnostic started at 55% and +4,314 mA with external power connected. It set a temporary 57% limit. At +110 s the battery was at 57% and 0 mA, with positive external input. The diagnostic restored the 80% preference and verified it by reading it back. | macOS applied a limit below 80%, and the bank kept powering the Mac at the end of the trial. The stable-hold check required two idle samples, and the first arrived on the final sample. |
| Live native hold | HOLD was enabled at 72% at 15:52:42. The version under test targeted 74%. The table reported `FROM_PLUG` and `IDLE` at 15:55:17, 2 min 35 s later. It still showed the same power state and 74% at 16:13:20. | This run confirmed a hold of at least 18 minutes with external power and an idle battery. Turning awake mode off left HOLD active. |
| Live hold with the current clamp | HOLD was enabled at 76% at 16:16:38, targeting 76%. Charging continued to 77%. At 16:18:30 the table reported `FROM_PLUG` and `DISCHARGING`. The battery returned to 76% and was reported idle from 16:30:12 through the last row at 17:06:27. | The observed overshoot and return are consistent with macOS enforcing the 76% ceiling. The bank was supplying power at every sampled transition, and the battery was reported idle at 76% for at least 36 minutes. |

The native path requires a charge limit already enabled in macOS. The script saves its value, writes a temporary `mclLimitValue`, and notifies `PowerUIAgent` to reload it. On release it restores and reads back the saved preference. macOS and the firmware handle the actual charging transition. [Native charge limit reference](https://amperebattery.app/tech.html#firmware-without-chte-macos-27)

### Target selection

The native diagnostic and the first live run used a target two percentage points above the starting level. The implementation briefly used the current level with a 15% floor. The current rule is `clamp(level, 11%, usual limit)`. With a usual limit of 80%, a start at 10% targets 11%, a start at 72% targets 72%, and a start at 85% uses 80%. HOLD releases below 10%.

Simulated tests covered the current bounds, restoration on Down, unplug, low battery and exit, and restoration after a notification failure. The 76% run exercised the current rule in the middle of its range. A live check at the 11% floor and a logged charging restart after releasing native HOLD remain to be recorded.

## 2026-12-08 · macOS calibration overrides native HOLD

On the M5 MacBook Air running macOS 26.7.3 (25G342), the battery charged from 50% to 89% while `charging-inhibition` displayed `TRUE`. After HOLD was released, charging continued to 99%. The owner had previously seen macOS charge past the usual 80% limit without dors-pas. This was the first observed occurrence with HOLD active.

| Local time (UTC+07) | Evidence |
| --- | --- |
| 12:38:04 | `powerd` recorded that the last full charge was 21.0 days ago, requested a full charge, and posted `com.apple.system.powersources.chargingtofulloverride`. `PowerUIAgent` logged `Battery mitigations are in place, MCL will be ignored`. |
| 12:38:17–12:38:19 | The script started at 50%, and Up turned HOLD on. `PowerUIAgent` logged again at 12:38:19 that it was ignoring the limit. With the usual 80% ceiling, the script's target rule gives a temporary target of 50%. |
| 12:39:05–13:17:59 | The table showed `FROM_PLUG` and `CHARGING` at 50%, then showed charging past 80% at 13:06:55 and up to 89% at 13:17:59 with HOLD still on. |
| 13:18:35–13:38:32 | HOLD was released at 89%. The battery reached 99% before unplugging. At unplug, `powerd` still reported `Charge To Full Request:1`. |
| 13:40:15–14:00:21 | After reconnecting, HOLD was enabled again at 99%, and the table again showed `FROM_PLUG` and `CHARGING` before unplugging cleared HOLD. `PowerUIAgent` continued to log that the limit was ignored. |

Apple documents occasional full charges to keep the battery gauge accurate even with Charge Limit enabled. The system journal confirms that this happened here. A later read-only `notifyutil -g com.apple.system.powersources.chargingtofulloverride` returned state `1`. The old native HOLD check read back the preference, which could still contain the requested target while macOS ignored it. [Apple Charge Limit documentation](https://support.apple.com/en-us/102338#charge-limit) · [Ampere's technical notes on the native override](https://amperebattery.app/tech.html#firmware-without-chte-macos-27)

dors-pas now reads the override before requesting a native HOLD and checks it during the hold. If macOS reports an override or the state cannot be verified, the script prints the reason and refuses the request or releases the active hold and restores the previous limit. Awake mode continues independently. Press Up again after macOS clears the override to request another hold. macOS controls when its calibration charge ends.

## Reading the power state

The table reports the inhibit setting separately from the measured power flow. It uses external input power and signed battery current to show what the bank and internal battery are doing. HOLD can be active while macOS is still applying the limit and reporting charging.

The live timings describe when the table first reported each change. The hardware may have reacted before macOS published the new reading.
