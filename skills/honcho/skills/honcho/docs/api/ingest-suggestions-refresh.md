> Source: https://honcho.dev/docs/v3/api-reference/endpoint/ingest/suggestions-refresh.md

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

# Refresh Suggestions

> Queue a refresh of the suggested links between the workspace's accounts.

The refresh runs in the background and reads the imports as they are when
it runs: `GET /ingest/status` says `refreshing` until it's done. It adds new
suggestions and updates open ones; it never reopens one a person accepted or
dismissed. A refresh also runs on its own a few minutes after ingest last
changed the workspace's records (`ORGANIZER_AUTO_REFRESH`); ask for one to
see the result sooner, and before a reset: the evidence comes from the
imported records. Only workspace and admin keys may call it.

Experimental: ingest may change or stop working without notice.

> [!WARNING]
>
> Ingest is experimental and available only on self-hosted Honcho for now: this endpoint may change or stop working without notice. See [One Workspace from Several Sources](https://honcho.dev/docs/v3/contributing/experimental/ingest-sources.md).


## OpenAPI

````yaml post /v3/workspaces/{workspace_id}/ingest/suggestions/refresh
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
  /v3/workspaces/{workspace_id}/ingest/suggestions/refresh:
    post:
      tags:
        - ingest
      summary: Refresh Suggestions
      description: >-
        Queue a refresh of the suggested links between the workspace's accounts.


        The refresh runs in the background and reads the imports as they are
        when

        it runs: `GET /ingest/status` says `refreshing` until it's done. It adds
        new

        suggestions and updates open ones; it never reopens one a person
        accepted or

        dismissed. A refresh also runs on its own a few minutes after ingest
        last

        changed the workspace's records (`ORGANIZER_AUTO_REFRESH`); ask for one
        to

        see the result sooner, and before a reset: the evidence comes from the

        imported records. Only workspace and admin keys may call it.


        Experimental: ingest may change or stop working without notice.
      operationId: >-
        refresh_suggestions_v3_workspaces__workspace_id__ingest_suggestions_refresh_post
      parameters:
        - name: workspace_id
          in: path
          required: true
          schema:
            type: string
            description: ID of the workspace
            title: Workspace Id
          description: ID of the workspace
      responses:
        '202':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/IngestSuggestionsRefresh'
        '404':
          description: Workspace not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '405':
          description: Auto workspaces are off on this server
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '409':
          description: Not an auto workspace
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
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
    IngestSuggestionsRefresh:
      properties:
        queued:
          type: boolean
          title: Queued
      type: object
      required:
        - queued
      title: IngestSuggestionsRefresh
      description: Whether a refresh was queued; one already waiting covers this request.
    ErrorResponse:
      properties:
        detail:
          type: string
          title: Detail
          description: What went wrong
      type: object
      required:
        - detail
      title: ErrorResponse
      description: >-
        The body returned for every raised HonchoException.


        `HTTPValidationError` is FastAPI's own 422 shape, whose `detail` is an
        array

        of per-field errors. Honcho's handler returns a single message string

        instead (see `honcho_exception_handler` in `src/main.py`), so error
        codes

        raised from application code document this schema rather than that one.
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
