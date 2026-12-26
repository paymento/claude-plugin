# Paymento plugin for Claude

Agent skills that let AI coding agents integrate [Paymento](https://paymento.io), a non-custodial crypto payment gateway, into any website or app. Customers pay from their wallet straight to the merchant's wallet; Paymento never holds the funds.

| Skill | What it does |
| --- | --- |
| [`paymento-accept-payments`](skills/paymento-accept-payments/SKILL.md) | Integrates Paymento checkout into a backend: payment requests, the gateway redirect, signed IPN callbacks, verification and safe order fulfilment. Node.js reference code (tested), plus Python, PHP and C# building blocks. |

## Get it

- **Claude**: add **Paymento** from the Claude plugin directory.
- **Codex**: see the paymento/codex-plugin repository.
- **Any other agent**: point it at [`skills/paymento-accept-payments/SKILL.md`](skills/paymento-accept-payments/SKILL.md) and the files it links to.

Then ask your agent something like *"Add Paymento crypto checkout to this app"*.

## What's in this repository

```
skills/paymento-accept-payments/
  SKILL.md                     # the flow, the rules that break integrations, the done checklist
  references/api-reference.md  # endpoints, fields, envelopes, statuses
  references/ipn-callbacks.md  # callback format, signature, retries, processing, testing
  references/nodejs.md         # drop-in Node.js / TypeScript code
  references/other-languages.md# Python, PHP and C# building blocks
openapi.json                   # Paymento external API schema
.claude-plugin/                # Claude plugin and marketplace manifests
assets/logo.svg                # plugin logo
```

## Data handling

The plugin contains an agent skill and documentation only: no MCP server, connector or hooks. It does not read, store or send personal data, and it never reads the user's credentials.

Data leaves the machine only through the code the skill writes into the merchant's app:

| What | Sends to | Data |
| --- | --- | --- |
| The integration code the skill writes into the merchant's app, at the app's runtime | `https://api.paymento.io` (Paymento's API) | Payment requests and verifications, authenticated with the API key the merchant adds to their app's configuration |

Nothing is sent to Paymento or anyone else by the plugin itself.

## Development

The Node.js reference is executable documentation: the checks in the paymento/ai-tests repository extract its code blocks from this repository and run them against signed callbacks, failure cases and a concurrency race.

## License

[MIT](LICENSE), Copyright (c) 2026 Prokey Technologies Inc. Copy the snippets into your own code freely.

Paymento and the Paymento logo are trademarks of Prokey Technologies Inc. This license does not grant rights to use them.

## Support

- **Docs**: https://docs.paymento.io
- **Email**: support@paymento.io
- **Community**: https://paymento.io/contact-us
