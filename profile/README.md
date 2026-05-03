# 🦾 DClawstack

**Kubernetes-native AI app store and operating system for companies.**

One platform. One subscription. 65 AI-native service apps.

## 🚀 What We're Building

- **DClaw Platform** — K8s operator, app store, shared backbone (auth, billing, shield, voice)
- **65 AI-Native Apps** — Independently branded & marketed (Adobe Creative Cloud model)
- **Local-First AI** — Ollama on Mac M4 96GB, cloud fallback via OpenRouter + Kimi
- **BYOK** — Customers bring their own API keys

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│  DPanel (Next.js + shadcn/ui) — 9-dot launcher │
├─────────────────────────────────────────────┤
│  DClaw Operator (Go) — K8s CRD lifecycle     │
├─────────────────────────────────────────────┤
│  Shared Services: Identity · Billing · Shield │
│  · Voice · Updater · Bus (Redis)             │
├─────────────────────────────────────────────┤
│  Per-App: Next.js · FastAPI · PostgreSQL     │
│  · Tauri Desktop · Helm Chart                │
└─────────────────────────────────────────────┘
```

## 📦 Products

| Product | Description | Repo |
|---------|-------------|------|
| DClaw Chat | AI conversations | [`dclaw-chat`](https://github.com/dclawstack/dclaw-chat) |
| DClaw Flow | Workflow automation | [`dclaw-flow`](https://github.com/dclawstack/dclaw-flow) |
| DClaw Med | Clinical intelligence | [`dclaw-med`](https://github.com/dclawstack/dclaw-med) |
| DClaw Learn | Education AI | [`dclaw-learn`](https://github.com/dclawstack/dclaw-learn) |
| DClaw Code | AI coding assistant | [`dclaw-code`](https://github.com/dclawstack/dclaw-code) |

## 🛠️ Tech Stack

- **Go** — K8s operator (controller-runtime)
- **Next.js 14 + Tailwind + shadcn/ui** — DPanel & app frontends
- **FastAPI + uvicorn** — App backends
- **Tauri v2** — Desktop apps
- **PostgreSQL + CloudNativePG** — Databases
- **Ollama** — Local LLMs

## 🤝 Contributing

We welcome contributions. See our [Contributing Guide](https://github.com/dclawstack/.github/blob/main/CONTRIBUTING.md).

## 🏢 Enterprise

Private white-label builds and proprietary connectors available. Contact us.
