# Plan: Battery level calculation improvements

Status: **Draft — not implemented** (created 2026-10-19).
Baseline: [main/battery.c](../main/battery.c) at the date of writing.

The user confirmed on 2026-10-19 that the current **LUT + filtering** approach
stays (the official Waveshare linear formula `((V-3.0)/1.12)*100` is rejected).
This plan hardens that approach; it does **not** change the voltage→percentage
mapping in Phase 1. Phases are independently shippable and can be scheduled
separately.

---

## 1. Goal

Make the battery percentage trustworthy across the full operating envelope:

1. Never show a confidently wrong value (0% from a disconnected divider, a
   frozen value after an ADC fault).
2. Behave the same in service and during the out-of-service (OOS) night
   window, where the sample interval stretches from ~60 s to ~600 s.
3. Remove the `--%` blind spot at boot and while the clock-trust gate is
   closed.
4. Fix the documented-vs-actual mismatch (the "1 % deadband").

Accuracy *tuning* (divider calibration, LUT calibration) is Phase 2 and needs
bench hardware.

## 2. Non-goals

- Changing the LUT points or the filter topology.
- Coulomb counting (no current shunt on the board).
- Changing the 0–100 / `255` API contract or the footer rendering.
- Any change to `display.c`, `eta_fetcher.c`, or the fetch/render cadence.
- Deep sleep or new power-management states.

## 3. Current baseline

Pipeline as implemented ([battery.c](../main/battery.c)):

