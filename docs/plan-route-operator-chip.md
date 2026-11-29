# Plan: Operator chip on the bus-stop line (Col 2)

> Add a boxed operator label — `KMB` or `Citybus` — at the **left of the
> bus-stop line in Col 2**, with the bus-stop name following it to the right.
> 12 px glyphs (`u8g2_font_profont12_mf`), 1 px rectangular frame, 2 px vertical
> / 3 px horizontal padding, fit-to-content, 8 px gap to the stop name. The chip
> is vertically centred on the stop text. Col 1, Col 3, the header and the
> footer are untouched.
>
> **Revision 2 (2026-09-10).** Revision 1 placed the chip beneath the route
> number in Col 1. The user moved it to Col 2. See §6.7 for what that voids.

---

## 1. Confirmed Decisions

| # | Decision |
|---|---|
| D1 | **Label text**: `kmb` → `KMB`, `citybus` → `Citybus` (brand casing, not the raw `CTB` token). |
| D2 | **Placement (rev 2)**: on the **bus-stop line in Col 2**, as the left-most element — chip first, then the bus-stop name. |
| D3 | **Chip→name gap**: **8 px**. Chip is **vertically centred on the stop text's ink box**, not baseline-aligned. |
| D4 | **Horizontal anchor**: chip's left edge at `COL_INFO_X` (92) — the same left edge as the destination line above it. |
| D5 | **Frame**: 1 px stroke, **2 px vertical / 3 px horizontal padding inside the frame**, fit-to-content. |
| D6 | **Design-system exception**: the 1 px box inside a data row knowingly overrides design.md §6 (2 px minimum stroke; "no box borders") — a deliberate exception, not an oversight. |
| D7 | **Scope**: rendering-level only — **no behavioural change** to fetch, parsing, ETA maths, weather, battery, Wi-Fi, RTC, page logic, or `routes.json`. Requires one pass-through field in `route_data_t` and assignments in `main.c` (accepted, O1) — see §6.1. |
| D8 | **Mockup**: `mockup.html` is the approved visual reference (already updated to rev 2); previewed at http://localhost:8000/mockup.html. |
| D9 | **Field name**: `operator_name` — avoids the C++ keyword `operator`, since the project ships `.cpp` components (from O3). |
| D10 | **Mockup correction**: after the on-device build confirms a 16 px chip, correct `mockup.html`'s chip from 18 px to 16 px (from O4). |
| D11 | **Drop order (confirmed, from O5)**: the bus-stop name is primary content; the chip is secondary. If the stop name cannot fit alongside the chip, **drop the chip for that row**, never degrade or truncate the stop name. Mirrors the header's "time always wins over weather" precedent. |

**Void from revision 1:** the Col 1 two-line block, the ~10 px upward shift of
the route number (old D2/D10), and the chip-vs-Col-1-boundary guard. Col 1
returns to exactly its current code.

---

## 2. Current State Analysis

### 2.1 The operator value already exists — but not in the display layer

