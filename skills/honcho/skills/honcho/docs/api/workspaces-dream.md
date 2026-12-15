> Source: https://honcho.dev/docs/v3/api-reference/endpoint/workspaces/schedule-dream.md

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

# Schedule Dream

> Manually schedule a dream task for a specific collection.

This endpoint bypasses all automatic dream conditions (document threshold,
minimum hours between dreams) and schedules the dream task for a future execution.

Currently this endpoint only supports scheduling immediate dreams. In the future,
users may pass a cron-style expression to schedule dreams at specific times.


## OpenAPI

````yaml post /v3/workspaces/{workspace_id}/schedule_dream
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
  /v3/workspaces/{workspace_id}/schedule_dream:
    post:
      tags:
        - workspaces
      summary: Schedule Dream
      description: >-
        Manually schedule a dream task for a specific collection.


        This endpoint bypasses all automatic dream conditions (document
        threshold,

        minimum hours between dreams) and schedules the dream task for a future
        execution.


        Currently this endpoint only supports scheduling immediate dreams. In
        the future,

        users may pass a cron-style expression to schedule dreams at specific
        times.
      operationId: schedule_dream_v3_workspaces__workspace_id__schedule_dream_post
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
              $ref: '#/components/schemas/ScheduleDreamRequest'
              description: Dream scheduling parameters
      responses:
        '204':
          description: Successful Response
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
    ScheduleDreamRequest:
      properties:
        observer:
          type: string
          title: Observer
          description: Observer peer name
        observed:
          anyOf:
            - type: string
            - type: 'null'
          title: Observed
          description: Observed peer name (defaults to observer if not specified)
        dream_type:
          $ref: '#/components/schemas/DreamType'
          description: Type of dream to schedule
        session_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Session Id
          description: Session ID to scope the dream to if specified
        rebuild:
          type: boolean
          title: Rebuild
          description: >-
            card_refresh dreams only: rebuild the peer card from the current
            conclusions, without injecting the existing card (use after
            removals). Session summaries only point at candidates; an entry is
            kept only when a current conclusion supports it.
          default: false
      type: object
      required:
        - observer
        - dream_type
      title: ScheduleDreamRequest
    HTTPValidationError:
      properties:
        detail:
          items:
            $ref: '#/components/schemas/ValidationError'
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
    DreamType:
      type: string
      enum:
        - omni
        - card_refresh
      title: DreamType
      description: Types of dreams that can be triggered.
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
