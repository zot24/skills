> Source: https://docs.firecrawl.dev/api-reference/endpoint/research-search-papers.md

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.firecrawl.dev/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.firecrawl.dev/llms.txt
> Use this file to discover all available pages before exploring further.

# Search Papers

Search papers by topic, method, benchmark, author, or category. Results include canonical `paperId`, preferred `primaryId`, source ids, title, abstract, authors, creation and update dates, score, and optional ranking signals. Pass `sort=date_desc` to return the newest of the most relevant matches, newest first by created date. It does not list every paper in a date range; add `from` and `to` for that.

For a workflow overview, see the [Research Index guide](https://docs.firecrawl.dev/features/research.md).


## OpenAPI

````yaml api-reference/v2-openapi.json GET /search/research/papers
openapi: 3.0.0
info:
  title: Firecrawl API
  version: v2
  description: >-
    API for interacting with Firecrawl services to perform web scraping and
    crawling tasks.
  contact:
    name: Firecrawl Support
    url: https://firecrawl.dev/support
    email: support@firecrawl.dev
servers:
  - url: https://api.firecrawl.dev/v2
security:
  - bearerAuth: []
paths:
  /search/research/papers:
    get:
      tags:
        - Research
      summary: Search papers
      operationId: researchSearchPapers
      parameters:
        - name: query
          in: query
          required: true
          description: Natural-language paper search query.
          schema:
            type: string
            minLength: 1
        - name: k
          in: query
          required: false
          description: Maximum number of ranked papers to return.
          schema:
            type: integer
            minimum: 1
            maximum: 500
            default: 40
        - name: authors
          in: query
          required: false
          description: >-
            Author substring filter. Repeat or pass a comma-separated value; all
            filters must match.
          schema:
            type: string
        - name: categories
          in: query
          required: false
          description: >-
            Paper category filter. Repeat or pass a comma-separated value; all
            filters must match.
          schema:
            type: string
        - name: from
          in: query
          required: false
          description: Inclusive lower bound on created/updated date.
          schema:
            type: string
            format: date
        - name: to
          in: query
          required: false
          description: Inclusive upper bound on created/updated date.
          schema:
            type: string
            format: date
        - name: sort
          in: query
          required: false
          description: >-
            Result order. `relevance` (default) returns the most relevant papers
            first. `date_desc` returns the newest papers among the most relevant
            matches, newest first by created date, with undated papers last. It
            does not list every paper in a date range; use `from` and `to` for
            that.
          schema:
            type: string
            enum:
              - relevance
              - date_desc
            default: relevance
      responses:
        '200':
          description: Ranked paper results.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ResearchSearchPapersResponse'
              example:
                success: true
                results:
                  - paperId: '2014215642691656232'
                    primaryId: arxiv:2105.05233
                    ids:
                      arxiv:
                        - '2105.05233'
                    title: Diffusion Models Beat GANs on Image Synthesis
                    abstract: >-
                      We show that diffusion models can achieve image sample
                      quality superior to the current state-of-the-art
                      generative models...
                    authors:
                      - Prafulla Dhariwal
                      - Alex Nichol
                    createdDate: '2021-05-11'
                    updateDate: '2021-06-01'
                    score: 0.0163934
        '400':
          description: Invalid request
        '401':
          description: Missing or invalid bearer token
        '429':
          description: Rate limit exceeded
        '500':
          description: Internal server error
      security:
        - bearerAuth: []
components:
  schemas:
    ResearchSearchPapersResponse:
      type: object
      required:
        - success
        - results
      properties:
        success:
          type: boolean
        results:
          type: array
          items:
            $ref: '#/components/schemas/ResearchPaperResult'
    ResearchPaperResult:
      type: object
      required:
        - paperId
        - primaryId
        - title
        - abstract
        - score
      properties:
        paperId:
          type: string
          description: >-
            Canonical paper id, or web:<url> for SERP-discovered display
            results.
        primaryId:
          type: string
          description: >-
            Preferred cite/fetch id such as arxiv:<id>, pmid:<id>, pmcid:<id>,
            or doi:<id>.
        ids:
          $ref: '#/components/schemas/ResearchIdMap'
        title:
          type: string
        abstract:
          type: string
        authors:
          type: array
          items:
            type: string
          description: >-
            First 20 author names. GET /search/research/papers/{id} returns the
            full list.
        createdDate:
          type: string
          format: date
          description: Creation date, YYYY-MM-DD.
        updateDate:
          type: string
          format: date
          description: Last update date, YYYY-MM-DD.
        score:
          type: number
          format: double
        signals:
          $ref: '#/components/schemas/ResearchPaperSignals'
    ResearchIdMap:
      type: object
      description: Source identifiers grouped by namespace.
      additionalProperties:
        type: array
        items:
          type: string
      example:
        arxiv:
          - '2105.05233'
    ResearchPaperSignals:
      type: object
      required:
        - structural
        - semantic
        - articleRank
        - seedOverlap
      properties:
        structural:
          type: number
          format: double
          description: Raw structural graph signal.
        semantic:
          type: number
          format: double
          description: Semantic score from the intent search.
        articleRank:
          type: number
          format: double
          description: Structural expansion article-rank score.
        seedOverlap:
          type: integer
          minimum: 0
          description: Number of distinct seeds connected to this candidate.
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
