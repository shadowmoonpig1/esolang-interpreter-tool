<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1736,50:162c5e,100:FBBF24&height=200&section=header&text=Esolang%20Interpreter&fontSize=56&fontColor=ffffff&fontAlignY=35&desc=Playground%20for%20Esoteric%20Languages&descAlignY=55&descSize=24&animation=fadeIn" alt="Esolang Interpreter Tool">
</p>

<p align="center">
  <a href="https://share.google/MFXeDSsjLcKuCJ85P">
    <img src="https://github.com/user-attachments/assets/622f23cc-8254-40e2-99d0-9916e5e3e1c0" width="247" height="40" alt="btn-pulse-red (20)">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-FBBF24?style=for-the-badge&logo=statuspage&logoColor=black" alt="Status">
  <img src="https://img.shields.io/badge/Languages-15%2B-3B82F6?style=for-the-badge&logo=codeigniter&logoColor=white" alt="Languages">
  <img src="https://img.shields.io/badge/Interface-CLI_%2B_Web-2563EB?style=for-the-badge&logo=terminal&logoColor=white" alt="Interface">
  <img src="https://img.shields.io/badge/Mode-Step_Debugger-93C5FD?style=for-the-badge&logo=bugsnag&logoColor=black" alt="Debugger">
</p>

---

## 📌 What It Is

**Esolang Interpreter Tool** is a multi-language playground for esoteric programming languages. It runs Brainfuck, Befunge, Whitespace, Malbolge, LOLCODE, Chef, Shakespeare, and more in one place — with a real step debugger that shows the tape, stack, instruction pointer, and grid while your code executes.

It works from the terminal, from a local web playground, or as an importable library. Pick a language, load a file, and run it with optional execution limits so an accidental infinite loop never freezes your machine. Auto-detection reads the file extension and, where needed, sniffs the content to choose the right interpreter.

---

## 👥 Who It's Built For

| Role | What they do with it |
| --- | --- |
| **Esolang hobbyist** | Writes and tests programs in a dozen weird languages. |
| **Computer science student** | Explores Turing-completeness, interpreters, and programming paradigms. |
| **Code golfer** | Iterates on tiny programs with fast run-and-output feedback. |
| **Language designer** | Prototypes a new esolang by plugging into the interpreter registry. |
| **Teacher / demo maker** | Runs live examples in class without installing a separate toolchain per language. |

<img width="1671" height="941" alt="4eda205f-2cb9-468e-8b0d-d3d14bc6fa1b" src="https://github.com/user-attachments/assets/3e6a2aa0-a107-46bf-a93e-76fc7a96b1b8" />

---

## 🧩 Supported Languages

| Language | Extension | Model |
| --- | --- | --- |
| **Brainfuck** | `.bf` | Tape + pointer |
| **Ook!** | `.ook` | Brainfuck dialect |
| **Befunge-93 / 98** | `.bf93`, `.bef` | 2D grid |
| **Whitespace** | `.ws` | Stack machine |
| **Malbolge** | `.mal` | Self-modifying |
| **LOLCODE** | `.lol` | Statement-based |
| **Shakespeare (SPL)** | `.spl` | Character-driven |
| **Chef** | `.chef` | Stack + mixing bowls |
| **PROLOG-like toy?** — *no, keep to esolangs* | — | — |
| **Rockstar** | `.rock` | Lyric-based |
| **ArnoldC** | `.arnoldc` | Quote-based |
| **INTERCAL** | `.i` | Multi-statement |
| **Brain-Flak** | `.bflak` | Bracket stack |
| **Piet** | `.png` / `.gif` | Image-based |
| **Bitchang** | `.bit` | Register mask |

> Table lists the bundled backends; extension mapping lives in one registry file.

---

## ⚙️ Workflow — From File to Trace

1. **Drop a file** — the tool detects the language by extension or content.
2. **Run** — execute with stdin, argv, and an optional step limit.
3. **Inspect** — pause on any step and view tape cells, stack, grid, or registers.
4. **Trace back** — rewind or set a breakpoint on a step number.
5. **Tune** — adjust memory size, input source, and timeout.
6. **Export** — save the trace as JSON or share a permalink from the web playground.

Every run reports exit status, output, step count, and elapsed time.

---

## 🔥 Core Features

- **Multi-Language Registry** — add a backend by implementing one interface.
- **Step Debugger** — pause, step, rewind, and jump to step N.
- **Live State Views** — tape, stack, registers, 2D grid, and mixing bowls.
- **Breakpoints** — stop when the pointer reaches a cell or step count.
- **Execution Limits** — step budget and wall-clock timeout against infinite loops.
- **Auto-Detection** — language chosen from extension or content sniffing.
- **Stdin / Input Streaming** — feed input from a file or terminal.
- **Output Capture** — stdout and stderr separated and timestamped.
- **Trace Export** — full execution log in JSON for offline inspection.
- **Web Playground** — local browser UI with syntax highlighting and examples.
- **Library Samples** — bundled classic programs per language.
- **Batch Mode** — run multiple files and print a summary table.
- **Plugin API** — register custom esolangs from a single Python file.
- **Safe Sandboxing** — no filesystem or network access from interpreted code.

---

## 🧠 Why It Works

> **One debugger, every language.** The state viewer is generic — tape, stack, or grid — so switching from Brainfuck to Befunge keeps the same controls.

