> Source: https://docs.firecrawl.dev/features/scrape



Scrape


# Scrape


Turn any URL into clean Markdown or structured data


- It manages complexities: proxies, caching, rate limits, js-blocked content
- Handles dynamic content: dynamic websites, js-rendered sites, PDFs, images
- Outputs clean markdown, structured data, screenshots or html.


## Try it in the Playground


Need records rather than a page, such as company data or public filings? Run a <a href="#alexandria-data-tools" class="link">Firecrawl Alexandria</a> data tool with the same scrape call.


If a request fails, see <a href="/api-reference/errors" class="link">Errors</a> for the full catalog of error codes, causes, remedies, and retry guidance.


## <a href="#scraping-a-url-with-firecrawl" class="anchor-link" aria-label="Navigate to header: Scraping a URL with Firecrawl"></a><span id="_R_h9crmhld74t9_" class="cursor-pointer">Scraping a URL with Firecrawl</span>

### <a href="#/scrape-endpoint" class="anchor-link" aria-label="Navigate to header: /scrape endpoint"></a><span id="_R_j9crmhld74t9_" class="cursor-pointer">/scrape endpoint</span>


### <a href="#installation" class="anchor-link" aria-label="Navigate to header: Installation"></a><span id="_R_n9crmhld74t9_" class="min-w-0 break-words cursor-pointer">Installation</span>


Python


Node


CLI


``` shiki
# pip install firecrawl

from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)
```


``` shiki
// npm install firecrawl

import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});
```


``` shiki
# Install globally with npm
npm install -g firecrawl

# Authenticate (one-time setup)
firecrawl login
```


### <a href="#usage" class="anchor-link" aria-label="Navigate to header: Usage"></a><span id="_R_r9crmhld74t9_" class="min-w-0 break-words cursor-pointer">Usage</span>


Python


Node


cURL


CLI


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

# Scrape a website:
doc = firecrawl.scrape("https://firecrawl.dev", formats=["markdown", "html"])
print(doc)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

// Scrape a website:
const doc = await firecrawl.scrape('https://firecrawl.dev', { formats: ['markdown', 'html'] });
console.log(doc);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://firecrawl.dev",
    "formats": ["markdown", "html"]
  }'
```


``` shiki
# Scrape a URL and get markdown
firecrawl https://firecrawl.dev

# With multiple formats (returns JSON)
firecrawl https://firecrawl.dev --format markdown,html,links --pretty
```


``` shiki
doc = firecrawl.scrape("https://example.com/report.pdf", formats=["markdown"])
print(doc.markdown)
```


``` shiki
"parsers": [{ "type": "pdf", "maxPages": 10 }]
```


### <a href="#response" class="anchor-link" aria-label="Navigate to header: Response"></a><span id="_R_159crmhld74t9_" class="min-w-0 break-words cursor-pointer">Response</span>


``` shiki
{
  "success": true,
  "data" : {
    "markdown": "Launch Week I is here! [See our Day 2 Release 🚀](https://www.firecrawl.dev/blog/launch-week-i-day-2-doubled-rate-limits)[💥 Get 2 months free...",
    "html": "<!DOCTYPE html><html lang=\"en\" class=\"light\" style=\"color-scheme: light;\"><body class=\"__variable_36bd41 __variable_d7dc5d font-inter ...",
    "metadata": {
      "title": "Home - Firecrawl",
      "description": "Firecrawl crawls and converts any website into clean markdown.",
      "language": "en",
      "keywords": "Firecrawl,Markdown,Data,Mendable,Langchain",
      "robots": "follow, index",
      "ogTitle": "Firecrawl",
      "ogDescription": "The API to search, scrape, and interact with the web at scale.",
      "ogUrl": "https://www.firecrawl.dev/",
      "ogImage": "https://www.firecrawl.dev/og.png?123",
      "ogLocaleAlternate": [],
      "ogSiteName": "Firecrawl",
      "sourceURL": "https://firecrawl.dev",
      "statusCode": 200,
      "contentType": "text/html"
    }
  }
}
```


### <a href="#response-metadata-and-status-codes" class="anchor-link" aria-label="Navigate to header: Response metadata and status codes"></a><span id="_R_1b9crmhld74t9_" class="cursor-pointer">Response metadata and status codes</span>


- **API request status**: the HTTP status of the Firecrawl API call itself, alongside the `success` boolean in the response body. An accepted and processed request returns HTTP `200` with `success: true`, even if the target page underneath returned a non-2xx code.
- **Page status** (`data.metadata.statusCode`): the HTTP status the target website returned for that page (e.g. `200`, `301`, `404`, `403`, `500`). This is what tells you how the page itself responded.


## <a href="#scrape-formats" class="anchor-link" aria-label="Navigate to header: Scrape Formats"></a><span id="_R_1l9crmhld74t9_" class="cursor-pointer">Scrape Formats</span>


- Markdown (`markdown`)
- Summary (`summary`)
- HTML (`html`) - cleaned version of the page’s HTML
- Raw HTML (`rawHtml`) - unmodified HTML as received from the page
- Raw Base64 (`rawBase64`) - Base64-encoded original HTTP response body; must be the only format in the request
- Screenshot (`screenshot`, with options like `fullPage`, `quality`, `viewport`) — screenshot URLs expire after 24 hours
- Links (`links`)
- JSON (`json`) - structured output
- Images (`images`) - extract all image URLs from the page
- Branding (`branding`) - extract brand identity and design system
- Product (`product`) - extract a structured product (title, price, availability, variants) from product pages
- Audio (`audio`) - extract MP3 audio from supported video URLs, e.g. YouTube (returns a signed GCS URL, expires after 1 hour)
- Video (`video`) - extract video from supported video URLs, e.g. YouTube, at best quality or capped with `maxResolution` (returns a signed GCS URL, expires after 1 hour)
- Query (`query`, with `prompt` and optional `mode`) - ask a natural-language question about the page; the answer is returned in the `answer` field


## <a href="#extract-structured-data" class="anchor-link" aria-label="Navigate to header: Extract structured data"></a><span id="_R_1v9crmhld74t9_" class="cursor-pointer">Extract structured data</span>

### <a href="#/scrape-with-json-endpoint" class="anchor-link" aria-label="Navigate to header: /scrape (with json) endpoint"></a><span id="_R_219crmhld74t9_" class="cursor-pointer">/scrape (with json) endpoint</span>


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl
from pydantic import BaseModel

app = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

class CompanyInfo(BaseModel):
    company_mission: str
    supports_sso: bool
    is_open_source: bool
    is_in_yc: bool

result = app.scrape(
    'https://firecrawl.dev',
    formats=[{
      "type": "json",
      "schema": CompanyInfo.model_json_schema()
    }],
    only_main_content=False,
    timeout=120000
)

print(result)
```


