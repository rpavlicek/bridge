# Pavlicek System — Mnemonic Cheat Sheet

A focused study guide to unusual (`•`) and easily misremembered auctions in [pav-full.md](pav-full.md), organized by bidding area and distilled into unifying patterns. Item numbers (`#32`, `#38`, etc.) match [pav-full.md](pav-full.md). Throughout, "system on" covers natural `1N` openings and overcalls (`#571`, `#651`), plus `2N` openings, `2♣ → 2N` rebids, and natural `2N` overcalls (`#651`, `#721`, `#762`).

**Auction notation:** `→` separates partner-to-partner calls in uncontested auctions (`3N → 4♣ → ?`); `-` separates full-table calls when opponents act, with enemy calls in parentheses (`3N - (4♥) - ?`, `1N - 3♦ - (X)`).

---

## 1. Smolen (Stayman 3M Rebids & 3N Follow-Ups)

**References:** `#32`–`#33`, `#38`–`#41` (contrast `#34`–`#35`, `#37`, `#91`)

### Memory Strategy: "Bid the 4 to Right-Side the 5"

1. **Trigger:** After `1N → 2♣ → 2♦` (`#32`) or `2N → 3♣ → 3♦` (`#33`), opener has denied a 4-card major.
2. **Bid the 4-card major at the 3-level (GF):**
   - `3♥` (`•`) = **4♥ and 5+♠** (`4+♥` over `2N`)
   - `3♠` (`•`) = **4♠ and 5+♥**
3. **Why:** Hides the 5-card suit so the strong `1N`/`2N` hand declares `3N` (with 2-card support) or `4` of your 5-card major (with 3-card support).

### Overarching Pattern After `3N`: "Transfer Below, or Free Minor = 3 Cards (ST)"

When opener responds `3N` to deny 3-card support for your 5-card major, every 4-level continuation follows one positional rule:

1. **One step below the major = Texas-style transfer to play in `4M`:**
   - `4♦` transfers to `4♥` (after `3♠`, or after `2N ... 3♥` to show **5-5 majors**)
   - `4♥` transfers to `4♠` (after `3♥`)
2. **Any remaining free 4-level minor = `3 cards, ST`** (slam try):
   - `4♣` is never a transfer, so `4♣` is always `3 cards, ST`.
   - `4♦` is free in `1N → 2♣ → 2♦ → 3♥ → 3N` (`#38`), because `1N → 3♦` (`#91`) handles 5-5 majors directly.
   - **One-sided `2N` outlier (`#40`):** `2N → 3♣ → 3♦ → 3♥ → 3N → 4♦` takes over the `5-5` majors transfer slot (since `2N → 3♦` is Jacoby), a path-dependent exception with no mirror over `1N` or after `3♠`.

### At-a-Glance Summary (`#32`, `#33`, `#38`–`#41`)

| Opening + Stayman | Smolen Bid | Shows | After Opener's `3N`: `4♣` | `4♦` | `4♥` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `1N → 2♣ → 2♦` (`#32`, `#38`) | `3♥` | 5+♠, 4♥, GF | 3 cards, ST | **3 cards, ST** | transfer to `4♠` |
| `1N → 2♣ → 2♦` (`#32`, `#39`) | `3♠` | 5+♥, 4♠, GF | 3 cards, ST | transfer to `4♥` | — |
| `2N → 3♣ → 3♦` (`#33`, `#40`) | `3♥` | 5+♠, 4+♥, GF | 3 cards, ST | **transfer to `4♥` (5-5)** | transfer to `4♠` |
| `2N → 3♣ → 3♦` (`#33`, `#41`) | `3♠` | 5+♥, 4♠, GF | 3 cards, ST | transfer to `4♥` | — |

### Watch-Outs (Not Smolen)

- **Opener already showed a major (`2♥`/`3♥`/`3♠`):** Bidding the *other* major at the 3/4 level (`1N → 2♣ → 2♥ → 3♠` `#34`, `2N → 3♣ → 3♥ → 3♠` `#35`, `2N → 3♣ → 3♠ → 4♥` `#37`) is **not** Smolen; it artificially agrees opener's major as a slam try (`• agrees ♥/♠, ST`).
- **One-sided `2♠` checkback (`#34`):** `1N → 2♣ → 2♥ → 2♠` (`•`) asks about 4 spades (`F`) because `2♥` may hold both majors (`#31`). There is no mirror bid after `1N → 2♣ → 2♠` (which denies 4 hearts), and no 3-level checkback after `2N → 3♣ → 3♥` (`#35`, where `3N` signs off with 4 spades and `3♠` agrees hearts).

---

