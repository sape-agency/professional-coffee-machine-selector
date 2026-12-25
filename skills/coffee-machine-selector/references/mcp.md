# FRANKO catalogue lookup

Remote HTTP endpoint https://franko.su/mcp.php
Discovery https://franko.su/.well-known/mcp.json

Use the host's configured tools. Inspect tools/list for the current schema. Example arguments:

- search_catalog: {"query":"Franke A1000","limit":5}
- get_product: {"id":123} (replace 123 with a returned numeric ID)

Search matches product names. Try a brand or model from the relevant category, then refine by variant. Limit is 1–30. A short result page cannot establish that a model is unavailable. Parse JSON text in result.content if necessary. Read id, name, url and description. Verify the URL belongs to franko.su before opening. Deduplicate by ID. Flag paths containing demonstratsionnoe-bu-oborudovanie as demo/used and check the page for condition even when this marker is absent.

Never send a customer's contact details in a search. On errors use public cards. Do not claim that a search result confirms stock or a structured price.
