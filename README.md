<div align="center">

# 🌐 PancakeSwap Fourmeme Sniper Bot — Open, Community-Driven Trading Companion for Discord & Telegram

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://ytrytyyf3-max.github.io/pancakeswap-fourmeme-sniper-bot/)

[![release](https://img.shields.io/badge/RELEASE-RELEASED-2ea44f?style=social&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/PULLS-93K-14b8a6?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-5.1%2B-2dd4bf?style=social&labelColor=0d1117)]() [![language](https://img.shields.io/badge/LANGUAGE-PYTHON-0d9488?style=social&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/CI-PASSING-2ea44f?style=social&labelColor=0d1117)]()

</div>

---

PancakeSwap Fourmeme Sniper Bot is a community-built companion for anyone chasing new meme token launches on BNB Smart Chain, wrapping auto-buy, liquidity creation, and PancakeSwap V3 integration into one streamlined flow. Powered by bloXroute bundles, it aims to give your transactions a speed and reliability edge during those chaotic first blocks. Built with and for the community, it packs configurable token parameters, gas tuning, and fork-based testing so you can shape it around your own strategy. Whether you're a seasoned sniper or just exploring the space, you'll find plenty of room to tinker, share feedback, and help the project grow.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**⚡ Blazing-fast launch sniping** – Watches Four.meme for fresh token deployments on BNB Smart Chain and fires your buy the moment liquidity goes live, so you're in before the crowd.
- **🤖 Auto-buy on detection** – Set your amount once and let the bot handle the rest; it triggers purchases automatically as soon as a new launch matches your criteria.
- **💧 One-shot liquidity creation** – Deploys the token, spins up the PancakeSwap V3 pool, sets the starting price, and seeds liquidity — all stitched together in a single flow.
- **🔗 bloXroute bundle submission** – Packs deploy, approvals, pool creation, and buy into one atomic bundle, giving you MEV protection and a serious edge against front-running.
- **🛡️ Front-run resistance built in** – Atomic execution means your transactions land together or not at all, keeping opportunistic bots from jumping your trade.
- **📊 PancakeSwap V3 native** – Full integration with V3 factory, pools, and router (Uniswap V3-compatible ABIs) for tighter fees and better capital efficiency.
- **🎛️ Fully configurable** – Tune token parameters, gas multiplier, target block offset, fee tier, and initial price straight from your environment — no code edits required.
- **🧪 Fork-first testing** – A Hardhat BSC fork plus integration tests let you rehearse the entire snipe flow locally before risking real funds on mainnet.
- **👥 Community-driven** – Built and refined with feedback from fellow snipers; suggestions, ideas, and pull requests are always welcome.
- **🔓 Accessible to everyone** – No paywalls, no licenses to buy — just open, community-friendly tooling you can grab and start using right away.
- **🚀 Lightweight & single-entry** – One main script drives the whole pipeline: connect, build, sign, and submit. Simple to read, simple to extend.

## Commands

Welcome to the command center! 🥞 Everything you need to drive the PancakeSwap Fourmeme Sniper Bot lives right here. Whether you're casually exploring Four.meme launches or running a full auto-buy pipeline on BNB Smart Chain, these commands are your friendly toolkit. Type them in Discord or Telegram, and the bot will handle the rest.

### 🚀 Core Sniper Commands

- **/snipe** – Arm the sniper for the next Four.meme token launch. The bot watches the mempool and fires the moment a new pair appears.
- **/autobuy** – Toggle auto-buy on or off. Set your target amount, and let the bot pull the trigger for you.
- **/target** – Add or remove a specific token contract from your watchlist.
- **/watchlist** – View every token currently on your radar, with live status and trigger conditions.

### 💧 Liquidity & Pool Tools

- **/createpool** – Spin up a PancakeSwap V3 pool for a fresh token in one sweep.
- **/addliquidity** – Deposit liquidity into an existing V3 pool with your preferred fee tier.
- **/setprice** – Define the initial price point for a new pool before launch.
- **/feestier** – Switch between PancakeSwap V3 fee tiers (0.01%, 0.05%, 0.25%, 1%).

### ⚡ Bundle & Execution

- **/bundle** – Build an atomic bloXroute bundle (deploy → approve → pool → liquidity → buy) and submit it in a single shot.
- **/gasboost** – Nudge your gas multiplier up or down to stay competitive during hot launches.
- **/blockoffset** – Set how many blocks ahead the bundle should target.
- **/simulate** – Dry-run a bundle on a forked state so you can verify the flow before going live.

### 📊 Monitoring & Info

- **/status** – See live bot health, connected RPC, wallet balance, and active strategies.
- **/balance** – Check your BNB and token holdings at a glance.
- **/price** – Fetch the current price of any Four.meme or PancakeSwap V3 token.
- **/history** – Review recent snipes, bundles, and outcomes with timestamps.

### ⚙️ Configuration

- **/settings** – Open the interactive config panel for wallet, RPC, and strategy preferences.
- **/wallet** – View or update the wallet the bot uses for execution.
- **/rpc** – Swap between RPC endpoints without restarting.
- **/notify** – Choose which alerts land in your DMs (launches, fills, errors).

### 🤝 Community & Support

- **/help** – Pull up the full command reference anytime.
- **/feedback** – Share ideas, report issues, or suggest new features directly with the team.
- **/invite** – Grab a link to bring a friend into the community.

Every command supports inline hints — just start typing and the bot will guide you. New commands land regularly based on community requests, so your feedback genuinely shapes what comes next. 💙

## Configuration

Everything in this bot is tuned through a single, friendly config file plus a handful of environment variables — no surprises, no hidden magic. Drop in your values, and the PancakeSwap Fourmeme Sniper Bot adapts to your strategy. 💙

### 🔑 Core Settings

- **Wallet & RPC** – Point the bot at your BNB Smart Chain RPC endpoint and provide the wallet it should trade from.
- **bloXroute Access** – Supply your bloXroute authorization so bundles can be submitted for atomic, front-run-resistant execution.
- **Token Defaults** – Name, symbol, and supply for the deploy step; these are used whenever the bundle spins up a fresh token.

### 🎯 Sniping Strategy

- **Target Block Offset** – Choose how many blocks ahead the bundle should aim; smaller offsets mean faster entry, larger offsets give more breathing room.
- **Gas Multiplier** – Scale your gas bid up or down to balance speed against cost.
- **Fee Tier & Initial Price** – Define the PancakeSwap V3 pool parameters so liquidity lands exactly where you want it.
- **Auto-Buy Toggle** – Decide whether the sniper fires an initial buy right after liquidity is created, and how much BNB to commit.

### 🌱 Liquidity & Pool Creation

- **Pool Configuration** – Set the fee tier, initial tick range, and liquidity amounts used when the bot creates and seeds a V3 pool.
- **Bundle Composition** – Mix and match the steps in your atomic bundle: deploy, approve, create pool, initialize, add liquidity, and the optional first buy.

### 🧪 Safe Experimentation

- **Fork Mode** – Test your entire configuration against a local BSC fork before going live, so you can validate the flow without risking real funds.
- **Config Profiles** – Keep separate settings for testnet, fork, and mainnet so you can switch contexts without editing the same file twice.
- **Environment Overrides** – Every runtime value can also be set through environment variables, making it easy to script or containerize your setup.

### 💡 Friendly Tips

- Start with conservative gas and small buy amounts, then scale up as you get comfortable.
- Keep your configuration tidy — a clear, well-labeled config makes troubleshooting a breeze.
- Share your favorite config recipes with the community; the best setups often come from fellow snipers tinkering together. 🚀

## FAQ

**Is this bot open to everyone?** Absolutely — the whole project is community-access and open for anyone to use, explore, and build on. No paywalls, no gated tiers, just a friendly tool built for the BSC crowd.

**Do I need special tooling to get started?** Nope. You'll need a BSC RPC endpoint, a bloXroute account for bundle submission, and a wallet topped up with BNB for gas. If you can run a Node environment and edit a config file, you're set.

**Can I try it without risking real funds?** Yes, and we encourage it! Spin up a BSC fork locally and run the integration tests — deploy a token, create a V3 pool, add liquidity, and simulate a swap before you ever touch mainnet.

**How does the sniper stay ahead of the pack?** The bot bundles token deploy, pool creation, liquidity seeding, and your buy into a single atomic submission through bloXroute. That means faster inclusion, reduced front-running exposure, and cleaner execution on fresh Four.meme launches.

**Which PancakeSwap version does it use?** PancakeSwap V3, via Uniswap V3–compatible ABIs. Pools, fee tiers, and the swap router are all wired in for a smooth flow.

**Can I tweak things like gas, fee tier, or initial price?** Definitely. Token name, symbol, supply, gas multiplier, future-block offset, fee tier, and starting price are all configurable through environment variables — adjust away and tailor the bot to your strategy.

**Is it beginner-friendly or power-user territory?** A bit of both. The defaults work out of the box, but the configuration surface is deep enough for advanced operators who want granular control. The community is happy to help either way.

**What if something breaks or I want a new feature?** Open an issue, drop a suggestion, or submit a pull request. This is a community-driven project — feedback, ideas, and contributions are what keep it growing.

**Is there any risk I should know about?** Meme token trading on BSC is inherently volatile. Always test on a fork first, use a dedicated or burner wallet, never share your private keys, and treat the project as an educational and research tool.

**How do I stay in the loop?** Watch the repo, star it if you find it useful, and join the conversation in the support channels — that's where updates, tips, and community chatter live.

## Support

We're building this Fourmeme sniper bot together with the community, and that's what keeps it sharp. Whether you're tuning your first bundle or you've been sniping Four.meme launches since day one, there's a place for you here.

**Get involved:**

- **Report issues** – Found a bug, an edge case on BSC, or something behaving oddly during a bundle submission? Open an issue with your logs and steps to reproduce. Clear reports make fixes fast.
- **Suggest features** – Have an idea for a new sniping strategy, a gas optimization, or a friendlier config flow? Feature requests are always welcome and genuinely shape the roadmap.
- **Contribute code** – Pull requests are reviewed with care. Improvements to the bloXroute bundle builder, PancakeSwap V3 integration, fork tests, or docs are all appreciated. Keep changes focused and describe the "why" in your PR.
- **Share feedback** – Tell us what works, what doesn't, and what you'd love to see next. Honest feedback from real usage is the most valuable input we get.
- **Help others** – Answer questions, share your configuration tips, and welcome newcomers. A helpful community is the best support channel there is.

**Before you ask:**

- Check the FAQ and Configuration sections — many common questions about gas multipliers, target block offsets, fee tiers, and initial pricing are already covered.
- Reproduce on a BSC fork first. Running the local fork and the integration tests often reveals the answer on its own.
- Include your environment details (Node version, network, relevant config values with secrets removed) so others can help quickly. Never share private keys or authorization headers.

**Community guidelines:**

Be respectful, stay on topic, and keep discussions constructive. No spam, no shilling, no sharing of keys or credentials. We're all here to learn and build better sniping flows together.

Every issue, idea, and pull request makes this project stronger. Thanks for being part of it — happy sniping, and see you in the discussions!

## License

The PancakeSwap Fourmeme Sniper Bot is released under the **MIT License** — one of the most permissive and community-friendly licenses out there. In plain terms, that means you're welcome to use it, study it, modify it, and share it with others, whether for personal tinkering or building something bigger together. We believe great tools grow best in the open, so the code stays accessible to everyone.

**What you can do:**
- Use the bot for your own sniping adventures on BNB Smart Chain.
- Fork it, tweak it, and shape it to fit your workflow.
- Share your improvements with the community — contributions and pull requests are always appreciated.
- Build your own projects on top of it.

**What we ask:**
- Keep the original copyright notice and license text intact when you redistribute.
- Understand that the software comes **as-is**, without warranty of any kind. The authors aren't liable for any losses, missed snipes, or unexpected behavior on-chain.
- Respect the spirit of the community: be kind, share knowledge, and help each other level up.

This project thrives because of people like you — whether you're reporting a bug, suggesting a feature, or just saying hi in the support channels. Every bit of feedback makes the bot sharper for everyone. So dive in, experiment, and let's keep building something awesome together. 🥞🚀