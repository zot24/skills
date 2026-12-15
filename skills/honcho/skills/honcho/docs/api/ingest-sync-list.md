> Source: https://honcho.dev/docs/v3/api-reference/endpoint/ingest/sync-list.md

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

# List Sync

> The sources connectors follow in this workspace, with each one's last sync.

Only workspace and admin keys may call it.

Experimental: ingest may change or stop working without notice.

> [!WARNING]
>
> Ingest is experimental: this endpoint may change or stop working without notice. See [Following a source live](https://honcho.dev/docs/v3/contributing/experimental/ingest.md#following-a-source-live).


## OpenAPI

````yaml get /v3/workspaces/{workspace_id}/ingest/sync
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
  /v3/workspaces/{workspace_id}/ingest/sync:
    get:
      tags:
        - ingest
      summary: List Sync
      description: >-
        The sources connectors follow in this workspace, with each one's last
        sync.


        Only workspace and admin keys may call it.


        Experimental: ingest may change or stop working without notice.
      operationId: list_sync_v3_workspaces__workspace_id__ingest_sync_get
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
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/IngestSyncSource'
                title: >-
                  Response List Sync V3 Workspaces  Workspace Id  Ingest Sync
                  Get
        '404':
          description: Workspace not found, or no state saved for the source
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
          description: >-
            Not an auto workspace, or the state changed since the revision the
            connector read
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
    IngestSyncSource:
      properties:
        source:
          type: string
          title: Source
        source_instance:
          type: string
          title: Source Instance
        last_synced_at:
          type: string
          format: date-time
          title: Last Synced At
          description: When the connector last saved its position
        last_record_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Last Record At
          description: The source time of the newest record the connector has sent
        error:
          anyOf:
            - type: string
            - type: 'null'
          title: Error
          description: The connector's last error; null once it's fine
      type: object
      required:
        - source
        - source_instance
        - last_synced_at
      title: IngestSyncSource
      description: How a connector following one source is doing.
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
