# ABC Remonty Oleba MCP

Check renovation labour rates, service coverage and completed projects in Warsaw, Piaseczno and nearby towns in Poland. This public, read-only MCP server is operated by [ABC Remonty Oleba](https://oleba.pl/). The company publishes the source material in Polish.

[Instrukcja po polsku](#instrukcja-po-polsku) · [Price list](https://oleba.pl/cennik-uslug-remontowych-oleba/) · [Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/pl.oleba%2Fremonty/versions/latest)

## Connect

Use an MCP client with **Streamable HTTP** support. Add a remote server named `oleba` with the URL `https://oleba.pl/mcp`. No local installation, account, API key or payment is required to query the server. Your client or model provider may have separate costs.

For VS Code with GitHub Copilot, open **MCP: Add Server** in the Command Palette, select HTTP, enter the URL above and choose a trusted configuration scope. Alternatively, merge the following entry into the `servers` object of your MCP configuration. Preserve any other servers.

```json
{
  "servers": {
    "oleba": {
      "type": "http",
      "url": "https://oleba.pl/mcp"
    }
  }
}
```

Start the server connection, review its tools and try one of the prompts below. MCP requests use JSON-RPC over HTTP POST. Opening the endpoint in a browser may show a separate information page. Use the MCP client to run tools.

## Try it

| Ask your assistant | Tool | What to check |
| --- | --- | --- |
| Does Oleba offer bathroom renovations in Piaseczno? | `check_service_area` | Service and location evidence |
| What is the labour rate for laying large-format tiles? | `get_prices` | Unit, rate range and source |
| Show two examples of mezzanines built by Oleba. | `get_realizations` | Links to real projects |
| Show examples of fireplace surrounds. | `ask_oleba` | Relevant service and portfolio pages |

Polish terms give the most direct match to the catalogue. For example, call `get_realizations` with `{"query":"antresola","limit":2}`. Use `get_realization` to explore a selected project and `get_renovation_calculator` to estimate specified work. Inspect `tools/list` for current input schemas.

## Interpreting results

- Prices are indicative labour rates in PLN. Materials and additional costs are separate. A room's floor area can differ from the area to be tiled or painted.
- A project photo illustrates workmanship. It does not establish a fixed price or current availability. Ask for clarification when the dimensions or scope are missing.
- The server reads public information. It cannot book a contractor, send an enquiry or change the website. Do not put personal contact details or a precise home address in tool queries. Use the [contact form](https://oleba.pl/kontakt/) for an individual quote.

## Instrukcja po polsku

Połącz asystenta obsługującego MCP z adresem `https://oleba.pl/mcp`. Wybierz **Streamable HTTP**. Połączenie z serwerem Oleby jest bezpłatne i nie wymaga klucza. Konfigurację dla VS Code znajdziesz powyżej.

| Przykładowe pytanie | Narzędzie |
| --- | --- |
| Czy wykonujecie remonty łazienek w Piasecznie? | `check_service_area` |
| Ile kosztuje układanie płytek wielkoformatowych za m²? | `get_prices` |
| Pokaż dwie realizacje antresoli. | `get_realizations` |
| Pokaż przykłady zabudowy kominka. | `ask_oleba` |

Stawki dotyczą robocizny i są podawane w złotych. Materiały i koszty dodatkowe należy policzyć osobno. Przy nieznanych wymiarach lub niepełnym zakresie prac poproś o listę informacji potrzebnych do wyceny. Ceny i przykłady realizacji mają charakter orientacyjny. Serwer odczytuje publiczne informacje, a wysłanie zapytania wymaga skorzystania z [kontaktu z firmą](https://oleba.pl/kontakt/).

## Repository contents

This repository publishes the connection guide and [MCP Registry manifest](server.json). The server runs on oleba.pl. Its implementation and customer data are outside this repository.

[Live server card](https://oleba.pl/.well-known/mcp/server-card.json) · [Company details](https://oleba.pl/dane-firmy/)
