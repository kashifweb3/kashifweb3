### Security Engineer & Systems Architect | Rust & Applied Math

Building **CircuitGuard (ZeroDrift AI)** — an open-source, API-first runtime security middleware and transaction signing firewall engineered in **Rust** to stop high-velocity financial drains, AI agent tool abuse, and internal lateral movement.

---

#### Core Architecture & Focus Areas
- **Low-Latency Decision Engine (Rust):** Fail-closed state machines, idempotency enforcement, and microsecond-level request evaluation.
- **Statistical Circuit-Breakers:** Multi-window velocity tracking (`1m` to `7d`), Z-score anomaly scoring, and real-time accounting invariants.
- **AI Runtime Guardrails:** Cosine similarity, vector intent filtering, and Shannon entropy detection to block prompt injections and unauthorized agent actions.
- **Graph-Based Blast-Radius Control:** Live privilege graphs and shortest-path pruning (`BFS` / `Dijkstra`) to isolate compromised identities before they reach signing infrastructure.
- **Transaction Simulation & Tamper-Evident Telemetry:** Pre-execution dry-run verification, cryptographic policy enforcement, and SHA-256 chained audit logs.

---

#### Tech Stack & Ecosystem
- **Systems & Backend:** `Rust`, `Tokio`, `Axum`, `Linux (Ubuntu)`, `Docker`, `Redis`, `PostgreSQL`
- **Math, AI & Graph Engines:** `ndarray`, `statrs`, `petgraph`, `ONNX Runtime (ort)`
- **Cryptography & Web3 Security:** `ring`, `ed25519-dalek`, `sha2`, `alloy`, `revm`

---

#### Current Engineering Roadmap
- [x] **Architecture:** 8-Layer Autonomous Runtime Security & Transaction Firewall Blueprint
- [ ] **Phase 1:** Core Rust Systems Foundation & Statistical Anomaly Engine (`TxGuard-CLI` & `CircuitBreaker-v1`)
- [ ] **Phase 2:** AI Agent Vector & Entropy Guardrail Proxy (`VectorWall-Proxy`)
- [ ] **Phase 3:** Graph Lateral Movement Isolator & Pre-Execution Transaction Simulator (`CircuitGuard Core MVP`)
