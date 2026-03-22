<div align="center">

# ⟁ GHSPOOF SCANNER

### `v2.0` — GitHub Commit Authenticity Analyzer

<br>

<img src="https://img.shields.io/badge/PYTHON-3.10+-00FFFF?style=for-the-badge&logo=python&logoColor=00FFFF&labelColor=0A0A0F" alt="Python"/>
<img src="https://img.shields.io/badge/GUI-CustomTkinter-FF00FF?style=for-the-badge&logo=python&logoColor=FF00FF&labelColor=0A0A0F" alt="GUI"/>
<img src="https://img.shields.io/badge/API-GitHub_REST_v3-39FF14?style=for-the-badge&logo=github&logoColor=39FF14&labelColor=0A0A0F" alt="API"/>
<img src="https://img.shields.io/badge/LICENSE-MIT-FFE600?style=for-the-badge&labelColor=0A0A0F" alt="License"/>

<br>
<br>

```
╔══════════════════════════════════════════════════════════════════════════╗
║                                                                          ║
║   ANYONE CAN IMPERSONATE ANYONE ON GITHUB.                               ║
║                                                                          ║
║   This tool catches them.                                                ║
║                                                                          ║
║   Push-Event Cross-Referencing • Impersonation Detection                 ║
║   Ghost Author Scanning • Timestamp Forensics • Bulk Pattern Analysis    ║
║                                                                          ║
╚══════════════════════════════════════════════════════════════════════════╝
```

**Stop getting rugged by fake GitHub repos. Verify before you ape.**

<br>

