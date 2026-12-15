> Source: https://honcho.dev/docs/v3/api-reference/endpoint/ingest/sync-save.md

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

# Save Sync

> Save where the connector following a source has got to.

Pass the `revision` you read to save only if nothing else has saved since:
a second runner on the same source, or a reset that forgot the state, makes
it a 409. The response has the new revision. Only workspace and admin keys
may call it.

Experimental: ingest may change or stop working without notice.

> [!WARNING]
>
> Ingest is experimental: this endpoint may change or stop working without notice. See [Following a source live](https://honcho.dev/docs/v3/contributing/experimental/ingest.md#following-a-source-live).


## OpenAPI

````yaml put /v3/workspaces/{workspace_id}/ingest/sync/{source}/{source_instance}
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
  /v3/workspaces/{workspace_id}/ingest/sync/{source}/{source_instance}:
    put:
      tags:
        - ingest
      summary: Save Sync
      description: >-
        Save where the connector following a source has got to.


        Pass the `revision` you read to save only if nothing else has saved
        since:

        a second runner on the same source, or a reset that forgot the state,
        makes

        it a 409. The response has the new revision. Only workspace and admin
        keys

        may call it.


        Experimental: ingest may change or stop working without notice.
      operationId: >-
        save_sync_v3_workspaces__workspace_id__ingest_sync__source___source_instance__put
      parameters:
        - name: workspace_id
          in: path
          required: true
          schema:
            type: string
            description: ID of the workspace
            title: Workspace Id
          description: ID of the workspace
        - name: source
          in: path
          required: true
          schema:
            type: string
            maxLength: 64
            pattern: ^[a-zA-Z0-9_-]+$
            description: The source, e.g. `discord`
            title: Source
          description: The source, e.g. `discord`
        - name: source_instance
          in: path
          required: true
          schema:
            type: string
            maxLength: 128
            pattern: ^[a-zA-Z0-9_-]+$
            title: Source Instance
            description: The server, team or account inside the source
          description: The server, team or account inside the source
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/IngestSyncStateSave'
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/IngestSyncState'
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
    IngestSyncStateSave:
      properties:
        position:
          additionalProperties: true
          type: object
          title: Position
          description: The connector's own cursor; Honcho stores it as is
        revision:
          anyOf:
            - type: string
              maxLength: 64
            - type: 'null'
          title: Revision
          description: >-
            The revision the connector read. When given, the save is refused
            (409) if the state has changed or been forgotten since
        last_record_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Last Record At
          description: The source time of the newest record sent; kept when omitted
        error:
          anyOf:
            - type: string
              maxLength: 2000
            - type: 'null'
          title: Error
          description: The connector's last error
      type: object
      required:
        - position
      title: IngestSyncStateSave
      description: A connector's position and health, to save.
    IngestSyncState:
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
        position:
          additionalProperties: true
          type: object
          title: Position
          description: The connector's own cursor, as it saved it
        revision:
          type: string
          title: Revision
          description: >-
            Changes on every save: pass it back to save only if nothing else has
            saved since
      type: object
      required:
        - source
        - source_instance
        - last_synced_at
        - position
        - revision
      title: IngestSyncState
      description: >-
        Where a connector following one source has got to: its position and
        health.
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
