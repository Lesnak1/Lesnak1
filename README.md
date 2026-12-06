<p align="center">
  <img src="./assets/header.svg" alt="Lesnak1 — Protocol Engineer, Web3 & AI Infrastructure, Ecosystem Growth" width="100%" />
</p>

<p align="center">
  <a href="https://proofofcite.com/"><img src="https://img.shields.io/badge/ProofOfCite-proofofcite.com-0F172A?style=for-the-badge&logo=vercel&logoColor=60A5FA&labelColor=090D16" alt="ProofOfCite" /></a>
  <a href="https://proofofcite.com/tools/ai-crawler-checker"><img src="https://img.shields.io/badge/Live_Tool-AI_Crawler_Checker-0F172A?style=for-the-badge&logo=cloudflare&logoColor=F59E0B&labelColor=090D16" alt="AI Crawler Checker" /></a>
  <a href="https://x.com/LesnaCrex"><img src="https://img.shields.io/badge/X-@LesnaCrex-0F172A?style=for-the-badge&logo=x&logoColor=white&labelColor=090D16" alt="X @LesnaCrex" /></a>
  <a href="https://x.com/ProofOfCite"><img src="https://img.shields.io/badge/Studio-@ProofOfCite-0F172A?style=for-the-badge&logo=x&logoColor=A78BFA&labelColor=090D16" alt="X @ProofOfCite" /></a>
  <img src="https://img.shields.io/badge/Discord-kresna6773-0F172A?style=for-the-badge&logo=discord&logoColor=818CF8&labelColor=090D16" alt="Discord kresna6773" />
</p>

<br />

