> Source: https://honcho.dev/docs/v3/api-reference/endpoint/ingest/decisions.md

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

# List Decisions

> Who decided who is who, and why: the workspace's decision log, newest first.

Every suggestion the organizer applied, and every one a person accepted,
dismissed or undid, with the suggestion's evidence as it was then; every
suggestion a refresh promoted to `high` or dropped (to `low`, withdrawn, or
an applied link taken back because its accounts talk to each other); and
every link and unlink a person made directly. Like the suggestions, it can
reveal that two accounts are one person, so only workspace and admin keys
may call it.

Experimental: ingest may change or stop working without notice.

> [!WARNING]
>
> Ingest is experimental and available only on self-hosted Honcho for now: this endpoint may change or stop working without notice. See [Ingesting Source Records](https://honcho.dev/docs/v3/contributing/experimental/ingest.md).


## OpenAPI

````yaml get /v3/workspaces/{workspace_id}/ingest/decisions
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
  /v3/workspaces/{workspace_id}/ingest/decisions:
    get:
      tags:
        - ingest
      summary: List Decisions
      description: >-
        Who decided who is who, and why: the workspace's decision log, newest
        first.


        Every suggestion the organizer applied, and every one a person accepted,

        dismissed or undid, with the suggestion's evidence as it was then; every

        suggestion a refresh promoted to `high` or dropped (to `low`, withdrawn,
        or

        an applied link taken back because its accounts talk to each other); and

        every link and unlink a person made directly. Like the suggestions, it
        can

        reveal that two accounts are one person, so only workspace and admin
        keys

        may call it.


        Experimental: ingest may change or stop working without notice.
      operationId: list_decisions_v3_workspaces__workspace_id__ingest_decisions_get
      parameters:
        - name: workspace_id
          in: path
          required: true
          schema:
            type: string
            description: ID of the workspace
            title: Workspace Id
          description: ID of the workspace
        - name: peer_id
          in: query
          required: false
          schema:
            anyOf:
              - type: string
                maxLength: 512
              - type: 'null'
            description: >-
              Only decisions about this person: kept, merged, or the person one
              of its accounts mapped to when decided
            title: Peer Id
          description: >-
            Only decisions about this person: kept, merged, or the person one of
            its accounts mapped to when decided
        - name: record_id
          in: query
          required: false
          schema:
            anyOf:
              - type: string
                maxLength: 64
              - type: 'null'
            description: >-
              Only decisions about the account that wrote this record: why the
              record is on the person it is
            title: Record Id
          description: >-
            Only decisions about the account that wrote this record: why the
            record is on the person it is
        - name: page
          in: query
          required: false
          schema:
            type: integer
            maximum: 2147483647
            minimum: 1
            description: Page number (offset mode)
            default: 1
            title: Page
          description: Page number (offset mode)
        - name: size
          in: query
          required: false
          schema:
            type: integer
            maximum: 100
            minimum: 1
            description: Page size
            default: 50
            title: Size
          description: Page size
        - name: cursor
          in: query
          required: false
          schema:
            anyOf:
              - type: string
              - type: 'null'
            description: >-
              Opt in to cursor pagination. Send an empty value for the first
              page, then the `next_page` value from each response. When set,
              `page` is ignored and the response is a cursor page with no
              `total`.
            title: Cursor
          description: >-
            Opt in to cursor pagination. Send an empty value for the first page,
            then the `next_page` value from each response. When set, `page` is
            ignored and the response is a cursor page with no `total`.
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                anyOf:
                  - $ref: '#/components/schemas/Page_IngestDecision_'
                  - $ref: '#/components/schemas/CursorPage_IngestDecision_'
                title: >-
                  Response List Decisions V3 Workspaces  Workspace Id  Ingest
                  Decisions Get
        '404':
          description: Workspace or record not found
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
    Page_IngestDecision_:
      properties:
        items:
          items:
            $ref: '#/components/schemas/IngestDecision'
          type: array
          title: Items
        total:
          type: integer
          minimum: 0
          title: Total
          description: >-
            Number of matching rows, exact up to the server's
            PAGINATION_COUNT_LIMIT (default 100000). Past the limit it is the
            limit plus one, or, with the server's cache enabled, the list's last
            full count, which may be up to
            CACHE_PAGINATION_ESTIMATE_REFRESH_SECONDS (default 600) old. While a
            next page exists it is at least one more than this page's last row,
            so `pages` always reaches the end of the list. On the page that ends
            the list it is the number of rows up to that page's last row; an
            empty page after the first reports at most the rows before it, so
            `pages` ends a walk there. `total_kind` says which of these applies.
        page:
          type: integer
          minimum: 1
          title: Page
        size:
          type: integer
          minimum: 1
          title: Size
        pages:
          type: integer
          minimum: 0
          title: Pages
        total_kind:
          type: string
          enum:
            - exact
            - estimate
            - at_least
            - at_most
          title: Total Kind
          description: >-
            How to read `total`. "exact": a count of the matching rows (pages
            after the first may reuse one taken up to
            CACHE_PAGINATION_COUNT_TTL_SECONDS, default 60, earlier).
            "estimate": a full count taken in the background, up to
            CACHE_PAGINATION_ESTIMATE_REFRESH_SECONDS (default 600) old.
            "at_least": a lower bound, either the limit plus one or one more
            than this page's last row (display as "100,000+"). "at_most": an
            upper bound, reported by an empty page after the first.
          default: exact
        next_cursor:
          anyOf:
            - type: string
            - type: 'null'
          title: Next Cursor
          description: >-
            Send as `cursor` to read the rest of the list in cursor mode, which
            seeks past this page's last row and runs no count. Null on the page
            that ends the list.
      type: object
      required:
        - items
        - total
        - page
        - size
        - pages
      title: Page[IngestDecision]
    CursorPage_IngestDecision_:
      properties:
        items:
          items:
            $ref: '#/components/schemas/IngestDecision'
          type: array
          title: Items
        total:
          anyOf:
            - type: integer
            - type: 'null'
          title: Total
        current_page:
          anyOf:
            - type: string
            - type: 'null'
          title: Current Page
          description: Cursor to refetch the current page
        current_page_backwards:
          anyOf:
            - type: string
            - type: 'null'
          title: Current Page Backwards
          description: Cursor to refetch the current page starting from the last item
        previous_page:
          anyOf:
            - type: string
            - type: 'null'
          title: Previous Page
          description: Cursor for the previous page
        next_page:
          anyOf:
            - type: string
            - type: 'null'
          title: Next Page
          description: Cursor for the next page
      type: object
      required:
        - items
      title: CursorPage[IngestDecision]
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
    IngestDecision:
      properties:
        id:
          type: string
          title: Id
        suggestion_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Suggestion Id
          description: The suggestion decided, or null for a direct link or unlink
        kind:
          type: string
          enum:
            - same_person
            - bot
            - noisy_session
          title: Kind
        action:
          type: string
          enum:
            - applied
            - accepted
            - dismissed
            - undone
            - linked
            - unlinked
            - promoted
            - dropped
            - released
            - discarded
          title: Action
          description: >-
            What was decided. `promoted` and `dropped` are a refresh's: a
            suggestion that rose to `high`, or one that fell back to `low`, was
            withdrawn while `high`, or (an applied link) was taken back.
            `released` and `discarded` are about a person whose accounts were
            held for review: their records were written, or dropped
        actor:
          type: string
          enum:
            - organizer
            - person
          title: Actor
          description: 'Who decided: the organizer, or a person through the API'
        peer_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Peer Id
          description: >-
            For a link, the person kept; for an unlink or an undo, the person
            kept before
        merged:
          items:
            type: string
          type: array
          title: Merged
          description: >-
            For a link, the people merged into `peer_id`; for an unlink or an
            undo, the people given their accounts back
        accounts:
          items:
            $ref: '#/components/schemas/IngestSuggestionAccount'
          type: array
          title: Accounts
          description: The accounts it was about, as they were when decided
        confidence:
          anyOf:
            - type: string
              enum:
                - high
                - low
            - type: 'null'
          title: Confidence
        score:
          anyOf:
            - type: number
            - type: 'null'
          title: Score
        stage:
          anyOf:
            - type: string
              enum:
                - rules
                - model
            - type: 'null'
          title: Stage
        evidence:
          items:
            $ref: '#/components/schemas/IngestSuggestionEvidence'
          type: array
          title: Evidence
          description: Why, as the suggestion said when decided
        organizer_tokens:
          type: integer
          title: Organizer Tokens
          description: Model tokens the suggestion cost, 0 for rules
          default: 0
        moved_records:
          type: integer
          title: Moved Records
          description: Stored records whose author it changed
          default: 0
        created_at:
          type: string
          format: date-time
          title: Created At
      type: object
      required:
        - id
        - kind
        - action
        - actor
        - accounts
        - created_at
      title: IngestDecision
      description: One decision about who is who, from the workspace's decision log.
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
    IngestSuggestionAccount:
      properties:
        source:
          type: string
          title: Source
        source_instance:
          type: string
          title: Source Instance
        id:
          anyOf:
            - type: string
            - type: 'null'
          title: Id
          description: The account's ID in the source, when it has one
        display_name:
          anyOf:
            - type: string
            - type: 'null'
          title: Display Name
        handle:
          anyOf:
            - type: string
            - type: 'null'
          title: Handle
          description: Its username in the source, when the source sent one
        peer_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Peer Id
          description: The person it maps to now; null if it's gone
        records:
          type: integer
          title: Records
          description: Records it had written when the suggestion was made
      type: object
      required:
        - source
        - source_instance
        - records
      title: IngestSuggestionAccount
      description: One account of a suggestion, as it was when the suggestion was made.
    IngestSuggestionEvidence:
      properties:
        signal:
          type: string
          enum:
            - email
            - names
            - shared_work
            - self_reference
            - conflict
            - model
            - bot_name
            - templated
            - schedule
            - never_replies
            - mostly_bots
          title: Signal
        level:
          type: string
          enum:
            - strong
            - medium
            - weak
          title: Level
        detail:
          type: string
          title: Detail
      type: object
      required:
        - signal
        - level
        - detail
      title: IngestSuggestionEvidence
      description: One reason for a suggestion.
  securitySchemes:
    HTTPBearer:
      type: http
      scheme: bearer

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