## 2. Minor Suit Stayman (MSS)

**References:** `#71`–`#78` (applies over both `1N` and `2N`, opening or natural overcall)

### Memory Strategy: "Spades Ask Minors; Majors Show Shortness or 5-5 Slam"

1. **Entry (`#71`, `#76`):** Cheapest spade bid (`1N → 2♠`, I+; `2N → 3♠`, GF) shows **5-4+ in the minors** (`4-4` allowed with slam interest).
2. **Opener's `1N` Min/Max Split (`#71`):**
   - **Minimum (`NF`):** stays below `3♥`: `2N` / `3♣` / `3♦`.
   - **Maximum:** bids `3♥` or higher: `3♥`/`3♠` (strength in suit, GF), `3N` (max, NF), `4♣`/`4♦` (max, pure values, GF).
3. **Opener's `2N` Compression (`#76`):** No room for min/max, so `3N` = no fit/wrong values; `4♣`/`4♦` = that minor fit; **`4♥` (`•`) = no 4-card fit, good values**.
4. **Responder's Major Rebids Follow One Rule:**
   - **After `2N`, `3♣`, or `3♥` (`#72`–`#74`):** `3♥`/`3♠` = **shortness** (`GF`, or `ST` after `3♥`). **One-sided paths:** `1N → 2♠ → 3♥ → 3♠` (`#74`) relies on `3♠` fitting between `3♥` and `3N` (no lower `3♥` shortness slot exists if opener bids `3♠`), and `4♥` after `3♥` (`#74`) is a natural 3-card suggestion to play (`NF`).
   - **After `3N` or `4♣` (`#75`, `#77`, `#78`):** **`4♥` (`•`) = at least 5-5 minors, ST** ("Hearts = Huge 5-5 minors"), while `4♣`/`4♦` = `5+ cards, ST`. After `2N → 3♠ → 4♣` (`#78`), `4♦` fits below `4♥` as `5+♦, ST` (a one-sided room advantage of opener holding clubs rather than diamonds).

### Opener's Responses (`#71`, `#76`)

| Auction | `2N` | `3♣` / `3♦` | `3♥` / `3♠` | `3N` | `4♣` / `4♦` | `4♥` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `1N → 2♠` (`#71`) | min, NF | min, NF | strength in suit, GF | max, NF | max, pure values, GF | — |
| `2N → 3♠` (`#76`) | — | — | — | no fit or wrong values | that minor fit | `•` no 4-card fit, good values |

### Responder's Follow-Ups (`#72`–`#75`, `#77`–`#78`)

| Opener Rebid | Minor Bid (`3♣`/`3♦` or `4♣`/`4♦`) | Major Bid (`3♥`/`3♠`) | `3N` | `4♥` | `5♣` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1N → 2♠ → 2N` (`#72`) | `3♣`/`3♦`: 5+, NF; `4♣`/`4♦`: 5+, ST | `3♥`/`3♠`: shortness, GF | sign-off | — | — |
| `1N → 2♠ → 3♣` (`#73`) | `3♦`: 5+, GF; `4♣`: 5-5+, I | `3♥`/`3♠`: shortness, GF | choice of game, NF | — | — |
| `1N → 2♠ → 3♥` (`#74`) | `4♣`/`4♦`: 5+, F (may be orig. I) | `3♠`: shortness, ST | sign-off | 3♥, suggest to play, NF | — |
| `1N → 2♠ → 3N` (`#75`) | `4♣`/`4♦`: 5+, ST | — | — | `•` 5-5+ minors, ST | — |
| `2N → 3♠ → 3N` (`#77`) | `4♣`/`4♦`: 5+, ST | — | — | `•` 5-5+ minors, ST | — |
| `2N → 3♠ → 4♣` (`#78`) | `4♦`: 5+♦, ST | — | — | `•` 5-5+ minors, ST | slam remote, NF |

---

## 3. Shape Bids Over 1N (`3♦` Majors & `3♥`/`3♠` Splinters)

**References:** `#91`–`#94`, `#101`–`#106` (specific to `1N` opening or natural `1N` overcall; off over `2N`, where `3♦`/`3♥` are Jacoby and `3♠` is MSS)

### The `3♦`–`3♥`–`3♠` Shape Ladder (`#21`)

- `1N → 3♦` (`•`) = **5-5+ majors, GF** (`#91`)
- `1N → 3♥` (`•`) = **Splinter** (short ♥, `4-4-4-1` or `5-4-4-0`), **ST** (`#101`)
- `1N → 3♠` (`•`) = **Splinter** (short ♠, `4-4-4-1` or `5-4-4-0`), **ST** (`#102`)

