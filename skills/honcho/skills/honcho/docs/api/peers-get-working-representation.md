> Source: https://honcho.dev/docs/v2/api-reference/endpoint/peers/get-working-representation.md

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

# Get Representation

> Get a curated subset of a Peer's Representation. A Representation is always a subset of the total
knowledge about the Peer. The subset can be scoped and filtered in various ways.


If a session_id is provided in the body, we get the Representation of the Peer scoped to that Session.
If a target is provided, we get the Representation of the target from the perspective of the Peer.
If no target is provided, we get the omniscient Honcho Representation of the Peer.


## OpenAPI

````yaml post /v3/workspaces/{workspace_id}/peers/{peer_id}/representation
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
  /v3/workspaces/{workspace_id}/peers/{peer_id}/representation:
    post:
      tags:
        - peers
      summary: Get Representation
      description: >-
        Get a curated subset of a Peer's Representation. A Representation is
        always a subset of the total

        knowledge about the Peer. The subset can be scoped and filtered in
        various ways.


        If a session_id is provided in the body, we get the Representation of
        the Peer scoped to that Session.

        If a target is provided, we get the Representation of the target from
        the perspective of the Peer.

        If no target is provided, we get the omniscient Honcho Representation of
        the Peer.
      operationId: >-
        get_representation_v3_workspaces__workspace_id__peers__peer_id__representation_post
      parameters:
        - name: workspace_id
          in: path
          required: true
          schema:
            type: string
            title: Workspace Id
        - name: peer_id
          in: path
          required: true
          schema:
            type: string
            title: Peer Id
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PeerRepresentationGet'
              description: Options for getting the peer representation
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RepresentationResponse'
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
    PeerRepresentationGet:
      properties:
        session_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Session Id
          description: Optional session ID within which to scope the representation
        filters:
          anyOf:
            - additionalProperties: true
              type: object
            - type: 'null'
          title: Filters
          description: >-
            Optional filters to scope the representation. This endpoint supports
            only the 'session_id' key: a session id, a list of session ids, or
            {"in": [...]}. When session_id is also set, it must be included in
            the allowlist.
        scope:
          anyOf:
            - type: string
            - items:
                type: string
              type: array
              maxItems: 100
              minItems: 1
            - type: 'null'
          title: Scope
          description: >-
            Optional (unprefixed) scope name(s) to confine the representation. A
            single scope reads the scope's own representation of the target
            peer, formed only from the scope's member sessions. A list of scopes
            restricts the representation to conclusions from the union of the
            scopes' member sessions (explicit allowlist, fail-closed: an empty
            union yields an empty representation). Mutually exclusive with
            `filters` and `session_id`. Requires a workspace- or admin-level
            key.
        target:
          anyOf:
            - type: string
            - type: 'null'
          title: Target
          description: >-
            Optional peer ID to get the representation for, from the perspective
            of this peer
        search_query:
          anyOf:
            - type: string
            - type: 'null'
          title: Search Query
          description: >-
            Optional input to curate the representation around semantic search
            results
        search_top_k:
          anyOf:
            - type: integer
              maximum: 100
              minimum: 1
            - type: 'null'
          title: Search Top K
          description: >-
            Only used if `search_query` is provided. Number of
            semantic-search-retrieved conclusions to include in the
            representation
        search_max_distance:
          anyOf:
            - type: number
              maximum: 1
              minimum: 0
            - type: 'null'
          title: Search Max Distance
          description: >-
            Only used if `search_query` is provided. Maximum distance to search
            for semantically relevant conclusions
        include_most_frequent:
          anyOf:
            - type: boolean
            - type: 'null'
          title: Include Most Frequent
          description: >-
            Only used if `search_query` is provided. Whether to include the most
            frequent conclusions in the representation
        max_conclusions:
          anyOf:
            - type: integer
              maximum: 100
              minimum: 1
            - type: 'null'
          title: Max Conclusions
          description: >-
            Only used if `search_query` is provided. Maximum number of
            conclusions to include in the representation
          default: 25
      type: object
      title: PeerRepresentationGet
    RepresentationResponse:
      properties:
        representation:
          type: string
          title: Representation
      type: object
      required:
        - representation
      title: RepresentationResponse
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
