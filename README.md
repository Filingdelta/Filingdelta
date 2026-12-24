# FilingDelta

What changed, cited, machine readable.

FilingDelta (https://filingdelta.xyz) sells cited JSON cards that say what changed in a company's latest SEC filing, a central-bank rate decision, or a US macro or CPI release, with a source link for each change. The live [catalog](https://filingdelta.xyz/catalog) lists 50 companies and 22 central banks, plus macro, CPI and bundle cards.

## Try a free sample

No wallet, no key and no payment:

```bash
curl -sS https://filingdelta.xyz/sample/NVDA
```

Every card type has a free sample. The full list of ids, prices and `content_hash` values is in the [catalog](https://filingdelta.xyz/catalog).

## Use it from an agent

- **MCP:** `https://filingdelta.xyz/mcp` (Streamable HTTP). The free tools need no sign-in.
- **x402:** pay per card in USDC on Base. An unpaid call returns HTTP 402 with the payment terms. Discovery: [/.well-known/x402](https://filingdelta.xyz/.well-known/x402).
- **Credit key:** buy a pack by card at [/buy](https://filingdelta.xyz/buy) ($5 for 100 cards, or $20 for 450 cards, which includes 50 bonus cards) and send the key as an `X-API-Key` header.
- **LangChain:** [`langchain-filingdelta`](https://pypi.org/project/langchain-filingdelta/) on PyPI.

A single card is $0.05. Bundles: SEMIS $0.30, CENTRALBANKS $0.20, BRICS $0.20, AI $0.25, SPORTS $0.20.

## Repositories

- [FilingDelta-examples](https://github.com/Filingdelta/FilingDelta-examples): curl, Python and Node examples, MCP client config and an installable agent skill.
- [langchain-filingdelta](https://github.com/Filingdelta/langchain-filingdelta): FilingDelta's MCP tools for LangChain agents.

## Links

- Docs: https://filingdelta.xyz/docs
- llms.txt: https://filingdelta.xyz/llms.txt
- OpenAPI: https://filingdelta.xyz/openapi.json
- X: https://x.com/FilingDeltax402
- Substack: https://filingdeltax402.substack.com
- Medium: https://medium.com/@hello_50717

Informational only, not investment advice.