> **Execution limits are mandatory for esolangs.** A step budget turns "my machine froze" into a clear error at step 1,000,000.

> **Registry, not branches.** Each backend is a small module implementing a shared interface, so adding a language never touches the core loop.

> **Traces are data.** An exported execution log can be diffed, replayed, and shared without the program being installed.

---

## 🏗️ Architecture

```
┌──────────────┐      load / run      ┌──────────────────────┐
│  CLI / Web   │◄────────────────────►│  Runner              │
│  Playground  │                      │  limits · stdin      │
└──────────────┘                      └───────────┬──────────┘
                                                  │
                                                  ▼
┌────────────────────────────┐       ┌────────────────────────────┐
│  Debugger State Views      │◄──────│  Language Backends         │
│  tape · stack · grid       │       │  bf · befunge · ws · lol   │
└────────────────────────────┘       │  mal · chef · spl · ...    │
                                     └────────────────────────────┘
```

---

## 🏗️ Project Layout

```
esolang-interpreter/
├── esolang/
│   ├── core/
│   │   ├── runner.py      # execution loop, limits, traps
│   │   ├── debugger.py    # breakpoints, step/rewind, state snapshots
│   │   ├── registry.py    # language discovery and detection
│   │   └── trace.py       # trace events and JSON export
│   ├── languages/
│   │   ├── brainfuck.py
│   │   ├── befunge.py
│   │   ├── whitespace.py
│   │   ├── malbolge.py
│   │   ├── lolcode.py
│   │   ├── chef.py
│   │   └── ...
│   ├── cli.py             # command-line entry point
│   └── web/               # local playground server
├── examples/              # sample programs per language
├── tests/
└── pyproject.toml
```

---

## 🚀 Quick Start

### ⬇️ Download from the button

The button at the top of this page (and the one at the bottom) links straight to the download — one click and the archive is yours, no forms or build steps.

1. **Click the download button** — the archive starts immediately.
2. **Extract it** anywhere on your machine.
3. **Run the tool** with a sample program.

### Install from source

```bash
git clone <repo-url>
cd esolang-interpreter
pip install -e .
```

### Run a program

```bash
# Auto-detect language
esolang run examples/hello.bf

# Force a language
esolang run examples/grid.bf --lang befunge

# With limits and input
esolang run loop.bf --max-steps 500000 --timeout 5 --stdin input.txt
```

### Debug step by step

```bash
esolang debug examples/hello.bf --break 12
esolang debug examples/grid.bf --lang befunge --step 30
esolang trace examples/hello.bf --out trace.json
```

### Web playground

```bash
esolang serve --port 5173
```

Open `http://localhost:5173`, pick a sample, and step through it.

### Batch run

```bash
esolang batch examples/*.bf --summary
```

---

## 💻 Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **Python** | 3.9 | 3.12 |
| **OS** | Windows 10 / macOS 12 / Linux | Windows 11 / Ubuntu 22.04 |
| **RAM** | 128 MB | 512 MB |
| **Storage** | 20 MB | 100 MB for examples/traces |
| **Browser** | For web playground only | Latest Chrome / Firefox / Safari |

---

## 🧠 Pro Tips

- 🧱 Start with **Brainfuck** to learn the debugger, then try **Befunge** for 2D flow.
- 🔢 Keep `--max-steps` low while developing; raise it only when needed.
- 🏷️ Use `--lang` when a file extension is ambiguous (`.bf` could be Brainfuck or Befunge-93).
- 🧑‍🍳 Malbolge programs often need long runs — raise the step budget and watch for the first halt.
- 🐛 Set a breakpoint just before the output you expect; comparing two states usually shows the bug.
- 📤 Export traces and diff them to see exactly where two runs diverged.
- 🔌 Add your own language by dropping a module in `languages/` and registering it — no core changes needed.

---

## ❓ FAQ

**Which languages are included?**
Brainfuck, Ook!, Befunge-93/98, Whitespace, Malbolge, LOLCODE, Shakespeare, Chef, Rockstar, ArnoldC, INTERCAL, Brain-Flak, Piet, and Bitchang.

**Can it execute infinite loops safely?**
Yes — set a step limit and timeout; the runner stops and reports the reached step.

**Does interpreted code have filesystem access?**
No — programs cannot touch the filesystem or network.

**Can I add a new esolang?**
Yes — implement a backend module and register it; the CLI, debugger, and playground pick it up.

**Is the web playground an online service?**
No — it runs locally on your machine.

**Can I export execution traces?**
Yes — traces are saved as JSON for inspection or sharing.

---

## 🗺️ Roadmap

- [ ] Optional syntax-highlighted editor in the playground
- [ ] More 2D and image-based backends
- [ ] Time-travel debugging with reverse step
- [ ] Code-golf scoreboard per language
- [ ] Plugin marketplace for community interpreters

---

<p align="center">
  <a href="https://share.google/MFXeDSsjLcKuCJ85P">
    <img src="https://github.com/user-attachments/assets/622f23cc-8254-40e2-99d0-9916e5e3e1c0" width="247" height="40" alt="btn-pulse-red (20)">
  </a>
</p>

<p align="center">
  <b>⭐ Fifteen strange languages. One debugger.</b><br>
  <i>Load. Step. Inspect. Understand.</i>
</p>