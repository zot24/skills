> Source: https://docs.firecrawl.dev/api-reference/endpoint/webhook-agent-action.md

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

# Agent Action


## OpenAPI

````yaml api-reference/webhooks-openapi.json webhook agentAction
openapi: 3.1.0
info:
  title: Firecrawl Webhooks
  version: v2
servers: []
security: []
paths: {}
webhooks:
  agentAction:
    post:
      tags:
        - Agent
      summary: Agent Action
      operationId: agentAction
      parameters:
        - $ref: '#/components/parameters/FirecrawlSignature'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - success
                - type
                - id
                - webhookId
                - data
              properties:
                success:
                  type: boolean
                  const: true
                type:
                  type: string
                  const: agent.action
                id:
                  type: string
                  format: uuid
                  description: The agent job ID.
                webhookId:
                  type: string
                  format: uuid
                  description: Unique identifier for this webhook delivery.
                data:
                  type: array
                  description: Array with a single object describing the action taken.
                  items:
                    type: object
                    properties:
                      creditsUsed:
                        type: number
                        description: >-
                          Estimated credits consumed so far. The final count is
                          only available in the terminal event (`completed`,
                          `failed`, or `cancelled`).
                      action:
                        type: string
                        description: >-
                          The tool that was executed, e.g. `scrape`, `search`,
                          `extract`.
                      input:
                        type: object
                        description: The input parameters passed to the tool.
                        additionalProperties: true
                metadata:
                  $ref: '#/components/schemas/WebhookMetadata'
            example:
              success: true
              type: agent.action
              id: 550e8400-e29b-41d4-a716-446655440000
              webhookId: d4e5f6a7-0002-0000-0000-000000000000
              data:
                - creditsUsed: 5
                  action: scrape
                  input:
                    url: https://example.com
              metadata: {}
      responses:
        '200':
          description: Return any `2xx` status code to acknowledge receipt.
components:
  parameters:
    FirecrawlSignature:
      name: X-Firecrawl-Signature
      in: header
      required: false
      description: >-
        HMAC-SHA256 signature of the raw request body, formatted as
        `sha256=<hex>`. Present when an HMAC secret is configured in your
        [account settings](https://www.firecrawl.dev/app/settings?tab=advanced).
        See [Webhook Security](/webhooks/security) for verification details.
      schema:
        type: string
        example: sha256=abc123def456789...
  schemas:
    WebhookMetadata:
      type: object
      description: >-
        The custom metadata object you provided in the webhook configuration.
        Echoed back in every delivery.
      additionalProperties:
        type: string

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