I build at the intersection of **Core Protocol / SDK Engineering**, **Autonomous AI Agents**, and **Ecosystem Growth (DevRel & GTM)** — shipping production fixes into Tier-1 ZK, FHE, L2, and Web3 messaging codebases while launching end-to-end products like **[ProofOfCite](https://proofofcite.com/)**.

| **12** Merged External PRs | **587** Contributions *(Past Year)* | **50** Original Public Repos | **Winner** · Movement Hackathon '24 |
| :---: | :---: | :---: | :---: |
| *7 upstream organizations* | *345 commits · 89 PRs · 59 reviews* | *20+ live production & testnet apps* | *Developer infra & Move AI tooling* |

---

### Verified Merged Open-Source Contributions

Strictly merged upstream pull requests — focused on SDK lifecycle correctness, security hardening, and edge-case reliability:

| Ecosystem | Repository | Merged PRs | Engineering Impact |
| :--- | :--- | :--- | :--- |
| **Polygon Miden** *(ZK Rollup)* | [`0xMiden/web-sdk`](https://github.com/0xMiden/web-sdk) | [`#468`](https://github.com/0xMiden/web-sdk/pull/468) · [`#465`](https://github.com/0xMiden/web-sdk/pull/465) · [`#284`](https://github.com/0xMiden/web-sdk/pull/284) | Fixed `useSessionAccount` unmount cancellation & polling memory leaks, same-store signer reconnect crashes, and filter-keyed note cache clobbering across React SDK hooks. |
| **Fhenix** *(FHE)* | [`FhenixProtocol/cofhesdk`](https://github.com/FhenixProtocol/cofhesdk) | [`#409`](https://github.com/FhenixProtocol/cofhesdk/pull/409) · [`#405`](https://github.com/FhenixProtocol/cofhesdk/pull/405) · [`#315`](https://github.com/FhenixProtocol/cofhesdk/pull/315) | Added fail-fast `chainId` validation between decrypt builders and ACP signatures, hardened `0x` hex parsing/validation, and fixed Hardhat non-mock network detection. |
| **Arch Network** *(Bitcoin-Native)* | [`Arch-Network/arch-wallet-hub`](https://github.com/Arch-Network/arch-wallet-hub) | [`#139`](https://github.com/Arch-Network/arch-wallet-hub/pull/139) · [`#138`](https://github.com/Arch-Network/arch-wallet-hub/pull/138) | Enforced host-allowlist validation on Chrome wallet direct-indexer URLs (security fix) and hardened AWS CDK dependencies. |
| **XMTP** *(Web3 Messaging)* | [`xmtp/libxmtp`](https://github.com/xmtp/libxmtp) | [`#3996`](https://github.com/xmtp/libxmtp/pull/3996) | Fixed LRU cache eviction bug in `agent-sdk` `LimitedMap` so updating existing keys does not evict active entries. |
| **Nous Research** *(AI Agents)* | [`NousResearch/Hermes-Bot-Mode`](https://github.com/NousResearch/Hermes-Bot-Mode) | [`#7`](https://github.com/NousResearch/Hermes-Bot-Mode/pull/7) | Surfaced `@agent` handles across roster and routine views when custom titles are configured. |
| **Logos** *(Decentralized Stack)* | [`logos-co/logos-docs`](https://github.com/logos-co/logos-docs) | [`#579`](https://github.com/logos-co/logos-docs/pull/579) | Synchronized ecosystem repository links, glossary formatting, and developer entry points. |
| **Awesome llms.txt** *(AI Discovery)* | [`SecretiveShell/Awesome-llms-txt`](https://github.com/SecretiveShell/Awesome-llms-txt) | [`#526`](https://github.com/SecretiveShell/Awesome-llms-txt/pull/526) | Listed `proofofcite.com` (`llms.txt` & `llms-full.txt`) in the open AI discovery directory. |

#### Active Upstream PRs & Security Research *(In Review)*
- **Base (Coinbase L2):** [`account-sdk#425`](https://github.com/base/account-sdk/pull/425) *(subaccount switch state fix)* · [`contracts#450`](https://github.com/base/contracts/pull/450) *(Safe nonce override validation)* · [`withdrawer#100`](https://github.com/base/withdrawer/pull/100) *(Go L2 withdrawal receipt validation)* · [`base-builder-mcp#12`](https://github.com/base/base-builder-mcp/pull/12) & [`#17`](https://github.com/base/base-builder-mcp/pull/17)
- **LayerZero & Tempo:** [`LayerZero-Labs/devtools#1957`](https://github.com/LayerZero-Labs/devtools/pull/1957) *(`OFTUpgradeable` `sharedDecimals` mutability alignment)* · [`tempoxyz/tempo-std#135`](https://github.com/tempoxyz/tempo-std/pull/135) & [`#138`](https://github.com/tempoxyz/tempo-std/pull/138) *(TIP-1091 & TIP-1034 interfaces)*
- **Encrypted EVM & zkTLS:** [`SeismicSystems/seismic#404`](https://github.com/SeismicSystems/seismic/pull/404) & [`#409`](https://github.com/SeismicSystems/seismic/pull/409) *(overloaded-fn plaintext-leakage fix & explorer helpers)* · [`primus-labs/zktls-js-sdk#17`](https://github.com/primus-labs/zktls-js-sdk/pull/17) · [`giwa-io/dojang#38`](https://github.com/giwa-io/dojang/pull/38)
- **Circle Arc Security Disclosures:** [`circlefin/arc-node#439`](https://github.com/circlefin/arc-node/issues/439) & [`#491`](https://github.com/circlefin/arc-node/issues/491) *(genesis `Denylist` & `ValidatorManager` zero-address and voting-power bounds validation)*
- **Agent Infrastructure & Tooling:** [`flop-labs/technocore-chat#1008`](https://github.com/flop-labs/technocore-chat/pull/1008) & [`#1035`](https://github.com/flop-labs/technocore-chat/pull/1035) · [`genlayerlabs/genlayer-cli#431`](https://github.com/genlayerlabs/genlayer-cli/pull/431) & [`#432`](https://github.com/genlayerlabs/genlayer-cli/pull/432) · [`Canonry/canonry#1511`](https://github.com/Canonry/canonry/pull/1511) · [`bruhosdotai/bruhOS#195`](https://github.com/bruhosdotai/bruhOS/pull/195) & [`#182`](https://github.com/bruhosdotai/bruhOS/pull/182) · [`NousResearch/hermes-agent#85633`](https://github.com/NousResearch/hermes-agent/pull/85633)

---

### Flagship Products & Protocols

#### AI Search Visibility & Crawler Engineering — [ProofOfCite](https://proofofcite.com/)
| Repository | Focus | Highlights | Stack |
| :--- | :--- | :--- | :--- |
| **[ProofOfCite Platform](https://proofofcite.com/)** | **GEO / AEO Diagnostics** | Live AI crawler diagnostics (`OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`), Cloudflare WAF 403 checker, and `/llms.txt` DNS/RPC validator ([Try Free Tool](https://proofofcite.com/tools/ai-crawler-checker)). | TypeScript, Python, Chromium, Vercel |
| **[`proofofcite-ai-inflow`](https://github.com/Lesnak1/proofofcite-ai-inflow)** | **Open-Source Attribution SDK** | Zero-dependency, cookie-free AI crawler & answer-engine referral attribution SDK for Cloudflare Workers, Vercel, Next.js, and Express (ChatGPT, Perplexity, Claude, Gemini, Grok). | JavaScript, Edge Middleware, MIT |
| **[`crypto-ai-search-benchmark`](https://github.com/Lesnak1/crypto-ai-search-benchmark)** | **Open Research & Standards** | 11-protocol crypto & DeFi AI search visibility benchmark dataset, Cloudflare Verified Bot WAF Skip rules, and `/llms.txt` engineering specifications. | GEO/AEO, Cloudflare WAF, Markdown |

#### Autonomous Agents & Programmable Web3 Payments
| Repository | Live | Highlights | Stack |
| :--- | :---: | :--- | :--- |
| **[`tabwrit`](https://github.com/Lesnak1/tabwrit)** | [App](https://tabwrit.vercel.app) | Contract-enforced spending Tabs for merchants and autonomous AI agents on NEAR. | TypeScript, NEAR Smart Contracts |
| **[`tchagent`](https://github.com/Lesnak1/tchagent)** | [App](https://tchagent.vercel.app) | Autonomous Ed25519/Sr25519 FLOP Testnet compute-channel & Technocore room agent with dynamic fee preflight guards, `OfferExpired` protection, and multi-indexer failover. | TypeScript, Next.js, Polkadot.js, `@flop-labs/sdk` |
| **[`auraslash-protocol`](https://github.com/Lesnak1/auraslash-protocol)** · **[`verimodel-protocol`](https://github.com/Lesnak1/verimodel-protocol)** | [Aura](https://auraslash-protocol.vercel.app) · [Veri](https://verimodel-protocol.vercel.app) | Autonomous AI agent SLA escrow, behavioral slashing, and verifiable model evaluation protocols. | Python (GenVM), TypeScript |

#### Trading Terminals, Prediction Markets & L1/L2 Infrastructure
| Repository | Live | Highlights | Stack |
| :--- | :---: | :--- | :--- |
| **[`Pollapse`](https://github.com/Lesnak1/Pollapse)** | [App](https://pollapse.vercel.app) | Cross-market intelligence & multi-leg smart trading terminal for Polymarket CLOB V2 with event correlation mapping and price-divergence scanning. | JavaScript, TypeScript, CLOB V2 |
| **[`Emberline`](https://github.com/Lesnak1/Emberline)** | [App](https://emberline-theta.vercel.app) | Real-time market intelligence & portfolio risk command center for Hotstuff perpetuals (live order books, funding, risk-aware sizing). | TypeScript, Web3, Real-Time Feeds |
| **[`ondol`](https://github.com/Lesnak1/ondol)** | [App](https://ondol-one.vercel.app) | Blockchain intelligence, automated Solidity audits, live whale telemetry, and Dojang verified identity AI payment escrow sandbox for GIWA Chain (OP Stack L2). | JavaScript, Solidity, OP Stack |
| **[`movement-ai-assistant`](https://github.com/Lesnak1/movement-ai-assistant)** | 🏆 Winner | **Movement Hackathon 2024 Winner** — AI engine trained on Movement SDK and Move smart contract semantics. | Move, Python, RAG |
| **[`momentum-liquidity-platform`](https://github.com/Lesnak1/momentum-liquidity-platform)** | [App](https://momentum-liquidity-platform.vercel.app) | Automated quantitative liquidity & signal platform for prop-firm Forex and Crypto analysis. | Python, FastAPI, Quant Models |

<details>
<summary><strong>More Shipped Prototypes & Ecosystem Tools</strong> (Kairos, Shelby Cortex, NexaPact, PolySignal, Monara NFT, Veo3 Studio, Zama FHE Playground)</summary>

<br />

- **[`kairos`](https://github.com/Lesnak1/kairos)** ([Live](https://kairos-teal-five.vercel.app)) — Autonomous AI execution OS for Raiku on Solana with sub-30ms pre-confirmations and compute-unit auctions.
- **[`shelby-cortex`](https://github.com/Lesnak1/shelby-cortex)** ([Live](https://shelby-cortex.vercel.app)) — Autonomous decentralized hot-storage & AI agent engine on Aptos L1 for Shelby Protocol.
- **[`nexapact`](https://github.com/Lesnak1/nexapact)** ([Live](https://nexapact.vercel.app)) — Decentralized agent labor and multi-milestone intelligent escrow protocol.
- **[`psignal`](https://github.com/Lesnak1/psignal)** ([Live](https://psignal.vercel.app)) — Real-time Polymarket whale trade signals and volume analytics.
- **[`monara-nft`](https://github.com/Lesnak1/monara-nft)** ([Live](https://monara-nft.vercel.app)) — Dynamic on-chain state machine & NFT evolution dApp on Monad Testnet.
- **[`veo3-vertical-studio`](https://github.com/Lesnak1/veo3-vertical-studio)** ([Live](https://veo3-vertical-studio.vercel.app)) — AI-powered vertical video conversion and studio production workflow.
- **[`zama-fhe-playground`](https://github.com/Lesnak1/zama-fhe-playground)** ([Live](https://zama-fhe-playground.vercel.app)) — Interactive Fully Homomorphic Encryption learning & developer playground.

</details>

---

### Core Stack & Focus Areas

| Domain | Technologies & Protocols |
| :--- | :--- |
| **Languages** | TypeScript, JavaScript (Node / Edge / Browser), Python, Solidity, Go, Rust *(Foundations)*, Move |
| **Protocol & Cryptography** | Polygon Miden *(ZK-STARK)*, Fhenix *(FHE / `@cofhe/sdk`)*, Base *(OP Stack / AA)*, XMTP, Substrate / Polkadot.js, NEAR, Solana, Viem / Ethers |
| **AI & Agentic Systems** | Autonomous Compute & Payment Agents, MCP Servers, Nous Hermes, LLM Tool Calling, RAG, GEO / AEO & AI Crawler Telemetry |
| **Quality & DevOps** | Vitest, Node Test Runner, PyTest, Foundry, Mutation Testing, GitHub Actions CI/CD, Cloudflare Workers, Vercel |
| **Growth & Ecosystem** | Developer Relations (DevRel), Technical Product Architecture, Crypto GTM & Distribution, Hackathon Execution |

---

<p align="center">
  <sub>Open to <strong>Protocol / SDK Engineering</strong>, <strong>AI × Web3 Infrastructure</strong>, and <strong>Developer Relations / Ecosystem Growth</strong> collaborations.</sub>
</p>