- `routes.json` already carries `"operator": "KMB"` / `"CTB"` per route ([routes.json](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/spiffs_data/routes.json#L5-L31)). **No config change is needed.**
- [route_config.c](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/route_config.c#L34-L44) `normalise_operator()` maps `"KMB"` → `"kmb"` and `"CTB"` → `"citybus"`. An unrecognised operator causes the route to be **skipped at load** ([route_config.c](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/route_config.c#L55-L64)) — every route reaching the screen already has a valid, normalised token.
- [route_config.h](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/route_config.h#L16-L23) `route_config_t.operator` — `char[OPERATOR_LEN]` (8), documented `"kmb" or "citybus"`.
- The same token contract is duplicated in [eta_fetcher.h](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/eta_fetcher.h#L6-L7) as `KMB_OPERATOR` / `CTB_OPERATOR`.
- **The display layer never receives it.** [route_data_t](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.h#L46-L53) holds only `route_num`, `dest_zh`, `stop_zh` and three ETA epochs. [render_route_row()](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.c#L165-L181) has no operator parameter.

**Consequence:** the operator string lives in `s_pages` (file-scope `static` in main.c) and reaches `display.c` only via `route_data_t`. The chip **cannot** be implemented entirely inside `display.c` — see §6.1.

### 2.2 Col 2 geometry as it stands

- Row band: `ZONE_ROW1_Y` 36, `ZONE_ROW_H` 81, `ZONE_ROW_GAP` 1 ([display.h](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.h#L15-L23)).
- Col 2 starts at **fixed** `COL_INFO_X` = 92 and owns the width budget `COL2_AVAIL_W = 400 − 120 − 92 − 8 = 180` ([display.h](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.h#L26-L29), [display.c](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.c#L145)).
- Col 2 content is a **two-line block**, vertically centred: destination (top), then bus-stop name (bottom), separated by a 4 px gap ([display.c](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.c#L206-L251)).
- **Both lines share the same 180 px budget** today — each is measured against `COL2_AVAIL_W` independently ([display.c](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.c#L186-L204)).
- **Stop-name shrink chain**: `zhhk_stop_20 → helvR10_tr → helvR08_tr`; the loop picks the first font whose measured width fits ([display.c](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.c#L157-L163)).
- Col 1 and Col 3 are independent of Col 2's content. **Col 1 is unchanged by this work.**

### 2.3 Measured font metrics

| Font | ascent | descent | ink height (`ascent − descent`) | Notes |
|---|---|---|---|---|
| `u8g2_font_profont12_mf` (chip label) | 8 | −2 | **10** | monospace, from the header in `u8g2_fonts.c` |
| `u8g2_font_zhhk_stop_20` (stop name) | 15 | −5 | **20** | from the header in `u8g2_font_zhhk_stop_20.c` |

The stop font's header comment records `Glyphs: 27942/42220`, `BBX Build Mode: 0`.
CJK glyphs are **full-width ≈ 1 em = 20 px** at this 20 px font size.

> **Cross-check that anchors this number:** the longest stop names in
> `routes.json` are 6 glyphs ≈ 120 px, and they render correctly today inside
> the 180 px budget at `zhhk_stop_20`. That is only possible if the CJK advance
> is ≈ 20 px, not ~40 px. So 20 px/glyph is the reliable figure to plan against.

### 2.4 Row fit arithmetic (chip on the bus-stop line)

```
Chip (profont12_mf, ink height 10)
  chip_h      = 10 + 2*2 padding + 2*1 frame        = 16
  chip_w      = GetStrWidth(label) + 2*3 + 2*1
                KMB      : 18..21 + 8               = 26..29
                Citybus  : 42..49 + 8               = 50..57

Stop line (bottom line of Col 2)
  chip_x      = COL_INFO_X                          = 92
  stop_x      = 92 + chip_w + 8                     = 126..157
  stop_budget = 180 - chip_w - 8                    = 143 (KMB) / 115 (Citybus)

Vertical
  stop ink height 20  >=  chip_h 16
  => stop line height is still governed by the stop text (20)
  => combined_h, block_top and the stop baseline are UNCHANGED
  => chip_y = stop_line_top + (20 - 16)/2           = +2
```

**Vertical: no change at all.** Because the 16 px chip is shorter than the 20 px
stop text, the two-line block keeps its current height and position. The route
number, the destination line and the ETAs do not move.

**Horizontal: this is where the change bites.** The chip and the stop name now
compete for the same 180 px, and the chip takes its share **only on that line**.

### 2.5 Current `routes.json` vs. the new budget

| Row | Stop name | Glyphs | Width ≈ | Operator | Chip | Budget | Fits? |
|---|---|---|---|---|---|---|---|
| 30X | 荃灣大河道 | 5 | 100 | KMB | 26–29 | 143 | yes |
| 238X | 海濱花園總站 | 6 | 120 | KMB | 26–29 | 143 | yes |
| 930X | 聯仁街 | 3 | 60 | Citybus | 50–57 | 115 | yes |
| 49X | 荃灣橫龍街 | 5 | 100 | KMB | 26–29 | 143 | yes |
| A31 | 荃灣馬頭壩道 | 6 | 120 | KMB | 26–29 | 143 | yes |
| 33B | 荃灣聯仁街 | 5 | 100 | KMB | 26–29 | 143 | yes |
| 33 | 荃灣聯仁街 | 5 | 100 | KMB | 26–29 | 143 | yes |

**Every row in the current config still fits** — the 6-glyph names all happen to
be on KMB rows, where the budget is 143 px.

The failure case is **6+ glyph CJK stop name on a `Citybus` route**: 120 px of
name against a 115 px budget — **5 px short**. It does not occur in the current
`routes.json`, but the margin is thin and a future config could trip it.

### 2.6 The ASCII-only fallback hazard in the stop shrink chain

The stop chain's fallbacks (`helvR10_tr`, `helvR08_tr`) are **ASCII-only** — they
contain no CJK glyphs. For a CJK string, `u8g2_GetUTF8Width` measured against
those fonts does not represent real rendered width, so the "first font that fits"
loop can select an ASCII font for a CJK name, which then renders as missing
glyphs.

This is a **pre-existing latent bug**, currently unreachable because the CJK
names fit the 180 px budget at `zhhk_stop_20` and the loop short-circuits on the
first font. Reducing the effective budget by the chip's width makes it
**reachable**. This plan fixes it as part of the change (§4.2) — see §6.4.

### 2.7 Call sites that must stay in sync

| Location | Role |
|---|---|
| [main.c:481-483](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/main.c#L481-L483) | Live path — copies static fields into the inactive buffer each fetch cycle. |
| [main.c:890-908](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/main.c#L890-L908) | Boot path — seeds **both** buffers before the first fetch. |
| [main.c:459-478](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/main.c#L459-L478) | Stale-preserve path — touches **ETAs only**; static fields are re-copied at 481-483, so no operator handling needed. |
| [main.c:783-786](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/main.c#L783-L786) | `render_dashboard()` call. |
| [display.c:402-404](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.c#L402-L404) | The **only** caller of `render_route_row()`. |
| [display.c:430-441](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.c#L430-L441) | `DISPLAY_TEST` — constructs `route_data_t` with designated initialisers. |

`u8g2_DrawFrame()` exists in the vendored u8g2 ([u8g2.h](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/components/u8g2/u8g2.h#L1910)).

---

## 3. Design Specification (what the chip is)

| Attribute | Value |
|---|---|
| Label strings | `kmb` → `KMB`; `citybus` → `Citybus` |
| Font | `u8g2_font_profont12_mf` (12 px, regular — design.md §2's 12 px font) |
| Frame | 1 px rectangle, `u8g2_DrawFrame()`, draw colour 1 (black) |
| Padding | 2 px top/bottom, 3 px left/right **inside** the frame |
| Size | `w = GetStrWidth(label) + 8`, `h = 16` (fit-to-content) |
| Position | chip x = `COL_INFO_X` (92); y = stop-line top + 2 (centred on the 20 px stop ink box) |
| Line order | chip, 8 px gap, then the bus-stop name |
| Missing/unknown token | Draw nothing, and give the stop name the full 180 px |
| If the stop name can't fit | Drop the chip for that row (D11) |

---

## 4. Proposed Changes

### 4.1 `main/display.h`
- Add one field to `route_data_t`: `const char *operator_name;` (D9 — deliberately **not** `operator`). Holds the **normalised token** (`"kmb"` / `"citybus"`), pointing into `s_pages` static storage — the same lifetime pattern as the existing `route_num` / `dest_zh` / `stop_zh` pointers.
- Add one parameter to `render_route_row()`: `const char *op` (after `route_num`).

### 4.2 `main/display.c` — Col 2 bus-stop line only
- Add a file-static helper `operator_label(const char *token)` returning `"KMB"`, `"Citybus"`, or `NULL`. All token→label mapping lives here; the stored data stays a machine token.
- Add a small helper to test whether a string is pure ASCII (`< 0x80` bytes) — used by the fallback guard below.
- **Bus-stop line becomes a horizontal group** at the existing `stop_bl` baseline:
  1. Resolve the label and compute `chip_w` (`0` if no label). Resolve the gap (`0` if no chip).
  2. Compute `stop_budget = COL2_AVAIL_W − chip_w − gap`.
  3. **Font selection** — same shrink-chain loop, but measured against `stop_budget`, and with the new eligibility rule: **ASCII-only fallback fonts may only be chosen when `stop_zh` is pure ASCII**. If no eligible font fits `stop_budget`:
     - **Drop the chip for this row** (D11): set `chip_w = 0`, `gap = 0`, recompute `stop_budget = COL2_AVAIL_W` and re-run the selection. Log once.
  4. Draw the chip (if any) at x = `COL_INFO_X`, vertically centred on the stop ink box; then draw the stop name at `COL_INFO_X + chip_w + gap` with the existing "往"-style left alignment convention already used at that baseline.
- Keep the destination line's font selection exactly as today (still the full 180 px — only the stop line carries the chip).
- Extend the existing stop-name diagnostic log ([display.c:231-234](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/display.c#L231-L234)) to print `stop_budget`, `chip_w` and whether the chip was dropped — this is what §5 verification reads.
- `render_dashboard()`: pass `routes[i].operator_name` through to `render_route_row()`.
- `DISPLAY_TEST`: give the three sample routes operator tokens (`kmb`, `kmb`, `citybus`) so the test exercises both chip widths.
- **Nothing else changes** — not `render_header()`, `render_footer()`, `render_divider()`, Col 1, Col 3, the dividers, or the block/vertical arithmetic (which is untouched per §2.4).

### 4.3 `main/main.c` — pass-through plumbing only (see §6.1)
- [main.c:481-483](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/main.c#L481-L483): add `s_route_buf[inactive][p][i].operator_name = s_pages[p].routes[i].operator;`
- [main.c:890-908](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/main.c#L890-L908): set `.operator_name` in **both** the populated and the blank-row branches (`""` for blank) — otherwise rows show no chip until the first fetch completes.
- No other change: no logic, control flow, timing or task changes.

### 4.4 Not changed
- `routes.json` — already contains `operator` (D7). The source key keeps its name; only the new struct field is `operator_name` (D9).
- `route_config.c` / `route_config.h` — parsing and normalisation already correct.
- `eta_fetcher.c` / `http_util.c` / `weather_hko.c` / `battery.c` / `button.c` / and `main.c`'s fetch, page and power logic.
- Col 1 (route number), Col 3 (ETAs), header, footer, dividers, the fixed 3-slot grid, and the Col 2 **vertical** block arithmetic.
- `PRD.md` — no functional requirement covers a per-row operator label.

### 4.5 Documentation
- `design.md`: §2 typography table (new 12 px operator-label row); §3 rule 2 Col 2 (describe the chip leading the bus-stop line, the 8 px gap and the drop order); §6 (record the deliberate 1 px box exception per D6); §7 checklist (one new item).
- `CLAUDE.md`: new/extended section covering the operator chip, the token→label mapping, and the Col 2 budget arithmetic.
- `HANDOFF.md`: update §1 / §3 after the verified build.

---

## 5. Verification

1. `idf.py build` — expect PASS, no new warnings.
2. `idf.py -DCMAKE_C_FLAGS="-DDISPLAY_TEST=1" build` — compile-verifies the updated `DISPLAY_TEST`.
3. **Serial log check (before eyeballing the panel):** confirm from the extended stop-name log that no row reports a *dropped* chip and that every stop name still resolves to `zhhk_stop_20`. If a row does shrink, the budget arithmetic in §2.5 is wrong and the config needs a look.
4. On-device (you flash): page 1 shows `KMB` before `荃灣大河道` and `海濱花園總站`, and `Citybus` before `聯仁街`; page 3's single row shows its chip; blank slots show no chip and no frame; Col 1, the destination line, the ETA column, the header, the footer and both dividers are visually unchanged from today.
5. Visual reconciliation (D10): compare against `mockup.html`, confirm the chip measures **16 px** tall, then correct the mockup's chip height 18 px → 16 px.

---

## 6. Self-Critical Review

### 6.1 The "display-only, no touch on other logic" constraint is still not literally achievable

Unchanged from revision 1, and still the most important structural finding. The
operator string lives in `s_pages`, `static` inside `main.c`; `display.c` has no
access to it and no way to derive it. The feature therefore requires:

- one new field in `route_data_t` (a display-layer struct, but declared in `display.h`),
- three assignments in `main.c` (two buffers + the live copy).

**How the plan keeps the spirit of D7:** the `main.c` edits are pure pass-through — no branch, arithmetic, timing, task or I/O behaviour change. The alternative (a getter exporting `s_pages`, or `display.c` reaching into config) would invert the data flow and couple the renderer to the config module.

**Honest verdict:** a display-rendering change plus one field of plumbing — *not* confined to `display.c`. D7 is stated as "no behavioural change outside rendering" (O1, accepted).

### 6.2 Duplicated operator-token contract (maintainability risk)

The `"kmb"` / `"citybus"` tokens now live in three places: `normalise_operator()` (route_config.c), `KMB_OPERATOR`/`CTB_OPERATOR` (eta_fetcher.h), and the new `operator_label()` in display.c. Reusing `eta_fetcher.h`'s macros would couple the renderer to the HTTP fetcher — a layering violation for two string constants.

**Recommendation:** accept the duplication in `operator_label()`, with a comment naming both existing definitions. Low risk (2 fixed strings), but it should be visible rather than silent.

### 6.3 The Col 2 width budget is the real cost of this design (rev 2's headline finding)

Moving the chip into Col 2 puts it in direct competition with the bus-stop name
on the **same line, same 180 px**. Concretely, `Citybus` costs the stop name
**~58 px** (57 px chip + 8 px gap), cutting its budget from 180 px to 115 px.

- With today's `routes.json` nothing breaks (§2.5) — but only by luck of
  assignment: the 6-glyph names are all on KMB rows (143 px budget).
- The margin is ~5 px. A single 6-glyph CJK stop name on a Citybus route, or a
  seventh glyph anywhere on a Citybus route, tips it over.

**Mitigation:** the drop order in D11 keeps the stop name intact and sacrifices
the chip instead. This is the same priority rule the header already uses (time
beats weather) and the same reasoning design.md §6 gives for never truncating
text. The cost is that the operator label becomes *conditional* — it is not
guaranteed to appear on every row.

**This is a design trade-off, not a bug, and it is now settled (O5 → D11): the chip is dropped for that row.** The alternative — always showing the chip and letting the stop name shrink — cannot work, because there is no smaller CJK stop font in the chain (see §6.4).

### 6.4 The ASCII-only fallback hazard becomes reachable (pre-existing latent bug)

Today the stop chain can only settle on a font that genuinely fits, because the
CJK names fit `zhhk_stop_20` and the loop short-circuits on the first entry.
Shrinking the budget removes that safety: the loop may fall through to
`helvR10_tr`, measure a CJK string against a font with no CJK glyphs, get a
meaningless width, and select it — producing a stop name rendered as missing
glyphs. That is **not** a cosmetic shrink; it is a broken render.

**Fix included in §4.2:** ASCII-only fallbacks are only eligible for pure-ASCII
strings. On top of that, the drop order (D11) prevents the budget from being the
trigger in the first place. I deliberately did **not** propose adding a smaller
CJK stop font: generating and flashing another ~1.6 MB font is out of proportion
to this feature and is listed as out of scope.

### 6.5 The mockup and the firmware will not match pixel-for-pixel

| | Mockup (`mockup.html`) | Firmware (this plan) |
|---|---|---|
| Chip height | 18 px (CSS 12 px line box + 4 padding + 2 frame) | **16 px** (10 px u8g2 ink box + 4 padding + 2 frame) |
| Label advance | Courier New ≈ 7.2 px/char (`Citybus` ≈ 50 px) | profont12 ≈ 6–7 px/char (≈ 42–49 px) |
| Stop-name overflow | clipped (`overflow: hidden`) | font-shrink chain, then chip dropped |

Two of these favour caution and one does not:

- The chip is **wider** in the mockup → conservative for chip fit.
- The mockup is **2 px too tall** → not a faithful height reference; corrected in D10.
- The mockup **clips** the stop name where firmware shrinks/drops → the browser
  preview will look **tidier than the panel**. Do not treat a clean mockup as
  evidence that the budget is fine; §5 step 3 is the check that counts.

### 6.6 Smaller items, checked and cleared

- **Blank rows (pages with 1–2 routes)**: the chip is drawn inside `render_route_row()`, called only when `i < route_count`. Blank slots stay empty and the dividers are untouched. No change needed.
- **Pointer lifetime**: `route_data_t.operator_name` points into `s_pages` static storage — identical to the existing `route_num` / `dest_zh` / `stop_zh` pointers. Safe.
- **Boot gap**: if the seed at [main.c:890-908](file:///Users/alanlee/Documents/trae_projects/hkbus-eta-rlcd/main/main.c#L890-L908) is missed, rows render without a chip until the first fetch cycle. Called out in §4.3 because it is easy to overlook.
- **Vertical layout**: verified unchanged — the 16 px chip is shorter than the 20 px stop ink box, so `combined_h`, `block_top` and the stop baseline are all identical to today (§2.4). This is why rev 2 is a smaller change than rev 1 on the vertical axis.
- **Destination line**: still has the full 180 px; the chip does not touch it.
- **`operator` is a C++ keyword**: no C++ translation unit includes `display.h` today (verified — only `display.c` and `main.c`, both C). Resolved by naming the field `operator_name` (D9).
- **Fonts / binary size**: `profont12_mf` is already linked; no new font data.
- **Refresh cost**: one extra frame plus one extra short string per row — negligible against the 10 s render cadence.
- **Thread safety**: written into the inactive buffer by `eta_fetch_task`, read via the swapped index by `display_task`; adding a field does not alter the swap discipline.

### 6.7 What revision 2 voids, and the one thing it gains

Void: the Col 1 two-line block, the block-height arithmetic, the ~10 px route-number shift (old D10/O2), and the guard against the chip crossing into Col 2. **Col 1 is now completely untouched by this feature.**

Gained: the change is *simpler* vertically than rev 1 — because the chip is
`max()`-fitted inside an existing line whose text is taller than the chip, there
is **no vertical layout change at all**. The entire risk moved to the horizontal
axis, where it is now concentrated on one line and one budget (§6.3).

---

## 7. Open Decisions — All Resolved

All five decisions were resolved on 2026-09-10. O5 was the last one outstanding and is settled in favour of D11. **No open items remain.**

| # | Question | Outcome |
|---|---|---|
| O1 | Accept that `main.c` + `display.h` are touched for pass-through plumbing, and restate D7? | **Accepted.** D7 restated in §1; §6.1 kept. |
| O2 | Accept the ~10 px upward shift of the route number? | **Void (rev 2).** Col 1 is no longer touched, so there is no shift. |
| O3 | Field name `operator` vs `operator_name`? | **`operator_name`** (D9). Reflected in §4.1 / §4.2 / §4.3. |
| O4 | Correct `mockup.html`'s chip height 18 → 16 px after flashing? | **Yes** (D10); §5 step 5 and §6.5. |
| **O5** | **When a CJK stop name cannot fit alongside the chip, drop the chip (keeping the name intact), or keep the chip and accept a degraded name?** | **Drop the chip — confirmed** (D11). The stop name is primary, the chip is secondary; mirrors the header's time-beats-weather rule and design.md's no-truncation rule. |

On O5 there was no third option: with only one CJK stop font in the chain, "keep
both" is not achievable without generating new font data (§6.4). The plan is
**ready to implement**.

---

## 8. Out of Scope

- No change to fetching, parsing, direction filtering, ETA computation, weather, battery, Wi-Fi reconnect, RTC, light sleep, DFS, page toggle, or `routes.json`.
- **No new font and no font regeneration** — in particular, no smaller CJK stop font to relieve the §6.3 budget pressure.
- No change to Col 1, Col 3, the header, the footer, the dividers, the fixed 3-slot grid, or the Col 2 vertical block arithmetic.
- No colour, dithering, icons or animation — design.md §1 / §6 still govern.
- No PRD change unless you want the operator label recorded as a requirement.