``` shiki
import { Firecrawl } from "firecrawl";
import { z } from "zod";

const app = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR_API_KEY",
});

// Define schema to extract contents into
const schema = z.object({
  company_mission: z.string(),
  supports_sso: z.boolean(),
  is_open_source: z.boolean(),
  is_in_yc: z.boolean()
});

const result = await app.scrape("https://firecrawl.dev", {
  formats: [{
    type: "json",
    schema: schema
  }],
});

console.log(result);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer YOUR_API_KEY" for higher rate limits:
curl -X POST https://api.firecrawl.dev/v2/scrape \
    -H 'Content-Type: application/json' \
    -d '{
      "url": "https://firecrawl.dev",
      "formats": [ {
        "type": "json",
        "schema": {
          "type": "object",
          "properties": {
            "company_mission": {
                      "type": "string"
            },
            "supports_sso": {
                      "type": "boolean"
            },
            "is_open_source": {
                      "type": "boolean"
            },
            "is_in_yc": {
                      "type": "boolean"
            }
          },
          "required": [
            "company_mission",
            "supports_sso",
            "is_open_source",
            "is_in_yc"
          ]
        }
      } ]
    }'
```


``` shiki
{
    "success": true,
    "data": {
      "json": {
        "company_mission": "AI-powered web scraping and data extraction",
        "supports_sso": true,
        "is_open_source": true,
        "is_in_yc": true
      },
      "metadata": {
        "title": "Firecrawl",
        "description": "AI-powered web scraping and data extraction",
        "robots": "follow, index",
        "ogTitle": "Firecrawl",
        "ogDescription": "AI-powered web scraping and data extraction",
        "ogUrl": "https://firecrawl.dev/",
        "ogImage": "https://firecrawl.dev/og.png",
        "ogLocaleAlternate": [],
        "ogSiteName": "Firecrawl",
        "sourceURL": "https://firecrawl.dev/"
      }
    }
}
```


### <a href="#extracting-without-schema" class="anchor-link" aria-label="Navigate to header: Extracting without schema"></a><span id="_R_2d9crmhld74t9_" class="cursor-pointer">Extracting without schema</span>


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

app = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

result = app.scrape(
    'https://firecrawl.dev',
    formats=[{
      "type": "json",
      "prompt": "Extract the company mission from the page."
    }],
    only_main_content=False,
    timeout=120000
)

print(result)
```


``` shiki
import { Firecrawl } from "firecrawl";

const app = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR_API_KEY",
});

const result = await app.scrape("https://firecrawl.dev", {
  formats: [{
    type: "json",
    prompt: "Extract the company mission from the page."
  }]
});

console.log(result);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer YOUR_API_KEY" for higher rate limits:
curl -X POST https://api.firecrawl.dev/v2/scrape \
    -H 'Content-Type: application/json' \
    -d '{
      "url": "https://firecrawl.dev",
      "formats": [{
        "type": "json",
        "prompt": "Extract the company mission from the page."
      }]
    }'
```


``` shiki
{
    "success": true,
    "data": {
      "json": {
        "company_mission": "AI-powered web scraping and data extraction"
      },
      "metadata": {
        "title": "Firecrawl",
        "description": "AI-powered web scraping and data extraction",
        "robots": "follow, index",
        "ogTitle": "Firecrawl",
        "ogDescription": "AI-powered web scraping and data extraction",
        "ogUrl": "https://firecrawl.dev/",
        "ogImage": "https://firecrawl.dev/og.png",
        "ogLocaleAlternate": [],
        "ogSiteName": "Firecrawl",
        "sourceURL": "https://firecrawl.dev/"
      }
    }
}
```


### <a href="#json-format-options" class="anchor-link" aria-label="Navigate to header: JSON format options"></a><span id="_R_2n9crmhld74t9_" class="cursor-pointer">JSON format options</span>


- `schema`: JSON Schema for the structured output.
- `prompt`: Optional prompt to help guide extraction when a schema is present or when you prefer light guidance.

## <a href="#extract-brand-identity" class="anchor-link" aria-label="Navigate to header: Extract brand identity"></a><span id="_R_2t9crmhld74t9_" class="cursor-pointer">Extract brand identity</span>

### <a href="#/scrape-with-branding-endpoint" class="anchor-link" aria-label="Navigate to header: /scrape (with branding) endpoint"></a><span id="_R_2v9crmhld74t9_" class="cursor-pointer">/scrape (with branding) endpoint</span>


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key='fc-YOUR_API_KEY',
)

result = firecrawl.scrape(
    url='https://firecrawl.dev',
    formats=['branding']
)

print(result.branding)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const result = await firecrawl.scrape('https://firecrawl.dev', {
    formats: ['branding']
});

console.log(result.branding);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://firecrawl.dev",
    "formats": ["branding"]
  }'
```


