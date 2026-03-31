<div align="center">

<pre>
████████╗ █████╗ ████████╗██╗   ██╗ █████╗
╚══██╔══╝██╔══██╗╚══██╔══╝██║   ██║██╔══██╗
   ██║   ███████║   ██║   ██║   ██║███████║
   ██║   ██╔══██║   ██║   ╚██╗ ██╔╝██╔══██║
   ██║   ██║  ██║   ██║    ╚████╔╝ ██║  ██║
   ╚═╝   ╚═╝  ╚═╝   ╚═╝     ╚═══╝  ╚═╝  ╚═╝
</pre>

### **तत्त्व** &nbsp;·&nbsp; *Fundamental Reality*

**The language that speaks to humans in English and to machines in thunder.**

[![Status](https://img.shields.io/badge/status-pre--alpha-red?style=flat-square)](https://github.com/tanaytr/tatva)
[![Phase](https://img.shields.io/badge/phase-1%20%E2%80%94%20compiler%20bootstrap-orange?style=flat-square)](https://github.com/tanaytr/tatva)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Host Language](https://img.shields.io/badge/written%20in-C%2B%2B%20%2B%20LLVM-lightgrey?style=flat-square)](https://llvm.org)

</div>

---

## What is Tatva?

Tatva is a **Neural-Native Systems Language** — built from the ground up to be the last language you ever need.

It has the ergonomics of Python, the speed of C++, the type safety of Rust, the portability of Java, and — for the first time in any language — **AI primitives as first-class citizens**, not bolted-on libraries.

The name comes from Sanskrit: *तत्त्व* (Tatva) means **Fundamental Reality** — the irreducible element beneath all things. That is what this language aims to be for software.

```
// This is real Tatva.
// No semicolons. No braces. No ceremony.

include "physics_engine.h" from C++        // swallow decades of C++ instantly
include "numpy" from Python                // pull in Python's entire ecosystem
include "crypto" from Rust                 // take Rust's safety-critical crates

tensor weights at GPU                      // first-class neural memory
input "Enter a force value" into magnitude // human-scale I/O

let result = apply_force(weights, magnitude) // calling C++ — zero overhead
print "Simulation complete. Output:" and result
```

---

## The Tagline

> **Write like a human. Execute like a machine.**

---

## Why Tatva Exists

Every language alive today is a compromise.

| Language | What you gain | What you sacrifice |
|---|---|---|
| Python | Ease, speed of thought | Raw performance |
| C++ | Raw performance | Your sanity |
| Rust | Memory safety | Steep learning cliff |
| TypeScript | Web ergonomics | Systems control |
| Java | Portability | Speed, verbosity |
| SQL | Data querying | It's not a real language |
| Swift/Kotlin | Mobile beauty | Platform lock-in |

**Tatva refuses all of these compromises.**

It is a single language that compiles to native binaries for servers, mobile devices, browsers (via WebAssembly), and bare metal hardware — from the same source file, without rewriting a single line.

---

## Core Features

### 🗣️ Plain English Syntax — Zero Learning Curve
In the age of LLMs, nobody should have to learn a new cryptic grammar. Tatva reads like a technical manual, not a puzzle.

```
function calculateTax(amount, rate)
    return amount * rate
end

loop from 1 to 100
    print "Step" and index
end

find name in users where age is greater than 21
```

No `{}`. No `->`. No `::`. No `$`. Just logic.

---

### 🌍 Universal Language Swallowing — The Ghost Interop
The most important feature Tatva has: **zero-overhead swallowing of any language's ecosystem.**

Not just C++. Every language. Decades of Python libraries, Rust crates, JavaScript packages, Java JARs, Go modules, Ruby gems — all become native Tatva functions. You don't wrap them. You don't rewrite them. You point Tatva at them and they disappear into the language as if they were always there.

```
include "openssl/ssl.h" from C++           // systems libraries
include "numpy" from Python                // scientific computing
include "tokio" from Rust                  // async runtime
include "express" from JavaScript          // web framework
include "com.google.gson" from Java        // JVM ecosystem
include "net/http" from Go                 // Go standard library
```

The compiler performs a **Static Safety Audit** on every swallowed symbol regardless of origin. Type systems are reconciled. Memory contracts are enforced. Raw pointers become safe linear references. Ambiguous lifecycles are flagged before the code ever runs — with an English explanation.

```
Error at Line 4:
  numpy.array() returns a reference-counted Python object.
  Tatva needs to know its memory contract.
  Fix: add 'owned by Tatva' to transfer ownership, or 'borrowed' to keep Python managing it.
```

Zero glue code. Zero wrappers. Zero overhead. Every ecosystem, one language.

---

### 🧠 Neural-Native — AI as a First-Class Citizen
PyTorch is Python calling C++ calling CUDA. Every boundary costs you speed and sanity.

In Tatva, **Tensors and Token Streams are primitive types** — like integers, but aware of memory topology.

```
tensor weights[512, 512] at GPU_0     // VRAM-resident, shape-typed
tensor gradients[512, 512] at GPU_0

function loss(predictions, targets)
    return mean_squared_error(predictions, targets)
end

// Automatic differentiation — built into the compiler, not a library
let grad = loss.gradient(weights)
weights = weights - (0.01 * grad)
```

No `.to(device)`. No `cuda()`. No import chain. The compiler manages VRAM and System RAM as a **unified address space** and targets Tensor Cores directly via MLIR.

---

### 🎯 One Codebase, Every Target

```
@target(Server)   // → Optimized Linux/macOS binary
@target(Mobile)   // → Native Android + iOS (no VM)
@target(Client)   // → WebAssembly (browser-native)
@target(Core)     // → Kernel / firmware / embedded
@target(AI)       // → MLIR + Tensor Core binary
```

The same validation logic. The same math. The same business rules — running on a server, a phone, and a microcontroller. No rewriting. No "platform-specific" branches.

---

### 🔍 Natural Query — SQL is Dead
```
// Instead of:
// SELECT name, email FROM users WHERE age > 21 ORDER BY name;

find name and email in users where age is greater than 21 sorted by name
```

This is not a library call. The compiler optimizes this directly into B-Tree operations at the machine level.

---

### 🎨 Declarative UI — Native, GPU-Accelerated
```
show window called "Dashboard"
    place text "Welcome back" at top center
    place button "Run Analysis" at center
    place chart of results at bottom
end
```

Not Electron. Not a WebView. A native GPU-rendered UI — same language as your kernel code.

---

### ⏪ Time-Travel Debugging
Because Tatva owns memory linearly, the runtime records execution state with less than 1% overhead. Crash a program — rewind to the exact microsecond a variable was corrupted.

```
Error: Null reference at line 47 in simulation.tv

[Time-Travel Trace]
  Line 31: weights was initialized correctly — ✓
  Line 39: apply_force() moved weights to C++ — ✓
  Line 44: C++ returned null (magnitude was zero) — ✗ ← here

Fix: add 'if magnitude is 0' guard before calling apply_force
```

---

## Compilation Targets

| Target | Output | Use Case |
|---|---|---|
| `@target(Server)` | Native binary (ELF/Mach-O) | APIs, backends, CLIs |
| `@target(Mobile)` | Android APK / iOS .ipa | Mobile apps, no VM |
| `@target(Client)` | WebAssembly | Browser apps |
| `@target(Core)` | Raw machine code | OS kernels, firmware |
| `@target(AI)` | MLIR + Tensor Core binary | Neural networks, inference |

---

## Development Roadmap

```
Phase 0 ──── Study          Understand compiler fundamentals. Build a toy language. [ DONE ]
Phase 1 ──── Bootstrap      C++ compiler. English syntax. Core language works on PC. [ IN PROGRESS ]
Phase 2 ──── The Bridge     Universal Ghost Interop. Any language, zero overhead.    [ PLANNED ]
Phase 3 ──── Ecosystem      tatva CLI. VS Code extension. LSP. Package system.       [ PLANNED ]
Phase 4 ──── Neural Native  Tensors, MLIR, auto-diff, GPU mapping.                  [ PLANNED ]
Phase 5 ──── Ascension      Self-hosting. Tatva compiler written in Tatva.           [ PLANNED ]
Phase 6 ──── The World      Public release. Registry. Playground. Community.         [ PLANNED ]
```

---

## Current State (Phase 1)

The compiler is being bootstrapped in C++ targeting LLVM. What works today:

- [x] Lexer — English-lite tokenization
- [x] Core keyword recognition (`input`, `print`, `tensor`, `include`, `from`)
- [x] LLVM environment initialization
- [x] Tensor → LLVM address space mapping (CPU/GPU)
- [x] libclang bridge skeleton for C++ header swallowing
- [ ] Full parser / AST
- [ ] Tree-walk interpreter
- [ ] LLVM codegen for core constructs
- [ ] Error system (English diagnostics)
- [ ] Universal language bridge (Python, Rust, JS, Java, Go)
- [ ] End-to-end: `.tv` → working binary

**This is pre-alpha. Nothing is stable. Everything is intentional.**

---

## Building from Source

### Prerequisites
```bash
# Ubuntu / Debian
sudo apt install llvm-dev libclang-dev build-essential

# macOS
brew install llvm
export PATH="$(brew --prefix llvm)/bin:$PATH"
```

### Build
```bash
git clone https://github.com/tanaytr/tatva
cd tatva
make
```

### Run
```bash
./tatva tests/hello.tv
```

### Your first Tatva program
```
# tests/hello.tv
print "Tatva is alive."
```

---

## Project Structure

```
tatva/
├── src/
│   ├── main.cpp          # CLI driver & pipeline orchestrator
│   ├── lexer.cpp         # English-lite tokenizer
│   ├── parser.cpp        # AST construction
│   ├── bridge.cpp        # Universal language swallower
│   └── codegen.cpp       # LLVM IR generator
├── include/
│   ├── lexer.hpp
│   ├── parser.hpp
│   ├── bridge.hpp
│   └── codegen.hpp
├── tests/
│   ├── hello.tv          # Basic smoke test
│   └── neural_cpp.tv     # Bridge + tensor test
├── stdlib/               # Standard library (Tatva, eventually)
└── Makefile
```

---

## The Vision

> *"Tatva is the final thread of software development. A language where you can write a neural network, a database query, and an OS kernel in the same paragraph of English — and have it run faster than hand-coded assembly."*

The software world has spent 70 years building a Tower of Babel — Python for AI, C++ for systems, JavaScript for web, SQL for data, Swift for mobile. Every boundary between these worlds costs engineers weeks of glue code, performance loss, and mental overhead.

Tatva tears down the tower. One language. One binary. Every ecosystem. No compromises.

---

## Contributing

Tatva is in its earliest phase. If you're a compiler engineer, LLVM contributor, or just someone who believes the fragmentation of software is a solvable problem — open an issue. Start a conversation.

The roadmap is public. The vision is clear. The hard work starts now.

---

## License

MIT — because foundational technology should be free.

---

<div align="center">

**तत्त्व** &nbsp;·&nbsp; *Fundamental Reality*

*Write like a human. Execute like a machine.*

</div>