### Shared Patterns Across Both `3♦` and `3♥`/`3♠`

1. **Opener's `3N` = Bad Fit / Minor-Heavy (`NF`):** Over `3♦` (`#91`) it shows extreme minor strength; over `3♥`/`3♠` (`#101`, `#102`) it shows no fit or wrong values.
2. **After `3N`, `4♣`/`4♦` = Minor Slam-Interest Hand:** Over `3♦ → 3N` (`#93`), `4♣`/`4♦` = shortness, ST; over `3♥ → 3N` (`#104`), `4♣`/`4♦` = 5 cards.
3. **If Doubled (`(X)`, `#94`, `#106`):** In `1N - 3♦ - (X)` (`#94`) and `1N - 3♥ - (X)` (`#106`), `Pass` = negative (no ♦ control over `3♦`; no 4+ fit and doubts about `3N` over `3♥`); **`Rdbl` = strong length wanting to play in the doubled suit** (`5+` ♦ over `3♦`; `4+` ♥ over `3♥`); all other bids unchanged.

### `3♦` (5-5+ Majors) Specifics (`#91`–`#94`)

- **Opener's Major Fits (`#91`):** `3♥`/`3♠` = better fit (normal); **`4♥`/`4♠` (`•`) = great fit, both minor aces**.
- **One-sided `3♥ → 3♠` outlier (`#92`):** After `1N → 3♦ → 3♥`, **`3♠` (`•`) = two singletons, ST** (`6-5-1-1` or `5-6-1-1`). Because `3♠` sits between `3♥` and `3N`, this bid exists strictly on the `3♥` path—no `1N → 3♦ → 3♠` follow-up table is defined because no step remains below `3N`. Other `3♥` rebids: `3N` = honors in short suits, NF; `4♣`/`4♦` = shortness, ST; `4♥` = sign-off.
- **After `1N → 3♦ → 3N` (`#93`):** `4♣`/`4♦` = shortness, ST; `4♥` = no slam interest, NF, **correctable**; `4♠` = sign-off.

### `3♥`/`3♠` (3-Suited Splinters) Specifics (`#101`–`#106`)

- **Asymmetric Opener Fit Bids (`#101`, `#102`):** Over `3♥` (`#101`), `3♠`/`4♣`/`4♦` are fit-showing below `4♥`. Over `3♠` (`#102`), `3♠` removes the 3-level fit step, so `4♣`/`4♦` are fit-showing while hearts split asymmetrically into **`4♥` = discouraging slam** vs **`4♠` = good hand** (a one-sided cue step freed because responder is short in spades).
- **One-sided `1N → 3♥ → 3♠` (`#103`):** `3N` = blank honor, NF; `4♣`/`4♦` = control; **`4♥` = void**; `4♠` = minimal ST (NF). This sequence has no `1N → 3♠` mirror because `3♠` is unavailable below `3N` over `1N → 3♠`.
- **After `1N → 3♥ → 3N` (`#104`):** `4♣`/`4♦` = 5 cards; **`4♥` = super Gerber**; `4♠` = 5 spades, NF.
- **After `1N → 3♥ → 4♣` (`#105`):** `4♦`/`4♠` = control; **`4♥` = super Gerber**; `5♣` = minimal ST (NF). (`#104`–`#105` are given for the `3♥` splinter path in `pav-full.md`.)

---

## 4. One Notrump Forcing (`1♥`/`1♠ → 1N`)

**References:** `#231`–`#244` (plus passed-hand limit in `3.17` and Super Gerber rule `#852.1`)

### Scope (1-Liner)

`1♥/1♠ → 1N` shows **6–14 HCP** (rarely less with a fit, denies 4 spades over `1♥`), forcing for 1 round by an unpassed hand; by a passed hand it is limited and opener passes with 12 or less (`3.17`).

### Overarching Patterns

1. **The `1♥ → 1N` Free-Spade Rule (`2♠`/`3♠` `•`):** Because `1♥ → 1N` denies 4 spades, responder repeatedly uses a non-jump or cheap spade rebid artificially:
   - **After `1♥ → 1N → 2♣` (`#233`):** `2♠` (`•`) = `11+`, agrees clubs.
   - **After `1♥ → 1N → 3♣` (`#242`):** `3♠` (`•`) = `11+`, club raise (mirrors `2♠` over `2♣`).
   - **After `1♥ → 1N → 2♥` (`#236`):** `2♠*` (`•`) = `8+`, at least `5-5` minors, `F` (limit bidding follows).
   - **After `1♥ → 1N → 2N` (`#238`) or `3♥` (`#240`):** `3♠` (`•`) = at least `5-5` minors, `GF`.
