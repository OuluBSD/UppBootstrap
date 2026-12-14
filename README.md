# UppBootstrap

> Part of the OuluBSD U++ ecosystem. For an overview of all repositories and how they depend on each other, see [OuluBSD/Map](https://github.com/OuluBSD/Map).

**Zero-dependency U++ `umk` bootstrap toolchain for all system toolchains and shells.**

Part of the **OuluBSD U++ Modularization Architecture**:
```
UppBootstrap  <--  AdvancedBuilder (UppBuilder)  <--  BazaarCore  <--  IDE (DevEnv)
```
1. **`UppBootstrap`** (this repo) — Zero-dependency toolchain bootstrap (`umk` compiler & build methods).
2. **`AdvancedBuilder` (`UppBuilder`)** — Meta-builder with the 3-pillar bridge, deterministic config keys, and assembly chaining.
3. **`BazaarCore`** — Foundation assembly (`staged/uppsrc`), single amalgamated `Core/Ext`, and Tier 3 packages (`Docking`, `Terminal`, `Manager`...).
4. **`IDE` (`DevEnv`)** — Modular developer environment application built on top of `BazaarCore` via `UppBuilder`.

---

## 🎯 Purpose & Scope

The sole mission of `UppBootstrap` is to bring up the U++ build system on an empty system without requiring:
- Any pre-existing U++ installation or TheIDE binary
- Any external language runtime (zero Python, Perl, Node, Ruby)
- Any third-party build tools (works purely with standard system C++ compilers and shells)

It performs three distinct stages:
1. **Toolchain Detection & Build Method Provisioning**: Detects host C++ compiler (`clang++`, `g++`, `cl.exe`) and generates canonical `.bm` method files (`CLANG.bm`, `GCC.bm`, `MSVS22x64.bm`, `CLANG_macOS.bm`) in `~/.config/u++/theide/`, `~/.upp/theide/` or `%APPDATA%\u++\theide\`.
2. **Resource Transpilation**: Converts U++ `.brc` binary resource manifests into `.brcc` C++ compilation units.
3. **`umk` Build & Verification**: Executes the platform Makefile (`Makefile.linux64`, `Makefile.macos15`) or MSVC compilation unit to produce `bin/umk` (`bin/umk.exe`) and verifies functional execution via `--help`.

---

## 🚀 Quick Start (Fast Happy-Case)

### 1. Instant Bootstrap from Upstream U++ (Zero Manual Checkout)
```bash
git clone https://github.com/OuluBSD/UppBootstrap.git
cd UppBootstrap

# Downloads cached upstream release tarball (~29 MB) and bootstraps umk in seconds:
./bootstrap.sh --upstream
```

### 2. Bootstrap from OuluBSD BazaarCore (Upcoming Modular Framework)
```bash
# Fetches modular BazaarCore and bootstraps modern toolchains:
./bootstrap.sh --bazaar
```

### 3. Bootstrap from Existing Local Repository
```bash
# Point to your local U++ source tree:
./bootstrap.sh --upp-root /path/to/upp-root
```

### Windows (PowerShell or CMD)

```powershell
# PowerShell:
.\bootstrap.ps1 -UppRoot C:\Dev\upp-root
# Or CMD:
bootstrap.cmd --upp-root C:\Dev\upp-root
```

---

## 📂 Repository Layout

```
UppBootstrap/
├── bootstrap.sh            # POSIX shell entrypoint (sh / bash)
├── bootstrap.ps1           # Windows PowerShell entrypoint (MSVC auto-discovery)
├── bootstrap.cmd           # Windows CMD batch entrypoint
├── Makefile                # Minimal Makefile wrapper
├── src/
│   └── main.cpp            # Zero-dependency C++11 toolchain & umk builder
├── methods/                # Canonical U++ build method templates
│   ├── CLANG.bm
│   ├── GCC.bm
│   ├── MSVS22x64.bm
│   └── CLANG_macOS.bm
├── .github/
│   └── workflows/
│       └── ci.yml          # Multi-OS CI matrix (Linux, macOS, Windows)
├── AGENTS.md               # Technical notes for AI agents
└── README.md
```

---

## 🛠️ CLI Options

```
Usage: upp-bootstrap [options]

Options:
  --bootstrap, -bs      Bootstrap umk and configure default methods (default action)
  --upp-root PATH       Root directory of U++ source tree (default: auto-detected)
  --methods-dir PATH    Directory containing template .bm methods
  --install-methods     Only install .bm build methods to host config
  --verify              Verify umk executable execution
  --verbose, -v         Enable verbose diagnostic logs
  --help, -h            Show help documentation
```

---

## 📜 License

BSD-2-Clause / Ultimate++ License.
