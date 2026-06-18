# 🔍 Contract Security Scanner — Free Smart Contract Audit Tool

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/Live-Demo-5eead4?logo=ethereum)](https://cybermagi.space/tools/scanner/)
[![CyberMagi](https://img.shields.io/badge/Powered_by-CyberMagi-5eead4)](https://cybermagi.space)

**One-click detection of honeypots, rugpulls, minting exploits, and blacklists.**  
Supports ETH / BSC / Polygon / Arbitrum / Optimism.

> 中文：输入合约地址 → 一键检测貔貅/蜜罐/增发/黑名单。免费、开源。

---

## ✨ Features

- 🔴 **Honeypot Detection** — can you sell after buying?
- 🐷 **Ponzi/Rugpull Patterns** — hidden mint, proxy upgrade, owner privileges
- 📊 **Liquidity Analysis** — locked? burned? in a single wallet?
- 🚫 **Blacklist Check** — is your address blocked from transfers?
- ⚡ **Multi-chain** — ETH, BSC, Polygon, Arbitrum, Optimism
- 🔒 **100% Client-side** — your address never leaves your browser

## 🚀 Quick Start

```
1. Go to https://cybermagi.space/tools/scanner/
2. Paste a token contract address
3. Click "Scan"
4. See the risk report in seconds
```

No install. No signup. No API key.

## 📸 Screenshot

The scanner shows a clean dark-themed UI with:
- Risk score (0-100)
- Category breakdown (honeypot / liquidity / ownership / code)
- Individual check results with pass/warn/fail indicators

## 🛠 Tech Stack

- **Frontend**: Pure HTML/CSS/JS — zero dependencies
- **Data**: On-chain queries via public RPC endpoints
- **Hosting**: Static file server, ~10KB gzipped
- **Privacy**: All analysis runs client-side

## 📂 File Structure

```
contract-scanner/
├── index.html        # Complete scanner (self-contained)
├── README.md
└── LICENSE
```

## 🎯 Use Cases

- **DeFi traders** — check tokens before apeing in
- **Launchpad users** — verify presale tokens
- **Airdrop hunters** — avoid scam tokens
- **Developers** — audit your own contracts

## 🤝 Contributing

Found a false positive? Want to add a chain? PRs welcome!

1. Fork this repo
2. Add your detection logic
3. Submit a PR with example addresses

## 📜 License

MIT — do whatever you want. Just don't use this to scam people.

## 🔗 Links

- **Live Demo**: [cybermagi.space/tools/scanner](https://cybermagi.space/tools/scanner/)
- **More Free Tools**: [cybermagi.space/devtools](https://cybermagi.space/devtools/)
- **Gas Tracker Extension**: [github.com/cybermagi/gas-eye](https://github.com/cybermagi/gas-eye)

---

Built with ❤️ by [CyberMagi](https://cybermagi.space) — Free AI Tools for Everyone