### <a href="#response-2" class="anchor-link" aria-label="Navigate to header: Response"></a><span id="_R_359crmhld74t9_" class="min-w-0 break-words cursor-pointer">Response</span>


``` shiki
{
  "success": true,
  "data": {
    "branding": {
      "brandName": "Firecrawl",
      "colorScheme": "dark",
      "logo": "https://firecrawl.dev/logo.svg",
      "colors": {
        "primary": "#FF6B35",
        "secondary": "#004E89",
        "accent": "#F77F00",
        "background": "#1A1A1A",
        "textPrimary": "#FFFFFF",
        "textSecondary": "#B0B0B0",
        "link": "#FF6B35"
      },
      "fonts": [
        {
          "family": "Inter",
          "role": "body"
        },
        {
          "family": "Roboto Mono",
          "role": "code"
        }
      ],
      "typography": {
        "fontFamilies": {
          "primary": "Inter",
          "heading": "Inter",
          "code": "Roboto Mono"
        },
        "fontSizes": {
          "h1": "48px",
          "h2": "36px",
          "h3": "24px",
          "body": "16px"
        },
        "fontWeights": {
          "regular": 400,
          "medium": 500,
          "bold": 700
        }
      },
      "spacing": {
        "baseUnit": 8,
        "borderRadius": "8px"
      },
      "components": {
        "buttonPrimary": {
          "background": "#FF6B35",
          "textColor": "#FFFFFF",
          "borderRadius": "8px"
        },
        "buttonSecondary": {
          "background": "transparent",
          "textColor": "#FF6B35",
          "borderColor": "#FF6B35",
          "borderRadius": "8px"
        }
      },
      "images": {
        "logo": "https://firecrawl.dev/logo.svg",
        "favicon": "https://firecrawl.dev/favicon.ico",
        "ogImage": "https://firecrawl.dev/og-image.png",
        "logoHref": "/",
        "logoAlt": "Firecrawl logo"
      },
      "personality": {
        "tone": "modern",
        "energy": "medium",
        "targetAudience": "developers"
      }
    },
    "metadata": {
      "sourceURL": "https://firecrawl.dev",
      "statusCode": 200
    }
  }
}
```


### <a href="#branding-profile-structure" class="anchor-link" aria-label="Navigate to header: Branding Profile Structure"></a><span id="_R_3b9crmhld74t9_" class="cursor-pointer">Branding Profile Structure</span>


- `brandName`: The site or brand name
- `colorScheme`: The detected color scheme (`"light"` or `"dark"`)
- `logo`: URL of the primary logo. This can be a `data:` URI when the logo is an inline SVG.
- `colors`: Object containing brand colors:
  - `primary`, `secondary`, `accent`: Main brand colors
  - `background`, `textPrimary`, `textSecondary`: UI colors
  - `link`, `success`, `warning`, `error`: Semantic colors
- `fonts`: Array of font objects, each with a `family` and, when detected, a `role` (for example `body` or `heading`)
- `typography`: Detailed typography information:
  - `fontFamilies`: Primary, heading, and code font families
  - `fontSizes`: Size definitions for headings and body text
  - `fontWeights`: Weight definitions (light, regular, medium, bold)
  - `lineHeights`: Line height values for different text types
- `spacing`: Spacing and layout information:
  - `baseUnit`: Base spacing unit in pixels
  - `borderRadius`: Default border radius
  - `padding`, `margins`: Spacing values
- `components`: UI component styles:
  - `buttonPrimary`, `buttonSecondary`: Button styles
  - `input`: Input field styles
- `icons`: Icon style information
- `images`: Brand images (`logo`, `favicon`, `ogImage`), plus `logoHref` and `logoAlt` when the logo is a link or has alt text
- `animations`: Animation and transition settings
- `layout`: Layout configuration (grid, header/footer heights)
- `personality`: Brand personality traits (tone, energy, target audience)


### <a href="#combining-with-other-formats" class="anchor-link" aria-label="Navigate to header: Combining with other formats"></a><span id="_R_3j9crmhld74t9_" class="cursor-pointer">Combining with other formats</span>


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key='fc-YOUR_API_KEY',
)

result = firecrawl.scrape(
    url='https://firecrawl.dev',
    formats=['markdown', 'branding', 'screenshot']
)

print(result.markdown)
print(result.branding)
print(result.screenshot)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const result = await firecrawl.scrape('https://firecrawl.dev', {
    formats: ['markdown', 'branding', 'screenshot']
});

console.log(result.markdown);
console.log(result.branding);
console.log(result.screenshot);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://firecrawl.dev",
    "formats": ["markdown", "branding", "screenshot"]
  }'