2. **Responder's Value Jumps — Never Splinters (`#233`–`#236`, `#238`, `#242`–`#243`):**
   - Responder's jump shifts (`•`) **always show values (`13+` over min, `11+` over extras) and fit**, never shortness, and count as shown suits for Super Gerber (`#852.1`).
   - **Which suit they raise:** jumps **below `3N`** raise opener's **second suit** (`3♦`/`3♠` over `2♣` `#233`, `3♥` over `2♦` `#234`); jumps **above `3N`** (`4♦` over `2♣` `#233`, `4♣`/`4♥` over `2♦` `#234`) or **over `2♥`/`2N`/`3m`** raise opener's **first major** (`#235`–`#238`, `#242`–`#243`).

### Opener's Rebids (`#231`–`#232`) — Standard vs. Asymmetric

- **Standard:** `2♣`/`2♦` (or `2♥` over `1♠`) = `13–18` NF; `2M` = `13–15`, `6+M` NF; `2N`/`3M` = `16–18` I; `3m` (or `3♥` over `1♠`) = `19+`, `4+` (rare 3) GF; `3N` = `19+` NF; `4♣`/`4♦` (`•`) = `19+` splinter, `6+M`; `4M` = `19+`, `6+M`.
- **Asymmetric `1♥ → 1N → 2♠` (`#231`):** Not a plain reverse—shows **`17+` with `6+` hearts OR `19+`**, `F` (whereas `1♠ → 1N → 3♥` `#232` is `19+, 4+♥, GF`). Also `1♥ → 1N → 3♠` (`#231`) = `4+♠, 6+♥, GF`.
- **One-sided `1♠ → 1N → 4♥` (`#232`):** Shows **`16–18`, at least `5-5` majors, NF** (has no `1♥` mirror since `1♥ → 1N` denies 4 spades).

### Responder After Opener's Minimum (`#233`–`#236`)

- **Standard baseline:** `2M` preference = `6–10` w/2 or `4–7` w/`3+`, NF; `2N` = `11–12` I; `3N` = `13–14` NF; `3M` = `11–12`, `3M` I; `4M` = `13+`, `3M` NF; new nonjump suit (`2♦`/`2♥`/`3♣`/`3♦`) = `6–10`, `6+` (`5+♥` in `#234`), NF.
- **Minor vs. `2♥` asymmetry:**
  - `1♥ → 1N → 2♣ → 3♣` (`#233`) = `10–12, 5+` (rare 4), **NF**, whereas `1♠ → 1N → 2♦ → 3♦` (`#234`) = `10–12, 5+` (rare 4), **I** (`4m` is `10–12, 6+`, I in both).
  - After `1♠ → 1N → 2♥` (`#235`): `3♥` = `9–11, 4+♥` I; `4♥` = `12+, 4+♥` NF.
  - After `1♥ → 1N → 2♥` (`#236`, 6+♥): `3♥` = `11–12`, **2 hearts** I; `4♥` = `13+` w/2♥ or `11+` w/`3+`; `3♠`/`4♣`/`4♦` (`•`) = `13+` heart raise, values, GF; `2♠*` (`•`) = `8+`, `5-5+` minors, F.

### Responder After Opener Shows Extras (`#237`–`#244`)

| Opener Rebid | Wait / Weak Suit | Value / Fit Jumps (`•`) | One-Sided Outliers & Notes |
| :--- | :--- | :--- | :--- |
| `1♥ → 1N → 2♠` (`#237`) | `2N` = weak/waiting, `F`; `3♣`/`3♦` = `6+`, `F`; `4♥` = `8–10`, NF | `4♣`/`4♦` = `11+`, ♥ raise, values | `3♥`/`3♠` = `10+`, 3 cards, GF; `3N` = `10–12`, NF |
| `1♥ → 1N → 2N` (`#238`) | `3♣`/`3♦` = weak, `6+`, NF; `3♥` = weak sign-off | Jump suit = `11+`, ♥ raise, values | `3♠` (`•`) = `5-5+` minors, GF (one-sided `1♥` slot) |
| `1♠ → 1N → 2N` (`#239`) | `3♣`/`3♦` = weak, `6+`, NF; `3♠` = weak sign-off | Jump suit = `11+`, ♠ raise, values | `3♥` = `5+` hearts, `F` (no `5-5` minors slot) |
| `1♥ → 1N → 3♥` (`#240`) | `4♣`/`4♦` = `6+`, `F` | — | `3♠` (`•`) = `5-5+` minors, GF (one-sided `1♥` slot) |
| `1♠ → 1N → 3♠` (`#241`) | `4♣`/`4♦` = `6+`, `F` | — | `4♥` = `6+` hearts, NF (`3♠` leaves no `5-5` minors slot) |
| `1♥ → 1N → 3♣` (`#242`) | `3♥` = weak/waiting, `2+♥`; `4♥` = `11–12`, `3♥` | `4♦` = `11+`, ♥ raise, values | `3♠` (`•`) = `11+`, ♣ raise; `3♦` = `5+♦`; `4♣` = `6–10, 4+♣` |
| `1♠ → 1N → 3♦` (`#243`) | `3♠` = weak/waiting, `2+♠`; `4♠` = `11–12`, `3♠` | `4♥` = `11+`, ♠ raise, values | `3♥` = `5+♥`; `4♣` = `6+♣`; `4♦` = `4+♦` |
| `1♠ → 1N → 3♥` (`#244`) | `3♠` = weak/waiting, `2+♠`; `4♠` = `11–12`, `3♠` | — | `4♣`/`4♦` = `6+`, `F`; `4♥` = `4+♥` (rare 3) |

