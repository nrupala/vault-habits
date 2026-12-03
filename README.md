# 🛡️ Vault Habits v1.1.9

[![Licence](https://img.shields.io/badge/licence-AGPL--3.0-blue.svg)](LICENSE)

**Zero-Trust. Zero-Knowledge. 100% Private.**

Vault Habits is a premium, decentralized productivity suite designed for users who refuse to compromise on privacy. Built with a "Security-First" philosophy, it transforms your browser into a high-performance encryption engine where your notes, tasks, and habits are sealed with military-grade AES-256-GCM.

### 🌐 The Vault Ecosystem
Experience the full suite or use focused mini-apps for specific workflows:
- **[Vault Tracker](https://nrupala.github.io/vault-tracker/)** (Parent App)
- **[Vault Tasks](https://nrupala.github.io/vault-tasks/)** (Tasks & Calendar)
- **[Vault Notes](https://nrupala.github.io/vault-notes/)** (Notes & Research)
- **[Vault Habits](https://nrupala.github.io/vault-habits/)** (Habits & Streaks)
- **[Vault Ledger](https://nrupala.github.io/vault-ledger/)** (Finance & Budget)

![Vault Habits Icon](public/icon-512.png)

## Getting started

**Use it:** open the web app at https://nrupala.github.io/vault-habits/ — it runs
entirely in your browser; your data is encrypted locally (AES-256-GCM) and never
leaves your device. Android and desktop (Electron) builds are produced from this
repository's release workflows.

**Develop:**

```bash
npm install     # install dependencies
npm run dev     # Vite dev server
npm test        # vitest suite (src/tests/)
npm run build   # type-check + production build
```

Full help is in [HELP.md](HELP.md); deployment notes are in [Deploy.md](Deploy.md).

## ✨ New in v1.1.0
- **📱 Mobile Maturity**: High-fidelity PWA support with `viewport-fit=cover` for iOS/Android notch support and standalone native builds.
- **🔄 Universal Data Import**: Seamlessly import data from **JSON**, **Plain Text**, and **iCalendar (.ics)** formats directly into your encrypted vaults.
- **🔢 Version Tracking**: Official versioning now visible in-app (v1.1.0).

## 🛡️ The Trust Manifest: Why Vault Habits?

In an era of "Privacy Theater," Vault Habits is built on **Absolute Privacy by Architecture**. We don't ask for your trust; we make it mathematically irrelevant.

### 💎 Our USP: Unbreakable Sovereignty
1. **Zero-Knowledge by Default**: We never see your password, your keys, or your data. Encryption happens on *your* CPU, before storage.
2. **No Cloud Sync**: There is no sync feature and no server. Your vault stays in this device's IndexedDB until you export it yourself — and exports are plaintext files (see "Network and storage behaviour" below).
3. **No Account, No Tracking**: No sign-ups, no cookies, no analytics. Your identity is your Master Password.
4. **Local Mastery**: Your database is on your device. You own the hardware, the database, and the keys.

---

## 🔒 The Zero-Trust Model
Vault Habits operates on a **Local-Only** data persistence model:
1. **No Backend**: Your data never touches a server.
2. **PBKDF2 Derivation**: Your master password is used to derive a local encryption key (600,000 iterations, SHA-256, 16-byte random salt; the derived AES-256-GCM key is non-extractable).
3. **AES-GCM Encryption**: All content is encrypted *before* it hits the storage layer.
4. **Decentralized Storage**: Data is saved in your browser's IndexedDB, accessible only through your master key.

**Storage standard (decided 2026-10-18):** This app is migrating from IndexedDB (Dexie.js) to SQLite with SQLCipher — the whole database file encrypted with AES-256, keys derived from your master password and never leaving your device. Until the migration lands, the app runs on Dexie/IndexedDB with all content AES-256-GCM encrypted before it reaches the storage layer. Zero-knowledge throughout: we never hold your keys or your data.

## Network and storage behaviour (as built)

- **Network calls:** the app makes no fetch, XMLHttpRequest, or WebSocket calls and has no backend. The web build loads the Inter typeface from Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`); that request carries standard network information (such as your IP address) and no vault content — see `public/privacy.html`. Outbound links (GitHub, Buy Me a Coffee, GitHub Sponsors) open only when you click them. The Electron build loads `http://localhost:5173` in development only.
- **Voice input:** optional voice entry and dictation use the browser / operating-system speech service (`SpeechRecognition`); audio is processed by that provider under its own policy, only the transcript is parsed on-device, and the app stores no audio — see `public/privacy.html`.
- **Service worker:** the PWA service worker precaches the build output so the app works offline. Its config also carries a network-first rule for `/api/` paths, although this app has no API.
- **Storage points:** IndexedDB databases `VaultTrackerDB` (vaults, items, settings) and `VaultRescueDB` (pre-migration rescue snapshot), both via Dexie; the theme preference in `localStorage`. No cookies are set.
- **What is plaintext in storage:** vault name, item type, created/updated timestamps, priority, flagged state, colour, and tags are stored unencrypted so the app can sort and filter without unlocking every payload. Item payloads (titles and content inside the payload) are AES-256-GCM encrypted before storage, as are item history payloads.
- **Exports are plaintext:** JSON, CSV, and TXT exports contain your decrypted data. Keep exported files somewhere safe; anyone who can open the file can read it.
- **Android permission:** the Android manifest declares `android.permission.INTERNET` (Capacitor web-technology requirement; not used to send your content) and a non-exported FileProvider. The Electron preload exposes a read-only `vaultDesktop` bridge (`platform`, `version`).

## 🛠️ Tech Stack
- **Frontend**: React 19, TypeScript, Vite
- **Styling**: Vanilla CSS, Framer Motion (Animations)
- **Engine**: Web Crypto API; storage today is Dexie/IndexedDB (SQLite + SQLCipher is the family standard, migration in progress — see the storage-standard note above)
- **Tooling**: Capacitor (Mobile), Vitest (Tests)

---
Copyright © 2026 Nrupal Akolkar. Licensed under AGPL-3.0.

