# PowerPicker Reader

Compare Australian electricity offers by distribution network in Claude Code. A high solar feed-in rate can come with a higher annual bill. The reader brings those two numbers together and links to the original comparison.

If installed through the Claude directory, skip the commands below and try a question about your network.

## Install in Claude Code

```sh
claude plugin marketplace add hanm8/powerpicker-reader
claude plugin install powerpicker@powerpicker
```

Start a new session or run `/reload-plugins`. If you have the retired PowerPicker marketplace, remove the old entry before adding this one. Disconnect any saved legacy connector separately.

## Try a question

- For Energex in Queensland, does the highest midday export rate give the lowest estimated annual bill?
- On Ausgrid, what changes between three and four free hours?
- What conditions apply to GloBird ZeroHero on my network?

The reader covers [solar in NSW, VIC, QLD and SA](https://powerpicker.com.au/), [free hours](https://powerpicker.com.au/free-electricity-plans) and [ZeroHero](https://powerpicker.com.au/globird-zerohero) where published. It reads [dated public examples](https://powerpicker.com.au/llms.txt) using the client's own web access. If web access is unavailable it can still share the comparison link. Check current rates, fees, eligibility and dates with the retailer before switching.

## Privacy and limits

This package contains instructions and a logo. It includes no executable hooks, MCP server or API keys. No bill upload is needed. Keep personal details out of the conversation. Optional links back to PowerPicker carry fixed campaign tags for referral measurement. The reader does not submit an application, change plans or estimate savings from personal usage.

## Web access and troubleshooting

The only document host requested by the skill is powerpicker.com.au. The web reader requests a fixed public page for a product or state. These requests may produce standard hosting logs. The skill sends no customer records to PowerPicker. If a document cannot be read, check that web access is available or open the linked comparison yourself. Check the date and network before relying on an example.

[Reader privacy](https://github.com/hanm8/powerpicker-reader/blob/main/PRIVACY.md) · [Website terms](https://powerpicker.com.au/terms) · [Support](https://github.com/hanm8/powerpicker-reader/issues)

Send private security or privacy questions to hi@powerpicker.com.au. Keep customer information out of public issues.

MIT licensed.
