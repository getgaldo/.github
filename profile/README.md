# Galdo

Galdo automatically writes a step-by-step support guide while an agent solves a ticket. Nobody presses record.

An admin picks the sites where Galdo captures automatically. Each person agrees in their own browser first.

A lead approves each guide or SOP before the team sees it.

Read [one guide Galdo wrote automatically](https://getgaldo.com/sample-support-guide) from a demo ticket. More at https://getgaldo.com

---

## Developer packages (Mnemo)

The package is `getmnemo`, because `mnemo` was already taken on npm and PyPI. In Python the import module is `mnemo`.

```bash
# TypeScript / JavaScript            # Python
npm install getmnemo                 pip install getmnemo   # NOT "mnemo" — that's someone else's package
```

```ts
import { Mnemo } from "getmnemo";
const mem = new Mnemo({ apiKey: process.env.GETMNEMO_API_KEY! });
await mem.add("Loves Italian food, allergic to shellfish.");
const hits = await mem.search("dinner ideas");
```

```python
import os
from mnemo import Mnemo            # the module is `mnemo`; you installed it via `pip install getmnemo`
mem = Mnemo(api_key=os.environ["GETMNEMO_API_KEY"])
mem.add("Loves Italian food, allergic to shellfish.")
hits = mem.search("dinner ideas")
```

MCP server (Claude Desktop, Cursor, Windsurf):

```bash
npx -y getmnemo-mcp
```

### Core SDKs

| Language | Package | Install |
| --- | --- | --- |
| TypeScript / JavaScript | [`getmnemo`](https://www.npmjs.com/package/getmnemo) | `npm install getmnemo` |
| Python | [`getmnemo`](https://pypi.org/project/getmnemo/) | `pip install getmnemo` (import `mnemo`) |

### Tooling

| Tool | Package | Install |
| --- | --- | --- |
| CLI | [`getmnemo-cli`](https://www.npmjs.com/package/getmnemo-cli) | `npm i -g getmnemo-cli` → run `getmnemo` |
| MCP server | [`getmnemo-mcp`](https://www.npmjs.com/package/getmnemo-mcp) | `npx -y getmnemo-mcp` |

### Framework adapters

| Framework | Package | Install |
| --- | --- | --- |
| Anthropic SDK | [`getmnemo-anthropic`](https://www.npmjs.com/package/getmnemo-anthropic) | `npm install getmnemo-anthropic` |
| Vercel AI SDK | [`getmnemo-vercel-ai`](https://www.npmjs.com/package/getmnemo-vercel-ai) | `npm install getmnemo-vercel-ai` |
| Mastra | [`getmnemo-mastra`](https://www.npmjs.com/package/getmnemo-mastra) | `npm install getmnemo-mastra` |

API: `https://api.mnemohq.com`
