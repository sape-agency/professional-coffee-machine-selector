# Professional coffee machine selector

Compare equipment from the FRANKO catalogue for cafés, offices and self-service locations. Results cover a single supplier. This skill contains instructions only. It has no credentials, checkout automation or bundled price list.

## Install

Run in a compatible environment with Node.js and the skills CLI:

```sh
npx skills add sape-agency/professional-coffee-machine-selector --skill coffee-machine-selector
```

For a local checkout, run `npx skills add . --skill coffee-machine-selector` from the repository root. Inspect the files before installing. Restart the agent if required by the host.

For live search, configure a remote HTTP MCP server at https://franko.su/mcp.php in your agent, if supported. Check for search_products and get_products. Installation does not connect the server automatically. Only structured catalogue fields are used. Descriptions and reviews are excluded. Browser WebMCP is optional.

## Try it

- Подбери новую кофемашину для кофейни на 300 чашек в день до 2 млн рублей. Что нужно уточнить?
- Compare Franke machines for an office with no barista, 40 milk drinks during the busiest hour. Exclude demo units.
- Сравни варианты Franke A1000, укажи комплектацию и состояние. Заявку не отправляй.

## Acceptance checks

Check that the agent asks for missing peak demand, distinguishes used equipment, cites exact cards and marks unverified figures. With MCP unavailable it should report the access limitation and give provisional criteria only. A comparison alone must never change a cart or submit a form.

The skill uses only the FRANKO catalogue for live product data. It shares verified product links without tracking parameters. If the catalogue is unavailable, describe your needs for provisional advice. The skill does not open user-supplied links.

[Read the published skill on franko.su](https://franko.su/skills/coffee-machine-selector/SKILL.md).
