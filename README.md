# ABC Remonty Oleba MCP

Check renovation labour rates, service coverage and completed projects in Warsaw, Piaseczno and nearby towns in Poland. This public, read-only MCP server is operated by [ABC Remonty Oleba](https://oleba.pl/). The company publishes the source material in Polish.

[ABC Remonty Oleba MCP on oleba.pl](https://oleba.pl/oleba-mcp/) · [Instrukcja po polsku](#instrukcja-po-polsku) · [Price list](https://oleba.pl/cennik-uslug-remontowych-oleba/) · [Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/pl.oleba%2Fremonty/versions/latest)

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

### Read all matching prices

Call `get_prices` with `{"limit":20,"offset":0}`. While `has_more` is true, use the returned `next_offset` as `offset` and keep any query filter unchanged. Restart from zero if `source_revision` changes. `total` is the number of matching rows, not a quoted price.

### Find a photo of a specific job

Ask `ask_oleba` with `{"query":"Ile kosztuje montaż umywalki nablatowej bez szafki? Pokaż zdjęcia.","mode":"compact"}`. When a price includes a `photo_lookup` suggestion, call `get_realizations` with its arguments and any confirmed location. For example, use `{"photo_query":"montaż umywalki nablatowej","photo_exclude":"szafka","limit":3}`. Open `matched_image.gallery_url` for the selected photo. Matches use the public ALT text and caption. Missing metadata cannot establish whether a fixture is present or absent. Check `photo_search.status` before interpreting empty results.

### Find work based on a supplied design

Try `get_realizations` with `{"query":"projekt AI","mode":"compact"}` to see which customers used AI visualizations. Use `{"query":"projekt z ChatGPT","mode":"compact"}` for projects that explicitly mention ChatGPT. Check `match.feature_evidence` for the relevant passage. For questions about working with architects, use `ask_oleba` with `{"query":"Czy współpracujecie z architektami?"}`. The examples describe construction and finishing work. A visualization still needs to be checked against measurements and installation routes.

### Match a room size and location

Try `ask_oleba` with `{"query":"Remont łazienki 6 m² w Piasecznie. Ile kosztuje i jakie są realizacje?","mode":"compact"}`. Read `realizations.exact_count` before describing a project as a match. If it is zero, label alternatives using each project's location. The project list and comparison use the same location labels. Use `full` for additional quotes, tags and diagnostics.

The service area can have published projects even when none match the requested size. If `service_area.published_realizations.items_omitted` is true, `sample_count` is zero because the bundle skips those examples. Call `check_service_area` with `{"service":"remont_lazienki","location":"Piaseczno","realization_limit":3}` to request examples without the size filter.

### Check VAT and material costs in 0.10.5

Try `ask_oleba` with `{"query":"Ile kosztuje generalny remont mieszkania 60 m² w Piasecznie i czy doliczacie VAT?","mode":"compact"}`. Read the indicative labour estimate in `price_summary.estimate.answer` together with the VAT terms in `answer_context.price_faq.answer`. Oleba uses a VAT exemption and adds no VAT to the agreed labour price. Check any assumptions about the condition of the property before comparing estimates.

To check who buys the materials, ask “Czy kupujecie i dostarczacie materiały budowlane? Czy mogę skorzystać ze swoich rabatów?” in a separate call. Materials are billed separately against receipts or invoices. Customers can use their own discounts. Check the agreed delivery and purchasing costs.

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

Wyszukaj zdjęcia według pracy, np. `montaż umywalki nablatowej`. Pole `matched_image.gallery_url` prowadzi do konkretnego zdjęcia. Jeżeli pytanie dotyczy prac „blisko mnie”, podaj miejscowość lub dzielnicę, bez adresu. W [cenniku](https://oleba.pl/cennik-uslug-remontowych-oleba/) możesz wybrać usługę i przejść do formularza wyceny. Samodzielnie sprawdzasz treść i decydujesz o wysyłce.

W narzędziu `get_prices` zacznij od `{"limit":20,"offset":0}`. Jeśli `has_more` ma wartość `true`, podaj `next_offset` jako kolejny `offset` i zachowaj ten sam filtr. Po zmianie `source_revision` zacznij od początku. Pole `total` oznacza liczbę pasujących pozycji. Ceny robocizny dotyczą jednostek wskazanych w cenniku.

Od wersji 0.10.2 możesz zapytać o remont według projektu klienta. Zapytaj `ask_oleba` „Czy współpracujecie z architektami?” lub wywołaj `get_realizations` z parametrami `{"query":"projekt AI","mode":"compact"}`. Przykłady obejmują [łazienkę w Piasecznie](https://oleba.pl/remont-lazienki-kompleksowa-przebudowa-w-piasecznie/) i [montaż fototapety w sypialni](https://oleba.pl/tapetowanie-warszawa-piaseczno/). Pole `match.feature_evidence` zawiera cytat z opisu pracy. Do sprawdzenia możliwości wykonania potrzebne są również wymiary pomieszczenia i informacje o instalacjach.

### Jak sprawdzić metraż i miejscowość

Zapytaj `ask_oleba` „Ile kosztuje remont łazienki 6 m² w Piasecznie i jakie są realizacje?”. Liczba realizacji spełniających wszystkie warunki jest w polu `realizations.exact_count`. Gdy wynosi zero, wymień miejscowości podane przy przykładach z okolicy. Na liście i w porównaniu obowiązują te same oznaczenia. Tryb `compact` skraca odpowiedź, a `full` zawiera dodatkowe cytaty i szczegóły dopasowania.

### Jak sprawdzić VAT i koszty materiałów w wersji 0.10.5

Zapytaj `ask_oleba` „Ile kosztuje generalny remont mieszkania 60 m² w Piasecznie i czy doliczacie VAT?”. Orientacyjny koszt robocizny znajdziesz w `price_summary.estimate.answer`, a zasady rozliczenia VAT w `answer_context.price_faq.answer`. Firma korzysta ze zwolnienia z VAT, więc do uzgodnionej ceny robocizny nie dolicza tego podatku. Sprawdź, jaki stan mieszkania przyjęto do obliczeń.

Osobno zapytaj „Czy kupujecie i dostarczacie materiały budowlane? Czy mogę skorzystać ze swoich rabatów?”. Na Twoje zlecenie firma może kupić i dostarczyć materiały. Zakupy rozlicza oddzielnie według faktur lub paragonów. Możesz kupować samodzielnie i korzystać z własnych rabatów. Koszty transportu i organizacji zakupów zależą od umowy.

## Repository contents

This repository publishes the connection guide and [MCP Registry manifest](server.json). The server runs on oleba.pl. Its implementation and customer data are outside this repository.

[Live server card](https://oleba.pl/.well-known/mcp/server-card.json) · [Company details](https://oleba.pl/dane-firmy/)
