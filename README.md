# Paiza Mongolian IME

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
[![Commercial license available](https://img.shields.io/badge/Commercial_license-available-green.svg)](COMMERCIAL-LICENSE.md)

A Traditional Mongolian (ᠮᠣᠩᠭᠣᠯ ᠪᠢᠴᠢᠭ) input method with a shared,
platform-neutral C++20 engine and native front-ends on **Windows** (Text
Services Framework), **macOS** (InputMethodKit) and **Linux** (IBus). All
three are at feature and settings-UI parity (see
**docs/platform-parity.md**); Windows is the reference front-end, built on
a loosely-coupled candidate service process and an extensible
candidate-source architecture.

## Screenshots

Typing `sa` — vertical Mongolian candidates with their selection number
above each word, the highlighted candidate, and the page indicator with
page buttons in the bottom-right corner.

**Windows** (Direct2D/DirectWrite). The narrow strip on the left is the
preedit — the composition as typed:

![Paiza candidate window on Windows: preedit strip plus seven vertical Mongolian candidates](docs/images/candidates-windows.png)

**Linux** (cairo/Pango), light and dark palettes, rendered at 2x:

| Light | Dark |
|---|---|
| ![Paiza candidate panel on Linux, light palette](docs/images/candidates-linux-light.png) | ![Paiza candidate panel on Linux, dark palette](docs/images/candidates-linux-dark.png) |

**macOS** (Core Text), light and dark palettes, rendered at 2x. Captured
on an Apple Silicon-era build of macOS via `tools/macos/panel_preview.mm`
— the same offscreen harness the Linux shots use, running the real
`candidate_panel.mm` Core Text drawing code (no IME install, no host app):

| Light | Dark |
|---|---|
| ![Paiza candidate panel on macOS, light palette](docs/images/candidates-macos-light.png) | ![Paiza candidate panel on macOS, dark palette](docs/images/candidates-macos-dark.png) |

All of these are reproducible without installing the IME. On Windows,
`PaizaService.exe --preview-candidates` shows the real candidate window
with sample data, no TSF registration and no host application needed. On
Linux and macOS the panels have **offscreen** preview harnesses that draw
to a plain image surface — no display, no ibus, no GTK — so they also run
in CI and containers:

```bash
# Linux
cmake --build build --target paiza_candidate_preview
OUT_DIR=/tmp PAIZA_INPUT=sa ./build/bin/paiza_candidate_preview

# macOS
cmake --build build --target paiza_panel_preview
OUT_DIR=/tmp PAIZA_INPUT=sa ./build/bin/paiza_panel_preview
```

That writes `panel_light.png`, `panel_dark.png` and `panel_page2.png`
(the Linux harness also writes `panel_spine.png`, a debug overlay that
draws a reference line per column so stem alignment can be verified). Both
harnesses render at 2x. See docs/linux-port.md and docs/macos-port.md.

### The ZCode profile

The same window, the same code, a different input profile: candidates here
come from an **external engine process** and are ZCode form code, not
Unicode Mongolian. Typing `bagsi`:

| Windows | Linux | macOS |
|---|---|---|
| ![ZCode candidates on Windows: preedit "bagsi" and seven vertical form-code candidates](docs/images/zcode-candidates-windows.png) | ![The same list rendered by the Linux panel](docs/images/zcode-candidates-linux-light.png) | *not captured yet* |

These are only legible in a ZCode ("Z52") font — the profile names one.
A Unicode Mongolian font would render the same code points as the Sibe and
Manchu letters they are in Unicode: wrong text, not a different look.

Typing a word the engine's 38,743-word dictionary does not hold (`bicig`)
still gives something to commit — the engine's own reading of what was
typed, which is what the `full` mode exists for:

![One candidate for bicig: the shaped letters, because the dictionary has no such word](docs/images/zcode-out-of-vocabulary.png)

And the habit model, same query before and after committing what was the
fourth candidate once:

| No history | After one commit |
|---|---|
| ![bagsi ranked by the dictionary alone](docs/images/zcode-candidates-windows.png) | ![the committed word now leads](docs/images/zcode-habit-after.png) |

Reproducible the same way, with a user dictionary passed in — without one
there are no habits to show:

```
PaizaService.exe --preview-candidates --profiles data\profiles --profile zcode --query bagsi --user %TEMP%\habit.db
```

```bash
PAIZA_PROFILES=data/profiles PAIZA_PROFILE=zcode PAIZA_INPUT=bagsi PAIZA_USER=/tmp/habit.db OUT_DIR=/tmp ./build/bin/paiza_candidate_preview
```

The engine executable is resolved inside the profiles directory, so
`zcode_stdio` (or `zcode_stdio.exe`) has to be sitting next to the profile
files for either of these to find it.

The macOS harness does not take a profile yet — it has `PAIZA_INPUT` and
`PAIZA_DICT` but none of `PAIZA_PROFILES`, `PAIZA_PROFILE` or
`PAIZA_USER`, which is why the column above is empty. Adding them, the way
`tools/linux/candidate_preview.cc` has them, is what the third screenshot
is waiting on.

## Architecture (Windows reference topology)

```
 host application process                     service process
┌───────────────────────────────┐            ┌──────────────────────────────┐
│  PaizaTsf.dll (TSF TIP)       │            │  PaizaService.exe            │
│  ┌─────────────────────────┐  │            │  ┌────────────────────────┐  │
│  │ TextService             │  │ named pipe │  │ CandidateService       │  │
│  │  key sink / composition │◄─┼────────────┼─►│  NamedPipeServer       │  │
│  │  EngineProxy (fallback: │  │  PZMI      │  │ CandidateEngine        │  │
│  │  built-in translit.)    │  │  protocol  │  │  ├ LocalDictionary     │  │
│  └───────────┬─────────────┘  │            │  │  ├ CloudSource (stub)  │  │
│  ┌───────────▼─────────────┐  │            │  │  └ (AI / speech / ...) │  │
│  │ paiza_ui                │  │            │  │ SettingsWindow         │  │
│  │  CandidateWindow        │  │            │  │  (Ctrl+Alt+P hotkey)   │  │
│  │  D2D/DWrite vertical    │  │            │  └────────────────────────┘  │
│  └─────────────────────────┘  │            └──────────────────────────────┘
└───────────────────────────────┘
```

| Target         | Kind       | Purpose                                             |
|----------------|------------|-----------------------------------------------------|
| `paiza_common` | static lib | logging, UTF-8/16 conversion                        |
| `paiza_core`   | static lib | transliterator, `CandidateSource`, `CandidateEngine`|
| `paiza_ipc`    | static lib | wire protocol, named-pipe client/server             |
| `paiza_ui`     | static lib | widget toolkit (Direct2D/DirectWrite, vertical text)|
| `PaizaTsf`     | DLL        | the TSF text service loaded into host apps          |
| `PaizaService` | EXE        | candidate service + settings dialog                 |
| `paiza_tests`  | EXE        | GoogleTest unit + IPC round-trip tests              |

## Repository layout & cross-platform strategy

```
src/
  common/, core/        platform-neutral C++ (builds on Windows/macOS/Linux)
  platform/windows/     TSF DLL, D2D/DWrite UI, named-pipe IPC, service
  platform/macos/       InputMethodKit app: vertical candidate panel,
                        settings window (see docs/macos-port.md)
  platform/linux/       IBus engine + GTK settings dialog + vertical
                        candidate window (see docs/linux-port.md)
tests/                  portable tests run on all three OSes in CI;
                        IPC/registry tests are Windows-only
data/                   dictionary and default configs, shared by all OSes
```

Everything that defines the IME's *behaviour* — transliteration, key
mapping (keymap.txt), candidate engine and sources, dictionary format,
font stem calibration format, settings semantics, UI string tables — lives
in `common`/`core` with no Win32 dependencies (`std::filesystem`,
`std::chrono`, hand-rolled UTF-8 conversion that handles both 16-bit and
32-bit `wchar_t`). The GitHub Actions matrix
(`.github/workflows/ci.yml`) builds and tests it on Windows, Ubuntu and
macOS on every push, which is what keeps the macOS/Linux front-ends
feature-identical to the Windows version. Platform front-ends are thin
adapters: key events in, committed text out, plus a native-rendered
candidate window.

## Keystroke → editor flow (object-oriented design)

One key press to committed Mongolian text, on all three platforms. The
object-oriented idea is **one shared core behind interchangeable platform
adapters**: each OS front-end is a thin adapter (key event in, committed
text out) over the *same* `paiza_core`. The adapters differ only at the
edges (native key events and the native "insert text" call); everything
that defines behaviour is polymorphism inside the core — `CandidateEngine`
depends only on the abstract `CandidateSource`, so new candidate providers
plug in without touching the pipeline.

```mermaid
flowchart TB
    K(["Key press — the 's' key"]):::io

    subgraph L1["① Platform adapter — thin, one per OS"]
        direction LR
        MAC["macOS<br/>PaizaInputController<br/><i>IMKInputController</i>"]:::ad
        LNX["Linux<br/>PaizaEngine<br/><i>IBusEngine</i>"]:::ad
        WIN["Windows<br/>TextService<br/><i>TSF, own key policy</i>"]:::ad
    end

    subgraph L2["② Shared platform-neutral core · paiza_core"]
        direction TB
        IS["InputSession<br/><i>key-policy state machine</i><br/>preedit · candidates · commit"]:::co
        CE["CandidateEngine<br/>merge · de-dup · rank<br/><i>Scorer · Romanize · Equivalence</i>"]:::co
        IS --> CE
    end

    subgraph L3["③ Candidate sources — one interface, many realizations"]
        direction LR
        CS{{"«interface»<br/>CandidateSource<br/>Query · priority"}}:::if
        UD["UserDictionary<br/>priority 200"]:::sr
        SL["StaticLexicon<br/>priority 100"]:::sr
        LD["LocalDictionary<br/>fallback"]:::sr
        CC["CloudSource<br/>extension point"]:::sr
    end

    subgraph L4["④ Native commit — same adapter, output path"]
        direction LR
        MO["macOS<br/>insertText:"]:::ad
        LO["Linux<br/>commit_text"]:::ad
        WO["Windows<br/>TSF insert"]:::ad
    end

    ED(["Editor — ᠰᠠᠶᠢᠨ"]):::io

    K --> MAC & LNX & WIN
    MAC --> IS
    LNX --> IS
    WIN -.->|"named-pipe IPC · CandidateService"| IS
    CE ==>|query| CS
    UD & SL & LD & CC -.->|implements| CS
    CE ==>|ranked candidates| MO & LO & WO
    MO & LO & WO --> ED

    classDef io fill:#e8eaed,stroke:#9aa0a6,color:#202124
    classDef ad fill:#d2e3fc,stroke:#1a73e8,color:#0b1b3a
    classDef co fill:#ceead6,stroke:#188038,color:#0b2a14
    classDef if fill:#e9d2fc,stroke:#a142f4,color:#2a0b3a
    classDef sr fill:#fef2c8,stroke:#f29900,color:#3a2a0b
```

The class relationships that make the pipeline extensible — one interface,
many realizations, aggregated and queried polymorphically:

```mermaid
classDiagram
    class CandidateSource {
        <<interface>>
        +name() wstring
        +priority() int
        +IsAvailable() bool
        +Query(latin, max) vector~Candidate~
    }
    class CandidateEngine {
        +AddSource(CandidateSource*)
        +Query(latin) vector~Candidate~
    }
    class InputSession {
        +HandleLetter(char) KeyResult
        +HandleDigit(int) KeyResult
        +preedit() wstring
        +candidates() vector~Candidate~
    }
    CandidateSource <|.. UserDictionary
    CandidateSource <|.. StaticLexicon
    CandidateSource <|.. LocalDictionarySource
    CandidateSource <|.. CloudCandidateSource
    CandidateEngine o-- "1..*" CandidateSource : holds and queries
    InputSession --> CandidateEngine : drives
    InputSession --> KeyMappingStore : uses
```

Why this is the design's payoff:

* **One behaviour, three shells.** `InputSession` (the key-policy state
  machine) and `CandidateEngine` live once in `paiza_core`; the Windows,
  macOS and Linux front-ends are adapters. The CI contract tests on
  `InputSession` are what keep the three shells identical.
* **Open/closed via `CandidateSource`.** Local dictionary, mmap lexicon,
  cloud, and future AI / speech / handwriting are all just another
  `AddSource(...)` — `CandidateEngine` never changes.
* **Priority-ordered polymorphism.** Each source advertises a `priority()`;
  the engine merges and de-duplicates so user words (200) outrank the
  static lexicon (100) outrank the fallback, with no source-specific code
  in the merge loop. (One profile-level exception, below: when an external
  engine takes the user's words to rank them itself, the user dictionary
  stops answering queries and becomes storage only -- otherwise it would
  sit above the engine and pin every committed word to the top for ever.)

For the full class reference — every engine class with its attributes,
methods and relationships, per-layer diagrams, the search cascade, threading
and lifetime contracts, and an assembly recipe — see
**[docs/engine-architecture.md](docs/engine-architecture.md)**.

## Core engine v2 (dual-track, SQLite-backed)

The engine follows the architecture in **docs/core-engine-spec.md**
(SQLite offline management + a compiled mmap static lexicon + tolerant
search + bigram prediction + in-memory user overlay, exposed through a C
FFI). **Phases 1, 2 and 3 are all implemented**, plus the
input-canonicalization layer below.

**Phase 1 — dynamic user layer.** The **user dictionary**
(`core/user_dictionary`) is an in-memory overlay ranked above the static
lexicon, fed by every committed candidate (frequency boosting +
user-coined words), persisted asynchronously to SQLite (vendored,
`third_party/sqlite`) in the user profile, with a settings-page
**Import…** button for TAB-separated TXT files whose entries may be
single letters or whole phrases.

**Phase 2 — compiled static layer.** An offline compiler
(`tools/compile_lexicon`, run at build time) turns the plain-text
dictionary into a compact binary `lexicon.bin` — a CRC-validated,
versioned, endian-checked file that the runtime memory-maps for zero
parse at startup (`core/static_lexicon`). Lookups do exact + prefix
search by binary search over the sorted key table, plus Damerau
edit-distance≤1 fault tolerance (insert/delete/substitute + adjacent
transposition) over an implicit trie. Candidates rank through a shared
log-domain scorer (`core/scorer`: edit-cost penalty + bigram bonus +
ln(system freq) + ln(user freq) with 30-day recency decay, tunable via
`scoring.txt`). A CSR bigram table gives context-aware ranking: each
commit sets the previous word so the next query rewards its likely
successors (and `PredictNext` exposes zero-input suggestions).
Data-driven key equivalences (`core/equivalence_table`,
`equivalences.txt`) make configured "same sound, different key"
confusions cost-free.

**Phase 3 — scale.** The compiled key table is now a **minimal numbered
DAWG** (`core/dawg`) — a directed acyclic word graph that shares both
prefixes and suffixes, with each state carrying its sub-language word
count so an accepted key maps back to its entry by lexicographic rank (a
minimal perfect hash, no key→id table). Fault tolerance runs as a joint
DFS over the DAWG and an explicit **Damerau-Levenshtein automaton**
(`core/levenshtein_automaton`) — a DFA×FST intersection replacing Phase
2's implicit-trie walk. A build-time benchmark (`tools/lexicon_bench`)
and a scoring evaluator (`tools/tune_scoring`) round it out. On a
synthetic 500k-key / 427k-unique-key dictionary the DAWG holds 156k
states (36.5% of the keys, a 2.7× reduction), mmaps in ~87ms
(table-driven CRC), and answers queries at **P99 ≈ 1.9ms** — inside the
5ms target, with real (smaller, less prefix-dense) dictionaries faster.

**Input canonicalization.** On top of the phases, a middle layer makes
lookup robust to how people actually type (full details in
docs/core-engine-spec.md, "Input canonicalization" section):

* **Lossless romanization + dual-key/dual-query** (`core/romanization`).
  Every key is queried both as raw Latin *and* as the romanized preedit
  (the inverse of the default keymap), so gloss-style and remapped-keyboard
  input both hit, independent of the user's `keymap.txt`.
* **Soft equivalence** (`core/equivalence_table`, `equivalences.txt`):
  same-glyph confusions `o/u · q/v · h/g · t/d · E/w` match at a small
  `variant_cost` (not a hard merge, so exact spellings still rank first).
  Each pair is an independent **checkbox in the settings dialog** on all
  three platforms.
* **Consonant-skeleton input**: type consonants and omit vowels
  (vowel-optional subsequence match over the DAWG; the leading letter is
  never skippable).
* **Whole-phrase candidates**: typing the first word can commit a whole
  phrase, keyed on the first word and filtered by conditional probability.
* **Compose-side MVS insertion + suffix harmony** (`core/fixed_sequences`,
  `fixed_sequences.txt`): GB/T table D.2 suffix forms get the Mongolian
  Vowel Separator inserted and gender-harmonized at commit time.

To exercise the engine from the command line with no UI — feed a key
sequence, get the ranked candidate list back — use the `paiza_query`
REPL; see **docs/engine-tools.md** for that and the rest of the toolchain:
`compile_lexicon`, the corpus pipeline (`corpus_normalize` →
`build_dictionary` → `compile_lexicon` → `lexicon.bin`), `lexicon_bench`
and `tune_scoring`.

External hosts can use the C API in `core/engine_c_api.h`
(`Engine_Initialize / Search / CommitCandidate / ImportUserDictionary /
Destroy`).

## Input profiles and external engines

One build serves more than one Mongolian text encoding. An **input profile**
is the bundle of settings that distinguishes them -- keymap, lexicon, user
database, candidate font, orthography flags -- as one plain text file per
profile under `data/profiles/`. Profiles are referenced by a string id, so
adding one is a data change, not a schema change. See
**docs/input-profiles.md**.

Two ship today:

| Profile | Text | Candidates from |
|---|---|---|
| `unicode` | Unicode Mongolian (GB/T) | the compiled lexicon, the user dictionary, the plain-text dictionary |
| `zcode` | ZCode form code, the 52 borrowed code points `U+1865..U+18AA` | an **external engine process** |

### The engine contract

A profile may name an engine that Paiza did not write. It runs in **its own
process** and speaks a line protocol over a pipe -- see
**docs/engine-contract.md**. Three reasons, in order:

1. **Licence isolation.** Paiza is AGPL-3.0 and is also offered
   commercially. An engine under an incompatible licence (the first one is
   GPL-2.0-or-later) is driven across a process boundary instead of being
   linked in, so the core stays dual-licensable.
2. **Fault isolation.** On Windows the text service is loaded into
   arbitrary host applications, including sandboxed browser renderers; a
   crashing or wedged engine must never reach a host's UI thread.
3. **Language independence.** An engine can be written in anything that can
   read and write lines.

The engine only ever reads stdin and writes stdout, on every platform; what
the host puts behind those two handles differs (overlapped named pipes on
Windows, so the per-exchange timeout is enforceable; anonymous pipes and
`poll()` elsewhere), and that is the host's business. The host treats the
engine as untrusted: a hard timeout per exchange, a response size cap, a
candidate count cap, and per-candidate validation (valid UTF-8, no control
characters, no bidirectional overrides, inside the profile's declared
code-point range) before anything reaches the user's document.

The reference engine is [zcode-cpp](https://github.com/hugohu789-droid/zcode-cpp),
a C++20 port of the form-code shaper and dictionary of
[east-mod/ime](https://github.com/east-mod/ime).

### What to ask the engine for

`engine_mode` is the one profile field the host does not interpret: it goes
into the protocol's `<mode>` field unchanged, so the set of modes belongs to
the engine and adding one stays a data change. The ZCode profile asks for
`full` -- dictionary words with every metric behind their ranking, followed
by the engine's own reading of what was typed. The metrics matter because
position alone is not enough once the host has candidates of its own to
merge in; the fallback matters because the engine's dictionary holds 38,743
words and a mode that answers with words alone leaves the candidate window
blank for anything outside them.

### The user's own words

**The host stores; the engine ranks.** The user dictionary keeps every
commit, per profile, in SQLite as it always did. For a profile whose engine
takes them (`engine_user_words`), `ProfileSwitch::Bind` replays that store
into the engine at startup and subscribes the engine to later commits, and
the engine places them in its own ranking. Where a word belongs in a
candidate list is a question only the thing that scored the rest of the
list can answer.

The habit model is time-decayed, so an old choice fades instead of ruling
for ever:

```
bonus = weight x count/(count + saturation) x 0.5^(days since / half_life)
```

added to a score the engine normalises to at most 1. The three numbers are
profile fields (`engine_habit_weight`, `engine_habit_half_life`,
`engine_habit_saturation`, default `1.0 / 10 / 2`). All of this is optional
on both sides: an engine that refuses the requests keeps working without
them, and the host leaves the dictionary answering queries itself.

### What else a profile decides

| Field | Effect |
|---|---|
| `romanize_query` | Whether a keystroke also queries on the romanization of the preedit. Off for a profile whose preedit is not Unicode Mongolian, where that second key means nothing and only adds noise. |
| `skeleton_input`, `vowel_keys` | Consonant-skeleton input (`bgs` reaches `bagsi`) and which keys it may skip. An abbreviation convention of one orthography, not a property of lexicon lookup. |
| `inline_default` | How much of the composition the host application shows in its own document. A *default*: the user's setting wins. ZCode declares `hidden`, because the host renders it in its own font and that font has no glyphs for form code. |
| `font` | The candidate-window font. The stored setting keeps **one value per profile**, so a form-code face chosen for ZCode does not become the Unicode profile's font; the profile's declaration is the fallback. |

When a profile's engine will not start, the settings dialog says so under
the profile selector, on all three platforms — and only then. A profile
that silently produces no candidates is otherwise indistinguishable from a
dictionary that does not know the word.

## Design decisions

### IPC: named pipes (spec item 11)

Chosen over the alternatives for concrete reasons:

* **Sandbox reach.** The TSF DLL is loaded into arbitrary processes,
  including low-integrity browser renderers and UWP AppContainers. A named
  pipe accepts an explicit SDDL
  (`D:(A;;GA;;;WD)(A;;GA;;;AC)S:(ML;;NW;;;LW)`) that grants exactly those
  callers; most other transports cannot.
* **Message framing.** Message-mode pipes preserve datagram boundaries,
  matching the request/reply protocol one-to-one.
* **Hard timeouts.** Overlapped I/O gives the client hard deadlines
  (200 ms connect / 300 ms I/O), so a wedged service can never hang a host
  application's UI thread — the TIP falls back to its built-in algorithm.
* Rejected: ALPC (undocumented), out-of-proc COM (heavyweight, registration
  burden inside sandboxes), shared memory (no flow control, more code).

The transport is isolated behind `paiza_ipc`; the protocol
(`src/ipc/message.h`) is transport-agnostic and fully bounds-checked, since
the pipe is reachable from untrusted processes.

### Settings dialog: hosted in the service process (spec item 14)

No third project. Rationale: the service is the single owner of settings
(registry `HKCU\Software\PaizaIME`); UI must never run inside host
application processes; and a global hotkey cannot be reliably registered
from sandboxed TSF hosts. Wake-up paths:

* **Ctrl+Alt+P** global hotkey (registered by the service),
* `PaizaService.exe --settings` (forwards to the running instance),
* a `kShowSettings` IPC message from any TSF client.

### Loose coupling of algorithm and framework (spec item 3)

`PaizaTsf.dll` contains only the "simple algorithm"
(`core/transliterator`): a table-driven Latin→Mongolian mapping that keeps
the composition string showing Mongolian script even when the service is
down. Dictionary candidates come exclusively from the service via
`EngineProxy`, which auto-launches `PaizaService.exe` (best-effort) on
first failure.

### Extensible candidate search (spec item 12)

Every retrieval method implements `paiza::CandidateSource`
(`name / priority / IsAvailable / Query`) and registers with
`CandidateEngine`, which merges, de-duplicates and ranks. Included:
`LocalDictionarySource` (prefix search over a tab-separated lexicon) and a
`CloudCandidateSource` stub. AI assistance, speech or handwriting inputs
are additional `AddSource` calls in `service/main.cc`.

## UI toolkit (spec items 4–6)

`paiza_ui` renders with Direct2D + DirectWrite —
`DWRITE_READING_DIRECTION_TOP_TO_BOTTOM` with left-to-right column flow is
required for correctly shaped vertical Mongolian. Controls are lightweight
widgets painted by their owning `Window` (no child HWNDs), so the IME
popups never steal focus (`WS_EX_NOACTIVATE` + `MA_NOACTIVATE`).

* `Window` — HWND base class; `EventDispatcher` + `Event`/`MouseEvent`
  route hover/capture/click to widgets.
* `Label` (horizontal & vertical), `Button` (h/v captions),
  `VerticalTooltip` (auto-hide popup), `ImageView` (WIC), and
* `CandidateListView` — paged columns, selection number **above** each
  word; `CandidateWindow` adds ◀ ▶ page buttons + page indicator in the
  bottom-right corner and follows the composition caret
  (`ITfContextView::GetTextExt`, falling back to the mouse position).

## Key bindings

| Key            | Action                                            |
|----------------|---------------------------------------------------|
| `a`–`z`        | extend composition (auto-transliterated preview)  |
| `Shift+a`–`z`  | second letter set (upper-case key, user-mappable) |
| `- _ @ # $ % *`| MVS, NNBSP, FVS1–4, Birga (user-mappable; any key in keymap.txt composes) |
| `1`–`9`        | commit that candidate on the current page (unshifted) |
| `Space`        | commit highlighted candidate                      |
| `Enter`        | commit the composition as it stands (see below)   |
| `Esc`          | cancel composition                                |
| `Backspace`    | delete last letter                                |
| `PgDn`         | next candidate page                               |
| `PgUp`         | previous candidate page                           |
| arrows         | move candidate highlight                          |
| `Ctrl+Alt+P`   | open settings dialog (global)                     |

Two of those depend on the active profile, because what "what I typed"
means does:

* **The first candidate** is the key mapping's own conversion of the keys,
  always, whatever the dictionary thinks is likelier. It is the one
  candidate predictable from the keys alone, and it is how a word the
  lexicon does not have gets entered at all. Under a profile with an
  **engine** and no key mapping (ZCode) there is no such conversion to
  offer -- converting the keys there would produce Unicode Mongolian
  beside form-code candidates -- so the list is the engine's, unaltered.
* **`Enter`** commits that same text: the key mapping's conversion, or,
  under an engine profile, the engine's best candidate, which is what the
  candidate window's preedit strip is showing. With nothing to commit it
  ends the composition instead of inserting an empty string.

## Candidate window font

The Mongolian font used in the candidate window is user-selectable. The
settings dialog's *Candidate window font* row opens a **font picker**
(`ui/font_picker.h`): a filter field over the installed families
(`RenderContext::EnumerateFontFamilies`), with Mongolian-capable fonts —
those with a glyph for U+1820 — listed first and marked with a ᠠ badge.

The picker is the one popup in this process that **takes focus**. Every
other one is `WS_EX_NOACTIVATE`, because an IME popup must never steal
focus from the host application; this one is in the settings dialog, where
there is nothing to steal from, and focus is what makes `WM_KEYDOWN`,
`WM_CHAR` and `WM_MOUSEWHEEL` arrive at all. A few hundred font families
is too many to reach by scrolling, so it has to be typed at:

| | |
|---|---|
| type | filters the list |
| `Tab` | filter field ↔ list |
| `↑` `↓` `PgUp` `PgDn` | move the highlight (and leave the filter field) |
| `Space` | choose the highlighted family, or, on the one already chosen, **clear** the choice — back to the font the profile declares |
| `Enter` | choose the highlighted family |
| `Esc` | close, changing nothing |
| wheel, scrollbar | scroll; the scrollbar thumb is draggable and its track pages |

Losing activation closes the picker, which is also how a click outside
dismisses it.

The default is Google's **Noto Sans Mongolian** (`kDefaultCandidateFont`),
and the Windows installer installs that font (OFL-1.1, vendored in
`third_party/fonts/`) as part of the input method itself — the Unicode
profile *names* that family, so it cannot be left to chance. The choice is
stored as `HKCU\Software\PaizaIME\CandidateFont` (REG_SZ), **one value per
profile** (`profile=family;profile=family`); the service resolves the
active profile's font into `CandidateFontEffective`, which is what the TSF
module reads on every candidate refresh, so a saved change takes effect on
the next keystroke.

## Vertical Mongolian rendering (stem alignment + uniform strokes)

Vertical Traditional Mongolian is drawn by `DrawVerticalCentredOnStem`
with two deliberate choices:

* **Uniform stroke weight.** Text is rendered at *physical device pixels*
  (identity transform, font size pre-multiplied by the DPI scale) rather
  than through the window's DPI scale transform. Under a scale transform
  DirectWrite skips stem grid-fitting, so glyph stems fall on fractional
  pixels and rasterize with uneven thickness — very visible on the
  NIRUGU/stem. Vertical text also uses **grayscale** antialiasing, because
  ClearType's horizontal sub-pixels fringe vertical stems.
* **Stem-centred columns (per-font calibration).** Centring a word by its
  ink bounding box makes the stem wander column-to-column (letters'
  teeth/tails pull the box off the stem — measured −5…−14 px of drift).
  Instead the word is laid out with *leading* cross-axis alignment, which
  places the stem a fixed distance from the box's leading edge (identical
  for every word, since all Mongolian letters share the stem); the box is
  then offset by `font_size * stem_ratio` so the stem lands on the column
  centre (verified at ±1 px). The stem ratio is **per-font calibration
  data** in `%APPDATA%\PaizaIME\fontstems.txt` (one `family<TAB>ratio`
  line each, hot-reloaded; created with built-in defaults — Noto Sans
  Mongolian = 0.672). **Fonts without an entry get no adjustment** and
  render with the standard centred layout. Because stem-centred display
  is horizontally asymmetric, `MeasureText` sizes such columns as twice
  the larger stem-side extent, so the wider side is never clipped at the
  column edge.

The candidate preview (`PaizaService.exe --preview-candidates`) includes
NIRUGU test words, and `CandidateWindow::SetDebugSpine(true)` overlays a
per-column reference line for checking stem alignment.

## High-DPI rendering

The whole UI renders at native pixels — no bitmap-stretch blur. The service
process declares Per-Monitor-V2 awareness (`SetProcessDpiAwarenessContext`
in `wWinMain`); the IME popups, which load into host processes whose DPI
awareness we do not control, are created and positioned under an explicit
`ScopedPerMonitorDpi` thread context (`ui/dpi.h`). Widget layout, painting
and mouse hit-testing all use logical 96-DPI units; the render target is
pinned to 96 DPI and `BeginDraw` applies the window's DPI scale as a
Direct2D transform, so text rasterizes at full resolution. Text uses
ClearType antialiasing. `WM_DPICHANGED` re-scales and re-lays-out live when
a window crosses monitors.

## UI languages

The settings dialog is localized in **English, Simplified Chinese and
Mongolian Cyrillic** (`service/localization.cc`). The default follows the OS
display language (Chinese for `LANG_CHINESE`, Cyrillic for `LANG_MONGOLIAN`,
English for everything else); the *Language* row in the settings
dialog overrides it — clicking cycles through the three languages, the
whole dialog re-labels immediately, and Save persists the choice
(`HKCU\Software\PaizaIME\UiLanguage`). Adding a language = one more
`UiStrings` table.

## Key mapping (user-editable, hot-reloaded)

Conversion is case-sensitive: Shift+letter (XOR CapsLock) produces the
upper-case key, which selects a second Mongolian letter set. Built-in
defaults (`core/key_mapping.cc`) approximate common Inner Mongolia
schemes; the upper-case specials are

```
F ᠹ (1839)  N ᠩ (1829)  K ᠻ (183B)  C ᠼ (183C)  H ᠾ (183E)
R ᠿ (183F)  L ᡀ (1840)  Z ᡁ (1841)  Q ᡂ (1842)
```

with all other upper-case letters defaulting to their lower-case value.
The digraph `ng` → ᠩ is matched greedily (type `monggol` for ᠮᠣᠩᠭᠣᠯ).

The whole table is user-editable: the settings dialog's **Key mapping**
section shows the live mapping and *Edit mapping file…* opens
`%APPDATA%\PaizaIME\keymap.txt` (created from the defaults on first use).
Format: `<key> <hex codepoint> [<hex codepoint>…]` per line, keys are
case-sensitive letters or multi-letter sequences, `#` comments. Both the
TSF module and the settings preview poll the file's timestamp
(`KeyMappingStore`, 500 ms throttle), so saving the file takes effect on
the next keystroke — no restart, no re-registration. Deleting the file
restores the defaults. Dictionary lookup is case-sensitive accordingly.

**Format validation (all platforms):** every reload first runs
`ValidateKeyMapFile` (core/key_mapping). If any non-comment line fails to
parse — bad key, bad hex codepoint, missing value — the edit is
rejected as a whole: the in-memory mapping keeps its previous state, the
file is restored to the last valid content, and the settings dialog
shows a localized error with the offending line number
(`KeyMappingStore::file_status()`). The unit tests cover
accept/reject/restore (`tests/key_mapping_test.cc`).

All three settings dialogs are also clamped to the monitor's work area:
on small screens the content scrolls (native scrollbar / NSScrollView /
GtkScrolledWindow) while the Save/Close footer stays pinned and visible
at the bottom.
Note: AppContainer-sandboxed hosts may not read `%APPDATA%`; they fall
back to the built-in defaults.

## Building

Requirements: VS2019 16.11+ (MSVC C++20), CMake ≥ 3.20, internet on first
configure (GoogleTest via FetchContent).

```powershell
cmake -S . -B build -G "Visual Studio 16 2019" -A x64
cmake --build build --config Debug
build\bin\Debug\paiza_tests.exe          # run unit tests
```

For the macOS (InputMethodKit) and Linux (IBus) builds and their
on-device bring-up notes, see **docs/macos-port.md** and
**docs/linux-port.md**.

## Installing the IME

**From a release:** download the installer from
[Releases](https://github.com/hugohu789-droid/paiza/releases) and run it.
Setup offers *Unicode + ZCode* or *Unicode Mongolian only* — one installer,
because the text encoding is a runtime profile you can switch afterwards in
the settings dialog, not a build variant. It is built on GitHub by
`.github/workflows/release-windows.yml`; `installer/README.md` says what
goes where and why. It is **not code-signed yet**, so SmartScreen will warn.

**From a build** (requires admin):

```powershell
# from an elevated prompt; use Release binaries for daily use
regsvr32 build\bin\Debug\PaizaTsf.dll
```

This registers the COM server and the TSF language profile for
`mn-Mong-CN` (LANGID 0x0850). Add "Mongolian (Traditional Mongolian,
China)" in Windows language settings, then pick *Paiza Mongolian IME*.
`regsvr32 /u` uninstalls. The service starts on demand (auto-launched by
the DLL) or manually: `build\bin\Debug\PaizaService.exe`.

Note: 32-bit hosts need an x86 build of `PaizaTsf.dll` registered as well
(`-A Win32`).

## Dictionary format

`data/dictionary.txt`, UTF-8, one entry per line:

```
<latin_key> TAB <mongolian_word> TAB <frequency>
```

Copied next to `PaizaService.exe` at build time.

## Testing

160 GoogleTest cases cover the transliterator, candidate engine merging,
dictionary prefix search, protocol round-trips, malformed-frame rejection
and a real named-pipe client/server round-trip, plus the v2 engine (DAWG,
Damerau-Levenshtein automaton, log-domain scorer, romanization, key
equivalences, fixed-sequence MVS insertion, compiled `lexicon.bin`
round-trips, user dictionary) and the cross-platform settings stores. The
portable subset runs on all three OSes in CI; IPC/registry cases are
Windows-only. Don't run the tests while `PaizaService.exe` is running —
both would listen on the same pipe name.

## License

Paiza Mongolian IME is **dual-licensed**:

* **Open source — GNU AGPL-3.0** ([LICENSE](LICENSE)). Free to use, study,
  modify and redistribute under the AGPL's copyleft terms: if you convey the
  software or offer a modified version to users over a network, you must make
  your complete corresponding source available under the AGPL as well.
* **Commercial license** ([COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md)). For
  shipping the code inside closed-source or proprietary products/services
  without the AGPL's source-disclosure obligations, a separate commercial
  license is available from the author (may involve a license fee). See the
  commercial-licensing doc for how to get in touch.

Third-party components keep their own licenses — notably the SQLite
amalgamation in `third_party/sqlite`, which is in the public domain.
