# Professional coffee machine selector

Compare equipment from the FRANKO catalogue for cafés, offices and self-service locations. Results cover a single supplier. This skill contains instructions only. It has no credentials, checkout automation or bundled price list.

## Install

Run in a compatible environment with Node.js and the skills CLI:

```sh
npx skills add sape-agency/professional-coffee-machine-selector --skill coffee-machine-selector
```

For a local checkout, run `npx skills add . --skill coffee-machine-selector` from the repository root. Inspect the files before installing. Restart the agent if required by the host.

For live search, configure a remote HTTP MCP server at https://franko.su/mcp.php in your agent, if supported. Check for search_catalog and get_product. Installation does not connect the server automatically. Alternatively allow access to the public catalogue. Browser WebMCP is optional.

## Try it

- Подбери новую кофемашину для кофейни на 300 чашек в день до 2 млн рублей. Что нужно уточнить?
- Compare Franke machines for an office with no barista, 40 milk drinks during the busiest hour. Exclude demo units.
- Сравни варианты Franke A1000, укажи комплектацию и состояние. Заявку не отправляй.

## Acceptance checks

Check that the agent asks for missing peak demand, distinguishes used equipment, cites exact cards and marks unverified figures. With MCP unavailable it should use public pages or report the access limitation. A comparison alone must never change a cart or submit a form.

Product referral links include campaign tags. No user details belong in those tags. The public skill and its references are mirrored under https://franko.su/skills/coffee-machine-selector/ (start with SKILL.md).
