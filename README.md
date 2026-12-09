<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark-v2.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light-v2.svg" />
    <img alt="Paolo Llantén — AI Systems, Compilers & Product Engineer" src="./assets/hero-dark-v2.svg" width="100%" />
  </picture>
</div>

<br />

<div align="center">

[![pproyect](https://img.shields.io/badge/pproyect-local%20LLM%20engines-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://github.com/pnll1991/pproyect)
[![X / Twitter](https://img.shields.io/badge/@pnll1991-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/pnll1991)
[![GitHub](https://img.shields.io/badge/GitHub-pnll1991-18181B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pnll1991)
[![Location](https://img.shields.io/badge/Argentina-UTC--3-27272A?style=for-the-badge)](#)

</div>

---

### About

I engineer systems **from the silicon up to the business layer** — writing custom **CUDA `sm_86` kernels**, **WebAssembly GC bytecode compilers**, **multi-agent orchestration platforms**, and **multi-tenant vertical SaaS / ERPs** used in real operations.

My edge is combining low-level systems engineering with years of **product, growth, and UX rigor**: I care as much about zero-register-spill FP8 kernels and PostgreSQL RLS isolation as I do about shipping products that convert and scale.

**Currently:** shipping [`pproyect`](https://github.com/pnll1991/pproyect) — two local LLM inference engines (Inkling 2 Mini + Qwen4-35B-A3B) squeezed onto a single 24 GB RTX 3090, with the receipts (full benchmark tables) in its README.

---

### Flagship Open Source

| Project | Domain | Highlights |
| :--- | :--- | :--- |
| **[`pproyect`](https://github.com/pnll1991/pproyect)** | **CUDA Inference · Local LLM Engines** | High-performance fork of Project Maya (`maya-ik2`) running **Inkling 2 Mini** and **Qwen4-35B-A3B** on a single **24 GB RTX 3090** (`sm_86`): custom FP8 Flash Attention (**69.7 TFLOPS** @ 131K), Hybrid N-gram4 + DSpark speculative decoding (**441.8 tok/s** code editing), DFlash2 Qwen4 at **512K–1M context**, exact **0-diff parity**, **28.65 W** idle in P8 and **0 register spills** in 82/82 hot kernels. |
| **[`deep-proyect`](https://github.com/pnll1991/deep-proyect)** | **CUDA Inference & Test-Time Compute** | High-performance C++/CUDA engine (`maya-ik2`) + **DeepConf** test-time compute loop, adversarial verification & hardened `bubblewrap` Python sandbox for running **Inkling 2 Mini (26B Looped MoE)** on a single **24 GB RTX 3090** (128–212 tok/s, 344K context). |
| **[`pz-web`](https://github.com/pnll1991/pz-web)** | **Compilers · WasmGC · Graphics** | Clean-room browser port of **Project Zomboid (v42)** powered by **JDK 25 + TeaVM WasmGC**, 35 bytecode transformers, GLSL AST → WebGL2 translation, Bullet C++ → Wasm, SQLite Wasm JDBC & a WebSocket ↔ UDP RakNet multiplayer bridge. |
| **[`p4-bot`](https://github.com/pnll1991/p4-bot)** | **Multi-Agent Platforms & MCP** | Fork of T3 Code built around persistent autonomous bots: multi-bot rooms, chief orchestrator delegation, proactive scheduling, 2-way Telegram bridge, Google Meet integration & per-bot **MCP + Composio** toolkits. |
| **[`ux-craft`](https://github.com/pnll1991/ux-craft)** | **Design Engineering** | Portable, dependency-free agent skill turning **30 evidence-led UX principles** and 6 web playbooks into auditable interfaces — not vague laws pasted into a prompt. |
| **[`maya-inkling-mini`](https://github.com/pnll1991/maya-inkling-mini)** | **GPU Systems** | Project Maya (`maya-ik2`) fork with all experts resident in VRAM on a single 24 GB GPU and cross-platform portability fixes — the base that grew into [`pproyect`](https://github.com/pnll1991/pproyect). |

---

### Selected Production Systems (Private)

- **Growthfy** — Multi-tenant operating system for marketing & growth agencies: clients, projects, hours, **ARCA/AFIP electronic invoicing (CAE + QR)**, client portal, Creative Studio AI & native **MCP** server backed by 68 PostgreSQL migrations with 100% RLS coverage.
- **Priam (`priam-soft` / `priam-lite`)** — Multi-tenant ERP for construction & architecture firms: certifications, cashboxes, atomic PL/pgSQL distributions, Cloudflare R2 storage & granular RBAC.
- **CarTech** — Local-first workshop & dealership operations platform (`Hono` + `node:sqlite` + `Vite` + `Alpine.js` + `Vercel Blob` public vehicle sheets + local Whisper/OCR).
- **FundedQuest & KoiSoft** — Financial analytics & Tradovate sync for Prop Firm traders, and multimodal AI bill-splitting with **AES-256-GCM** encrypted credentials.

---

### Core Stack

```text
Systems & GPU    │ CUDA (sm_86) · C++20 · OpenMP · JDK 25 · TeaVM WasmGC · WebGL2 · Emscripten
Backend & Data   │ PostgreSQL · PL/pgSQL · Supabase (RLS/Edge) · Node.js · Hono · Prisma · SQLite
AI & Agents      │ Test-Time Compute (DeepConf) · MCP · Vercel AI SDK · Speculative Decoding · Sandbox
Frontend & UX    │ TypeScript · Next.js · React 19 · Angular 20 · Alpine.js · Tailwind CSS · Core Web Vitals
```

---

<div align="center">
  <sub><i>"Build with intent. Measure with evidence. Ship from silicon to production."</i></sub>
</div>
