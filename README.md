# The Expected Value for Claude

Compare sealed products, look up a specific card or review your own Manafolio
collection. Daily EV is free without an account. Member features require a
linked The Expected Value (TEV) account and an eligible paid or gifted
membership. Sports research also requires MCP Data Access.

## Connect to The Expected Value

1. Add **The Expected Value** from Claude’s plugin directory. For manual setup,
   choose the plugin ZIP from this repository’s Releases and use **Customize →
   Plugins → Add → Upload plugin**.
2. Open **Connectors** and choose **Connect**. Some organizations require
   an owner to add the connector first.
3. Start with Daily EV. For member features, follow Claude’s sign-in prompt,
   sign in to TEV and review the requested permissions. You can approve
   pricing or portfolio reads without granting write access.

Use the built-in OAuth connection. Never share a password, personal key or
access token in a chat. See [setup and troubleshooting](https://theexpectedvalue.com/mcp#claude)
for the standalone connector and the pricing-only personal key option.

## Try the four workflows

- **Daily EV** (`daily-ev`). Ask “Which Magic Foundations displays have Daily
  EV coverage, and what are their expected values?” Results include the
  observation dates and the model’s exclusions.
- **Pricing and ProTools** (`tev-pricing`). Ask for a card’s price history,
  compare the cost of a box with opened EV or explore supported opening risk,
  Magic sell-through and price movers. Give the game, set, finish and
  marketplace for an exact comparison.
- **Sports cards and boxes** (`sports-card-research`). Identify a printing or
  sealed box and ask about dated Raw quotes, observed history or supported
  box models. Include the year, brand, set, card number and parallel when
  possible. Anonymous Daily EV excludes sports.
- **Manafolio** (`manafolio`). Ask for your holdings, costs or dated valuations.
  With separate permission, ask Claude to add or edit a lot, remove it from your
  active holdings, record a completed sale or opening, or undo a specific
  change. The plugin cannot make purchases, execute sales, send payments or
  contact other people.

Quotes have a source, date and currency. Coverage varies by printing, product
and source. Gaps remain visible. A quote does not guarantee stock or a sale.
Isolated reviewer accounts use labeled fictional Jordan Example records
for sports demonstrations.

## Permissions and privacy

Pricing uses `pricing:read`. Private holdings require `manafolio:read`, and
changes also require `manafolio:write`. Existing pricing access never grants
portfolio access on its own. Personal keys support pricing only. Portfolio
changes use version checks and idempotency keys. Undo stops if a later edit
conflicts with the requested change. See [MCP change history](https://theexpectedvalue.com/sealed-portfolio/public/mcp-changes.php).

Review or revoke your connection in [Manage MCP server access](https://theexpectedvalue.com/sealed-portfolio/public/mcp-access.php).
Reconnect when your authorization expires. Revoking access stops future
requests. Results already sent to Claude remain subject to Claude’s privacy
practices.

## Support and terms

[Support](https://theexpectedvalue.com/mcp#support) ·
[Privacy](https://theexpectedvalue.com/legal/privacy-policy) ·
[Terms of Service](https://theexpectedvalue.com/legal/terms-of-service)

The [distribution license](LICENSE) permits use and redistribution of this
unmodified plugin, including through Anthropic’s directory. It grants no
rights to the backend, datasets or third-party content. Service access
remains subject to TEV’s terms and the account requirements above.
