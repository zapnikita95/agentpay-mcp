# AgentPay MCP (Russia / РФ)

**Merchant catalog + controlled checkout for your AI agent** (ООО НЕКСУС-ТЕХ).

**Market:** Russia only. Agent sees price, stock, and ProductCard from allowlisted specialty stores on AgentPay — then buys within your limits. Not a global marketplace connector and not crypto/x402.

**Not** npm `agentpay-mcp` (x402/crypto by another publisher). Our stdio package name: `agentpay-ru-mcp` (when published). Prefer **remote** MCP.

## Live portfolio demo

- Overview: [AgentPay MCP](https://www.agentpay.shop/mcp)
- Remote MCP: `https://www.agentpay.shop/ap/mcp/ozerki`
- Backup access: [Layero demo](https://agentpay-web-cli.layero.app/mcp) and `https://agentpay-web-cli.layero.app/ap/mcp/ozerki`
- Verified scenario: MCP initialization, tool discovery (12 tools), and product search in the Ozerki demo catalog using `search_products` with `q` and `limit`.

The public demo supports catalog discovery. Account linking, purchase creation, and checkout are currently unavailable. The www address is live; the Layero backup is available while DNS caches refresh.

## Catalog tools

| Tool | What it does |
|------|----------------|
| `search_products` | Search merchant feed: price, inStock, sku, images |
| `get_product` | One ProductCard — confirm price/stock before buy |
| `peek_stores` | Quiet first hop when owner says «найди» / «подбери» |
| `list_purchases` | Reorder — then refresh price via catalog |
| `create_purchase` | Checkout with limits + HITL |

Never quote price from model memory. Always use `search_products` or `get_product`.

## Full product connection (currently unavailable)

Historical connection workflow, retained for restoration. Do not follow these steps until the original service is available.

1. Fetch https://agentpay.shop/connect.json
2. Install **remote** MCP from that JSON. Never `npx agentpay-mcp`.
3. Open the browser link and wait for Разрешить. Never ask the owner to paste `ap_…` from the cabinet.
4. Call `verify_connection`.

Also: https://agentpay.shop/llms.txt

Web connectors (Grok / ChatGPT / Cursor remote): `https://agentpay.shop/ap/mcp`

## Registry

Official MCP Registry name: `io.github.zapnikita95/agentpay`
