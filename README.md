<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0a0f,50:00ff88,100:00d4ff&height=160&section=header&text=NEX&fontSize=56&fontColor=ffffff&fontAlignY=36&animation=fadeIn" alt="NEX" />

<p>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=3200&pause=600&color=00FF88&center=true&vCenter=true&width=680&lines=Author+of+NEX;A+programming+language+I+built+from+scratch;Compilers+%C2%B7+LLVM+%C2%B7+Systems;Rust+%C2%B7+Go+%C2%B7+Python" alt="Typing SVG" />
</p>

<h1>NEX</h1>

<p><b>Language &amp; systems engineer</b><br/>
I build the tools I want to exist — compilers, runtimes, and the infrastructure around them.</p>

<p>
  <img src="https://img.shields.io/badge/Public%20Repos-61-00ff88?style=for-the-badge&logo=github&logoColor=white" alt="Repos" />
  <img src="https://img.shields.io/badge/Lines%20of%20Code-%7E300k-00d4ff?style=for-the-badge" alt="Lines" />
  <img src="https://img.shields.io/badge/Tests-1800%2B-7b61ff?style=for-the-badge" alt="Tests" />
  <img src="https://img.shields.io/badge/Languages-10-ffb020?style=for-the-badge" alt="Languages" />
</p>

<p>
  <a href="mailto:cokovali10@gmail.com"><img src="https://img.shields.io/badge/Email-cokovali10%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://t.me/Orangeali0"><img src="https://img.shields.io/badge/Telegram-%40Orangeali0-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
  <a href="https://cokovali10-sketch.github.io/"><img src="https://img.shields.io/badge/Website-cokovali10--sketch.github.io-00ff88?style=for-the-badge&logo=githubpages&logoColor=white" alt="Website" /></a>
</p>

</div>

---

## The one thing I want you to see

### NEX — a programming language, written from scratch

NEX is a native-compiled language built in Rust: source → lexer → parser → type
checker → NEX IR → LLVM IR → native executable. No interpreter, no transpiler,
no wrapper around another runtime.

```nex
fn add(a: i64, b: i64) -> i64:
    return a + b

fn main():
    var total = 0
    var i = 1
    while i <= 5:
        total = total + i
        i = i + 1
    print(total)
    print(add(2, 3))
```

<p align="center">
  <a href="https://github.com/cokovali10-sketch/NEX"><img src="https://img.shields.io/badge/Repository-NEX-00ff88?style=for-the-badge&logo=github&logoColor=white" alt="NEX repo" /></a>
  <img src="https://img.shields.io/badge/Backend-LLVM%20IR-7b61ff?style=for-the-badge&logo=llvm&logoColor=white" alt="LLVM" />
  <img src="https://img.shields.io/badge/Written%20in-Rust-dea584?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Tests-31%20passing-brightgreen?style=for-the-badge" alt="Tests" />
  <img src="https://img.shields.io/badge/Status-0.1%20Language%20Foundation-f59e0b?style=for-the-badge" alt="Status" />
</p>

| Layer | State |
|---|---|
| Lexer, parser, AST, diagnostics | Done |
| Semantic analysis + type inference (core subset) | Done |
| NEX IR, LLVM textual IR backend, native exe generation | Done |
| CLI (`nex`), end-to-end tests, example projects | Done |
| Generics, full stdlib, package manager, debugger, profiler, NEX Studio | Not yet |

**Design rules I hold it to:** simple programs, native output, every supported
feature covered by a test, and no performance or compatibility claim without a
measurement. Status is documented in the repo, including what does not work.

