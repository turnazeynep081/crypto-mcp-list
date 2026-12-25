# crypto-mcp-list

MCP servers for USDT / crypto payments, wallets, airdrops and AI agents.

Twelve stdio MCP servers, Node 18+, MIT, one-line install — no account, no API key, no signup.

## Servers

| Server | npm | What it does | Query it answers |
| --- | --- | --- | --- |
| [mcp-usdt-aml-check](https://github.com/turnazeynep081/mcp-usdt-aml-check) | `mcp-usdt-aml-check` | Check USDT wallet addresses against AML risk heuristics | usdt aml check, check usdt address for aml |
| [mcp-wallet-risk-check](https://github.com/turnazeynep081/mcp-wallet-risk-check) | `mcp-wallet-risk-check` | Analyze public wallet activity and outline risk indicators | crypto wallet risk check |
| [mcp-usdt-invoice](https://github.com/turnazeynep081/mcp-usdt-invoice) | `mcp-usdt-invoice` | Generate USDT invoices with network and amount validation | usdt invoice generator, usdt invoice without kyc |
| [mcp-usdt-address-validator](https://github.com/turnazeynep081/mcp-usdt-address-validator) | `mcp-usdt-address-validator` | Validate USDT wallet address formats across networks | usdt address checker |
| [mcp-usdt-transaction-check](https://github.com/turnazeynep081/mcp-usdt-transaction-check) | `mcp-usdt-transaction-check` | Verify USDT transaction status and confirmations | usdt transaction checker, trc20 txid |
| [mcp-tron-usdt-tools](https://github.com/turnazeynep081/mcp-tron-usdt-tools) | `mcp-tron-usdt-tools` | Read TRON balances, TRC20 tokens and account data | trc20 usdt balance check |
| [mcp-crypto-fee-calculator](https://github.com/turnazeynep081/mcp-crypto-fee-calculator) | `mcp-crypto-fee-calculator` | Estimate crypto transfer fees across networks | usdt transfer fee calculator |
| [mcp-crypto-payment-link](https://github.com/turnazeynep081/mcp-crypto-payment-link) | `mcp-crypto-payment-link` | Generate crypto payment links and URIs | crypto payment link generator |
| [mcp-crypto-token-check](https://github.com/turnazeynep081/mcp-crypto-token-check) | `mcp-crypto-token-check` | Compare token contracts with official USDT references | fake usdt token checker |
| [mcp-crypto-airdrop-finder](https://github.com/turnazeynep081/mcp-crypto-airdrop-finder) | `mcp-crypto-airdrop-finder` | Documented crypto airdrops and eligibility notes | crypto airdrop finder |
| [mcp-telegram-drops-checker](https://github.com/turnazeynep081/mcp-telegram-drops-checker) | `mcp-telegram-drops-checker` | Inspect Telegram airdrop links for scam indicators | telegram airdrop checker |
| [mcp-wallet-card-compare](https://github.com/turnazeynep081/mcp-wallet-card-compare) | `mcp-wallet-card-compare` | Compare crypto debit cards, fees, availability | crypto wallet debit card |

## Related tools

- [mcp-usdt-invoice](https://github.com/turnazeynep081/mcp-usdt-invoice) — the USDT invoice generator with network and amount validation (1–50000 USDT, at most two decimals), no account or API key.
- [heleket-invoice-mcp](https://github.com/turnazeynep081/heleket-invoice-mcp) — Heleket invoice archive MCP: `create_invoice`, payment statuses, webhook signature check.
- [heleket-skills](https://github.com/turnazeynep081/heleket-skills) — Claude skills for the same gateway.

## Install any server

Each server installs the same way — swap the name:

```bash
claude mcp add mcp-usdt-aml-check -- npx -y mcp-usdt-aml-check
```

Or register it in any MCP client's config:

```json
{
  "mcpServers": {
    "mcp-usdt-aml-check": {
      "command": ["npx", "-y", "mcp-usdt-aml-check"]
    }
  }
}
```

## What the servers do not do

They are read-only assistive tools: they validate formats, check public chain data and outline risks, and each server's README states its exact scope. A check is a heuristic, not financial or legal advice — no server holds funds, signs transactions or needs a wallet to run.

## Companion Telegram bot

[@getkickdrop_bot](https://t.me/getkickdrop_bot?start=src_mcplist) — daily USDT drops for Kick viewers ($20–$500, TRC-20 / ERC-20, no KYC), free wallet AML check, $1 Trust Wallet card, casino promo. Separate promo resource, not part of any tool contract.

## Registry

Every server is listed in the official MCP Registry as `io.github.turnazeynep081/<name>`.

## Licence

MIT

## Agent skills & hub pages

- Skills for these servers: https://github.com/turnazeynep081/heleket-skills (8 skills, published on https://skills-hub.ai/skills/)
- Heleket invoice MCP page on skills-hub: https://skills-hub.ai/mcp-servers/io-github-turnazeynep081-heleket-invoice-mcp
- Telegram bot: https://t.me/getkickdrop_bot?start=src_mcplist
