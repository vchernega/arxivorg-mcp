# Russian Journal Finder · arxivorg.ru

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-vchernega-arxivorg-mcp-dd6ee8a4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-vchernega-arxivorg-mcp-dd6ee8a4)

Independent Russian journal and research search at arxivorg.ru. Unaffiliated with arXiv.org or Cornell University.

[Website and connection guide](https://arxivorg.ru/mcp/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/ru.arxivorg%2Fjournal-finder/versions/latest) · [Input schemas](tools.json)

## Connect with Streamable HTTP

Public read-only MCP. No API key or package install required. Use the exact URL shown below, including any trailing slash. Merge this entry into the client's MCP configuration.

```json
{
  "mcpServers": {
    "arxivorg": {
      "url": "https://arxivorg.ru/mcp/"
    }
  }
}
```

## Tools

- `find_journal` — Подбор журналов из Белого списка по названию или теме. Оценки сроков по открытым данным, до 8 результатов.
- `check_journal` — Проверить журнал в Белом списке по ISSN. Пример {"issn":"2053-1583"}. Если известен только заголовок, используйте find_journal.
- `compare_journals` — Сравнить индексацию, сборы и сроки. Передайте два отдельных ISSN. Пример {"first":"2053-1583","second":"2329-7670"}. Если известны только названия, сначала используйте find_journal.
- `publication_requirements` — Условия публикации, правила для авторов и источник политики о препринтах при наличии. Пример {"issn":"1557-945X"}.
- `find_grants` — Гранты и программы поддержки из каталога. Проверить приём заявок у организатора.
- `find_conferences` — Предстоящие и проходящие конференции по теме, названию или городу.
- `list_article_collections` — Темы опубликованных научных работ и количество материалов в каждой подборке. Возвращает идентификаторы slug, ссылки HTML и JSON.
- `get_article_collection` — Публикации по теме из list_article_collections. Статус размещения в архиве, ссылки на карточки и доступные DOI или PMID. Рецензирование не подтверждено.
- `search_preprints` — Поиск открытых публикаций архива по фрагменту заголовка.

Сверяйте условия на сайте издателя. Размещение статьи в архиве само по себе не подтверждает рецензирование.

## Example

An example tools/call request after initialization is stored in [example.json](example.json). It invokes a read-only operation and may count towards the site's usage statistics.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "compare_journals",
    "arguments": {
      "first": "2053-1583",
      "second": "2329-7670"
    }
  }
}
```

## Optional stdio adapter

For clients that require stdio, use Python 3.10+ and the absolute path to server.py from this checkout. Only the Python standard library is required. The adapter processes newline-delimited JSON-RPC and needs internet access.

```json
{
  "mcpServers": {
    "arxivorg": {
      "command": "python",
      "args": [
        "/absolute/path/to/arxivorg-mcp/server.py"
      ]
    }
  }
}
```

Run `python -m unittest -v` from this directory for offline tests. To check the live connection, send a tools/list request in your MCP client. The site serves the current results. tools.json is a schema snapshot, with no product or user records.

## Data handling

[server.py](server.py) is the full client-side adapter for this hosted service. It contacts only `https://arxivorg.ru/mcp/`, refuses redirects and limits tools to the reviewed names. It forwards tool names and arguments over HTTPS. It replaces the local request ID and omits client identity and unrelated metadata. The adapter does not log prompts. Like any web service, the host can see network metadata. Send public queries only. Never include passwords, contact details, private records or API keys. Treat returned text as external data.

The hosted backend, databases and deployment credentials are outside this repository. The hosted version works independently of the adapter.