[**🔬 How It Works**](#-how-it-works) · [**🎯 Real Spoofs Caught**](#-real-spoofs-caught-in-the-wild) · [**⚡ Install**](#-installation) · [**🕹️ Usage**](#%EF%B8%8F-usage) · [**🧠 Detection Flags**](#-detection-flags)

<br>
</div>

---

<br>

## 🧬 The Problem

Git does **NOT** verify who made a commit. Anyone with push access can do this:

```bash
git config user.name "vitalik.eth"
git config user.email "vitalik@ethereum.org"
git commit -m "feat: groundbreaking protocol upgrade"
git push
```

**That commit now shows Vitalik's avatar and profile on GitHub.** No verification needed. No alert triggered. GitHub links it by email match — and millions of people trust it at face value.

This is being actively exploited in crypto:

- 🪙 **Token scammers** clone legitimate repos and make it look like known founders are committing
- 🎭 **Impersonators** create orgs with display names matching real devs
- 📅 **Green square farmers** backdate fake commits to look like experienced developers
- 👻 **Ghost authors** use email addresses of real people who never actually contributed

**If you're making investment decisions based on GitHub activity — you need to verify it.**

<br>

---

<br>

## 🔬 How It Works

Most scanners just check if commits are signed. That catches maybe 20% of spoofs.

**GHSPOOF SCANNER v2 goes deeper with 3 layers no other tool has:**

<br>

### Layer 1: Push Event Cross-Reference (The Kill Shot)

GitHub's Events API records **who actually pushed each commit** — not just who the commit *claims* as author. This is the single most powerful spoof detector:

```
Commit says:    Author: aeyakovenko <anatoly@solana.com>     ← anyone can set this
Events API:     Pushed by: PerpolatorLabs                     ← GitHub recorded the REAL pusher
                                    ↑
                        THESE DON'T MATCH = SPOOFED
```

### Layer 2: Identity Forensics

- **Impersonation Detection** — Does the repo owner's display name mimic a different, well-known developer?
- **Fresh Account Alert** — Was the repo owner's account created in the last 30 days?
- **Ghost Author Scan** — Are commit emails linked to accounts that don't exist?

### Layer 3: Temporal & Behavioral Analysis

- **Backdated commits** — Dated before the repo was even created
- **Future-dated commits** — Timestamps set in the future
- **Bulk patterns** — Suspiciously regular automated commit intervals (green square farming)
- **Signature verification** — GPG/SSH signing status on every commit

<br>

---

<br>

## 🎯 Real Spoofs Caught In The Wild

### Case Study 1: `PerpolatorLabs/percolator`

A repo impersonating **Anatoly Yakovenko** (Solana co-founder):

| Evidence | Detail |
|:---------|:-------|
| 🔴 **709 commits** all claim | `aeyakovenko <anatoly@solana.com>` |
| 🔴 **Events API reveals** | Actual pusher: `PerpolatorLabs` — **NOT aeyakovenko** |
| 🔴 **Account age** | `PerpolatorLabs` created **March 21, 2026** — 1 day old |
| 🔴 **Display name** | Set to `"aeyakovenko"` — impersonation |
| 🔴 **Signatures** | Every single commit **UNSIGNED** |
| 🔴 **Not a fork** | Content copied, not forked from the real repo |

```
GHSPOOF SCANNER VERDICT:  ██████████████████  SPOOFED
Risk per commit: UNSIGNED(30) + PUSHER≠AUTHOR(50) + IMPERSONATION(45) + FRESH ACCOUNT(20) = 145
```

<br>

### Case Study 2: `sparklingonberry/sparklingonberry`

A "SparkOS" repo with 479 commits from people who never contributed:

| Evidence | Detail |
|:---------|:-------|
| 🔴 **479 commits** from | `psql`, `kafischer`, `rsms`, `lingonberryorg` |
| 🔴 **rsms** = | **Rasmus Andersson** (ex-Figma, 7.8k followers) — not contributing to unknown SparkOS |
| 🔴 **Repo owner** | `sparklingonberry` — has **ZERO** commits of their own |
| 🔴 **lingonberryorg** | Fresh account (Jan 2026), 1 follower — likely same person |
| 🔴 **Technique** | Uses `username@users.noreply.github.com` to auto-link real profiles |
| 🔴 **All commits** | **UNSIGNED** |

```
GHSPOOF SCANNER VERDICT:  ████████████████  CRITICAL
Fabricated contributor list using noreply email matching
```

<br>

---

<br>

## 🧠 Detection Flags

Every commit is scored against **13 detection rules**. Risk scores stack:

| Flag | Risk | What It Catches |
|:-----|:----:|:----------------|
| `PUSHER≠AUTHOR` | **50** | 🔥 Actual git pusher ≠ claimed commit author (Events API) |
| `IMPERSONATION` | **45** | 🎭 Repo owner display name mimics a different user |
| `FUTURE-DATED` | **40** | ⏰ Commit timestamp set in the future |
| `GHOST AUTHOR` | **35** | 👻 Author email not linked to any GitHub account |
| `UNSIGNED` | **30** | ✍️ No GPG/SSH signature |
| `GHOST COMMITTER` | **30** | 👻 Committer email not linked to any account |
| `CLONE NOT FORK` | **30** | 📋 Content duplicates another repo without forking |
| `BACKDATED` | **25** | 📅 Commit dated before the repo existed |
| `FRESH ACCOUNT` | **20** | 🆕 Repo owner account < 30 days old |
| `TIME MISMATCH` | **20** | ⏱️ Author date vs commit date differ > 24 hours |
| `BULK PATTERN` | **20** | 🤖 Suspiciously regular automated intervals |
| `AUTHOR≠COMMITTER` | **15** | 👥 Different people in author/committer fields |
| `NOREPLY MISMATCH` | **10** | 📧 GitHub noreply email doesn't match linked account |

<br>

### Risk Levels

```
  CLEAN     0        ██████████  All clear
  LOW       1-29     ██████████  Minor concerns
  MEDIUM    30-59    ██████████  Review recommended
  HIGH      60+      ██████████  Likely spoofed or forged
```

### Repo Verdicts

```
  HEALTHY       ██  Most commits signed, no anomalies
  CAUTION       ██  Many unsigned commits
  SUSPICIOUS    ██  Multiple spoofing indicators
  CRITICAL      ██  High-risk commits, possible forgery
  SPOOFED       ██  CONFIRMED: Pusher ≠ Author + Impersonation
```

<br>

---

<br>

## ⚡ Installation

```bash
git clone https://github.com/YOUR_USERNAME/ghspoof-scanner.git
cd ghspoof-scanner
pip install -r requirements.txt
```

**Dependencies:** Python 3.10+, `customtkinter`, `requests`

<br>

## 🕹️ Usage

```bash
python ghspoof_scanner.py
```

1. **Enter repo** — `owner/repo` or full GitHub URL
2. **Add token** *(optional)* — boosts rate limit from 60 → 5,000 requests/hr
3. **Set max commits** — default 100, up to 1,000
4. **SCAN** — wait for the cross-reference magic

<br>

### Getting a GitHub Token

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Generate a **classic** token with `public_repo` scope
3. Paste it into the TOKEN field

<br>

### Reading Results

Each commit card shows:

```
┌─────────────────────────────────────────────────────────────────────────┐
│ ██ a1b2c3d4  feat: groundbreaking protocol upgrade                  145│
│ ██ claims: aeyakovenko  pushed by: PerpolatorLabs  2026-03-22     HIGH │
│ ██ [PUSHER≠AUTHOR] [IMPERSONATION] [UNSIGNED] [FRESH ACCOUNT]         │
└─────────────────────────────────────────────────────────────────────────┘
        ↑                     ↑                                    ↑
  click SHA to          RED = mismatch                        click any
  open on GitHub        GREEN = matches                       flag for
                                                              details
```

<br>

---

<br>

## 🛡️ How To Protect Yourself

### As a developer — sign your commits:

```bash
# Generate GPG key
gpg --gen-key

# Tell git to use it
git config --global user.signingkey YOUR_KEY_ID
git config --global commit.gpgsign true
```

### As an investor/user — verify before you trust:

1. **Run GHSPOOF SCANNER** on any repo before making decisions
2. **Check if commits are signed** — the ✓ Verified badge means it's cryptographically proven
3. **Cross-reference the contributor list** — do these people actually know about this project?
4. **Check account ages** — fresh accounts impersonating known devs = red flag
5. **Verify forks** — legitimate derivatives fork the original; scammers copy without forking

<br>

---

<br>

## 📡 API Limitations

| Constraint | Detail |
|:-----------|:-------|
| **Events API** | Only retains ~90 days of push events — older commits can't be cross-referenced |
| **Rate limits** | 60 req/hr without token, 5,000/hr with token |
| **Private repos** | Requires a token with appropriate access |

<br>

---

<br>

<div align="center">

### Built for the culture. Stop trusting. Start verifying.

**If this tool saved you from a rug, star the repo.** ⭐

<br>

```
⟁ GHSPOOF SCANNER v2.0 — MIT License — Use responsibly
```

<br>

<img src="https://img.shields.io/badge/DYOR-Always_Verify-FF3131?style=for-the-badge&labelColor=0A0A0F" alt="DYOR"/>

</div>
