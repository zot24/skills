> Source: https://honcho.dev/docs/v3/api-reference/endpoint/ingest/suggestions.md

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

# List Suggestions

> What the organizer noticed about the imports, strongest first, with the evidence.

A `same_person` suggestion names two accounts that look like one person,
as they were when it was made, the person each maps to now (`linked` once
they're one), and the person accepting it would keep (`keeps`). A `bot`
one names an account that looks like a bot its source didn't flag, and a
`noisy_session` one a session whose records come mostly from bots
(`excluded` once they're no longer modeled). During the dry run the
organizer applies a `high` `same_person` suggestion on its own (`applied`)
unless the workspace's `organizer.apply` is false; nothing else changes
until a suggestion is accepted. The evidence can reveal that two accounts
are one person, so only workspace and admin keys may call it.

Experimental: ingest may change or stop working without notice.

> [!WARNING]
>
> Ingest is experimental and available only on self-hosted Honcho for now: this endpoint may change or stop working without notice. See [One Workspace from Several Sources](https://honcho.dev/docs/v3/contributing/experimental/ingest-sources.md).


## OpenAPI

````yaml get /v3/workspaces/{workspace_id}/ingest/suggestions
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
  /v3/workspaces/{workspace_id}/ingest/suggestions:
    get:
      tags:
        - ingest
      summary: List Suggestions
      description: >-
        What the organizer noticed about the imports, strongest first, with the
        evidence.


        A `same_person` suggestion names two accounts that look like one person,

        as they were when it was made, the person each maps to now (`linked`
        once

        they're one), and the person accepting it would keep (`keeps`). A `bot`

        one names an account that looks like a bot its source didn't flag, and a

        `noisy_session` one a session whose records come mostly from bots

        (`excluded` once they're no longer modeled). During the dry run the

        organizer applies a `high` `same_person` suggestion on its own
        (`applied`)

        unless the workspace's `organizer.apply` is false; nothing else changes

        until a suggestion is accepted. The evidence can reveal that two
        accounts

        are one person, so only workspace and admin keys may call it.


        Experimental: ingest may change or stop working without notice.
      operationId: list_suggestions_v3_workspaces__workspace_id__ingest_suggestions_get
      parameters:
        - name: workspace_id
          in: path
          required: true
          schema:
            type: string
            description: ID of the workspace
            title: Workspace Id
          description: ID of the workspace
        - name: status
          in: query
          required: false
          schema:
            type: string
            pattern: ^(open|applied|accepted|dismissed|all)$
            description: Only suggestions in this state, or `all`
            default: open
            title: Status
          description: Only suggestions in this state, or `all`
        - name: confidence
          in: query
          required: false
          schema:
            anyOf:
              - type: string
                pattern: ^(high|low)$
              - type: 'null'
            description: Only `high` or only `low`
            title: Confidence
          description: Only `high` or only `low`
        - name: stage
          in: query
          required: false
          schema:
            anyOf:
              - type: string
                pattern: ^(rules|model)$
              - type: 'null'
            description: 'Only suggestions this stage made: `rules` or `model`'
            title: Stage
          description: 'Only suggestions this stage made: `rules` or `model`'
        - name: kind
          in: query
          required: false
          schema:
            anyOf:
              - type: string
                pattern: ^(same_person|bot|noisy_session)$
              - type: 'null'
            description: 'Only this kind: `same_person`, `bot` or `noisy_session`'
            title: Kind
          description: 'Only this kind: `same_person`, `bot` or `noisy_session`'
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
                  - $ref: '#/components/schemas/Page_IngestSuggestion_'
                  - $ref: '#/components/schemas/CursorPage_IngestSuggestion_'
                title: >-
                  Response List Suggestions V3 Workspaces  Workspace Id  Ingest
                  Suggestions Get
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
    Page_IngestSuggestion_:
      properties:
        items:
          items:
            $ref: '#/components/schemas/IngestSuggestion'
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
      title: Page[IngestSuggestion]
    CursorPage_IngestSuggestion_:
      properties:
        items:
          items:
            $ref: '#/components/schemas/IngestSuggestion'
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
      title: CursorPage[IngestSuggestion]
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
    IngestSuggestion:
      properties:
        id:
          type: string
          title: Id
        kind:
          type: string
          enum:
            - same_person
            - bot
            - noisy_session
          title: Kind
          description: >-
            `same_person`: two accounts that look like one person. `bot`: an
            account that looks like a bot its source didn't flag.
            `noisy_session`: a session whose records come mostly from bots
        stage:
          type: string
          enum:
            - rules
            - model
          title: Stage
          description: >-
            What made it: `rules`, the identity rules, or `model`, a model
            judging a pair the rules left at `low`. With `confidence`, it names
            a group of suggestions, such as `rules:high` or `model:high`
        confidence:
          type: string
          enum:
            - high
            - low
          title: Confidence
          description: '`high`: evidence to accept at a glance. `low`: needs a closer look'
        score:
          type: number
          title: Score
          description: Orders suggestions; higher is stronger
        status:
          type: string
          enum:
            - open
            - applied
            - accepted
            - dismissed
          title: Status
          description: >-
            `open`: waiting. `applied`: the organizer linked the accounts and no
            person has confirmed it; accepting confirms it, undoing takes it
            back. `accepted`: a person did. `dismissed`: a person said no, and
            the organizer won't apply it
        linked:
          type: boolean
          title: Linked
          description: >-
            For `same_person`: the two accounts map to one person now, however
            it happened
        excluded:
          type: boolean
          title: Excluded
          description: >-
            For `bot`: the account's person isn't modeled now. For
            `noisy_session`: the session isn't reasoned about now
          default: false
        keeps:
          anyOf:
            - type: string
            - type: 'null'
          title: Keeps
          description: >-
            For `same_person`: the person accepting it keeps, whose name and
            configuration stay (unless `keep` names the other): a peer a link
            can't merge away, else the account with the most complete name, then
            the one with more records. Null when accepting links nothing:
            dismissed, an account is gone, or they're one person already
        accounts:
          items:
            $ref: '#/components/schemas/IngestSuggestionAccount'
          type: array
          title: Accounts
          description: The two accounts of `same_person`, or the one account of `bot`
        session:
          anyOf:
            - $ref: '#/components/schemas/IngestSuggestionSession'
            - type: 'null'
          description: The session of `noisy_session`
        evidence:
          items:
            $ref: '#/components/schemas/IngestSuggestionEvidence'
          type: array
          title: Evidence
        refreshed_at:
          type: string
          format: date-time
          title: Refreshed At
          description: When a refresh last made it
      type: object
      required:
        - id
        - kind
        - stage
        - confidence
        - score
        - status
        - linked
        - accounts
        - evidence
        - refreshed_at
      title: IngestSuggestion
      description: >-
        Something the organizer noticed about an import, and why.


        During the dry run the organizer applies a `same_person` suggestion it
        is

        confident about (`applied`), unless the workspace turns that off;
        anything

        else waits for a person.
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
    IngestSuggestionSession:
      properties:
        session_id:
          type: string
          title: Session Id
        display_name:
          anyOf:
            - type: string
            - type: 'null'
          title: Display Name
        source:
          anyOf:
            - type: string
            - type: 'null'
          title: Source
        source_instance:
          anyOf:
            - type: string
            - type: 'null'
          title: Source Instance
        records:
          type: integer
          title: Records
          description: Records it held when the suggestion was made
      type: object
      required:
        - session_id
        - records
      title: IngestSuggestionSession
      description: >-
        The session of a `noisy_session` suggestion, as it was when the
        suggestion was made.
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