```


## <a href="#extract-product-data" class="anchor-link" aria-label="Navigate to header: Extract product data"></a><span id="_R_3p9crmhld74t9_" class="cursor-pointer">Extract product data</span>


### <a href="#/scrape-with-product-endpoint" class="anchor-link" aria-label="Navigate to header: /scrape (with product) endpoint"></a><span id="_R_3v9crmhld74t9_" class="cursor-pointer">/scrape (with product) endpoint</span>


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key='fc-YOUR_API_KEY',
)

result = firecrawl.scrape(
    url='https://example.com/products/wireless-headphones',
    formats=['product']
)

print(result.product)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const result = await firecrawl.scrape('https://example.com/products/wireless-headphones', {
    formats: ['product']
});

console.log(result.product);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/products/wireless-headphones",
    "formats": ["product"]
  }'
```


### <a href="#response-3" class="anchor-link" aria-label="Navigate to header: Response"></a><span id="_R_439crmhld74t9_" class="min-w-0 break-words cursor-pointer">Response</span>


``` shiki
{
  "success": true,
  "data": {
    "product": {
      "title": "Wireless Noise-Cancelling Headphones",
      "brand": "Acme",
      "category": "Electronics > Audio > Headphones",
      "url": "https://example.com/products/wireless-headphones",
      "description": "Over-ear wireless headphones with active noise cancellation, 30-hour battery life, and plush memory-foam ear cushions for all-day comfort.",
      "variants": [
        {
          "id": "wireless-headphones-black",
          "sku": "ACME-WH-BLACK",
          "gtin": "012345678905",
          "mpn": "WH-1000",
          "condition": "new",
          "title": "Wireless Noise-Cancelling Headphones — Black",
          "values": {
            "color": "Black"
          },
          "price": {
            "amount": 199.99,
            "currency": "USD",
            "formatted": "$199.99"
          },
          "sale": {
            "originalPrice": {
              "amount": 249.99,
              "currency": "USD",
              "formatted": "$249.99"
            }
          },
          "availability": {
            "inStock": true,
            "text": "In Stock"
          },
          "images": [
            {
              "url": "https://example.com/images/headphones-black.jpg",
              "alt": "Wireless Noise-Cancelling Headphones — Black"
            }
          ]
        }
      ]
    }
  }
}
```


### <a href="#product-object-structure" class="anchor-link" aria-label="Navigate to header: Product object structure"></a><span id="_R_499crmhld74t9_" class="cursor-pointer">Product object structure</span>


- `title`: The product name
- `brand`: The product brand (optional)
- `category`: The product category (optional)
- `url`: The canonical URL of the product
- `description`: The product description (optional)
- `variants`: Array of product variants. Pricing, availability, and images live on each variant — a single-SKU product still returns exactly one variant carrying these. Each variant has:
  - `id`, `sku`, `title`: variant identifiers and label (all optional)
  - `gtin`: the variant’s Global Trade Item Number (GTIN-8, 12, 13 or 14), when the page publishes one (optional)
  - `mpn`: the manufacturer part number, when the page publishes one (optional)
  - `condition`: one of `"new"`, `"used"`, `"refurbished"` or `"damaged"`, when the page states it (optional)
  - `values`: a map of option name to value, e.g. `{ "color": "Charcoal" }` (optional)
  - `price`: the current price object (optional):
    - `amount`: The numeric price value
    - `currency`: The currency code, reported only when the page sources it (optional)
    - `formatted`: The price as displayed on the page (optional)
  - `sale`: present only when the variant is discounted (optional). Contains:
    - `originalPrice`: The original (pre-discount) price, same shape as `price`
  - `availability`: availability information, always present on a variant:
    - `inStock`: `true` when the page says the variant is in stock, `false` when it says it is out of stock, and `null` when the page doesn’t state stock
    - `text`: The raw availability text from the page (optional)
  - `images`: array of variant images, each with a `url` and optional `alt` text (optional)


- Python `firecrawl-py` 4.59.0
- JavaScript `@mendable/firecrawl-js` 4.57.0
- Java `firecrawl-java` 1.19.0
- Go 1.17.0
- Rust 2.22.0
- Ruby `firecrawl-sdk` 1.18.0
- PHP `firecrawl/firecrawl-sdk` 1.17.0
- .NET 1.16.0


### <a href="#how-product-extraction-works" class="anchor-link" aria-label="Navigate to header: How product extraction works"></a><span id="_R_4h9crmhld74t9_" class="cursor-pointer">How product extraction works</span>


### <a href="#combining-with-other-formats-2" class="anchor-link" aria-label="Navigate to header: Combining with other formats"></a><span id="_R_4p9crmhld74t9_" class="cursor-pointer">Combining with other formats</span>


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key='fc-YOUR_API_KEY',
)

result = firecrawl.scrape(
    url='https://example.com/products/wireless-headphones',
    formats=['markdown', 'product']
)

print(result.markdown)
print(result.product)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const result = await firecrawl.scrape('https://example.com/products/wireless-headphones', {
    formats: ['markdown', 'product']
});

console.log(result.markdown);
console.log(result.product);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/products/wireless-headphones",
    "formats": ["markdown", "product"]
  }'
```


## <a href="#audio-extraction" class="anchor-link" aria-label="Navigate to header: Audio extraction"></a><span id="_R_4v9crmhld74t9_" class="cursor-pointer">Audio extraction</span>


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

doc = firecrawl.scrape("https://www.youtube.com/watch?v=dQw4w9WgXcQ", formats=["audio"])
print(doc.audio)  # Signed GCS URL to the MP3 file
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const doc = await firecrawl.scrape('https://www.youtube.com/watch?v=dQw4w9WgXcQ', {
  formats: ['audio']
});

console.log(doc.audio); // Signed GCS URL to the MP3 file
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
    "formats": ["audio"]
  }'
```


