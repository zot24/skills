> Source: https://honcho.dev/docs/v3/api-reference/endpoint/workspaces/search-workspace.md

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

# Search Workspace

> Search messages in a Workspace using optional filters. Use `limit` to control the number of
results returned.

Pass `scope` to restrict the search to a scope's member sessions. A scope
with no member sessions returns no results (fail-closed).


## OpenAPI

````yaml post /v3/workspaces/{workspace_id}/search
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
  /v3/workspaces/{workspace_id}/search:
    post:
      tags:
        - workspaces
      summary: Search Workspace
      description: >-
        Search messages in a Workspace using optional filters. Use `limit` to
        control the number of

        results returned.


        Pass `scope` to restrict the search to a scope's member sessions. A
        scope

        with no member sessions returns no results (fail-closed).
      operationId: search_workspace_v3_workspaces__workspace_id__search_post
      parameters:
        - name: workspace_id
          in: path
          required: true
          schema:
            type: string
            title: Workspace Id
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/WorkspaceMessageSearchOptions'
              description: Message search parameters
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Message'
                title: >-
                  Response Search Workspace V3 Workspaces  Workspace Id  Search
                  Post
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
    WorkspaceMessageSearchOptions:
      properties:
        query:
          type: string
          title: Query
          description: Search query
        filters:
          anyOf:
            - additionalProperties: true
              type: object
            - type: 'null'
          title: Filters
          description: Filters to scope the search
        limit:
          type: integer
          maximum: 100
          minimum: 1
          title: Limit
          description: Number of results to return
          default: 10
        scope:
          anyOf:
            - type: string
            - type: 'null'
          title: Scope
          description: >-
            Optional (unprefixed) scope name restricting search to the scope's
            member sessions. A scope with no member sessions returns no results.
            Mutually exclusive with a 'session_id' key in `filters`.
      type: object
      required:
        - query
      title: WorkspaceMessageSearchOptions
      description: Workspace-level message search options, extended with `scope`.
    Message:
      properties:
        id:
          type: string
          title: Id
        content:
          type: string
          title: Content
        peer_id:
          type: string
          title: Peer Id
        session_id:
          type: string
          title: Session Id
        metadata:
          additionalProperties: true
          type: object
          title: Metadata
        created_at:
          type: string
          format: date-time
          title: Created At
        workspace_id:
          type: string
          title: Workspace Id
        token_count:
          type: integer
          title: Token Count
        receipt_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Receipt Id
          description: >-
            The write receipt of the background work this message's write
            queued, read at GET /sessions/{session_id}/receipts/{receipt_id}.
            Set only in the response to the write that created the message.
      type: object
      required:
        - id
        - content
        - peer_id
        - session_id
        - created_at
        - workspace_id
        - token_count
      title: Message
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
