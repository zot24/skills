> Source: https://honcho.dev/docs/v3/api-reference/endpoint/experimental/list-experimental-features.md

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

# List Experimental Features

> List every experimental feature and whether this server has it on.

A feature that is off answers its routes with 405. Its switch is
`EXPERIMENTAL_<NAME>_ENABLED`, or `<NAME>_ENABLED` under `[experimental]`
in `config.toml`.

Each feature's switch is `EXPERIMENTAL_<NAME>_ENABLED` on the server. See [Experimental Features](https://honcho.dev/docs/v3/contributing/experimental/overview.md).


## OpenAPI

````yaml get /v3/experimental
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
  /v3/experimental:
    get:
      tags:
        - experimental
      summary: List Experimental Features
      description: >-
        List every experimental feature and whether this server has it on.


        A feature that is off answers its routes with 405. Its switch is

        `EXPERIMENTAL_<NAME>_ENABLED`, or `<NAME>_ENABLED` under
        `[experimental]`

        in `config.toml`.
      operationId: list_experimental_features_v3_experimental_get
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                items:
                  $ref: '#/components/schemas/ExperimentalFeature'
                type: array
                title: Response List Experimental Features V3 Experimental Get
      security:
        - HTTPBearer: []
components:
  schemas:
    ExperimentalFeature:
      properties:
        name:
          type: string
          title: Name
          description: The feature's name, such as `auto_workspaces`
        description:
          type: string
          title: Description
          description: What the feature is
        enabled:
          type: boolean
          title: Enabled
          description: >-
            Whether this server has it on. Its switch is
            `EXPERIMENTAL_<NAME>_ENABLED`, with the name in capitals.
      type: object
      required:
        - name
        - description
        - enabled
      title: ExperimentalFeature
      description: An experimental feature this server knows about, and whether it is on.
  securitySchemes:
    HTTPBearer:
      type: http
      scheme: bearer

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