| Stage | Implementation | Reference |
|---|---|---|
| ADC | ADC1 ch3 (GPIO4), DB_12 / 12-bit, curve-fitting calibration, ×3 divider | [battery.c#L140-L200](../main/battery.c#L140-L200) |
| Frame average | 16 back-to-back reads, arithmetic mean | [battery.c#L179-L187](../main/battery.c#L179-L187) |
| Outlier rejection | 5-slot rolling median | [battery.c#L88-L92](../main/battery.c#L88-L92), [L221-L236](../main/battery.c#L221-L236) |
| Smoothing | EMA, α = 0.2 per sample | [battery.c#L238-L245](../main/battery.c#L238-L245) |
| Mapping | 11-point Li-ion LUT, 4.20 V → 3.00 V | [battery.c#L32-L69](../main/battery.c#L32-L69) |
| Jump guard | >6-point change requires a second agreeing reading | [battery.c#L250-L308](../main/battery.c#L250-L308) |
| Cadence | every 2nd call to `battery_sample_if_due()` | [battery.c#L105-L106](../main/battery.c#L105-L106), [L204-L208](../main/battery.c#L204-L208) |
| Call site | end of every fetch cycle, after `WIFI_PS_MIN_MODEM` | [main.c#L500-L504](../main/main.c#L500-L504) |
| Boot | `battery_init()` before Wi-Fi; first sample only after the first successful fetch | [main.c#L849-L852](../main/main.c#L849-L852), [L412-L421](../main/main.c#L412-L421) |
| Display | `255` → `Battery:  --%` | [display.c#L335-L359](../main/display.c#L335-L359) |

### Known defects

| # | Defect | Impact | Evidence |
|---|---|---|---|
| B1 | Frame average always divides by 16, even when some reads fail | Voltage biased low on a flaky ADC | [battery.c#L181-L187](../main/battery.c#L181-L187) |
| B2 | No plausibility window | Disconnected divider / dead ADC reads ~0 V → displays "0%" | [battery.c#L51-L69](../main/battery.c#L51-L69) |
| B3 | No stale timeout | After an ADC fault the last percentage is shown forever | [battery.c#L316-L323](../main/battery.c#L316-L323) |
| B4 | Cadence is call-count based | ~60 s in service, ~600 s during OOS | [battery.c#L204-L208](../main/battery.c#L204-L208) |
| B5 | EMA α is per-sample, not per-second | Time constant ≈4.5 min in service, ≈45 min at night | [battery.c#L238-L245](../main/battery.c#L238-L245) |
| B6 | No 1-point deadband (documented but absent) | ±1 flicker; doc drift | [CLAUDE.md#L150-L152](../CLAUDE.md#L150-L152) |
| B7 | No sample at boot; sampling is deferred by the clock-trust gate | `--%` until the first successful fetch — possibly never | [main.c#L412-L421](../main/main.c#L412-L421), [L500-L504](../main/main.c#L500-L504) |
| B8 | `battery_init()` return value unchecked | Silent ADC init failure | [main.c#L849](../main/main.c#L849) |
| B9 | EMA easing fights the jump guard | A genuine large step is accepted only after ~5 samples | [battery.c#L238-L245](../main/battery.c#L238-L245), [L265-L300](../main/battery.c#L265-L300) |

## 4. Decisions to confirm before implementation

| # | Decision | Recommended value | Rationale |
|---|---|---|---|
| D1 | Boot sample | **Yes** — one forced sample right after `battery_init()`, before Wi-Fi starts | Radio is off, so no TX-sag risk; footer has a value on the first paint |
| D2 | Plausibility window | **2.50–4.40 V** inclusive; outside → invalid (`255`) | Separates "no battery / broken divider" from "empty battery" |
| D3 | Stale timeout | **15 min** without a valid sample → `255`; use the monotonic clock (`esp_timer_get_time()`), not `time()` | Must work while the clock is untrusted (epoch ≈ 1970) |
| D4 | Cadence gate | **Time-based, 60 s minimum interval**; first call always samples | Works at boot, consistent in service and OOS, replaces the call counter |
| D5 | EMA time constant | **τ = 300 s**, `α = 1 − exp(−dt/τ)` | Equivalent to today's α=0.2 at 60 s (derived τ ≈ 269 s); keeps night behaviour time-consistent |
| D6 | Deadband | **±1 point**, applied before the 6-point jump guard; clears any pending jump | Removes ±1 flicker; matches the documented behaviour |
| D7 | EMA snap on confirmed jump | **Yes** — on confirmation, set the EMA to the new median | Removes B9's multi-sample easing |
| D8 | Sampling inside the untrusted-clock branch | **No (defer)** — boot sample + stale timeout only | If Wi-Fi is connected-but-unsynced, sampling there can coincide with TX; not worth the risk |
| D9 | Valid-read threshold | **≥12 of 16** conversions; otherwise discard the frame | Allows some transient failures without biasing the mean |
| D10 | Median age window (Phase 1b) | **10 min**; always include the newest sample | Prevents a 25-min-old outlier from dominating at night |
| D11 | Mapping / LUT | **Unchanged** | User decision 2026-10-19 |

## 5. Phase 1a — correctness fixes

No accuracy tuning; all changes are local to `battery.c` (`main.c` for D1/B8).
Each item is independently revertible.

### 5.1 `battery.c`

#### 5.1.1 Fix the frame average (B1, D9)

In `battery_read_voltage()`:

1. Count successful `adc_oneshot_read()` calls.
2. If fewer than 12 succeeded, return the existing error sentinel (`-1.0f`)
   and log at debug level.
3. Otherwise average over the successful count (not 16).
4. Apply the same count to the uncalibrated fallback path.

#### 5.1.2 Add the plausibility window (B2, D2)

Immediately after a successful conversion, before pushing into history:

- Valid range: **2.50 V ≤ V ≤ 4.40 V** (pack voltage after the ×3 divider).
- Out of range → log a warning, discard the sample, and do **not** update the
  history or the EMA. The displayed value is governed by the stale timeout
  (5.1.3).

Constants: `BATTERY_MIN_VALID_V`, `BATTERY_MAX_VALID_V`.

#### 5.1.3 Add the stale timeout (B3, D3)

New state: `int64_t s_last_valid_us` (monotonic, `esp_timer_get_time()`).

- Update on every accepted raw voltage (before filtering is fine, but after
  the plausibility check).
- In `battery_get_percentage()`: if `s_last_valid_us == 0` or
  `now - s_last_valid_us > 15 min`, return `255` (display shows `--%`).
- Keep `s_last_displayed_pct` intact so recovery is immediate on the next
  valid sample.
- `esp_timer` is already in the component `REQUIRES` list
  ([main/CMakeLists.txt#L7](../main/CMakeLists.txt#L7)) — no build change.

#### 5.1.4 Add the 1-point deadband (B6, D6)

In `battery_sample_if_due()`, after the LUT step and before the jump guard:

1. First valid reading (`current == 255`) → accept.
2. `|raw_pct − current| ≤ 1` → keep `current`, clear any pending jump.
3. `|raw_pct − current| ≤ 6` → accept, clear pending (existing behaviour).
4. Otherwise → existing two-reading confirmation (same direction, within
   ±2 points).

Order matters: the deadband must run first so a ±1 wobble cannot leave the
pending state armed.

#### 5.1.5 Single critical-section commit (hygiene)

The history, index/count, EMA, and pending fields are currently mutated
outside the spinlock; only the copy-out and the final percentage are locked.

- Take the spinlock once around history mutation, then copy the history to a
  local array.
- Run `qsort`/median and the EMA math on locals, outside the lock.
- Commit `s_smoothed_v`, `s_pending_*`, `s_last_displayed_pct`, and
  `s_last_valid_us` in one final critical section.

No behavioural change today (single writer), but it removes the
half-protected state.

### 5.2 `main.c`

- **B8:** check the return of `battery_init()` (log a warning; continue — a
  failed ADC already degrades to `--%`).
- **D1:** immediately after `battery_init()` and **before**
  `wifi_init_sta()`, call `battery_sample_if_due()` once. With D4 the first
  call always samples. The existing 50 ms settle delay is harmless at boot.
- Do **not** add a sample in the clock-untrusted branch (D8).

### 5.3 `battery.h`

Doc-comment updates only (no signatures change):

- `battery_init()` — note the plausibility range and that failure degrades to
  `255`.
- `battery_sample_if_due()` — cadence becomes "at most once per 60 s, first
  call always samples"; note the boot call is intentional.
- `battery_get_percentage()` — document the 15-min stale timeout.

### 5.4 Documentation

- [CLAUDE.md](../CLAUDE.md) §Permanent Never List battery bullet: keep the
  1-point deadband text (now true) and add: plausibility window, ≥12/16
  valid conversions, 15-min stale expiry, monotonic-clock timeout.
- No `PRD.md` change (behaviour-level requirements already satisfied).
- `README.md` "Battery percentage is approximate" caveat remains accurate —
  no change.
- Update `HANDOFF.md` §1 and §3 after the build (workspace rule).

### 5.5 Phase 1a acceptance

- Build passes with no new warnings.
- Boot: footer shows a percentage (not `--%`) before Wi-Fi connects.
- ADC failure path: after 15 min without a valid sample the footer reverts to
  `--%`, and recovers on the next valid sample.
- USB-powered with no battery (or divider disconnected): `--%`, never `0%`.
- No change to ETA/weather/header rendering.

## 6. Phase 1b — time-aware filtering

Behavioural tuning; do this only after Phase 1a is verified on device.

### 6.1 Cadence gate (B4, D4)

Replace `s_cadence_counter` with a monotonic-time gate:

- Sample when `now_us − s_last_sample_us ≥ 60 s`, or on the first call.
- Keep the 50 ms settle delay inside the module.
- Consequence: during OOS the sample interval equals the fetch interval
  (~300 s), not ~600 s. Cost is one ADC burst + 50 ms per cycle — negligible.

### 6.2 Time-aware EMA (B5, D5)

- Store `s_last_sample_us`.
- `dt = now − s_last_sample_us`; `alpha = 1 − expf(−dt / 300.0f)`.
- Clamp `alpha` to `[0.2, 1.0]` as a safety floor/ceiling.
- First sample after boot/reset initialises the EMA directly (existing
  behaviour).
- `math.h`/`expf` cost is once per sample — negligible.

### 6.3 Time-windowed median (D10)

- Store a timestamp per history slot.
- Compute the median over slots younger than **10 min**, always including the
  newest slot.
- With a 60 s cadence this is unchanged (5 slots ≈ 5 min); at night it
  prevents a 25-min-old outlier from dominating.

### 6.4 EMA snap on confirmed jump (B9, D7)

- On the "confirmed" branch (second reading agrees), set
  `s_smoothed_v = median_v` in addition to accepting `raw_pct`.
- Reduces a genuine large step from ~5 samples to 2; no effect on the
  rejection path.

### 6.5 Diagnostic log (recommended)

One `ESP_LOGI` per accepted sample:
`raw=%d mV, median=%.3f V, ema=%.3f V, pct=%u`. At 60 s cadence this is
cheap and makes LUT/divider calibration possible from a serial log.

### 6.6 Phase 1b acceptance

- In service: a bench step from 3.90 V to 3.30 V is accepted after two
  samples (≈2 min), and the displayed value matches the LUT within ±1 point.
- OOS: inject a 5-minute-spaced log run; α and the median window must behave
  the same as the 60 s case (check the diagnostic log).
- No flicker at a fixed 3.75 V ±20 mV input.

## 7. Phase 2 — accuracy calibration (hardware required)

Do not start until Phase 1a/1b are verified.

### 7.1 Divider ratio and offset

1. Power the board from a bench PSU at the battery terminals (or use a
   charged 18650 and measure it).
2. At 3–4 voltages (e.g. 4.10, 3.80, 3.50 V), record the module's calibrated
   millivolt reading from the diagnostic log and the multimeter reading.
3. Fit `V_pack = a · V_adc + b`; replace the hardcoded `×3.0` with `a` and
   add `b`.
4. Verify the residual is < 10 mV across the range.

Expected gain: 1 % resistor tolerances alone can produce ~2 % voltage error,
which is ~5–7 percentage points on the LUT plateau.

### 7.2 LUT calibration for the actual cell

- Log voltage and percentage during one full discharge from 100 % to the
  protection cutoff.
- Adjust the 11 points so each measured plateau voltage maps to a sensible
  state of charge; keep the table monotonic and the endpoints (4.20 V / 3.00 V).
- Re-run the bench sweep from 7.1 to confirm monotonicity.

### 7.3 Charge detection (investigate only)

- The board has a hardware CHG LED and no documented charge-status GPIO
  ([docs/waveshare-pinout.md](waveshare-pinout.md)).
- Check `docs/ESP32-S3-RLCD-4.2-schematic.pdf` for a VBUS/CHG sense line
  usable as a GPIO input. **Do not invent a pin.**
- If none exists, a sustained upward voltage trend is a weak proxy for
  charging; only then consider relaxing the downward-only assumption. No
  charging UI unless the PRD changes.

### 7.4 Temperature compensation (deferred)

- SHTC3 is on the shared I2C bus and already available.
- Li-ion voltage drops at low temperature; a small correction below ~10 °C
  could reduce winter error. Indoor Hong Kong use makes this low priority.

## 8. Verification plan

| # | Test | Method | Pass criterion |
|---|---|---|---|
| T1 | Build | `idf.py build` | PASS, no new warnings |
| T2 | Boot sample | Serial log + footer on first render | Percentage shown before Wi-Fi connects |
| T3 | No battery / open divider | USB only | `--%` (never `0%`) |
| T4 | Stale expiry | Disable sampling (temporary log hook) or let a fault persist | `--%` after 15 min, recovers on next valid sample |
| T5 | Bench sweep | PSU 4.20 → 3.00 V in 0.1 V steps | Monotonic, matches LUT ±1 point |
| T6 | Noise | PSU fixed at 3.75 V ± 20 mV | Displayed value fixed (deadband) |
| T7 | Large step | PSU 3.90 → 3.30 V | 2 samples to accept (Phase 1b), LUT-accurate |
| T8 | OOS cadence | Run through the OOS window with the diagnostic log | Sample interval ≈ fetch interval; EMA behaves time-consistently |
| T9 | Regression | Dashboard, ETA, weather, header | Unchanged |

Initial `idf.py flash`/monitor and on-device checks are the user's step (as
with previous plans).

## 9. Risks and rollback

| Risk | Mitigation |
|---|---|
| Boot sample delays boot | Adds 16 ADC reads + 50 ms — negligible against the 10 s boot target |
| Plausibility window hides a deeply discharged pack (<2.5 V) | The protection circuit cuts before that; `--%` is preferable to a false 0% |
| Time-aware EMA changes responsiveness | τ = 300 s reproduces the current in-service feel; tune τ if needed |
| Median age window drops history at night | Always include the newest sample; 10-min window is a starting point |
| False large jump confirmed twice → visible jump | Existing ±2-point agreement rule still applies; log accepted jumps at debug level |
| Stale timeout hides the value while the clock is untrusted | Boot sample still shows the charge for the first 15 min; acceptable (D8) |

Rollback: each phase is a self-contained commit; reverting restores the prior
behaviour with no API or config change. Phase 1a and 1b touch only
`battery.c`, `battery.h`, and two lines in `main.c`.

## 10. Out of scope

- Coulomb counting / fuel-gauge IC.
- Charging UI or a charge-status indicator (needs a hardware pin and a PRD
  change).
- Deep sleep or changes to the fetch/render cadence.
- Host unit tests (the mapping function could later be extracted for
  testability, but that is not part of this plan).
- Any change to the LUT or the official linear mapping.

## 11. Implementation checklist

Phase 1a:
- [ ] D1 boot sample after `battery_init()` in `main.c`
- [ ] B8 check `battery_init()` return
- [ ] B1 count successful ADC conversions (≥12/16)
- [ ] B2 plausibility window 2.50–4.40 V
- [ ] B3 15-min stale timeout on the monotonic clock
- [ ] B6 1-point deadband before the jump guard
- [ ] B7-related: verify boot percentage appears before Wi-Fi connects
- [ ] Single critical-section commit
- [ ] `battery.h` comments + `CLAUDE.md` bullet
- [ ] Build + T1–T4, T9
- [ ] `HANDOFF.md` §1/§3 update

Phase 1b:
- [ ] D4 time-based 60 s cadence gate (first call samples)
- [ ] D5 time-aware EMA (τ = 300 s)
- [ ] D10 10-min median age window
- [ ] D7 EMA snap on confirmed jump
- [ ] Diagnostic log line
- [ ] Build + T5–T8
- [ ] `CLAUDE.md` §Display Refresh / battery bullet
- [ ] `HANDOFF.md` §1/§3 update

Phase 2 (optional, hardware):
- [ ] Divider ratio/offset fit and code update
- [ ] LUT calibration from a real discharge
- [ ] Charge-status pin investigation (schematic only)
- [ ] Build + full sweep re-verification
- [ ] `HANDOFF.md` §1/§3 update
