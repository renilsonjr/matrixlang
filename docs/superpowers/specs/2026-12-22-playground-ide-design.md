# The Construct as one screen — the playground redesign

Status: **Proposed. Nothing is implemented.** Umbrella spec: five phases, one
PR each, each phase getting its own short plan before code.
Inputs: `site/index.html`, `site/playground.js`, `site/glue.py`,
`site/style.css` as of `a5bb3bc` (#151, the front page is the playground);
`site/tests/playground.test.mjs` and `site/tests/dom.mjs` (the id contract);
`site/checks/no_semantics.py` and `key_handling.py` (the gates); the earlier
playground specs, two of whose decisions this one reverses on purpose (§9).

#151 put the playground on the front page. It did not change what the
playground *is*: one tall column — output canvas, **Describe a program**,
**Or paste Python**, **MatrixLang**, **Show glyphs**, **Input**, **Run it** —
with Operator collapsed underneath. Using it on the live site, every problem
below was hit in one session of writing a program and running it.

## The problems

| # | Problem | Where it bites |
| --- | --- | --- |
| P-1 | **Code and result are never on screen together.** At desktop width the canvas sits about two screens above **Run it**. | Every run. EF-7 recorded this as an accepted cost; it is the main one. |
| P-2 | **Four ways to get code, four boxes.** Scribe, Python, Operator and the editor each have their own input and button, and nothing says they are alternatives. | #107 and #111 — code pasted into Scribe — were this, twice. |
| P-3 | **Two input mechanisms.** A pre-filled `#program-input` box *and* an `#answer-row` that appears mid-run. A reader has to learn when each applies. | Every program that uses `jackin`. |
| P-4 | **Output exists only as falling glyphs.** Reading what `trace` printed means toggling the cascade to Latin and catching it as it falls. | Every run whose output matters more than its look. |
| P-5 | **The glyph face is a second copy below the editor**, not a view of the same program. The project's thesis — two faces of one tree — is shown as two boxes. | Show glyphs. |
| P-6 | **Errors have no place in the code.** A string `[line 4, column 11] …` lands in `#miss`; the reader counts lines. | Every parse and runtime error. |
| P-7 | **Examples cannot be opened.** The Examples tab renders them; none can be loaded into the editor and run. | The first thing a newcomer wants to do. |

## Decisions

| # | Question | Decision |
| --- | --- | --- |
| IDE-1 | Shape | **One screen, three regions:** an *assist bar* across the top, the **editor** and the **cascade** side by side, a **console** underneath. Mobile stacks them, cascade first and collapsible (§2). |
| IDE-2 | What leads | Still the editor (EF-1 stands). The assist bar is one line above it, not a block before it. |
| IDE-3 | Code generators | **One assist bar with a mode switch: `Scribe · Python · Operator`.** One input, one button, one result path into the editor (§3). |
| IDE-4 | Scribe stays visible | Yes, as the default mode. EF-3's reason — it is for people who do not know the syntax — still holds; a mode chip is not a `<details>`. |
| IDE-5 | Operator's key | Shown **only** in Operator mode, with the warning text verbatim. CSP, SRI and the in-memory-only key are untouched. |
| IDE-6 | Reading output | **A Latin console** shows every `output` event as text, in order. The cascade keeps falling; it stops being the only place a result can be read. |
| IDE-7 | Input | **`jackin` is answered in the console**, terminal-style, through the existing re-run-with-answers protocol (§5). The pre-supplied `stdin` survives as a console affordance, not a separate box. |
| IDE-8 | The glyph face | **Shown in place of the editor, in the same pane, read-only.** The editor's text is never rewritten (§6). |
| IDE-9 | Errors | **A structured position** on the error event, so the editor marks the line and the console links to it (§7). `#miss` keeps its single-slot role for non-run messages. |
| IDE-10 | Examples | **A drawer on the assist bar** loads any example into the editor. Same `examples.json`; it is never edited by hand (§8). |
| IDE-11 | Boot | **The editor works before Pyodide does.** Typing, examples and the layout cost nothing; the first action that needs the interpreter boots it. The 13 MB notice becomes one line next to it (§8). |
| IDE-12 | The semantic boundary | **Unchanged.** `glue.py` remains the only place the language is known. `no_semantics.py` and `key_handling.py` pass unmodified in every phase. |

## 1. The layout

```
┌ assist ───────────────────────────────────────────────────────────┐
│ [Scribe|Python|Operator]  [ count from 1 to 10        ] Write it  Examples ▾ │
└───────────────────────────────────────────────────────────────────┘
┌ program.rain ──── ASCII | ｸﾞﾘﾌ  ▶ Run ┐ ┌ cascade ────────── Latin ┐
│ 1 construct i = 1                      │ │  ｱ  ﾃ   ﾄ ｧ  ﾅ            │
│ 2 dejavu i <= 10                       │ │   ﾄ   ｧ  ｾ   ﾗ           │
│ 3   trace i                            │ │  ｾ  i   ﾀ  ｱ             │
│ 4   i = i + "1"   ← marked             │ │                          │
│ 5 flatline                             │ │                          │
└────────────────────────────────────────┘ └──────────────────────────┘
┌ console ──────────────────────────────────── prefill input ▾ ─────┐
│ 1                                                                 │
│ line 4, column 11: cannot add int and string            → go to   │
│ jackin › _                                                        │
└───────────────────────────────────────────────────────────────────┘
```

The editor and cascade share one row, with `minmax(0, 1fr)` columns so a
long line scrolls inside the editor rather than widening the grid. The
console spans both. The masthead and tabs above shrink so that on a 900px-tall
laptop screen the assist bar, editor, cascade and the top of the console are
all visible without scrolling — the measurable form of P-1.

## 2. Desktop and mobile

The existing `--layout` switch (`layout.js`, `[data-layout]`, the
`@container style()` rule) decides between the two arrangements; this spec
adds no second mechanism.

- **Desktop:** §1 as drawn.
- **Mobile:** assist bar → cascade (about 30vh, collapsible to its header) →
  editor → console. The cascade comes first because on a narrow screen a run
  otherwise happens out of sight. Collapsing it is the reader's choice and is
  remembered for the session only.

## 3. The assist bar (IDE-3, IDE-4, IDE-5)

One input, three modes:

| Mode | Input | Button | Calls |
| --- | --- | --- | --- |
| Scribe (default) | single line, `count from 1 to 10` | Write it | `glue.write` |
| Python | grows to a multi-line box | Translate it | `glue.translate_python` |
| Operator | single line, plus the key field and warning | Ask Operator | the existing Operator path |

Every mode writes into the editor by the same function and reports failure
into the same diagnostic slot. Two rules come from the bugs that motivated
this:

- **Pasting code into Scribe** — the #107 case — offers a one-click switch to
  Python mode (if it parses as Python) or straight into the editor (if it
  lexes as MatrixLang). The detection stays in `glue.py`; the JS only shows
  the offer it is given.
- **Switching modes keeps the text** in the input, so a request typed in the
  wrong mode is not lost.

The `#python-panel` and `#operator-panel` `<details>` elements are removed.

## 4. The console (IDE-6)

An `aria-live="polite"` region, monospace, Latin. For each run it shows:

- every `output` event's text, one per line, as it arrives in the event list;
- a terminal error, if there is one (§7);
- a `jackin ›` prompt, when the run ends in `needs_input` (§5).

It is cleared at the start of each run. `statement` events are not printed;
they belong to the cascade. The console never transliterates anything — it is
the Latin place by definition — so it adds nothing for `no_semantics.py` to
catch.

## 5. Input through the console (IDE-7)

The protocol does not change. `glue.run(source, stdin, interactive=True,
answers)` already returns a terminal `needs_input` instead of blocking, and
the page re-runs from the start with one more answer. Only where the answer is
typed moves:

- `#answer-row` becomes the console's last line: the program's most recent
  output as the prompt, an input after it, Enter to send.
- `#program-input` becomes **Prefill input**, a collapsed box in the console
  header. It is still passed as `stdin`, still read first, and the two stay
  separate arguments to `glue.run` for the reasons `_InteractiveSource`
  records.

This is the one change to the id contract `playground.test.mjs` pins: the
ids may survive on the moved elements, but the tests that assert
`answer-row` visibility are rewritten against the console, not deleted.

## 6. The glyph face, in place (IDE-8)

`glue.glyph`'s docstring says the toggle shows the face *beside* the typed
text and **never rewrites the editor**. That stays true. The reason is real:
`render_ascii(parse(text))` keeps comments but normalizes spacing to the
canonical form, and replacing the textarea's value would also throw away the
reader's caret and undo history. A toggle that silently reformats what you
typed is not a view.

What changes is where the face is drawn. The `ASCII | ｸﾞﾘﾌ` toggle swaps
which of two elements occupies the editor pane: the editable `<textarea>`,
or the read-only `<pre>` holding `glue.glyph(text)`. Toggling back shows the
textarea exactly as it was, because it was never touched. Typing while the
glyph face is showing switches back to ASCII. A source that does not parse
keeps ASCII showing and reports the error as §7 does.

The tab label stays Latin-safe for the gate: the `ｸﾞﾘﾌ` label lives in
`index.html`, not in a `.js` file.

## 7. Errors with a position (IDE-9)

The error event gains two fields; the message string does not change:

```python
{"kind": "error", "message": "[line 4, column 11] …", "line": 4, "column": 11}
```

`line` and `column` are `None` when the error has no honest position —
`TooDeepError` already says so, and the page then marks nothing rather than
pretending line 0 is real. `glue.glyph`'s failure dict gains the same two
fields. The change is additive: the CLI, the REPL and `web-ui/` never read
them.

With them, the editor marks the line in a gutter, and the console's error
line links to it. `#miss` keeps its one-slot, carefully-cleared role (EF-6)
for the messages that are not about a line of the program: Scribe misses,
Operator failures, boot failures.

## 8. Examples and boot (IDE-10, IDE-11)

**Examples.** An **Examples** button on the assist bar opens a list of the
entries in `examples.json`, each shown by its request. Choosing one puts its
source in the editor, and its request in the Scribe input so the reader can
see what produced it. The Examples tab stays as the document it is.

**Boot.** The whole layout renders at page load. The editor, the examples
drawer and the mode switch work immediately. The first **Run**, **Write it**,
**Translate it** or glyph toggle boots Pyodide, shows progress in the
console, and then performs the action it was asked for. The 13 MB and
nothing-leaves-your-machine notice becomes one line under the assist bar until
the first boot. `GATED_CONTROL_IDS` keeps its meaning — controls that need the
interpreter — but they trigger a boot instead of being dead until one.

## 9. Decisions this reverses

| Earlier decision | What it said | Why it no longer holds |
| --- | --- | --- |
| EF-7 (2026-08-19) | Scribe writing upward into an off-screen editor is accepted. | It was accepted because the column was the layout. With editor and assist bar adjacent, the cost disappears instead of being tolerated. |
| EF-9 (2026-08-19) | No `playground.js` changes. | That was a scope guard for a markup-only change. This spec is a behaviour change and says so phase by phase. |
| `glue.glyph` docstring | The face is shown *beside* the editor. | Kept in substance — the editor is never rewritten — but "beside" becomes "in place of, in the same pane". The docstring is updated in phase 4. |

## 10. Phases

Each is one PR, merged before the next starts, each with its own plan in
`docs/superpowers/plans/`.

| Phase | Delivers | Fixes | Touches |
| --- | --- | --- | --- |
| 1. Layout and console | The §1 grid, §2 mobile order, the §4 console. Inputs and assist untouched. | P-1, P-4 | `index.html`, `style.css`, `playground.js` (console rendering) |
| 2. Assist bar | §3: one input, three modes, the paste offer. Removes both `<details>`. | P-2 | `index.html`, `style.css`, `playground.js`, `glue.py` (paste detection) |
| 3. Input in the console | §5: `jackin ›` prompt, Prefill input. | P-3 | `playground.js`, tests for `answer-row` rewritten |
| 4. Faces and errors | §6 in-place face, §7 positions and line marking. | P-5, P-6 | `glue.py`, `playground.js`, `style.css` |
| 5. Examples and boot | §8 drawer and boot-on-first-use. | P-7 | `index.html`, `playground.js` |

Phase 1 alone fixes the problem that matters most. If the redesign stops
there, the page is still better than it is today.

## 11. Module boundaries

| Path | Change |
| --- | --- |
| `site/index.html`, `site/style.css` | Every phase. |
| `site/playground.js` | Phases 1–5. Never gains a glyph literal, a table, or a lexer — IDE-12. |
| `site/glue.py` | Phase 2 (paste detection), phase 4 (position fields, docstring). |
| `site/tests/*.mjs`, `site/tests/dom.mjs` | The stub DOM gains the new ids in the phase that adds them. |
| `tests/test_site_glue.py` | Phase 4: the position fields, including the `None` case. |
| `src/matrixlang/` | **Untouched.** Errors already carry `line` and `column`. |
| `web-ui/` | **Untouched**, including `cascade.js`, which the site copies at deploy time. |
| `.github/workflows/pages.yml` | Only if a phase adds a new file to the site. |

**Load-bearing assertions, every phase:** `no_semantics.py` and
`key_handling.py` pass unmodified; `tests/test_site_examples.py` passes;
the CSP meta tag and the Pyodide `integrity` hash are byte-identical.

## 12. Testing

| Layer | Approach |
| --- | --- |
| `glue.py` | pytest, as today: position fields on parse, runtime and `TooDeepError` events; paste detection on MatrixLang, Python and plain English. |
| `playground.js` | The `dom.mjs` stub harness: console clears on each run; output events print in order; `needs_input` shows the prompt and an answer re-runs with it; a stale error never outlives its run; mode switching keeps the text; a gated control boots instead of failing. |
| Layout | A real browser, per the earlier specs' reasoning. Check Desktop and Mobile at the layout switch: editor, cascade and console top visible together at 1280×900; the cascade first and collapsible on mobile; a run error marks the right line. |

## 13. Deliberately out of scope

- **Syntax highlighting or a code-editor library.** The no-dependency,
  no-build-step rule from `dom.mjs` applies to the page too. A gutter and a
  line mark are within reach without one.
- **Editing in the glyph face.** The lexer accepts it, but an editable glyph
  pane would need its own input method story. Read-only is enough to show the
  thesis.
- **Persisting the program across visits.** Worth doing; a separate spec.
- **Changes to the language, the cascade engine, or `web-ui/`.**
