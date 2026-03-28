<h1 align="center">norejs</h1>

<p align="center">
  <strong>JavaScript infrastructure research — micro-frontend, SSR, Service Worker & build tools</strong>
</p>

---

Exploring the deep end of frontend engineering. Frameworks and libraries that push browser boundaries.

### Micro-Frontend

| Project | Description |
|---------|-------------|
| **[minister](https://github.com/norejs/minister)** | Micro-frontend framework with **iframe + Proxy sandbox** — cross-app communication, shared base modules, centralized upgrades |
| **[mfe-checklist](https://github.com/norejs/mfe-checklist)** | Automated evaluation checklist for micro-frontend frameworks — compare features, test custom implementations |

### Service Worker & Performance

| Project | Description |
|---------|-------------|
| **[prefetch](https://github.com/norejs/prefetch)** | Intelligent data prefetching via Service Workers — request dedup, cross-app sharing, offline support, React hooks integration |
| **[swiftcom](https://github.com/norejs/swiftcom)** | Call ServiceWorker methods like main-thread functions (`npm i swiftcom`) |

### Frameworks

| Project | Description |
|---------|-------------|
| **[j20](https://github.com/norejs/j20)** | Next-gen UI framework from scratch — JSX, Fiber-inspired, custom reactivity (codename "歼20") |
| **[nore-ssr](https://github.com/norejs/nore-ssr)** | Lightweight, universal server-side rendering — framework-agnostic |

### Utilities

| Project | Description |
|---------|-------------|
| **[firestar](https://github.com/norejs/firestar)** | Canvas particle animation — fire & star effects (`npm i @norejs/firestar`) |
| **[norejs](https://github.com/norejs/norejs)** | Monorepo — @norejs/cli (Rollup bundler), React utils, table engine |

### Quick Start

```bash
# Use swiftcom to simplify ServiceWorker communication
npm install swiftcom

# Evaluate micro-frontend frameworks
git clone https://github.com/norejs/mfe-checklist
cd mfe-checklist && npm install && npm start
```