---

## 5. Three Notrump Opening (Forcing 9+ Trick 1-Suiter)

**References:** `#561`–`#567` (also `#11` and `5.1`, replacing the abolished `2♣` specific ace ask)

### Scope (1-Liner)

`3N` is forcing and shows a self-sufficient suit with **9+ playing tricks** (typically `11–16` HCP, unlimited; extreme shape if a minor since `3N` is ruled out as a contract).

### Overarching Patterns

1. **Initial Ace-Count Ladder (`#561`) — "1, 0/2, 3" (`4♣` / `4♦` / `4N`):**
   - `4♣` (`•`) = **1 ace**, `F`
   - `4♦` (`•`) = **0 aces (assumed) or 2 aces**, `F`
   - `4♥` / `4♠` = **7+ cards (strong 6), at most 1 ace, NF** (natural sign-off attempt)
   - `4N` (`•`) = **3 aces**, `F` to slam
   *(Mnemonic: odd step `4♣` = 1 ace; even step `4♦` = 0 or 2; `4N` = 3.)*
2. **Opener's Follow-Ups (`#562`–`#565`) — "Cheapest Step = Strength Ask; `4N` = Ace/Key Ask":**
   - **After `4♣` (1 ace, `#562`–`#563`):** `4♦` (`•`) = **strength ask**; `4N` (`•`) = **asks which ace** (responder bids it); any suit (`4♥`/`4♠`/`5♣`/`5♦`) = sign-off.
   - **After `4♦` (0 or 2 aces, `#564`):** `4N` (`•`) = **strength ask** (`3 steps: nothing, something, much` — even opposite 0 aces); any suit = real suit, NF.
   - **2-Ace Reveal (`#564`):** When responder actually holds **2 aces** after `3N → 4♦` and opener signs off in a suit, responder continues by bidding a **non-ace suit** to pinpoint locations (opener then signs off without control there, bids slam, or uses the cheapest other bid as a 3-step strength ask).
   - **One-sided `3N → 4♥ → 4N` (`#565`):** After responder's natural `4♥`, **`4N` = Blackwood** (major key); any other suit = real suit, NF. (`pav-full.md` defines this table for `4♥`; after `4♠`, `4N` sits at the same level above spades rather than below `4♠`.)
3. **3-Step Strength-Ask Reply Ladder (`#563`, `#564`):**
   - After `3N → 4♣ → 4♦` (`#563`): `4♥` (`•`) = nothing extra; `4♠` (`•`) = something extra; **`4N` (`•`) = much extra with ♠A**; **`5♣`/`5♦`/`5♥` (`•`) = much extra with that ace**.
   - After `3N → 4♦ → 4N` (`#564`): 3 steps = nothing, something, much.
4. **Over Interference (`#566`–`#567`) — Step Ace-Counts + Penalty Double:**
   - **Over `(X)` (`#566`):** Double is not a bid, so the structure stays intact with `Pass*` = **0 aces**, no likely tricks (allows opener to stop in `4♣`/`4♦`); `Rdbl` = **1 ace + defensive strength**; other bids unchanged.
   - **Over `(4♥)` (`#567`):** `Pass*` = nondescript (opener always competes at 4-level, optional at 5-level); `Dbl` = **trump stack, penalty**; **`Cheapest suit` = 1 ace**; `Other suit` = natural, NF; **`Cheapest NT` = 2 aces, F**; **`5N jump` = 3 aces, F**.
   - **Inferred extension for `3N - (4♣)` or `3N - (4♦)` (unlisted in `pav-full.md`):** Because `#567` uses generic step terms (`Cheapest suit`, `Other suit`, `Cheapest NT`, `5N jump`) and `Pass*` absorbs `0` aces, the same map applies directly: `Dbl` = penalty; `Cheapest suit` (`4♦` over `(4♣)`, `4♥` over `(4♦)`) = **1 ace**; `Cheapest NT` (`4N`) = **2 aces, F**; `5N` = **3 aces, F**; and remaining unbid suits (`4♥`/`4♠`/`5♦` over `(4♣)`; `4♠`/`5♣` over `(4♦)`) = **natural, NF**. (The trade-off is that `4♥` over `(4♦)` is lost as a natural sign-off.)