## <a href="#video-extraction" class="anchor-link" aria-label="Navigate to header: Video extraction"></a><span id="_R_579crmhld74t9_" class="cursor-pointer">Video extraction</span>


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

doc = firecrawl.scrape("https://www.youtube.com/watch?v=dQw4w9WgXcQ", formats=["video"])
print(doc.video)  # Signed GCS URL to the video file
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const doc = await firecrawl.scrape('https://www.youtube.com/watch?v=dQw4w9WgXcQ', {
  formats: ['video']
});

console.log(doc.video); // Signed GCS URL to the video file
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
    "formats": ["video"]
  }'
```


### <a href="#capping-the-resolution" class="anchor-link" aria-label="Navigate to header: Capping the resolution"></a><span id="_R_5f9crmhld74t9_" class="cursor-pointer">Capping the resolution</span>


``` shiki
{
  "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
  "formats": [{ "type": "video", "maxResolution": "480p" }]
}
```


## <a href="#question-format" class="anchor-link" aria-label="Navigate to header: Question format"></a><span id="_R_5r9crmhld74t9_" class="cursor-pointer">Question format</span>


- `question` (required for `type: "question"`): the question to answer. Maximum 10,000 characters.


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

doc = firecrawl.scrape(
    "https://firecrawl.dev",
    formats=[{"type": "question", "question": "What is Firecrawl?"}],
)
print(doc.answer)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const doc = await firecrawl.scrape('https://firecrawl.dev', {
  formats: [{ type: 'question', question: 'What is Firecrawl?' }],
});

console.log(doc.answer);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://firecrawl.dev",
    "formats": [
      { "type": "question", "question": "What is Firecrawl?" }
    ]
  }'
```


## <a href="#highlights-format" class="anchor-link" aria-label="Navigate to header: Highlights format"></a><span id="_R_6d9crmhld74t9_" class="cursor-pointer">Highlights format</span>


- `query` (required for `type: "highlights"`): the source-text selection request. Maximum 10,000 characters.


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

doc = firecrawl.scrape(
    "https://firecrawl.dev",
    formats=[{"type": "highlights", "query": "What is Firecrawl?"}],
)
print(doc.highlights)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const doc = await firecrawl.scrape('https://firecrawl.dev', {
  formats: [{ type: 'highlights', query: 'What is Firecrawl?' }],
});

console.log(doc.highlights);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://firecrawl.dev",
    "formats": [
      { "type": "highlights", "query": "What is Firecrawl?" }
    ]
  }'
```


## <a href="#pii-redaction" class="anchor-link" aria-label="Navigate to header: PII redaction"></a><span id="_R_6t9crmhld74t9_" class="cursor-pointer">PII redaction</span>


## <a href="#interacting-with-the-page-with-actions" class="anchor-link" aria-label="Navigate to header: Interacting with the page with Actions"></a><span id="_R_739crmhld74t9_" class="cursor-pointer">Interacting with the page with Actions</span>


- **Natural language** for flexible, non-deterministic flows. e.g. *“search for ‘wireless headphones’, filter to 4+ stars under \$200, and return the results”*.
- **Playwright or agent-browser code** for deterministic steps. e.g. `await page.click('#export')`.


### <a href="#example" class="anchor-link" aria-label="Navigate to header: Example"></a><span id="_R_7d9crmhld74t9_" class="min-w-0 break-words cursor-pointer">Example</span>


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

doc = firecrawl.scrape(
    url="https://example.com/login",
    formats=["markdown"],
    actions=[
        {"type": "write", "text": "john@example.com"},
        {"type": "press", "key": "Tab"},
        {"type": "write", "text": "secret"},
        {"type": "click", "selector": 'button[type="submit"]'},
        {"type": "wait", "milliseconds": 1500},
        {"type": "screenshot", "full_page": True},
    ],
)

print(doc.markdown, doc.screenshot)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const doc = await firecrawl.scrape('https://example.com/login', {
  formats: ['markdown'],
  actions: [
    { type: 'write', text: 'john@example.com' },
    { type: 'press', key: 'Tab' },
    { type: 'write', text: 'secret' },
    { type: 'click', selector: 'button[type="submit"]' },
    { type: 'wait', milliseconds: 1500 },
    { type: 'screenshot', fullPage: true },
  ],
});

console.log(doc.markdown, doc.screenshot);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer YOUR_API_KEY" for higher rate limits:
curl -X POST https://api.firecrawl.dev/v2/scrape \
    -H 'Content-Type: application/json' \
    -d '{
      "url": "https://example.com/login",
      "formats": ["markdown"],
      "actions": [
        { "type": "write", "text": "john@example.com" },
        { "type": "press", "key": "Tab" },
        { "type": "write", "text": "secret" },
        { "type": "click", "selector": "button[type=\"submit\"]" },
        { "type": "wait", "milliseconds": 1500 },
        { "type": "screenshot", "fullPage": true },
      ],
  }'
```


### <a href="#output" class="anchor-link" aria-label="Navigate to header: Output"></a><span id="_R_7h9crmhld74t9_" class="min-w-0 break-words cursor-pointer">Output</span>


JSON


