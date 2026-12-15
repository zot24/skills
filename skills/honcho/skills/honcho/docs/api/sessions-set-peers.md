> Source: https://honcho.dev/docs/v3/api-reference/endpoint/sessions/set-session-peers.md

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

# Set Session Peers

> Set the Peers in a Session. If a Peer does not yet exist, it will be created automatically.

This will fully replace the current set of Peers in the Session.

Scope peers cannot be set here; scope membership is managed via the scopes routes.


## OpenAPI

````yaml put /v3/workspaces/{workspace_id}/sessions/{session_id}/peers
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
  /v3/workspaces/{workspace_id}/sessions/{session_id}/peers:
    put:
      tags:
        - sessions
      summary: Set Session Peers
      description: >-
        Set the Peers in a Session. If a Peer does not yet exist, it will be
        created automatically.


        This will fully replace the current set of Peers in the Session.


        Scope peers cannot be set here; scope membership is managed via the
        scopes routes.
      operationId: >-
        set_session_peers_v3_workspaces__workspace_id__sessions__session_id__peers_put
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
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              additionalProperties:
                $ref: '#/components/schemas/SessionPeerConfigInput'
              description: >-
                List of peer IDs (with session-level configuration) to set for
                the session
              title: Peers
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Session'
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
    SessionPeerConfigInput:
      properties:
        observe_me:
          anyOf:
            - type: boolean
            - type: 'null'
          title: Observe Me
          description: >-
            Whether Honcho will use reasoning to form a representation of this
            peer
        observe_others:
          anyOf:
            - type: boolean
            - type: 'null'
          title: Observe Others
          description: >-
            Whether this peer should form a session-level theory-of-mind
            representation of other peers in the session
        joined_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Joined At
          description: >-
            When this peer joined the session; defaults to now for a new
            membership. Write-only. Set it when importing historical messages:
            peer_perspective search only returns messages created at or after
            the peer's join time. If the peer is already in the session, its
            join time is changed to this value. A timestamp without a timezone
            is read as UTC. A time more than five minutes in the future is
            rejected.
      type: object
      title: SessionPeerConfigInput
      description: >-
        A session-peer configuration as a request sends it.


        Adds ``joined_at``, which is write-only: it is a property of the
        membership

        row, not of the configuration, so ``SessionPeerConfig`` (what is stored
        and

        returned) does not have it.
    Session:
      properties:
        id:
          type: string
          title: Id
        uid:
          type: string
          title: Uid
          description: >-
            Immutable identifier Honcho assigns to this session. `id` is the
            name the client chose; `uid` is generated by the server.
        is_active:
          type: boolean
          title: Is Active
        workspace_id:
          type: string
          title: Workspace Id
        metadata:
          additionalProperties: true
          type: object
          title: Metadata
        configuration:
          additionalProperties: true
          type: object
          title: Configuration
        created_at:
          type: string
          format: date-time
          title: Created At
        scopes:
          anyOf:
            - items:
                type: string
              type: array
            - type: 'null'
          title: Scopes
          description: >-
            Names of the scopes this session is an active member of. Only
            returned by the session list when `include_scopes` is true.
      type: object
      required:
        - id
        - uid
        - is_active
        - workspace_id
        - created_at
      title: Session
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
