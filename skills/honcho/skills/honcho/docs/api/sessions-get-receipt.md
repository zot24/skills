> Source: https://honcho.dev/docs/v3/api-reference/endpoint/sessions/get-receipt.md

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

# Get Receipt

> Get the write receipt of a message write: what its background work
covers, and how each part ended.

A write's response carries the receipt's id on each message it created
(`receipt_id`). `status` is `pending` until every part of the work has
ended, then `applied`, or `failed` if any part failed; `applied` means
stored, not necessarily searchable yet. A receipt of a deleted session
reads `erased`. Receipts are deleted some days after their write
(`DERIVER_RECEIPT_RETENTION_SECONDS`), and then read as 404.


## OpenAPI

````yaml get /v3/workspaces/{workspace_id}/sessions/{session_id}/receipts/{receipt_id}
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
  /v3/workspaces/{workspace_id}/sessions/{session_id}/receipts/{receipt_id}:
    get:
      tags:
        - sessions
      summary: Get Receipt
      description: |-
        Get the write receipt of a message write: what its background work
        covers, and how each part ended.

        A write's response carries the receipt's id on each message it created
        (`receipt_id`). `status` is `pending` until every part of the work has
        ended, then `applied`, or `failed` if any part failed; `applied` means
        stored, not necessarily searchable yet. A receipt of a deleted session
        reads `erased`. Receipts are deleted some days after their write
        (`DERIVER_RECEIPT_RETENTION_SECONDS`), and then read as 404.
      operationId: >-
        get_receipt_v3_workspaces__workspace_id__sessions__session_id__receipts__receipt_id__get
      parameters:
        - name: workspace_id
          in: path
          required: true
          schema:
            type: string
            title: Workspace Id
        - name: session_id
          in: path
          required: true
          schema:
            type: string
            title: Session Id
        - name: receipt_id
          in: path
          required: true
          schema:
            type: string
            maxLength: 64
            title: Receipt Id
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/WriteReceipt'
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
    WriteReceipt:
      properties:
        id:
          type: string
          title: Id
        created_at:
          type: string
          format: date-time
          title: Created At
        status:
          type: string
          enum:
            - pending
            - applied
            - failed
            - erased
          title: Status
          description: >-
            erased if the session was deleted; otherwise pending while any entry
            is, failed if any entry failed, else applied (also when the write
            queued nothing)
        entries:
          items:
            $ref: '#/components/schemas/WriteReceiptEntry'
          type: array
          title: Entries
      type: object
      required:
        - id
        - created_at
        - status
        - entries
      title: WriteReceipt
      description: What a message write's queued background work covers, and how it ended.
    HTTPValidationError:
      properties:
        detail:
          items:
            $ref: '#/components/schemas/ValidationError'
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
    WriteReceiptEntry:
      properties:
        kind:
          type: string
          enum:
            - representation
            - summary_short
            - summary_long
          title: Kind
          description: >-
            A representation (one observer of one observed peer), or one tier of
            the session summary
        observer:
          anyOf:
            - type: string
            - type: 'null'
          title: Observer
          description: The observing peer, for a representation
        observed:
          anyOf:
            - type: string
            - type: 'null'
          title: Observed
          description: The observed peer, for a representation
        status:
          type: string
          enum:
            - pending
            - applied
            - failed
            - cancelled
          title: Status
          description: >-
            pending until the work ends; applied once its result is stored (not
            necessarily searchable yet); failed if it ended without one
        error:
          anyOf:
            - type: string
            - type: 'null'
          title: Error
          description: The type of failure, without its details
        completed_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Completed At
        erased:
          type: boolean
          title: Erased
          description: The session was deleted; the entry will not change again
      type: object
      required:
        - kind
        - status
        - erased
      title: WriteReceiptEntry
      description: One thing a write's queued work covers, and how it ended.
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
