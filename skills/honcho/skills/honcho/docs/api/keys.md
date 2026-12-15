> Source: https://honcho.dev/docs/v3/api-reference/endpoint/keys/create-key.md

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://honcho.dev/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://honcho.dev/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Key

> Create a new Key

> [!NOTE]
>
> Requires an admin key. On Honcho Cloud (`api.honcho.dev`) the returned key is a
> real cloud key on the calling key's instance, attributed to its owner and
> revocable from the [API Keys page](https://app.honcho.dev/api-keys). On a
> self-hosted instance it returns an error when `AUTH_USE_AUTH` is disabled.
>
> Provide at least one of `workspace_id`, `peer_id`, or `session_id` — a request
> carrying none of them is rejected. A key scoped to a peer or a session must also
> carry its `workspace_id`. On Honcho Cloud, pass either `admin=true` or a
> `workspace_id`.

For a directly accessed Honcho instance with authentication enabled, pass
`workspace_id` and `scope_id` to mint a JWT bound to a single named scope. It
supports scoped recall and message ingestion; do not combine `scope_id` with
`peer_id` or `session_id`. The scope must exist before the key is used. Existing
keys and minting inputs keep their behavior.

This new core JWT option does not add named-scope grants to Honcho Cloud's
managed key service. See [named-scope keys](https://honcho.dev/docs/v3/documentation/features/advanced/scopes.md#named-scope-api-keys)
for allowed operations, SDK usage, and rollout requirements.


## OpenAPI

````yaml post /v3/keys
openapi: 3.1.0
info:
  title: Honcho API
  summary: The Identity Layer for the Agentic World
  description: >-
    Honcho is a platform for giving agents user-centric memory and social
    cognition.
  contact:
    name: Plastic Labs
    url: https://honcho.dev/
    email: hello@plasticlabs.ai
  license:
    name: GNU Affero General Public License v3.0
    url: https://github.com/plastic-labs/honcho/blob/main/LICENSE
  version: 3.8.0
servers:
  - url: https://api.honcho.dev
    description: Production SaaS Platform
security: []
paths:
  /v3/keys:
    post:
      tags:
        - keys
      summary: Create Key
      description: Create a new Key
      operationId: create_key_v3_keys_post
      parameters:
        - name: workspace_id
          in: query
          required: false
          schema:
            anyOf:
              - type: string
              - type: 'null'
            description: ID of the workspace to scope the key to
            title: Workspace Id
          description: ID of the workspace to scope the key to
        - name: peer_id
          in: query
          required: false
          schema:
            anyOf:
              - type: string
              - type: 'null'
            description: ID of the peer to scope the key to
            title: Peer Id
          description: ID of the peer to scope the key to
        - name: session_id
          in: query
          required: false
          schema:
            anyOf:
              - type: string
              - type: 'null'
            description: ID of the session to scope the key to
            title: Session Id
          description: ID of the session to scope the key to
        - name: expires_at
          in: query
          required: false
          schema:
            anyOf:
              - type: string
                format: date-time
              - type: 'null'
            title: Expires At
        - name: scope_id
          in: query
          required: false
          schema:
            anyOf:
              - type: string
              - type: 'null'
            description: Named scope for recall and ingestion; requires workspace_id
            title: Scope Id
          description: Named scope for recall and ingestion; requires workspace_id
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema: {}
        '422':
          description: Validation Error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HTTPValidationError'
      security:
        - HTTPBearer: []
components:
  schemas:
    HTTPValidationError:
      properties:
        detail:
          items:
            $ref: '#/components/schemas/ValidationError'
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
    ValidationError:
      properties:
        loc:
          items:
            anyOf:
              - type: string
              - type: integer
          type: array
          title: Location
        msg:
          type: string
          title: Message
        type:
          type: string
          title: Error Type
        input:
          title: Input
        ctx:
          type: object
          title: Context
      type: object
      required:
        - loc
        - msg
        - type
      title: ValidationError
  securitySchemes:
    HTTPBearer:
      type: http
      scheme: bearer

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