### Uncontested Follow-Ups (`#561`–`#565`)

| Auction | Step / Strength Ask | Ace / Key Replies | Sign-Off / Natural |
| :--- | :--- | :--- | :--- |
| `3N → ?` (`#561`) | — | `4♣` = 1 ace; `4♦` = 0 or 2 aces; `4N` = 3 aces | `4♥`/`4♠` = 7+ cards (strong 6), ≤1 ace, NF |
| `3N → 4♣ → ?` (`#562`–`#563`) | `4♦` (`•`): `4♥` nothing, `4♠` something, `4N`/`5♣`–`5♥` much + that ace | `4N` (`•`) = asks which ace | `4♥`/`4♠`/`5♣`/`5♦` = sign-off |
| `3N → 4♦ → ?` (`#564`) | `4N` (`•`) = 3-step strength ask | 2 aces: bid a **non-ace suit** next | `4♥`/`4♠`/`5♣`/`5♦` = real suit, NF |
| `3N → 4♥ → ?` (`#565`) | — | `4N` = Blackwood (major key) | Suit = real suit, NF |

### Interference Follow-Ups (`#566`–`#567` + Inferred `(4♣)`/`(4♦)`)

| Enemy Action | `Pass*` / `Dbl` / `Rdbl` | Ace-Showing Bids | Natural / Other |
| :--- | :--- | :--- | :--- |
| `3N - (X) - ?` (`#566`) | `Pass*` = 0 aces, no tricks; `Rdbl` = 1 ace + defense | *same as `#561`* (`4♣`/`4♦`/`4N`) | *same as `#561`* (`4♥`/`4♠` natural, NF) |
| `3N - (4♥) - ?` (`#567`) | `Pass*` = nondescript; `Dbl` = penalty | `4♠` (`Cheapest suit`) = 1 ace; `4N` (`Cheapest NT`) = 2 aces, F; `5N` jump = 3 aces, F | `5♣`/`5♦` (`Other suit`) = natural, NF |
| `3N - (4♣) - ?` *(inferred from `#567`)* | `Pass*` = nondescript; `Dbl` = penalty | `4♦` = 1 ace; `4N` = 2 aces, F; `5N` = 3 aces, F | `4♥`/`4♠`/`5♦` = natural, NF |
| `3N - (4♦) - ?` *(inferred from `#567`)* | `Pass*` = nondescript; `Dbl` = penalty | `4♥` = 1 ace; `4N` = 2 aces, F; `5N` = 3 aces, F | `4♠`/`5♣` = natural, NF |

---

## 6. Super Gerber (`#851`–`#861`)

**References:** `#851`–`#861`, plus `#36`, `#55`–`#58`, `#104`–`#105`, `#201`–`#203`, `#211`–`#213`, `#222`, `#255`, `#257`, `#291`, `#293`–`#294`

### Preface: Why Super Gerber Trips People Up

In Pavlicek System, Super Gerber (`4♥` or `4♠` asking key cards for a minor) replaces `4N` Blackwood whenever `4N` needs to stay natural as a quantitative or sign-off bid. Responding to Super Gerber uses standard RKC steps (`#854`), so the real mental hurdle is **recognition**: spotting at the table that `4♥` or `4♠` is suddenly an artificial key-card ask overriding a natural suit or control-bid—and remembering the **Corollary (`#851`)** that `4N` on that exact same turn is **natural**.

### The 5-Gate Trigger (`#851`)

**"Four of the highest unshown major"** is Super Gerber when **all five** gates hold:

1. **Opening:** We opened `1♣`, `1♦`, `1♥`, `1♠`, `1N`, `2♣`, or `2N` (excludes weak twos, preempts, `3N` opening, and overcalls).
2. **No weak jump shift:** We did not make a weak jump shift response (`3.12`).
3. **Uncontested by enemy bids:** No opponent has **bid** (`(X)` is not a bid, so Super Gerber stays on after an enemy double).
4. **Minor shown:** At least one minor suit has been shown.
5. **No major fit:** We have not raised or agreed a major suit.

