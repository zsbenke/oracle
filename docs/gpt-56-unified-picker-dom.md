# GPT-5.6 unified Intelligence picker — observed DOM (2026-08-02)

Captured from a live signed-in ChatGPT Pro account (WebKit, chatgpt.com), reproducing the `gpt-5.6-sol` browser-mode failure:

```text
ERROR: Unable to find model option matching "GPT-5.6 Sol" in the model switcher.
Available: Instant5.5, Medium, High, Extra High, Pro, GPT-5.6 Sol.
```

## Structure

Composer pill (opens the picker):

- `<button>` text `Pro`, `aria-haspopup="menu"`, **no `data-testid`**.

Intelligence menu (radix, **no `data-testid` on the menu or any item** — every `model-switcher-*` testid is gone):

| role          | text          | attributes                                                       |
| ------------- | ------------- | ---------------------------------------------------------------- |
| menuitemradio | `Instant5.5`  | `aria-checked=false`                                             |
| menuitemradio | `Medium`      | `aria-checked=false`                                             |
| menuitemradio | `High`        | `aria-checked=false`                                             |
| menuitemradio | `Extra High`  | `aria-checked=false`                                             |
| menuitemradio | `Pro`         | `aria-checked=true`                                              |
| menuitem      | `GPT-5.6 Sol` | `aria-haspopup=menu`, `data-has-submenu=""`, `data-state=closed` |

Hovering the `GPT-5.6 Sol` trigger (`data-state` → `open`, `aria-expanded=true`) mounts a second `role=menu` containing **base-model radios**:

| role          | text          | attributes           |
| ------------- | ------------- | -------------------- |
| menuitemradio | `GPT-5.6 Sol` | `aria-checked=true`  |
| menuitemradio | `GPT-5.5`     | `aria-checked=false` |
| menuitemradio | `GPT-5.3`     | `aria-checked=false` |
| menuitemradio | `o3`          | `aria-checked=false` |

## Semantics change

- The Intelligence tiers (`Instant 5.5`, `Medium`, `High`, `Extra High`, `Pro`) are **effort levels of the current base model**, not models.
- The `GPT-5.6 Sol` submenu is the **base-model picker** (with legacy models).
- Therefore **`Pro` in the composer pill no longer implies the GPT-5.5 Pro model**. `GPT-5.6 Sol` base + `Pro` effort is the "Sol Pro" state — the pill legitimately reads `Pro` while Sol is selected.

## Why 0.16.1..68b8c51 fails

`src/browser/actions/modelSelection.ts` encodes the old semantics: a visible `Pro` composer pill while targeting the `sol` variant is treated as "wrong model still selected". Guards at (as of 68b8c51) `buttonMatchesTarget`, `composerSignalMatchesTarget`, `canTrustSelectedOption`, `configuredSelectionMatchesTarget`, and `assertResolvedModelSelection` all reject Sol+Pro combinations, so selection loops until `MAX_WAIT_MS` and surfaces `option-not-found` — even though the Sol submenu radio is already `aria-checked=true`.
