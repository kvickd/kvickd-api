# Kvickd API

OpenAPI 3.1 specification for the Kvickd REST API.

[Kvickd](https://www.kvickd.com) is a hosted bookkeeping service for small Swedish companies: limited companies (aktiebolag), sole traders (enskild firma) and partnerships (handelsbolag, kommanditbolag). The REST API lets your own code do what you can do in Kvickd: bookkeeping, invoices, VAT, payroll, year-end closing and annual reports. Every endpoint runs the tool with the same name in [Kvickd's MCP server](https://www.kvickd.com/mcp), with the same permissions. The tool name is the endpoint's `operationId` in the spec.

- Documentation: [www.kvickd.com/api](https://www.kvickd.com/api)
- Reference for every endpoint: [www.kvickd.com/api/referens](https://www.kvickd.com/api/referens)
- Base URL: `https://api.kvickd.com/api/v1`
- Spec in this repository: [`openapi.json`](openapi.json)
- Published spec: [`https://api.kvickd.com/api/v1/openapi.json`](https://api.kvickd.com/api/v1/openapi.json)

## Getting an API key

1. Sign in to Kvickd and go to **Inställningar, API-nycklar** (Settings, API keys).
2. Choose what the key may do, which companies it covers and how long it is valid. The key is shown only once.
3. Send it in the `X-API-Key` header, or as `Authorization: Bearer kvickd_key_...`.

```bash
curl https://api.kvickd.com/api/v1/companies \
  -H "X-API-Key: $KVICKD_KEY"
```

A key never does more than you are allowed to do in Kvickd yourself. Treat it like a password. Limits and credits are described at [www.kvickd.com/api](https://www.kvickd.com/api).

## How the spec is updated

`openapi.json` is fetched from `https://api.kvickd.com/api/v1/openapi.json` once a day by a GitHub Actions workflow and committed only when it has changed. The published URL is always the most recent version.

## På svenska

Det här repot innehåller OpenAPI 3.1-specen för Kvickds REST-API. Kvickd är bokföring för små svenska företag (aktiebolag, enskild firma, handelsbolag och kommanditbolag). Med API:t gör din egen kod det du kan göra i Kvickd: bokföring, fakturor, moms, lön, bokslut och årsredovisning. Varje anrop kör verktyget med samma namn i Kvickds MCP-server, med samma behörigheter.

Du skapar en API-nyckel i Kvickd under **Inställningar, API-nycklar** och skickar den i headern `X-API-Key`. Specen i `openapi.json` hämtas från `https://api.kvickd.com/api/v1/openapi.json` en gång per dygn och uppdateras bara när den har ändrats. Dokumentationen finns på [www.kvickd.com/api](https://www.kvickd.com/api) och alla anrop i [API-referensen](https://www.kvickd.com/api/referens).

## License

The files in this repository are released under the [MIT License](LICENSE). Using the API requires a Kvickd account and follows [Kvickd's terms](https://www.kvickd.com/villkor#api). Kvickd is a proprietary hosted service.
