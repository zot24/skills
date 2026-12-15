> Source: https://honcho.dev/docs/v2/api-reference/endpoint/peers/get-peers.md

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

# Get Peers

> Get all Peers for a Workspace, paginated with optional filters.

Scope peers are excluded by default; set `kind` to "scope" for scope peers
only, or "all" for everything. Set `exclude_merged` to leave out peers
linked into another peer.


## OpenAPI

````yaml post /v3/workspaces/{workspace_id}/peers/list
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
  /v3/workspaces/{workspace_id}/peers/list:
    post:
      tags:
        - peers
      summary: Get Peers
      description: >-
        Get all Peers for a Workspace, paginated with optional filters.


        Scope peers are excluded by default; set `kind` to "scope" for scope
        peers

        only, or "all" for everything. Set `exclude_merged` to leave out peers

        linked into another peer.
      operationId: get_peers_v3_workspaces__workspace_id__peers_list_post
      parameters:
        - name: workspace_id
          in: path
          required: true
          schema:
            type: string
            title: Workspace Id
        - name: reverse
          in: query
          required: false
          schema:
            type: boolean
            description: Whether to reverse the order of results
            default: false
            title: Reverse
          description: Whether to reverse the order of results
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
      requestBody:
        content:
          application/json:
            schema:
              anyOf:
                - $ref: '#/components/schemas/PeerGet'
                - type: 'null'
              description: Filtering options for the peers list
              title: Options
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                anyOf:
                  - $ref: '#/components/schemas/Page_Peer_'
                  - $ref: '#/components/schemas/CursorPage_Peer_'
                title: >-
                  Response Get Peers V3 Workspaces  Workspace Id  Peers List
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
    PeerGet:
      properties:
        filters:
          anyOf:
            - additionalProperties: true
              type: object
            - type: 'null'
          title: Filters
        kind:
          anyOf:
            - type: string
              enum:
                - scope
                - all
            - type: 'null'
          title: Kind
          description: >-
            Which kinds of peers to list. Omitted (default): regular peers only
            (scope peers are excluded). 'scope': scope peers only. 'all': every
            peer.
        exclude_merged:
          type: boolean
          title: Exclude Merged
          description: >-
            Experimental. Leave out peers that were linked into another peer
            (those whose `merged_into` is set). By default they are listed.
          default: false
      type: object
      title: PeerGet
    Page_Peer_:
      properties:
        items:
          items:
            $ref: '#/components/schemas/Peer'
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
      title: Page[Peer]
    CursorPage_Peer_:
      properties:
        items:
          items:
            $ref: '#/components/schemas/Peer'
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
      title: CursorPage[Peer]
    HTTPValidationError:
      properties:
        detail:
          items:
            $ref: '#/components/schemas/ValidationError'
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
    Peer:
      properties:
        id:
          type: string
          title: Id
        uid:
          type: string
          title: Uid
          description: >-
            Immutable identifier Honcho assigns to this peer. `id` is the name
            the client chose; `uid` is generated by the server.
        workspace_id:
          type: string
          title: Workspace Id
        created_at:
          type: string
          format: date-time
          title: Created At
        metadata:
          additionalProperties: true
          type: object
          title: Metadata
        configuration:
          additionalProperties: true
          type: object
          title: Configuration
        merged_into:
          anyOf:
            - type: string
            - type: 'null'
          title: Merged Into
          description: >-
            Experimental. In an auto workspace, the ID of the peer this peer was
            linked into as the same person: its imported records and session
            memberships moved there, and ingest refuses records sent to this
            peer's ID. Null for every other peer.
      type: object
      required:
        - id
        - uid
        - workspace_id
        - created_at
      title: Peer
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