**Key Corollary (`#851`):** Whenever Super Gerber applies, **`4N` is natural** (`1♠ → 2♦ → 3♣ → 4N` = slam invitational, because `4♥` would be Super Gerber).

**Key Minor Suit (`#853`):** Super Gerber always uses a minor key suit in strict priority: (1) **agreed minor** (`♦` if both agreed), else (2) **last shown minor**.

### Which Major Is It? The "Shown Suit" Nuance (`#852` & Addendum)

Normally `4♠` is Super Gerber if `♠` is unshown, and `4♥` is Super Gerber if `♠` was shown and `♥` is unshown. The tricky part is knowing which bids count as **"shown"** (`#852`) and when the **Addendum** flips it:

1. **Four artificial/special bids that DO count as "shown" (`#852`):**
   - **Value jump after `1N` forcing (`#852.1`):** e.g., `1♠ → 1N → 2♦ → 3♥` (`#234`) counts `♥` as shown.
   - **Opener's rebid after inverted minor raise (`#852.2`):** e.g., `1♦ → 2♦ → 2♠` (`#271`) counts `♠` as shown even when `2♠` is a stopper—meanwhile responder's stopper/strength rebid (`3♥` in `#272` / `#851`) is **not** in `#852`, leaving `♥` unshown (`1♦ → 2♦ → 2♠ → 3♥ → 3N → 4♥` = Super Gerber!).
   - **Opener's major rebid after minor-suit Stayman (`#852.3`):** e.g., `1N → 2♠ → 3♥` (`#71`, `#74`) counts `♥` as shown, so `4♥` is natural (`3♥, NF`) and `4♠` is Super Gerber.
   - **Fit-implying rebid by NT bidder, *except* the last unbid major (`#852.4`):** In `1N → 2♦ → 2♥ → 3♣ → 3♠` (`#55`), `♠` is the last unbid major, so `3♠` does **not** count as shown—keeping `4♠` as Super Gerber (`#55`, `#57`).
2. **The "Both Majors Shown" Addendum (`#851`):**
   - If a minor is **raised or agreed**, and **both** majors have been shown (neither raised), **4 of the highest major that did not show five** is Super Gerber.
   - *Example (`#851`):* `1♠ → 2♣ → 2♥ → 3N → 4♣ → 4♥` (`1♠` showed `5+♠`, `2♥` showed `4+♥`, `♣` is agreed → `4♥` is Super Gerber!).

### Recognition Map Across the System

| Auction Pattern | Which Bid Is Super Gerber? | Key Suit (`#853`) | Why / Trap (`#851`–`#852`) |
| :--- | :---: | :--- | :--- |
| `1♣/1♦ → 2N/3N` (`#222`, `#291`) | `4♠` | `♣` / `♦` | Both majors unshown (`4♥` natural ST/slam I) |
| `1♣ → 1♦ → 1N/2N` (`#203`, `#213`) | `4♠` | `♦` (last shown) | Both majors unshown |
| `1♣ → 1♥ → 1N/2N` (`#201`, `#211`) | `4♠` | `♣` | `♥` shown; `♠` unshown |
| `1♦ → 1♠ → 1N/2N` (`#202`, `#212`) | `4♥` | `♦` | `♠` shown; `♥` unshown (`4♠` sign-off) |
| `1♣ → 2N → 3♥` (`#293`) / `1♥ → 2N → 3♦` (`#294`) | `4♠` | `♣` / `♦` | `♠` unshown (`4♠` overrides spade control-bid) |
| `1♠ → 2♦ → 2N` (`#255`) | `4♥` | `♦` | `♠` shown; `♥` unshown (`4♥` overrides heart control-bid) |
| `1♥ → 2♣ → 2♦ → 2N → 3N` (`#257`) | `4♠` | `♦` (last shown) | `♥` shown; `♠` unshown |
| `1N → 2♦ → 2♥ → 3♣ → 3♠/3♦` (`#55`–`#58`) | `4♠` | `♣` | `3♠` not shown per `#852.4` (last unbid major) |
| `2N → 3♣ → 3♥ → 4♣` (`#36`) | `4♠` | `♣` | `3♥` shown; `♠` unshown |
| `1N → 3♥ → 3N` (`#104`) / `1N → 3♥ → 4♣` (`#105`) | **`4♥`** | `♦` (`#104`) / `♣` (`#105`) | Splinter exception: `3♥` promised `4♠` + short `♥`, so `4♥` asks |
| `1♦ → 2♦ → 2♠ → 3♥ → 3N` (`#851`) | `4♥` | `♦` (agreed) | `2♠` shown (`#852.2`); `3♥` not shown |
| `1♠ → 2♣ → 2♥ → 3N → 4♣` (`#851` Addendum) | `4♥` | `♣` (agreed) | Both majors shown, `♣` agreed; `♥` did not show 5 |

