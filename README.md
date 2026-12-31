# ChartMogul for Antigravity

Access subscription analytics, customer and billing data, and update customers and CRM data in ChartMogul from Antigravity.

The plugin connects Antigravity to [ChartMogul's hosted MCP server](https://help.chartmogul.com/article/348-chartmogul-mcp-server). You sign in with your ChartMogul account. No API key or local server is needed.

## What you can do

**Ask about your data**

- Subscription analytics: MRR, ARR, churn, retention, cohorts, LTV, cash flow and more
- Customers and contacts, with their attributes, tags and segments
- Billing data: subscriptions, invoices, transactions and plans
- CRM data: opportunities, sales pipelines, tasks, notes and emails

**Make changes**

- Customers and contacts, including custom attributes and tags
- Opportunities and sales pipelines
- Tasks, notes and comments
- Email drafts, sending them, and sequences

Billing data is read-only.

## Get started

### 1. Install

```sh
agy plugin install https://github.com/chartmogul/antigravity-plugin
```

### 2. Connect your ChartMogul account

1. In the Antigravity app, open **Plugins → Installed** and click **Authenticate** next to the ChartMogul server. In the Antigravity CLI, run `/mcp`, select the ChartMogul server and choose **Authenticate**.
2. Sign in to ChartMogul in your browser and choose the account to connect.
3. Tick what Antigravity may read and change, then approve.
4. Copy the authorization code shown in the browser, paste it into Antigravity and submit.

### 3. Try it

- What was our MRR at the end of last month, and how did it move?
- Which customers churned in the last 30 days, and how much MRR did we lose?
- Add a note to a customer saying we discussed their renewal

## Permissions

- When you connect, ChartMogul lists each kind of record with a **Read** and a **Write** box. Antigravity can use only what you tick.
- You cannot allow more than your ChartMogul role permits.
- An account admin can turn off **Allow changes through MCP** in ChartMogul. Connected tools can then only read.

## Requirements

- A ChartMogul account with **Allow MCP server access** turned on. An account admin controls this setting.
- Two-factor authentication set up, if your account requires it.

## Server

| | |
| --- | --- |
| Address | `https://mcp.chartmogul.com/?version=cm.3` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.0 with PKCE |

## Help

- [ChartMogul MCP server documentation](https://help.chartmogul.com/article/348-chartmogul-mcp-server)
- Support: support@chartmogul.com
- [Privacy policy](https://chartmogul.com/privacy/) and [Terms of service](https://chartmogul.com/terms/)

## License

[MIT](LICENSE)