``` shiki
{
  "success": true,
  "data": {
    "markdown": "Our first Launch Week is over! [See the recap 🚀](blog/firecrawl-launch-week-1-recap)...",
    "actions": {
      "screenshots": [
        "https://alttmdsdujxrfnakrkyi.supabase.co/storage/v1/object/public/media/screenshot-75ef2d87-31e0-4349-a478-fb432a29e241.png"
      ],
      "scrapes": [
        {
          "url": "https://www.firecrawl.dev/",
          "html": "<html><body><h1>Firecrawl</h1></body></html>"
        }
      ]
    },
    "metadata": {
      "title": "Home - Firecrawl",
      "description": "Firecrawl crawls and converts any website into clean markdown.",
      "language": "en",
      "keywords": "Firecrawl,Markdown,Data,Mendable,Langchain",
      "robots": "follow, index",
      "ogTitle": "Firecrawl",
      "ogDescription": "The API to search, scrape, and interact with the web at scale.",
      "ogUrl": "https://www.firecrawl.dev/",
      "ogImage": "https://www.firecrawl.dev/og.png?123",
      "ogLocaleAlternate": [],
      "ogSiteName": "Firecrawl",
      "sourceURL": "http://google.com",
      "statusCode": 200
    }
  }
}
```


## <a href="#location-and-language" class="anchor-link" aria-label="Navigate to header: Location and Language"></a><span id="_R_7n9crmhld74t9_" class="cursor-pointer">Location and Language</span>


### <a href="#how-it-works" class="anchor-link" aria-label="Navigate to header: How it works"></a><span id="_R_7r9crmhld74t9_" class="cursor-pointer">How it works</span>


### <a href="#usage-2" class="anchor-link" aria-label="Navigate to header: Usage"></a><span id="_R_7v9crmhld74t9_" class="min-w-0 break-words cursor-pointer">Usage</span>


- `country`: ISO 3166-1 alpha-2 country code (e.g., ‘US’, ‘AU’, ‘DE’, ‘JP’). Defaults to ‘US’.
- `languages`: An array of preferred languages and locales for the request in order of priority. Defaults to the language of the specified location.


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

doc = firecrawl.scrape('https://example.com',
    formats=['markdown'],
    location={
        'country': 'US',
        'languages': ['en']
    }
)

print(doc)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const doc = await firecrawl.scrape('https://example.com', {
  formats: ['markdown'],
  location: { country: 'US', languages: ['en'] },
});

console.log(doc.metadata);
```


``` shiki
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "formats": ["markdown"],
    "location": { "country": "US", "languages": ["en"] }
  }'
```


## <a href="#caching-and-maxage" class="anchor-link" aria-label="Navigate to header: Caching and maxAge"></a><span id="_R_899crmhld74t9_" class="cursor-pointer">Caching and maxAge</span>


- **Default freshness window**: `maxAge = 172800000` ms (2 days). If a cached page is newer than this, it’s returned instantly; otherwise, the page is scraped and then cached.
- **Soft maximum**: `maxAge` is capped at `604800000` ms (7 days). Values above 7 days are silently coerced to 7 days rather than failing the request, except in <a href="/features/lockdown" class="link">lockdown mode</a>.
- **Performance**: This can speed up scrapes by up to 5x when data doesn’t need to be ultra-fresh.
- **Always fetch fresh**: Set `maxAge` to `0`. Note that this bypasses the cache entirely, so every request goes through the full scraping pipeline, meaning that the request will take longer to complete and is more likely to fail. Use a non-zero `maxAge` if freshness on every request is not critical.
- **Skip caching**: Set `storeInCache` to `false` to keep the result of this request out of the cache, so it is never served to later requests. The request and its result still appear in your <a href="https://www.firecrawl.dev/app/logs" class="link" target="_blank" rel="noreferrer">activity logs</a>. To keep page content from being stored at all, use <a href="#zero-data-retention-zdr" class="link">Zero Data Retention</a>.
- **Cache-only lookup**: Set `minAge` to perform a cache-only lookup without triggering a fresh scrape. The value is in milliseconds and specifies the minimum age the cached data must be. If no cached data is found, a `404` with error code `SCRAPE_NO_CACHED_DATA` is returned. Set `minAge` to `1` to accept any cached data regardless of age.
- **Change tracking**: Requests that include `changeTracking` bypass the cache, so `maxAge` is ignored.
- **Credits**: Cached results still cost 1 credit per page. Caching improves speed, not credit usage.


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl
firecrawl = Firecrawl(api_key='fc-YOUR_API_KEY')

doc = firecrawl.scrape(url='https://example.com', max_age=0, formats=['markdown'])
print(doc)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({ apiKey: "fc-YOUR-API-KEY" });

const doc = await firecrawl.scrape('https://example.com', { maxAge: 0, formats: ['markdown'] });
console.log(doc);
```


``` shiki
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "maxAge": 0,
    "formats": ["markdown"]
  }'
```


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl
firecrawl = Firecrawl(api_key='fc-YOUR_API_KEY')

doc = firecrawl.scrape(url='https://example.com', max_age=600000, formats=['markdown', 'html'])
print(doc)
```


``` shiki
const firecrawl = new Firecrawl({ apiKey: "fc-YOUR-API-KEY" });

const doc = await firecrawl.scrape('https://example.com', { maxAge: 600000, formats: ['markdown', 'html'] });
console.log(doc);
```


``` shiki
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "maxAge": 600000,
    "formats": ["markdown", "html"]
  }'
