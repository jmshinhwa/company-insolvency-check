# Company Insolvency Check: UK, France, Norway

Already have a list to keep an eye on? [Watch your customers and suppliers every morning](https://jmshinhwa.org/watch).

**Ten to five. The van is loaded, on thirty days' credit. Paste the customer's name into Claude before it leaves the yard.**

![The register says Active. The court has the same company down for 13 January, 10:30](https://raw.githubusercontent.com/jmshinhwa/company-insolvency-check/main/assets/active_and_petition.png)

You give a list of customers or suppliers, by name or by number. Your assistant gets back who has a winding-up petition, an administration, a liquidation or a bankruptcy against them, the notice's own address, **the last day for a creditor to act and whom to write to**, as far as the notice names them.

**Free, no account, no key.** Endpoint (Streamable HTTP): `https://mcp.getreadystack.com/company/mcp`

## What comes back

*"Is anything wrong with this one before we ship on account?"*

> **WINDING-UP PETITION FILED: ▇▇▇▇▇▇▇▇ LTD (UK)**
> Somebody who says it owes them money has asked the court to wind it up. Published 31 December 2026.
> - **Petition by:** HM Revenue and Customs
> - **Hearing:** 13 January 2027, 10:30
> - **12 January 2027 (12 days left):** last day to tell the petitioner's solicitor that you want to be heard, for or against
> - **Write to:** General Counsel and Solicitor to HM Revenue and Customs, 14 Westfield Avenue, Stratford, London, E20 1HZ
> - Its accounts have been overdue for 28 days. The register still says active.
> - Notice (The Gazette): *its own address*

That is a real answer of 31 December 2026, with the name covered by us. A petition is a request to the court. The debt can be paid and the petition dismissed; once that is published, the check says **PETITION DISMISSED**.

## Why not just look the company up?

- **The register hears later.** We drew 135 UK companies by lot out of the notices of September to November 2026. For 129 there was a paper on both sides. In 119 of them The Gazette came before Companies House, by 8 days at the median.
- **It comes in heaps.** On 31 December 2026 alone we counted 91 winding-up petitions in The Gazette; 86 of them came from the tax office.
- **A web search is slower than the court.** The same evening we searched the web for two of that day's notices, one British and one French, by full name and company number. Neither came up. For the British firm the search offered another one with a similar name.

## What it reads

| Country | Who is it? | Is it in trouble? | How far back |
| :--- | :--- | :--- | :--- |
| United Kingdom | Companies House, live. By number, or by name: today's names and earlier ones, out of the register's file of 31 December 2026 | The Gazette's corporate insolvency notices, which we read ourselves once a day | Notices from 1 July 2026. Every answer says up to which day they were read. For anything older the register's own status counts |
| France | Recherche d'entreprises (INSEE, INPI), live. SIREN, SIRET, VAT number or name | BODACC, live | Notices since 2008 |
| Norway | Enhetsregisteret, live. Organisation number or name | Bankruptcy, forced dissolution and closing, as the register states them | The register's state of today |

It tells apart what gets mixed up: a petition and a winding-up order · a closing with everybody paid and one without · a French reorganisation and a liquidation · a strike-off and an insolvency.

## What it doesn't do

- **"No insolvency notice found" is not a clean bill of health.** It means that these sources published none that we know of.
- No credit score, no accounts, no guess about who will fail next.
- **No people.** Sole traders and directors are not looked up.
- Only these three countries. Germany and the EU as a whole are not in it.
- A shop's name is not always the company's name. Take the one on the invoice, or the number.
- It is public data, not legal advice. Before you act on a day, open the notice; its address stands in the answer.

## Add it

**Claude (web, desktop, phone).** Press, then *Add*: **[Add the Company Insolvency Check to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Company%20Insolvency%20Check&connectorUrl=https%3A%2F%2Fmcp.getreadystack.com%2Fcompany%2Fmcp)**. By hand: Settings → Connectors → Add custom connector, address `https://mcp.getreadystack.com/company/mcp`.

**Claude Code.** Only the tool:

```bash
claude mcp add --transport http company-insolvency-check https://mcp.getreadystack.com/company/mcp
```

With the skill that takes a whole customer list out of a spreadsheet and drafts the letter to the solicitor or liquidator:

```text
/plugin install company-insolvency-check --marketplace jmshinhwa/company-insolvency-check
```

**Cursor, VS Code and others** that speak MCP over HTTP:

```json
{ "mcpServers": { "company-insolvency-check": { "type": "http", "url": "https://mcp.getreadystack.com/company/mcp" } } }
```

**Nothing to install, if your assistant may use a shell.** Paste this:

```text
Use the MCP server https://mcp.getreadystack.com/company/mcp and tell me which of these companies has an insolvency notice against it: GB: Carillion plc, GB: Travis Perkins plc, FR: 339105553, NO: Optimera AS
```

## The one tool

`check_companies(companies, creditor_country?)` takes up to 10 companies at a time, written as `GB: name or number`, `FR: name or SIREN`, `NO: name or number`. `creditor_country` is where your own business sits; French claim deadlines depend on it (two months inside mainland France, four from outside). Read only.

**Hundreds of companies, or only what changed since last week?** The same engine runs on Apify at $0.002 a company, $0.0004 if nothing changed: [Company Registry & Insolvency Check API](https://apify.com/rulestamp/european-company-registry-status-diff).

## Privacy

Which companies you ask about is written down nowhere. The server notes the time, how many companies were asked, how many were found and how many had a notice, never which. What the registers answer stays in memory for under an hour, so that they aren't asked twice. No login, no cookie, no tracking. The names go from our server in the USA to the registers of France and Norway when they are looked up there; UK names are matched on our own server, and only the number goes to Companies House. Your chat itself runs under your assistant's own terms. In full: [PRIVACY.md](PRIVACY.md).

Questions, or a wrong answer: [support@jmshinhwa.org](mailto:support@jmshinhwa.org) or an [issue](https://github.com/jmshinhwa/company-insolvency-check/issues). A wrong answer is mended first.

---

*Made by Rulestamp, a new and small house. Not connected with Companies House, The Gazette, any court or Anthropic. Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) (Companies House, The Gazette), data under the French [Licence Ouverte](https://www.etalab.gouv.fr/licence-ouverte-open-licence/) (INSEE, BODACC) and under the [Norwegian Licence for Open Government Data](https://data.norge.no/nlod/en/2.0) (Brønnøysundregistrene). MIT licence for the text and the skill in this repository.*