### Responses, Follow-Ups & Interference (Compressed, `#854`–`#861`)

- **RKC Steps (`#854`):** `Step 1` = `0/3`, `Step 2` = `1/4`, `Step 3` = `2/5`, `Step 4*` = `2/5 + QOEL` (`*`disallowed if Step 3 is the key minor). Asker can sign off in `4N`, `6N`, or `5–7` of any shown suit.
- **Continuations (`#855`–`#858`):** Asker's `Asking major` = specific king ask (confirms 5 KC + QOEL); `Unshown suit*` = QOEL ask (`*`or agreed/shown suit if responder showed 4/5 KC); `5N` = choice of slam, `F`. Over QOEL/king ask, `Key suit` = denies (`no QOEL` / `no king`), `5N` = `QOEL` w/no king (or king in asking major), `Other suit` = that king.
- **Over `(X)` (`#859`):** `Pass*` (`•`) = no control in doubled major (asker can `Rdbl` to re-ask); other bids (`•`) = normal steps with control in doubled major.
- **Over Enemy Bid (`#860`–`#861`):** Below 6 of key suit = **DOPI** (`Dbl` = `0/3`, `Pass` = `1/4`, `Cheapest` = `2/5`, `Next*` = `2/5 + QOEL` unless cheapest is key suit); at/above 6 of key suit = **DEPO** (`Dbl` = `0/2/4`, `Pass` = `1/3/5`).

### System Take: Ambiguities, Gaps & Practical Anchors

1. **The `1N → 3♥` Splinter Exception (`#104`, `#105`) vs. `#851`:** Strictly reading `#851.4` ("shown at least one minor") and `#851` ("highest unshown major"), `1N → 3♥ → 3N` (`#104`) has neither minor explicitly bid yet, and `4♠` is unbid—yet `#104` makes `4♥` Super Gerber (`4♠` = 5♠, NF). Practically, a `3♥` splinter treats short `♥` as unshown, `4♠` as promised (`4-4-4-1`/`5-4-4-0`), and both minors as implied (making `♦` the key suit under `#853` in `#104` and `♣` in `#105`). Note that `pav-full.md` omits the `1N → 3♠ → 3N`/`4♣` tables; by analogy `4♠` would be Super Gerber, though unconfirmed in `#102`–`#105`.
2. **Inverted-Minor Asymmetry (`#852.2` vs. `#271`–`#272`):** `#852.2` defines *opener's* rebid after an inverted raise as "shown" while omitting *responder's* `3♥`/`2♠`/`3♣` strength/stopper bids (`#272`). That is why `1♦ → 2♦ → 2♠ → 3♥ → 3N → 4♥` (`#851`) uses `4♥` as Super Gerber—if you treat `3♥` as natural (`good 3, F` per `#272`), it still leaves the impression of a shown suit unless you anchor strictly to `#852.2` (opener's rebid counts; responder's does not).
3. **`1N → 2♦ → 2♥ → 3♣ → 3♦` (`#55`) Key-Suit Tension:** `#852.4` treats a NT bidder's fit-implying rebid as "shown" unless it is the last unbid major. Over `1N → 2♦ → 2♥ → 3♣` (`#55`), opener's `3♦` implies a **club** fit (artificial). If `#852.4` makes `3♦` a "shown minor", `#853.2` ("Last shown minor") could misread `♦` as the key suit over `♣`—whereas logically `♣` (responder's actual minor) is the intended key suit (`#56` uses `4♦` for the same club-fit strength over `2N`).
4. **MSS (`#75`, `#77`) `4♥` Conflict:** After `1N → 2♠ → 3N` (`#75`) or `2N → 3♠ → 3N` (`#77`), `4♥` (`•`) is explicitly defined as **5-5+ minors, ST**—not Super Gerber—because `2♠`/`3♠` was artificial (so `♠` remains the highest unshown major).
5. **Mental Shortcut at the Table:** Ask three questions before bidding `4♥`/`4♠` or `4N` in any minor-oriented or 2-over-1/NT-rebid auction: *(a) Did we open normally and avoid a major fit/weak jump shift/enemy bid? (b) Was any minor shown? (c) Which major has never been naturally promised (or lacked 5 if both were shown with a minor fit)?* If yes, that `4M` is Super Gerber—even when it looks like a slam control-bid—and `4N` stays natural.