📄 [Language spec](https://github.com/cokovali10-sketch/NEX/blob/master/specs/language.md) ·
[Grammar](https://github.com/cokovali10-sketch/NEX/blob/master/specs/grammar.md) ·
[Compiler architecture](https://github.com/cokovali10-sketch/NEX/blob/master/specs/compiler.md) ·
[Roadmap](https://github.com/cokovali10-sketch/NEX/blob/master/ROADMAP.md)

---

## Selected work

| Project | Language | What it is |
|---|---|---|
| [**NanoContainer**](https://github.com/cokovali10-sketch/NanoContainer) | Go | Linux container runtime from first principles: namespaces, cgroups v2, overlayfs, seccomp, bridge networking, 12,300+ lines |
| [**CoreEDR**](https://github.com/cokovali10-sketch/CoreEDR) | Rust | EDR engine: YARA scanning, ML classification, encrypted quarantine, MITRE ATT&CK mapping, REST API + web UI |
| [**SpectreShield**](https://github.com/cokovali10-sketch/SpectreShield) | Go | eBPF endpoint monitoring daemon, rootkit and behavioral detection, 24 security modules |
| [**ThreatForge**](https://github.com/cokovali10-sketch/ThreatForge) | Python | SOC platform: network monitoring, detection rules, incident response, forensics, dashboards |
| [**Helix**](https://github.com/cokovali10-sketch/helix) | Rust / Go / TS | SOC observability: purpose-built time-series database (WAL, memtable, SSTable) replacing ClickHouse + Prometheus |
| [**Ghostly**](https://github.com/cokovali10-sketch/Ghostly) | Python | Cookie-less, GDPR-friendly web analytics: single binary, SQLite, 3 KB script |
| [**glassparse-ai**](https://github.com/cokovali10-sketch/glassparse-ai) | Go | LLM-ready scraper: chaotic HTML → JSON, Markdown and embeddings with self-healing selectors |
| [**caffeine-glass-ui**](https://github.com/cokovali10-sketch/caffeine-glass-ui) | HTML / WebGL | Interactive 3D WebGL storefront with a glassmorphism design system |
| [**AgentMesh**](https://github.com/cokovali10-sketch/AgentMesh) | Python | Multi-agent orchestration: planner, router, layered memory, MCP tools, web panel |
| [**WorldScanner**](https://github.com/cokovali10-sketch/WorldScanner) | Kotlin | Minecraft region-file scanner: blocks, items, entities → JSON, CSV, TXT |

Full list → [github.com/cokovali10-sketch?tab=repositories](https://github.com/cokovali10-sketch?tab=repositories)

---

## What I work with

| Area | Stack |
|---|---|
| **Languages** | Rust · Go · Python · TypeScript · Kotlin · Java · C++ · NEX |
| **Compilers & runtimes** | LLVM IR · lexing/parsing · type systems · IR design · native codegen |
| **Systems** | Linux namespaces, cgroups v2, eBPF, seccomp, overlayfs, syscalls |
| **Security** | EDR/XDR, YARA, Sigma, MITRE ATT&CK, honeypots, threat detection |
| **AI** | MCP servers, multi-agent orchestration, RAG, local models (Ollama) |
| **Web** | WebGL/Three.js, FastAPI, aiogram, REST/gRPC, SQLite |
| **Infra** | Docker, Kubernetes, Helm, GitHub Actions |

---

## How I build

- **From scratch, then compare.** I rebuild a thing to understand it — a container runtime, a TSDB, a compiler — and only then judge the standard implementation.
- **Honest status.** Every serious repo states what works, what is partial, and what is missing. No inflated line counts, no fake benchmarks.
- **Tested in CI.** Every repository ships a workflow; where the workflow is red, the README says so.
- **Depth over volume.** 61 repositories is a byproduct, not a goal. The goal is that the language and its toolchain hold up.

---

<div align="center">

<img src="https://streak-stats.demolab.com/?user=cokovali10-sketch&theme=transparent&hide_border=true&stroke=00ff88&ring=00ff88&fire=00d4ff&currStreakLabel=00ff88" alt="Streak" />

<sub>Open to collaboration on compilers, runtimes, and systems infrastructure.</sub>

</div>
