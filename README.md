<div align="center">
  <img src="./assets/profile-banner-2.svg" width="100%" alt="vetmodev — Software Engineer" />
</div>

<h3 align="center">I build backend systems that stay up.</h3>

---

I'm vetmodev, a software engineer. I build backend systems and developer tools, and I care about the parts nobody demos: failure modes, latency budgets, and code that a stranger can read at 3 a.m.

I'd rather ship one system that survives real traffic than ten that look good in a demo.

## Selected work

- **[sluice](https://github.com/vetmodev/sluice)** — dependency-free HTTP load balancer in Go: least-connections selection that never locks, active health checks, retries that refuse to duplicate a `POST`, Prometheus metrics, graceful shutdown.
- **[quarry](https://github.com/vetmodev/quarry)** — append-only write-ahead log in Go: CRC-32C framing, segment rotation, torn-tail recovery that tells the truth about what survived a crash.
- **[funnel](https://github.com/vetmodev/funnel)** — token bucket rate limiting for sync and async Python, no runtime dependencies, deterministic tests via an injectable clock.
- **[latch](https://github.com/vetmodev/latch)** — lock-free single-producer/single-consumer ring buffer for the JVM, verified with a 200k-element concurrent transfer.
- **[bytepool](https://github.com/vetmodev/bytepool)** — bump allocator in C with overflow-safe alignment arithmetic and a sanitizer-clean test suite.
- **[spine](https://github.com/vetmodev/spine)** — header-only SPSC queue for C++20: cache-line padded, allocation-free, correct by the memory model.

## Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)

**Backend**

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Infrastructure**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## How I work

- **Design for failure first.** Retries, timeouts, and rollback paths get written before the happy path. Every service I ship has a runbook that a stranger can follow at 3 a.m.
- **Measure, then optimize.** No performance claim leaves my mouth without a benchmark in the repository and the hardware it ran on.
- **Small blast radius.** Feature flags, staged rollouts, and migrations that reverse with one command. Big changes get smaller before they get shipped.
- **Readable beats clever.** Code is read far more often than it is written. I optimize for the reviewer, not for the author.

## Signal

<p>
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=vetmodev&show_icons=true&count_private=true&hide_border=true&theme=transparent&rank_icon=github" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vetmodev&layout=compact&hide_border=true&theme=transparent&langs_count=8" alt="Top languages" />
</p>

<p>
  <img src="https://streak-stats.demolab.com?user=vetmodev&hide_border=true&theme=transparent" height="170" alt="Contribution streak" />
</p>

---

<p align="center">
  <sub>Every repository above has tests, CI, and a README that says what it does not do.</sub>
</p>
