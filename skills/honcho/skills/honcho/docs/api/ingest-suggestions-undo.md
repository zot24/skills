> Source: https://honcho.dev/docs/v3/api-reference/endpoint/ingest/suggestions-undo.md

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

# Undo

> Take back the link an applied or accepted `same_person` suggestion made.

Only during the dry run. Every account the link moved goes back to the
person it was on before, with its stored records and its places in
sessions; one unlinked by hand since stays where it is. The suggestion
becomes `dismissed`, so the organizer never applies it again.
Logged in `GET /ingest/decisions`. Only workspace and admin keys may call
it.

Experimental: ingest may change or stop working without notice.

> [!WARNING]
>
> Ingest is experimental and available only on self-hosted Honcho for now: this endpoint may change or stop working without notice. See [Ingesting Source Records](https://honcho.dev/docs/v3/contributing/experimental/ingest.md).


## OpenAPI

````yaml post /v3/workspaces/{workspace_id}/ingest/suggestions/{suggestion_id}/undo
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
  /v3/workspaces/{workspace_id}/ingest/suggestions/{suggestion_id}/undo:
    post:
      tags:
        - ingest
      summary: Undo
      description: >-
        Take back the link an applied or accepted `same_person` suggestion made.


        Only during the dry run. Every account the link moved goes back to the

        person it was on before, with its stored records and its places in

        sessions; one unlinked by hand since stays where it is. The suggestion

        becomes `dismissed`, so the organizer never applies it again.

        Logged in `GET /ingest/decisions`. Only workspace and admin keys may
        call

        it.


        Experimental: ingest may change or stop working without notice.
      operationId: >-
        undo_v3_workspaces__workspace_id__ingest_suggestions__suggestion_id__undo_post
      parameters:
        - name: workspace_id
          in: path
          required: true
          schema:
            type: string
            description: ID of the workspace
            title: Workspace Id
          description: ID of the workspace
        - name: suggestion_id
          in: path
          required: true
          schema:
            type: string
            description: ID of the suggestion
            title: Suggestion Id
          description: ID of the suggestion
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/IngestSuggestionUndone'
        '404':
          description: Workspace, suggestion, or its account or session not found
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
            Not an auto workspace; the suggestion was already decided the other
            way; the people have imported messages (reset the import first); or
            a bot's person holds other accounts too
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '422':
          description: '`keep` given for a suggestion that links no one'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '503':
          description: >-
            Contention outlasted the retries; nothing changed. Calling again is
            safe.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
      security:
        - HTTPBearer: []
components:
  schemas:
    IngestSuggestionUndone:
      properties:
        suggestion:
          $ref: '#/components/schemas/IngestSuggestion'
        unlinked:
          items:
            $ref: '#/components/schemas/IngestUnlinkResult'
          type: array
          title: Unlinked
      type: object
      required:
        - suggestion
        - unlinked
      title: IngestSuggestionUndone
      description: The undone suggestion, now dismissed, and the accounts given back.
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
    IngestUnlinkResult:
      properties:
        peer_id:
          type: string
          title: Peer Id
        account:
          $ref: '#/components/schemas/IngestAccount'
        moved_records:
          type: integer
          title: Moved Records
          description: >-
            Stored records that went back to the account's person: during the
            dry run, an unlink moves them instead of waiting for the next import
          default: 0
        sessions:
          items:
            type: string
          type: array
          title: Sessions
          description: Sessions whose members changed
      type: object
      required:
        - peer_id
        - account
      title: IngestUnlinkResult
      description: The person the account maps to again.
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
    IngestAccount:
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
          description: The newest name the source gave for the account
      type: object
      required:
        - source
        - source_instance
      title: IngestAccount
      description: One source account mapped to a peer.
  securitySchemes:
    HTTPBearer:
      type: http
      scheme: bearer

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
