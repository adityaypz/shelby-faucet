# 🚰 Shelby Faucet

A premium testnet token faucet UI for the **Shelby Protocol** (Shelbynet). Claim free ShelbyUSD and APT tokens for development and testing.

![Shelby Faucet](https://img.shields.io/badge/Network-Shelbynet-8b5cf6?style=for-the-badge) ![Chain ID](https://img.shields.io/badge/Chain_ID-110-60a5fa?style=for-the-badge) ![Aptos](https://img.shields.io/badge/Base_Layer-Aptos-34d399?style=for-the-badge)

## ✨ Features

- **Dark Glassmorphism UI** — Premium design with animated orb background and subtle grid overlay
- **ShelbyUSD / APT Toggle** — Switch between token types with a single click
- **Real-time Address Validation** — Validates `0x` hex Aptos wallet addresses as you type
- **Confetti Animation** — Celebratory particle burst on successful token claims
- **Claim History** — Tracks your last 10 claims in localStorage
- **Fully Responsive** — Mobile-first design that works on all screen sizes
- **Zero Dependencies** — Self-contained single HTML file (vanilla JS + CSS)

## 🚀 Quick Start

Just open `index.html` in your browser — no build step, no dependencies, no server needed.

```bash
# Clone the repo
git clone https://github.com/adityaypz/shelby-faucet.git
cd shelby-faucet

# Open in browser
start index.html    # Windows
open index.html     # macOS
xdg-open index.html # Linux
```

## 🔧 How It Works

1. **Select Asset** — Choose between ShelbyUSD (for upload fees) or APT (for gas fees)
2. **Enter Wallet Address** — Paste your Aptos wallet address (0x...)
3. **Claim Tokens** — Tokens are sent to your wallet via the Shelbynet faucet API
4. **View on Explorer** — Click the link to verify your transaction

## 🌐 Network Info

| Property | Value |
|----------|-------|
| Network | Shelbynet |
| Chain ID | 110 |
| Base Layer | Aptos |
| Faucet API | `faucet.shelbynet.shelby.xyz` |
| Explorer | [explorer.shelby.xyz/shelbynet](https://explorer.shelby.xyz/shelbynet) |

## 🛠 Tech Stack

- **HTML5** — Semantic markup
- **Vanilla CSS** — Custom properties, glassmorphism, CSS animations
- **Vanilla JavaScript** — No frameworks, no bundlers
- **Google Fonts** — Inter + JetBrains Mono
- **Canvas API** — Confetti particle system

## 📁 Project Structure

```
shelby-faucet/
└── index.html    # Everything in one file (30KB)
```

## 🔗 Related Links

- [Shelby Protocol](https://shelby.xyz)
- [Shelby Docs](https://docs.shelby.xyz)
- [Shelby Explorer](https://explorer.shelby.xyz/shelbynet)

## 📄 License

MIT
