> Source: https://honcho.dev/docs/v3/api-reference/endpoint/ingest/status.md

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

# Status

> What the workspace's imports produced, for review before deriving.

Records by derivation state, the tokens still deferred, and how many people
and sessions the records map to, with how many of each are not modeled.
Only workspace and admin keys may call it.

Experimental: ingest may change or stop working without notice.

> [!WARNING]
>
> Ingest is experimental and available only on self-hosted Honcho for now: this endpoint may change or stop working without notice. See [Ingesting Source Records](https://honcho.dev/docs/v3/contributing/experimental/ingest.md).


## OpenAPI

````yaml get /v3/workspaces/{workspace_id}/ingest/status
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
  /v3/workspaces/{workspace_id}/ingest/status:
    get:
      tags:
        - ingest
      summary: Status
      description: >-
        What the workspace's imports produced, for review before deriving.


        Records by derivation state, the tokens still deferred, and how many
        people

        and sessions the records map to, with how many of each are not modeled.

        Only workspace and admin keys may call it.


        Experimental: ingest may change or stop working without notice.
      operationId: status_v3_workspaces__workspace_id__ingest_status_get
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
                $ref: '#/components/schemas/IngestStatus'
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
    IngestStatus:
      properties:
        records:
          $ref: '#/components/schemas/IngestRecordCounts'
        deferred_tokens:
          type: integer
          title: Deferred Tokens
          description: >-
            Tokens in the messages of deferred records, modeled or not. `GET
            /ingest/estimate` counts only what will be derived
        held_tokens:
          type: integer
          title: Held Tokens
          description: Tokens in the messages of held records
          default: 0
        people:
          type: integer
          title: People
          description: Peers created for imported accounts
        people_held:
          type: integer
          title: People Held
          description: >-
            Of those, people with accounts held for review: link, release or
            discard them (POST /ingest/link, /ingest/release, /ingest/discard)
          default: 0
        people_not_modeled:
          type: integer
          title: People Not Modeled
          description: 'Of those, peers with `observe_me` off: nothing is derived about them'
        sessions:
          type: integer
          title: Sessions
          description: Sessions created for imported containers
        sessions_not_modeled:
          type: integer
          title: Sessions Not Modeled
          description: >-
            Of those, sessions whose reasoning is off (their own setting, else
            the workspace's)
        sessions_being_deleted:
          type: integer
          title: Sessions Being Deleted
          description: >-
            Sessions a reset marked for deletion that still hold imported
            records; 0 once the deletion has finished
          default: 0
        suggestions:
          $ref: '#/components/schemas/IngestSuggestionCounts'
          description: Open suggested links between accounts, by stage and confidence
        sources:
          items:
            $ref: '#/components/schemas/IngestSyncSource'
          type: array
          title: Sources
          description: The sources connectors follow, with each one's last sync
      type: object
      required:
        - records
        - deferred_tokens
        - people
        - people_not_modeled
        - sessions
        - sessions_not_modeled
      title: IngestStatus
      description: What the workspace's imports produced, for review before deriving.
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
    IngestRecordCounts:
      properties:
        deferred:
          type: integer
          title: Deferred
          description: Stored, waiting for POST /ingest/derive to release them
        pending:
          type: integer
          title: Pending
          description: Released, about to be queued
        queued:
          type: integer
          title: Queued
          description: Queued for derivation, or derived
        deleted:
          type: integer
          title: Deleted
          description: 'Tombstones: records the source deleted, kept so they don''t come back'
          default: 0
        held:
          type: integer
          title: Held
          description: >-
            From accounts first seen after the dry run, waiting for review:
            written once the person is linked or released
          default: 0
        discarded:
          type: integer
          title: Discarded
          description: 'From accounts a person discarded: never written'
          default: 0
      type: object
      required:
        - deferred
        - pending
        - queued
      title: IngestRecordCounts
      description: The workspace's ingested records by derivation state.
    IngestSuggestionCounts:
      properties:
        rules:
          $ref: '#/components/schemas/IngestSuggestionStageCounts'
          description: Accounts that look like one person, by the identity rules
        model:
          $ref: '#/components/schemas/IngestSuggestionStageCounts'
          description: >-
            Accounts that look like one person, by a model: the roster stage, or
            at the `high` level the per-pair judge
        bots:
          $ref: '#/components/schemas/IngestSuggestionStageCounts'
          description: Accounts that look like bots their source didn't flag
        noisy_sessions:
          $ref: '#/components/schemas/IngestSuggestionStageCounts'
          description: Sessions whose records come mostly from bots
        refreshing:
          type: boolean
          title: Refreshing
          default: false
      type: object
      title: IngestSuggestionCounts
      description: >-
        The workspace's open suggestions by kind and stage, and whether a
        refresh is under way.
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
    IngestSuggestionStageCounts:
      properties:
        high:
          type: integer
          title: High
          default: 0
        low:
          type: integer
          title: Low
          default: 0
      type: object
      title: IngestSuggestionStageCounts
      description: Open suggestions one stage made, by confidence.
  securitySchemes:
    HTTPBearer:
      type: http
      scheme: bearer

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
