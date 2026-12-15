> Source: https://docs.firecrawl.dev/api-reference/endpoint/webhook-agent-failed.md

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

# Agent Failed


## OpenAPI

````yaml api-reference/webhooks-openapi.json webhook agentFailed
openapi: 3.1.0
info:
  title: Firecrawl Webhooks
  version: v2
servers: []
security: []
paths: {}
webhooks:
  agentFailed:
    post:
      tags:
        - Agent
      summary: Agent Failed
      operationId: agentFailed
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
                - error
              properties:
                success:
                  type: boolean
                  description: Always `false` for this event.
                  const: false
                type:
                  type: string
                  const: agent.failed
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
                  items:
                    type: object
                    properties:
                      creditsUsed:
                        type: number
                        description: Total credits consumed before the failure.
                      stopReason:
                        type: string
                        enum:
                          - credit_limit_reached
                        description: >-
                          Why the run stopped early. `credit_limit_reached`
                          means the run hit its `maxCredits` limit.
                      partial:
                        description: >-
                          Best-effort JSON recovered from the incomplete run,
                          when available. It may be missing rows or fields, so
                          do not treat it as a completed result.
                      partialSchemaValid:
                        type: boolean
                        description: >-
                          Whether `partial` validates against the request's JSON
                          schema. Only present when `partial` is present and the
                          request included a `schema`.
                      message:
                        type: string
                        description: A short note on what is incomplete, when available.
                error:
                  type: string
                  description: Human-readable error message describing the failure.
                metadata:
                  $ref: '#/components/schemas/WebhookMetadata'
            example:
              success: false
              type: agent.failed
              id: 550e8400-e29b-41d4-a716-446655440000
              webhookId: d4e5f6a7-0004-0000-0000-000000000000
              data:
                - creditsUsed: 8
              error: Max credits exceeded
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
