# Company Insolvency Check: UK, France, Norway

Give Claude your customer or supplier list, by name or by number, from the chat or from a spreadsheet. It looks at the official sources (Companies House and The Gazette, France's BODACC, Norway's Enhetsregisteret) and tells you which ones have a winding-up petition, an administration, a liquidation or a bankruptcy against them, by when a creditor has to act and whom to write to. Then it drafts the letter, if you want one.

**How to use it:** say what you would say to a colleague, for example "anything wrong with these customers before we ship on account?" and paste the names as they stand on the invoice.

**Install in Claude Code:** `/plugin install company-insolvency-check --marketplace jmshinhwa/company-insolvency-check`

**Setup:** none. No account and no key. The plugin brings one skill (`check-before-credit`) and one connector (`https://mcp.getreadystack.com/company/mcp`, read only, ten companies in one call).

**Good to know:** a petition is a request to the court, not an insolvency. "No insolvency notice found" is not a clean bill of health. Private people are not looked up. Which companies you ask about is written down nowhere. Public data, not legal advice.

Sources, limits and privacy in full: https://github.com/jmshinhwa/company-insolvency-check (privacy: https://github.com/jmshinhwa/company-insolvency-check/blob/main/PRIVACY.md)