```


### <a href="#freshness-and-item-status" class="anchor-link" aria-label="Navigate to header: Freshness and item status"></a><span id="_R_8n9crmhld74t9_" class="cursor-pointer">Freshness and item status</span>


## <a href="#alexandria-data-tools" class="anchor-link" aria-label="Navigate to header: Alexandria data tools"></a><span id="_R_8t9crmhld74t9_" class="cursor-pointer">Alexandria data tools</span>


Python


Node


cURL


``` shiki
result = firecrawl.scrape(
    alexandria={
        "provider": "particle",
        "capability": "podcasts/episodes/search",
        "options": {"semantic_search": "AI agents", "limit": 2},
    },
)

print(result.alexandria[0].data)
```


``` shiki
const result = await firecrawl.scrape({
  alexandria: {
    provider: "particle",
    capability: "podcasts/episodes/search",
    options: { semantic_search: "AI agents", limit: 2 },
  },
});

console.log(result.alexandria[0].data);
```


``` shiki
curl -X POST https://api.firecrawl.dev/v2/scrape \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer fc-YOUR_API_KEY" \
  -d '{
    "alexandria": {
      "provider": "particle",
      "capability": "podcasts/episodes/search",
      "options": { "semantic_search": "AI agents", "limit": 2 }
    }
  }'
```


- The response has one item for each call in `data.alexandria`. Each item has `data` or an `error`. Examine each item, because one call can fail when the request succeeds.
- Send an array of up to 20 calls to run them in one request. You cannot use `alexandria` together with `url` or other scrape options.
- Each call costs the price listed on its tool. `data.creditsCost` shows the total.
- To retry, send the same `x-request-id` header with the same body. A completed request replays its result and does not run again. Without this header, a retry is a new charge. This replay applies to `alexandria` calls only. A URL scrape that a third-party data provider serves (for example, a LinkedIn URL) is charged on every request, so a retry pays the full cost of its provider steps again: for a LinkedIn profile when Apollo is first in your order and has the record. See <a href="/billing#provider-routed-urls" class="link">Provider-routed URLs</a> for each provider’s price.
- Some providers need an org admin to accept their terms first. Then the request fails with <a href="/api-reference/errors" class="link"><code>THIRD_PARTY_DATA_TERMS_REQUIRED</code></a>.


## <a href="#provider-routed-urls" class="anchor-link" aria-label="Navigate to header: Provider-routed URLs"></a><span id="_R_979crmhld74t9_" class="cursor-pointer">Provider-routed URLs</span>


- **LinkedIn profiles and company pages** (`linkedin.com/in/<handle>`, `linkedin.com/company/<slug>`, including country and mobile subdomains such as `uk.linkedin.com` and `m.linkedin.com`)
- **LinkedIn posts and Pulse articles** (`linkedin.com/posts/…`, `linkedin.com/feed/update/…`, `linkedin.com/pulse/…`)
- **Instagram profiles, posts, and reels** (`instagram.com/<handle>`, `/p/…`, `/reel/…`)
- **TikTok video pages** (`tiktok.com/@<handle>/video/<id>`)
- **X / Twitter posts and profiles** (`x.com`, `twitter.com`, and `mobile.twitter.com`)


- **Default routing and settings**: provider-routed URLs run automatically by default with no separate setup required. For LinkedIn profile and company pages, teams with no saved enrichment configuration use the default provider order automatically; an org admin can customize the provider order or turn enrichment off in the dashboard’s enrichment settings. Providers that require terms acceptance still return <a href="/api-reference/errors" class="link"><code>THIRD_PARTY_DATA_TERMS_REQUIRED</code></a> until accepted.
- **First match wins**: when multiple providers are configured in a waterfall, they are tried in order. The first one that returns a record answers the request, and the rest don’t run. A provider with no record passes to the next one. When none has a record, the request fails with `THIRD_PARTY_DATA_NOT_FOUND` (404) and costs nothing.
- **Supported paths**: for LinkedIn profiles and companies, only the root page (and `/company/<slug>/about`) is served; other sub-pages such as `/in/<handle>/details/experience` or `/company/<slug>/jobs` fail with `THIRD_PARTY_DATA_UNSUPPORTED_URL` (400). For TikTok, only `/@<handle>/video/<id>` pages route through providers.
- **Options that turn routing off**: these URLs can’t be served with `actions`, `profile`, `minAge`, `zeroDataRetention`, `lockdown`, `redactPII`, or any format other than `markdown`, `html`, `rawHtml`, `links`, `images`, `json`, `summary`, `question`, `highlights` and `query`. Such a request fails with `THIRD_PARTY_DATA_UNSUPPORTED_OPTION` (400), and `error` names the option. If your team’s policy enforces zero data retention, these URLs aren’t routed through providers. Page rendering options such as `headers`, `waitFor`, `mobile`, `location`, `proxy`, `includeTags` and `excludeTags` are ignored for these URLs.
- **Search `scrapeOptions`**: `/search` with `scrapeOptions` routes matching result URLs through providers even when `sources: ["web"]` is set. Pass domains in `excludeDomains` if you want `/search` to omit provider-routed sites.
- **Billing**: the request costs the sum of the credits its provider steps charged (`metadata.provider.creditsCost`, broken down in `steps`), in place of the 1-credit scrape base. Providers that return no record normally charge nothing, and format surcharges such as `json` still apply. Every request is charged, because `x-request-id` doesn’t replay URL scrapes. See <a href="/billing#provider-routed-urls" class="link">Billing</a> for current prices.


## <a href="#batch-scraping-multiple-urls" class="anchor-link" aria-label="Navigate to header: Batch scraping multiple URLs"></a><span id="_R_9j9crmhld74t9_" class="cursor-pointer">Batch scraping multiple URLs</span>


### <a href="#how-it-works-2" class="anchor-link" aria-label="Navigate to header: How it works"></a><span id="_R_9n9crmhld74t9_" class="cursor-pointer">How it works</span>


### <a href="#usage-3" class="anchor-link" aria-label="Navigate to header: Usage"></a><span id="_R_9t9crmhld74t9_" class="min-w-0 break-words cursor-pointer">Usage</span>


Python


Node


cURL


``` shiki
from firecrawl import Firecrawl

