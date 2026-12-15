> Source: https://honcho.dev/docs/v3/api-reference/endpoint/ingest/derive.md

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

# Derive

> Derive records that were ingested with `derive: "later"`.

Each call releases up to 1,000 deferred records, a session at a time, and
queues their derivation. Call again until `remaining` is 0. The body, when
given, narrows what is released and counted: one source's sessions, whole,
and records stored before a time. Any derive ends the workspace's dry run,
for every source. Configuration and observers are resolved when a record is
queued, not when it was ingested. Only workspace and admin keys may call it.

Experimental: ingest may change or stop working without notice.

> [!WARNING]
>
> Ingest is experimental and available only on self-hosted Honcho for now: this endpoint may change or stop working without notice. See [Ingesting Source Records](https://honcho.dev/docs/v3/contributing/experimental/ingest.md).


## OpenAPI

````yaml post /v3/workspaces/{workspace_id}/ingest/derive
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
  /v3/workspaces/{workspace_id}/ingest/derive:
    post:
      tags:
        - ingest
      summary: Derive
      description: >-
        Derive records that were ingested with `derive: "later"`.


        Each call releases up to 1,000 deferred records, a session at a time,
        and

        queues their derivation. Call again until `remaining` is 0. The body,
        when

        given, narrows what is released and counted: one source's sessions,
        whole,

        and records stored before a time. Any derive ends the workspace's dry
        run,

        for every source. Configuration and observers are resolved when a record
        is

        queued, not when it was ingested. Only workspace and admin keys may call
        it.


        Experimental: ingest may change or stop working without notice.
      operationId: derive_v3_workspaces__workspace_id__ingest_derive_post
      parameters:
        - name: workspace_id
          in: path
          required: true
          schema:
            type: string
            description: ID of the workspace
            title: Workspace Id
          description: ID of the workspace
      requestBody:
        content:
          application/json:
            schema:
              anyOf:
                - $ref: '#/components/schemas/IngestDeriveRequest'
                - type: 'null'
              title: Body
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/IngestDeriveResponse'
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
        '422':
          description: Validation Error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HTTPValidationError'
        '503':
          description: >-
            Contention outlasted the retries; nothing was released. Calling
            again is safe.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
      security:
        - HTTPBearer: []
components:
  schemas:
    IngestDeriveRequest:
      properties:
        source:
          anyOf:
            - type: string
            - type: 'null'
          title: Source
          description: >-
            Release the deferred records of every session holding a record of
            this source, whole: its other sources' records in those sessions too
        source_instance:
          anyOf:
            - type: string
            - type: 'null'
          title: Source Instance
          description: 'With `source`: only this instance of it'
        created_before:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Created Before
          description: >-
            Only records stored before this time, such as an estimate's `as_of`,
            so a confirmed estimate covers what is released
      type: object
      title: IngestDeriveRequest
      description: Which deferred records a derive call releases; all of them when empty.
    IngestDeriveResponse:
      properties:
        pending:
          type: integer
          title: Pending
          description: >-
            Deferred records this call released for derivation. They are queued
            before the response, or shortly after by a background sweep when
            their session was busy.
        remaining:
          type: integer
          title: Remaining
          description: Records in the workspace still deferred after this call
      type: object
      required:
        - pending
        - remaining
      title: IngestDeriveResponse
      description: What one derive call released. Call again until `remaining` is 0.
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
