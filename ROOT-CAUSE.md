# Root-cause analysis (ACPI/DSDT investigation, 2026-08)

Why a *kernel-only* fix cannot cover a dead-boot rail on UM5302TA firmware —
from the actual ACPI tables (DSDT + all 21 SSDTs disassembled):

1. `Device (\_SB.I2CA.SPKR)` (HID `CSC3551`, SUB `10431F12`) hosts both amps
   at I2C addresses 0x40/0x41, with a **single shared reset GPIO (pin 4,
   PullDown = held in reset by default)**, spk-id GPIO (pin 0x9B) and IRQ
   (pin 9).
2. The device has **no `_PS0`/`_PS3`/`_PR0`** — ACPI exposes **no rail
   control** for the amps at all.
3. Its `_STA` depends on `AMPD`, a field of the ASUS WMI/SMI exchange buffer
   `OperationRegion (EXBU, SystemMemory, 0xB7A1C698)` — populated by **EC
   firmware**. **No AML code anywhere (DSDT or SSDTs) ever writes `AMPD`**;
   there is no OS-callable method to enable the amp rail.
4. The primary hypothesis for "dead boots" is that the EC leaves the rail off;
   the unpowered amps appear to clamp the I2C bus, causing the DesignWare controller
   (`AMDI0010:00`) to report "controller timed out" on every transfer (not NACK)
   until the condition is cleared. Measured on a real failing boot (24 logged timeouts):
   - all 24 were on the amps' bus; the sibling controller (`AMDI0010:01`,
     which hosts the touchpad) logged **zero** — so the SoC's controller IP
     and its driver were entirely healthy;
   - every transfer took ~1.02 s, i.e. the adapter's 1 s timeout, with no
     variance — a latched condition, not a race;
   - exactly 2 transfers per amp per probe attempt, the same 4-per-cycle
     shape at cold boot and in all five later reload attempts;
   - the **first ever** transfer on that bus already timed out (t+1.5 s after
     boot), so nothing preceded it that could have corrupted the controller;
   - the pattern was byte-identical across 6 probe cycles over 16 minutes,
     and 0 of them ever succeeded.
   The controller is alive and reporting its own timeout, indicating this is
   not a brief readiness race. In observations, 6/6 probe attempts across 16
   minutes failed without clearing the condition, though the possibility of an
   unresolved controller fault remains open until the rebind test is performed.

5. An established OS-reachable event that triggers the platform to re-initialise
   the amp subsystem is a **suspend/resume boundary**. Hence the `rtcwake -m mem` fallback
   in `speakers.sh` — used by the boot service, and by the watchdog only within the
   first 10 minutes of uptime (it deliberately never power-cycles an established
   session). Pending the discriminating test below, this cycle is currently the
   known effective recovery on this platform.

Consequence: a kernel-side probe retry can help only on boots where the EC
enables the rail late, but cannot revive a dead-boot rail — and the failure
above is *measured* to be deterministic, so retrying is not a mitigation for
it at all. A userspace module reload has the same limitation. Under this model,
the suspend/resume fallback is the effective mechanism that reaches a dead-boot
rail, which is why it is wired into both the boot service and the watchdog's
boot-window escalation, and why `speakers.sh` now stops reloading as soon as
the clamped-bus signature appears instead of spending its whole budget first.
That combination is the deterministic solution here.

## Still open, and how to close it

The evidence localises the fault to the amps' bus segment, but two mechanisms
remain consistent with it: (a) the rail is off and the unpowered amps hold
the bus, as argued above; (b) the `AMDI0010:00` controller instance itself was
left unusable at cold boot and only its resume path re-initialises it. (b) is
disfavoured — the controller produced a normal transfer-timeout message and
its sibling instance was fine — but not excluded.

The discriminating test is cheap because the amps are the only clients on that
bus: unbind and rebind the `AMDI0010:00` controller from a root shell (`sudo -i`)
on a failing boot:

```bash
DEV="AMDI0010:00"
DRV_PATH=$(readlink -f "/sys/bus/platform/devices/$DEV/driver" 2>/dev/null)
if [[ -n "$DRV_PATH" && -d "$DRV_PATH" ]]; then
    echo "$DEV" > "$DRV_PATH/unbind"
    echo "$DEV" > "$DRV_PATH/bind"
fi
```

If the amps then bind, (b) holds and the machine-wide suspend could be dropped
in favour of a controller rebind. If they still fail, the result is inconclusive
(the controller hardware state may also require an ACPI resume cycle to reset),
leaving both mechanisms open without whole-machine suspend.

**Result (tested 2026-12-09, kernel 7.3.6, BIOS 313): do not run this.**
With amp 1 stuck after a resume, unbinding and rebinding `AMDI0010:00`
removed both amp devices, which were **not re-enumerated** after the rebind,
and the kernel logged `WARNING ... irq_nested_primary_handler` ("Primary
handler called for nested irq") plus `Failed to sync masks`. Speakers stayed
gone until a full power-off. So the rebind is not a usable recovery, and it
could not tell (a) from (b).

# Resume variant: bound amp, failed DSP firmware (2026-12)

A second, different failure appears after s2idle resume. Both amps **bind**,
but the DSP firmware upload fails on one of them, preceded by DesignWare
"lost arbitration" on `AMDI0010:00`:

```
i2c_designware AMDI0010:00: i2c_dw_handle_tx_abort: lost arbitration
cs35l41-hda i2c-CSC3551:00-cs35l41-hda.1: DSP1: ...wmfw.6: Failed to write 20420 bytes at 0 in PM_PACKED: -5
cs35l41-hda i2c-CSC3551:00-cs35l41-hda.1: Cannot Initialize Firmware. Error: -5
```

The amp then plays without its spk-prot firmware (quiet/thin). Measured on
one machine over three resumes:

- The left amp on the same bus usually loads fine, so the bus works for one
  amp while the other fails.
- Retrying the load via the amp's `R0 DSP1 Firmware Load` ALSA control
  succeeded on one resume after ~32 s, and on another after ~90 s. On a third,
  the amp stayed failed until a full power-off (a warm reboot is not enough).
- Disabling runtime PM on the amps does not prevent it.
- Cold boots show the same errors in the first seconds, but the driver's own
  retries load both amps within ~3 s.

`cs35l41-reload` handles this on resume/manual runs: if both amps are bound
but an amp's latest firmware result is a failure, it toggles that amp's
firmware-load control and retries with backoff (~70 s), then advises a power
cycle. It does not fix the cause, which is unknown; reported upstream as
https://bugzilla.kernel.org/show_bug.cgi?id=222404