firecrawl = Firecrawl(api_key="fc-YOUR-API-KEY")

job = firecrawl.batch_scrape([
    "https://firecrawl.dev",
    "https://docs.firecrawl.dev",
], formats=["markdown"], poll_interval=2, wait_timeout=120)

print(job)
```


``` shiki
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({ apiKey: "fc-YOUR-API-KEY" });

const job = await firecrawl.batchScrape([
  'https://firecrawl.dev',
  'https://docs.firecrawl.dev',
], { options: { formats: ['markdown'] }, pollInterval: 2, timeout: 120 });

console.log(job);
```


``` shiki
curl -s -X POST "https://api.firecrawl.dev/v2/batch/scrape" \
  -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://firecrawl.dev", "https://docs.firecrawl.dev"],
    "formats": ["markdown"]
  }'
```


### <a href="#response-4" class="anchor-link" aria-label="Navigate to header: Response"></a><span id="_R_a19crmhld74t9_" class="min-w-0 break-words cursor-pointer">Response</span>


#### <a href="#synchronous" class="anchor-link" aria-label="Navigate to header: Synchronous"></a><span id="_R_a59crmhld74t9_" class="min-w-0 break-words cursor-pointer">Synchronous</span>


``` shiki
{
  "status": "completed",
  "total": 36,
  "completed": 36,
  "creditsUsed": 36,
  "expiresAt": "2024-00-00T00:00:00.000Z",
  "next": "https://api.firecrawl.dev/v2/batch/scrape/123-456-789?skip=26",
  "data": [
    {
      "markdown": "[Firecrawl Docs home page![light logo](https://mintlify.s3-us-west-1.amazonaws.com/firecrawl/logo/light.svg)!...",
      "html": "<!DOCTYPE html><html lang=\"en\" class=\"js-focus-visible lg:[--scroll-mt:9.5rem]\" data-js-focus-visible=\"\">...",
      "metadata": {
        "title": "Build a 'Chat with website' using Groq Llama 3 | Firecrawl",
        "language": "en",
        "sourceURL": "https://docs.firecrawl.dev/learn/rag-llama3",
        "description": "Learn how to use Firecrawl, Groq Llama 3, and Langchain to build a 'Chat with your website' bot.",
        "ogLocaleAlternate": [],
        "statusCode": 200
      }
    },
    ...
  ]
}
```


#### <a href="#asynchronous" class="anchor-link" aria-label="Navigate to header: Asynchronous"></a><span id="_R_a99crmhld74t9_" class="min-w-0 break-words cursor-pointer">Asynchronous</span>


``` shiki
{
  "success": true,
  "id": "123-456-789",
  "url": "https://api.firecrawl.dev/v2/batch/scrape/123-456-789"
}
```


## <a href="#enhanced-mode" class="anchor-link" aria-label="Navigate to header: Enhanced Mode"></a><span id="_R_af9crmhld74t9_" class="cursor-pointer">Enhanced Mode</span>


## <a href="#zero-data-retention-zdr" class="anchor-link" aria-label="Navigate to header: Zero Data Retention (ZDR)"></a><span id="_R_al9crmhld74t9_" class="cursor-pointer">Zero Data Retention (ZDR)</span>


``` shiki
curl -X POST https://api.firecrawl.dev/v2/scrape \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer fc-YOUR_API_KEY" \
  -d '{
    "url": "https://example.com",
    "formats": ["markdown"],
    "zeroDataRetention": true
  }'
```


> <span data-as="p">Are you an AI agent that needs a Firecrawl API key? See <a href="https://www.firecrawl.dev/agent-onboarding/SKILL.md" class="link" target="_blank" rel="noreferrer">firecrawl.dev/agent-onboarding/SKILL.md</a> for automated onboarding instructions.</span>


<a href="https://github.com/firecrawl/firecrawl-docs/edit/main/features/scrape.mdx" class="h-fit whitespace-nowrap px-3.5 py-2 flex flex-row gap-3 items-center border-standard rounded-xl text-gray-600 dark:text-gray-400 hover:text-gray-700 dark:hover:text-gray-300 bg-white/50 dark:bg-codeblock/50 hover:border-gray-500 hover:dark:border-gray-500" target="_blank" rel="noopener noreferrer"><span class="small">Suggest edits</span></a><a href="https://github.com/firecrawl/firecrawl-docs/issues/new?title=Issue%20on%20docs&amp;body=Path:%20/features/scrape" class="h-fit whitespace-nowrap px-3.5 py-2 flex flex-row gap-3 items-center border-standard rounded-xl text-gray-600 dark:text-gray-400 hover:text-gray-700 dark:hover:text-gray-300 bg-white/50 dark:bg-codeblock/50 hover:border-gray-500 hover:dark:border-gray-500" target="_blank" rel="noopener noreferrer"><span class="small">Raise issue</span></a>


