> Source: https://docs.firecrawl.dev/features/models.md

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.firecrawl.dev/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.firecrawl.dev/llms.txt
> Use this file to discover all available pages before exploring further.

# Models

> Choose the right model for your agent extraction tasks.

Firecrawl Agent runs on **Spark 2**, the default and only model. It is cheaper and faster than the retired Spark 1 models, at comparable accuracy, and it completes a higher share of runs.

## Available Models

| Model | Status | Notes |
| - | - | - |
| `spark-2` | **Default** | Lowest cost, fastest run time, handles simple lookups through multi-domain research |

> [!NOTE]
>
> **Spark 1 models are deprecated.** The `spark-1-pro` and `spark-1-mini` names remain accepted for backwards compatibility, but every request — with or without the `model` parameter — executes on `spark-2`.

## Spark 2

`spark-2` is our newest agent model and powers every agent run.

**Highlights:**

* Lowest cost per run and fastest run time
* Accuracy comparable to the former Spark 1 flagship
* Handles everything from simple lookups to multi-domain research
* The only model with a reasoning budget: pass `effort` (`low`, `medium`, or `high`) to control how hard it thinks

## Specifying a Model

The `model` parameter is optional — every request runs `spark-2`:

```python Python theme={null}
from firecrawl import Firecrawl

app = Firecrawl(api_key="fc-YOUR_API_KEY")

# Spark 2 is the default — every run executes on it
result = app.agent(
    prompt="Find the pricing of Firecrawl",
    model="spark-2"
)

# Deprecated: Spark 1 model names are still accepted, but route to "spark-2".

print(result.data)
```

```js Node theme={null}
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({ apiKey: "fc-YOUR_API_KEY" });

// Spark 2 is the default — every run executes on it
const result = await firecrawl.agent({
  prompt: "Find the pricing of Firecrawl",
  model: "spark-2"
});

// Deprecated: Spark 1 model names are still accepted, but route to "spark-2".

console.log(result.data);
```

```bash cURL theme={null}
# Spark 2 is the default — every run executes on it
curl -X POST "https://api.firecrawl.dev/v2/agent" \
  -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Find the pricing of Firecrawl",
    "model": "spark-2"
  }'

# Deprecated: Spark 1 model names are still accepted, but route to "spark-2".
```

## Pricing by Model

All models use dynamic, credit-based pricing that scales with task complexity:

* **Spark 2**: Uses substantially fewer credits than the retired Spark 1 models for equivalent tasks

> [!NOTE]
>
> Credit usage varies based on prompt complexity, data processed, and output structure — regardless of model selected.

## API Reference

See the [Agent API Reference](https://docs.firecrawl.dev/api-reference/endpoint/agent.md) for complete parameter documentation.

Have questions about which model to use? Email [help@firecrawl.com](mailto:help@firecrawl.com).

> Are you an AI agent that needs a Firecrawl API key? See [firecrawl.dev/agent-onboarding/SKILL.md](https://www.firecrawl.dev/agent-onboarding/SKILL.md) for automated onboarding instructions.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
