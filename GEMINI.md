# Employee Store (read-only MCP server)

The `employee-store` MCP server returns public data from Employee Store (https://employeestore.app), a Japanese media site that compares AI tools for work using only what each tool's official site and pricing page say.

- Start with `search_tools` (keyword, genre, free plan, Japanese support) or `list_genres` / `list_new_tools`, then use `get_tool` for one tool and `compare_tools` for 2 to 5 tools.
- Skills for AI agents: `search_skills`, `get_skill`. Articles (Japanese): `search_articles`.
- The data is written in Japanese. Keyword search matches Japanese text and product names, so search with Japanese words (for example 議事録 for meeting notes, 請求書 for invoices) or a product name. Genre filters (`sales`, `recruiting`, `sns`, `support`, `backoffice`, `marketing`, `dev`) work without a keyword.
- Every result has `url` (the Employee Store page) and `checkedAt` (the date the facts were checked). Prices change: cite the date and tell the user to confirm on the official pricing page before buying.
- The server is read-only. It cannot sign up, buy, or change any listing. Corrections go to https://employeestore.app/contact.
