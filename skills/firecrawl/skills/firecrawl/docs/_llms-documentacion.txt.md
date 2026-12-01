> Source: https://docs.firecrawl.dev/_llms/es/v2/documentacion.txt

# Firecrawl Docs: Spanish v2 Documentación

> Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else. Use Firecrawl for any question that needs current or sourced facts, like companies, people, laws, filings, papers, prices, or any page on the web. Connect through the MCP server, the CLI, the SDKs or the API, all with one key. In Alexandria, discover a data tool, check its inputs and price, then run it.

## Documentación

### Primeros pasos

- [Introducción](https://docs.firecrawl.dev/es/introduction.md): La API de contexto para agentes de IA. Busca en la web, haz scraping de cualquier página e interactúa con ella desde una sola API.
- [Firecrawl en ChatGPT y Codex](https://docs.firecrawl.dev/es/integrations/chatgpt-codex.md): Busca en la web, lee páginas y trabaja con datos web en tiempo real desde ChatGPT y Codex.
- [Firecrawl en Claude y Claude Code](https://docs.firecrawl.dev/es/quickstarts/claude-code.md): Busca en la web y lee páginas desde Claude o desde tu sesión de Claude Code.
- [Firecrawl en Claude Desktop y Cowork](https://docs.firecrawl.dev/es/quickstarts/claude-desktop.md): Conecta Firecrawl una sola vez y úsalo en el chat de Claude Desktop, en Cowork y en la pestaña Code.
- [Búsqueda web y scraping con MCP en Cursor](https://docs.firecrawl.dev/es/quickstarts/cursor.md): Añade scraping web y búsqueda a Cursor en 2 minutos
- [CLI](https://docs.firecrawl.dev/es/sdks/cli.md): Las skills de Firecrawl son una forma sencilla de que agentes de IA como Codex, Claude Code, Cursor y OpenCode usen Firecrawl a través de la CLI.
- [Guía avanzada de scraping](https://docs.firecrawl.dev/es/advanced-scraping-guide.md): Configura opciones de scraping, acciones del navegador, rastreo, mapeo y el endpoint del agente con todas las capacidades de la API de Firecrawl.

#### MCP

- [Primeros pasos](https://docs.firecrawl.dev/es/mcp-server.md): Configura Firecrawl MCP con acceso sin clave, inicio de sesión en la cuenta o una clave de API.
- [Para agentes](https://docs.firecrawl.dev/es/mcp-server/keyless.md): Los agentes pueden empezar a usarlo al instante, sin necesidad de una clave de API. Añade una clave de API para acceder a más capacidad de uso.
- [Para personas](https://docs.firecrawl.dev/es/mcp-server/oauth.md): Inicia sesión desde tu navegador.

#### Planes y facturación

- [Facturación](https://docs.firecrawl.dev/es/billing.md): Cómo funcionan la facturación, los créditos y los planes en Firecrawl
- [Límites de tasa](https://docs.firecrawl.dev/es/rate-limits.md): Límites de tasa para distintos planes y solicitudes de API
- [Créditos de socio](https://docs.firecrawl.dev/es/partner-credits.md): Cómo funcionan los créditos de socio de Firecrawl, incluidos los requisitos, la caducidad y los límites del plan

#### Empresas

- [Enterprise](https://docs.firecrawl.dev/es/enterprise.md): Planes Enterprise, seguridad y funciones de Firecrawl a gran escala
- [Descripción general de seguridad](https://docs.firecrawl.dev/es/security.md): Cómo protege Firecrawl tus datos: retención cero de datos, DPA, SSO, controles de acceso y residencia de datos, todo en un solo lugar para tu revisión de seguridad.
- [SSO y SCIM](https://docs.firecrawl.dev/es/features/sso.md): Configura el inicio de sesión único (SSO) y la sincronización de directorio SCIM para que tu equipo inicie sesión a través de tu provider de identidad y el acceso de los usuarios se mantenga sincronizado con tu directorio.
- [Restricciones de IP](https://docs.firecrawl.dev/es/features/ip-restrictions.md): Restringe las claves de API de tu equipo a una lista de permitido de direcciones IP o rangos CIDR, para que solo funcionen desde redes aprobadas. Aplicadas en el servidor.
- [Restricciones de claves](https://docs.firecrawl.dev/es/features/key-restrictions.md): Restringe una clave de API individual a formatos de salida y endpoints específicos. Se aplica del lado del servidor, sin que una solicitud pueda omitirlo.
- [Protección contra amenazas](https://docs.firecrawl.dev/es/features/threat-protection.md): Bloquea solicitudes a URL riesgosas en todos los endpoints mediante una política controlada por tu organización. Se aplica en el servidor.
- [Registro de auditoría SIEM](https://docs.firecrawl.dev/es/features/siem.md): Envía un evento de auditoría estructurado a tu propio SIEM por cada scraping que realiza tu equipo, comenzando con Microsoft Sentinel. Entrega del lado del servidor.

### Endpoints principales

#### Búsqueda

- [Búsqueda](https://docs.firecrawl.dev/es/features/search.md): Busca en la web y obtén el contenido completo de los resultados
- [Highlights de búsqueda](https://docs.firecrawl.dev/es/features/search-highlights.md): Devuelve pasajes relevantes para la consulta en lugar de descripciones simples del sitio web
- [Índice de investigación](https://docs.firecrawl.dev/es/features/research.md): Busca artículos, lee pasajes de artículos y encuentra trabajos relacionados
- [Índice para desarrolladores](https://docs.firecrawl.dev/es/features/developer.md): Busca issues, pull requests fusionadas, archivos README de repositorios y sitios de documentación seleccionados
- [Government Index](https://docs.firecrawl.dev/es/features/gov.md): Busca leyes, reglamentos, códigos, sentencias judiciales y otras publicaciones gubernamentales

#### Scraping

- [extracción de datos web](https://docs.firecrawl.dev/es/features/scrape.md): Convierte cualquier URL en markdown limpio o datos estructurados
- [Scraping más rápido](https://docs.firecrawl.dev/es/features/fast-scraping.md): Acelera tus scrapes un 500% con el parámetro maxAge
- [Raspado en lote](https://docs.firecrawl.dev/es/features/batch-scrape.md): Raspar múltiples URL en un solo trabajo por lotes
- [Modo JSON - Resultado estructurado](https://docs.firecrawl.dev/es/features/llm-extract.md): Extrae datos estructurados de páginas mediante LLM
- [Seguimiento de cambios](https://docs.firecrawl.dev/es/features/change-tracking.md): Detecta y supervisa cambios en el contenido web entre ejecuciones de scraping
- [Modo mejorado](https://docs.firecrawl.dev/es/features/enhanced-mode.md): Usa proxies mejorados para realizar scraping fiable en sitios complejos
- [Modo de bloqueo](https://docs.firecrawl.dev/es/features/lockdown.md): Modo de scraping solo desde caché para cumplimiento normativo y entornos con aislamiento de red. Sin tráfico saliente.
- [Redacción de PII](https://docs.firecrawl.dev/es/features/pii-redaction.md): Oculta la información de identificación personal en la salida de scraping y procesado
- [Proxies](https://docs.firecrawl.dev/es/features/proxies.md): Conoce los tipos de proxy, las ubicaciones y cómo Firecrawl selecciona proxies para tus solicitudes.
- [Análisis de documentos](https://docs.firecrawl.dev/es/features/document-parsing.md): Conoce las capacidades de análisis de documentos.

#### Monitorización

- [Monitoreo](https://docs.firecrawl.dev/es/features/monitoring.md): Programa comprobaciones periódicas, detecta cambios y recibe notificaciones por webhook o correo electrónico
- [Supervisión de páginas](https://docs.firecrawl.dev/es/features/monitoring-page.md): Supervisa URLs conocidas y recibe alertas cuando haya cambios significativos en la página
- [Supervisión de sitios web](https://docs.firecrawl.dev/es/features/monitoring-website.md): Rastrea un sitio web de forma programada y detecta cambios en todas las páginas descubiertas
- [Monitorización a escala de toda la web](https://docs.firecrawl.dev/es/features/monitoring-web-scale.md): Ejecuta búsquedas web siempre activas y envía alertas cuando aparezcan nuevos resultados coincidentes

#### Interacción / sandbox del navegador

- [Interact tras el scraping](https://docs.firecrawl.dev/es/features/interact.md): Interactúa con una página que has obtenido mediante prompts o ejecutando código.
- [sandbox del navegador](https://docs.firecrawl.dev/es/features/browser.md): Un sandbox del navegador seguro donde los agentes pueden interactuar con la web.

### Más

- [Alexandria](https://docs.firecrawl.dev/es/features/alexandria.md): La biblioteca de conocimiento para la superinteligencia
- [Procesar](https://docs.firecrawl.dev/es/features/parse.md): Convierte documentos — PDF, Word, Excel, PowerPoint y más — en markdown limpio, contenido por página, bloques de diseño y JSON estructurado
- [Mapa](https://docs.firecrawl.dev/es/features/map.md): Introduce un sitio web y obtén todas las URLs del sitio — extremadamente rápido
- [Rastrear](https://docs.firecrawl.dev/es/features/crawl.md): Rastrea recursivamente un sitio web y obtén contenido de cada página
- [Agent](https://docs.firecrawl.dev/es/features/agent.md): Recopila datos dondequiera que se encuentren en la web.

### Inicios rápidos

- [Go](https://docs.firecrawl.dev/es/quickstarts/go.md): Empieza a utilizar Firecrawl en Go. Haz scraping, busca e interactúa con datos web utilizando la API REST.
- [Rust](https://docs.firecrawl.dev/es/quickstarts/rust.md): Empieza a usar Firecrawl en Rust. Busca, haz scraping e interactúa con datos web con el SDK oficial.
- [Elixir](https://docs.firecrawl.dev/es/quickstarts/elixir.md): Comienza a utilizar Firecrawl en Elixir. Busca, haz scraping e interactúa con datos web con el SDK oficial.

#### Node.js

- [Node.js](https://docs.firecrawl.dev/es/quickstarts/nodejs.md): Empieza a utilizar Firecrawl en Node.js. Haz scraping, busca e interactúa con datos web utilizando el SDK oficial.
- [Next.js](https://docs.firecrawl.dev/es/quickstarts/nextjs.md): Usa Firecrawl con Next.js para hacer scraping, buscar e interactuar con datos web en tu aplicación React.
- [Express](https://docs.firecrawl.dev/es/quickstarts/express.md): Usa Firecrawl con Express para crear APIs que busquen, hagan scraping e interactúen con la web.
- [NestJS](https://docs.firecrawl.dev/es/quickstarts/nestjs.md): Usa Firecrawl con NestJS para crear servicios que realicen búsquedas, hagan scraping e interactúen con la web.
- [Fastify](https://docs.firecrawl.dev/es/quickstarts/fastify.md): Usa Firecrawl con Fastify para crear APIs de alto rendimiento que buscan, hacen scraping e interactúan con la web.
- [Hono](https://docs.firecrawl.dev/es/quickstarts/hono.md): Usa Firecrawl con Hono para crear API ligeras que hacen búsquedas, scraping e interactúan con la web, y que funcionan en cualquier lugar.
- [Bun](https://docs.firecrawl.dev/es/quickstarts/bun.md): Usa Firecrawl con Bun para crear servidores rápidos que busquen, hagan scraping e interactúen con la web.
- [Remix](https://docs.firecrawl.dev/es/quickstarts/remix.md): Usa Firecrawl con Remix para hacer scraping, buscar e interactuar con datos de la web en tu aplicación full-stack de React.
- [Nuxt](https://docs.firecrawl.dev/es/quickstarts/nuxt.md): Usa Firecrawl con Nuxt para hacer scraping, buscar e interactuar con datos web en tu aplicación de Vue.
- [SvelteKit](https://docs.firecrawl.dev/es/quickstarts/sveltekit.md): Usa Firecrawl con SvelteKit para hacer scraping, buscar e interactuar con datos web en tu aplicación Svelte.
- [Astro](https://docs.firecrawl.dev/es/quickstarts/astro.md): Usa Firecrawl con Astro para hacer scraping, buscar e interactuar con datos web en tu sitio enfocado en el contenido.
- [Mastra](https://docs.firecrawl.dev/es/quickstarts/mastra.md): Conecta Firecrawl con las herramientas y los agentes de Mastra para que puedan buscar, hacer scraping e interactuar con páginas web en tiempo real.

#### Serverless

- [Cloudflare Workers](https://docs.firecrawl.dev/es/quickstarts/cloudflare-workers.md): Usa Firecrawl con Cloudflare Workers para buscar, hacer scraping e interactuar con datos web en el edge.
- [Funciones de Vercel](https://docs.firecrawl.dev/es/quickstarts/vercel-functions.md): Usa Firecrawl con Funciones de Vercel para buscar, hacer scraping e interactuar con datos web en despliegues serverless.
- [Vercel Marketplace](https://docs.firecrawl.dev/es/quickstarts/vercel-marketplace.md): Instala Firecrawl desde Vercel Marketplace, vincúlalo a un proyecto y usa la `FIRECRAWL_API_KEY` inyectada en tu aplicación de Vercel.
- [AWS Lambda](https://docs.firecrawl.dev/es/quickstarts/aws-lambda.md): Usa Firecrawl con AWS Lambda para buscar, hacer scraping e interactuar con datos web en funciones sin servidor.
- [Supabase Edge Functions](https://docs.firecrawl.dev/es/quickstarts/supabase-edge-functions.md): Usa Firecrawl con Supabase Edge Functions para buscar, hacer scraping e interactuar con datos web desde el edge.
- [Deno Deploy](https://docs.firecrawl.dev/es/quickstarts/deno-deploy.md): Usa Firecrawl con Deno Deploy para buscar, hacer scraping e interactuar con datos web en el edge.

#### PHP

- [PHP](https://docs.firecrawl.dev/es/quickstarts/php.md): Empieza a utilizar Firecrawl en PHP. Realiza scraping, busca e interactúa con datos web mediante la API REST.
- [Laravel](https://docs.firecrawl.dev/es/quickstarts/laravel.md): Usa Firecrawl con Laravel para buscar, hacer scraping e interactuar con datos web mediante la API REST.

#### Ruby

- [Ruby](https://docs.firecrawl.dev/es/quickstarts/ruby.md): Empieza a usar Firecrawl en Ruby. Busca, haz scraping e interactúa con datos web mediante la API REST.
- [Rails](https://docs.firecrawl.dev/es/quickstarts/rails.md): Usa Firecrawl con Ruby on Rails para buscar, hacer scraping e interactuar con datos de la web mediante la API REST.

#### Python

- [Python](https://docs.firecrawl.dev/es/quickstarts/python.md): Empieza a utilizar Firecrawl en Python. Realiza scraping, búsquedas e interactúa con datos web con el SDK oficial.
- [FastAPI](https://docs.firecrawl.dev/es/quickstarts/fastapi.md): Usa Firecrawl con FastAPI para crear APIs asíncronas de scraping y búsqueda web en Python.
- [Django](https://docs.firecrawl.dev/es/quickstarts/django.md): Usa Firecrawl con Django para hacer scraping, buscar e interactuar con datos web en tu aplicación web en Python.
- [Flask](https://docs.firecrawl.dev/es/quickstarts/flask.md): Usa Firecrawl con Flask para crear APIs de scraping y búsqueda web en Python.

#### Java

- [Java](https://docs.firecrawl.dev/es/quickstarts/java.md): Comienza a usar Firecrawl en Java. Busca, haz scraping e interactúa con datos web utilizando el SDK oficial.
- [Spring Boot](https://docs.firecrawl.dev/es/quickstarts/spring-boot.md): Usa Firecrawl con Spring Boot para buscar, hacer scraping e interactuar con datos web con el SDK oficial de Java.

#### .NET

- [.NET](https://docs.firecrawl.dev/es/quickstarts/dotnet.md): Comienza a utilizar Firecrawl en .NET. Realiza scraping, búsquedas e interactúa con datos web con la API REST.
- [ASP.NET Core](https://docs.firecrawl.dev/es/quickstarts/aspnet-core.md): Usa Firecrawl con ASP.NET Core para buscar, hacer scraping e interactuar con la web mediante la API REST.

### Guías para desarrolladores

- [Plantillas Full‑Stack](https://docs.firecrawl.dev/es/developer-guides/examples.md): Explora ejemplos reales y tutoriales de Firecrawl

#### Guías de uso

- [Cómo elegir el extractor de datos](https://docs.firecrawl.dev/es/developer-guides/usage-guides/choosing-the-data-extractor.md): Compara /agent, /extract y /scrape (modo JSON) para escoger la herramienta adecuada para extraer datos estructurados
- [Verificación de actualidad y vigencia](https://docs.firecrawl.dev/es/developer-guides/usage-guides/verifying-freshness-and-liveness.md): Comprende la diferencia entre la actualidad del contenido y si el estado representado por una página sigue vigente

#### SDKs y frameworks para LLM

- [OpenAI](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/openai.md): Usa Firecrawl con OpenAI para dar a los flujos de trabajo de IA contexto web en tiempo real
- [Anthropic](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/anthropic.md): Usa Firecrawl con Claude para dotar a los flujos de trabajo de IA de contexto web en tiempo real
- [Gemini](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/gemini.md): Usa Firecrawl con Gemini de Google para dotar a los flujos de trabajo con IA de contexto web en tiempo real
- [Kit de desarrollo de agentes (ADK)](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/google-adk.md): Integra Firecrawl con el ADK de Google mediante MCP para flujos de trabajo avanzados de agentes
- [Fundamenta Gemini en Vertex AI con la búsqueda de Firecrawl](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/vertex-ai-grounding.md): Despliega un pequeño adaptador en Cloud Run para que Gemini en Vertex AI pueda fundamentar sus respuestas en los resultados de búsqueda de Firecrawl
- [Vercel AI SDK](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/vercel-ai-sdk.md): Herramientas de Firecrawl para Vercel AI SDK. Web scraping, búsqueda, interacción y rastreo para aplicaciones de IA.
- [LangChain](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/langchain.md): Usa Firecrawl con LangChain para dotar a los flujos de trabajo de IA de contexto web en tiempo real
- [LangGraph](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/langgraph.md): Integra Firecrawl con LangGraph para crear flujos de trabajo de agentes
- [LlamaIndex](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/llamaindex.md): Usa Firecrawl con LlamaIndex para aplicaciones RAG
- [Mastra](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/mastra.md): Usa Firecrawl con Mastra para crear flujos de trabajo de IA
- [ElevenAgents](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/elevenagents.md): Dales a los agentes de voz y chat de ElevenLabs acceso a la web en tiempo real con Firecrawl
- [Jev](https://docs.firecrawl.dev/es/developer-guides/llm-sdks-and-frameworks/jev.md): Usa Firecrawl para buscar y realizar una extracción de datos web de la web y obtener un contexto limpio; después, hazle a Jev de TypeSafe questions estructuradas sobre ese contexto para tomar decisiones rápidamente

#### Cookbooks

- [Cómo crear un asistente de investigación con IA usando Firecrawl y el AI SDK](https://docs.firecrawl.dev/es/developer-guides/cookbooks/ai-research-assistant-cookbook.md): Crea un asistente de investigación completo con IA con capacidades de web scraping y búsqueda
- [Crear un generador de guías de estilo de marca con Firecrawl](https://docs.firecrawl.dev/es/developer-guides/cookbooks/brand-style-guide-generator-cookbook.md): Genera guías de estilo de marca profesionales en PDF extrayendo sistemas de diseño de cualquier sitio web usando el formato de branding de Firecrawl

#### Plataformas y frameworks

- [Hermes Agent](https://docs.firecrawl.dev/es/integrations/hermes.md): Usa Firecrawl como backend predeterminado de búsqueda web y extracción en Hermes Agent
- [Replit](https://docs.firecrawl.dev/es/integrations/replit.md): Conector oficial de Replit para la búsqueda web, el scraping y la interacción con el navegador de Firecrawl
- [Lovable](https://docs.firecrawl.dev/es/integrations/lovable.md): Conecta Firecrawl con aplicaciones de Lovable para realizar scraping y rastreo web en tiempo real
- [Stripe Projects](https://docs.firecrawl.dev/es/integrations/stripe-projects.md): Aprovisiona una cuenta de Firecrawl, una clave de API y un plan desde la CLI de Stripe Projects
- [LangChain](https://docs.firecrawl.dev/es/integrations/langchain.md): Usa Firecrawl en LangChain como cargador de documentos o herramienta de agente.
- [LlamaIndex](https://docs.firecrawl.dev/es/integrations/llamaindex.md): Firecrawl se integra con LlamaIndex como lector de documentos.
- [CrewAI](https://docs.firecrawl.dev/es/integrations/crewai.md): Aprende a usar Firecrawl con CrewAI
- [Camel AI](https://docs.firecrawl.dev/es/integrations/camelai.md): Firecrawl se integra con Camel AI como cargador de datos.
- [Praison AI](https://docs.firecrawl.dev/es/integrations/praison.md): Haz scraping web con Firecrawl como herramienta de Praison AI
- [Neuron AI](https://docs.firecrawl.dev/es/integrations/neuron-ai.md): Busca en la web y lee páginas en formato Markdown desde agentes de Neuron AI en PHP
- [Dify](https://docs.firecrawl.dev/es/integrations/dify.md): Plugin oficial de Firecrawl para flujos de trabajo de Dify y sincronización de sitios web con bases de conocimientos
- [Langflow](https://docs.firecrawl.dev/es/integrations/langflow.md): Aprende a usar Firecrawl en Langflow
- [Flowise](https://docs.firecrawl.dev/es/integrations/flowise.md): Aprende a usar Firecrawl con Flowise
- [Zapier](https://docs.firecrawl.dev/es/integrations/zapier.md): Tutoriales oficiales y plantillas de integración de Zapier para automatizar con Firecrawl
- [Make](https://docs.firecrawl.dev/es/integrations/make.md): Integración oficial y automatización de flujos de trabajo para Firecrawl y Make
- [n8n](https://docs.firecrawl.dev/es/integrations/n8n.md): Aprende a usar Firecrawl con n8n para dotar a tus flujos de trabajo de IA de capacidades de búsqueda, scraping e interacción web.
- [Tines](https://docs.firecrawl.dev/es/integrations/tines.md): Usa las funciones de búsqueda, scraping, extracción, mapeo y rastreo de Firecrawl desde stories de Tines mediante actions HTTP Request
- [Pipedream](https://docs.firecrawl.dev/es/integrations/pipedream.md): Añade pasos de scraping, crawl, search, map y extracción de Firecrawl a los flujos de trabajo de Pipedream
- [Composio](https://docs.firecrawl.dev/es/integrations/composio.md): Usa las herramientas de Firecrawl en los flujos de trabajo de agentes de Composio

### Webhooks

- [Descripción general](https://docs.firecrawl.dev/es/webhooks/overview.md): Notificaciones en tiempo real para tus operaciones de Firecrawl
- [Tipos de eventos](https://docs.firecrawl.dev/es/webhooks/events.md): Referencia de eventos de webhook
- [Seguridad](https://docs.firecrawl.dev/es/webhooks/security.md): Verificar la autenticidad de los webhooks
- [Pruebas](https://docs.firecrawl.dev/es/webhooks/testing.md): Probar y depurar webhooks

### Casos de uso

- [Casos de uso](https://docs.firecrawl.dev/es/use-cases/overview.md): Proporciona a tus aplicaciones y agentes de IA contexto web en tiempo real
- [Plataformas de IA](https://docs.firecrawl.dev/es/use-cases/ai-platforms.md): Impulse asistentes de IA y permita que los clientes creen aplicaciones de IA
- [Enriquecimiento de leads](https://docs.firecrawl.dev/es/use-cases/lead-enrichment.md): Extrae y filtra leads de sitios web para impulsar tu pipeline de ventas
- [Plataformas SEO](https://docs.firecrawl.dev/es/use-cases/seo-platforms.md): Optimiza sitios web para asistentes de IA y motores de búsqueda
- [Investigación profunda](https://docs.firecrawl.dev/es/use-cases/deep-research.md): Crea herramientas de investigación con agentes y capacidades de búsqueda avanzada en la web

#### Ver más

- [Producto y comercio electrónico](https://docs.firecrawl.dev/es/use-cases/product-ecommerce.md): Supervisa precios y controla el inventario en sitios de comercio electrónico
- [Generación de contenido](https://docs.firecrawl.dev/es/use-cases/content-generation.md): Genera contenido con IA a partir de datos web, imágenes y noticias
- [Desarrolladores y MCP](https://docs.firecrawl.dev/es/use-cases/developers-mcp.md): Crea integraciones potentes con compatibilidad con Model Context Protocol
- [Inversión y finanzas](https://docs.firecrawl.dev/es/use-cases/investment-finance.md): Seguir empresas y extraer información financiera a partir de datos web
- [Inteligencia competitiva](https://docs.firecrawl.dev/es/use-cases/competitive-intelligence.md): Supervisa los sitios web de la competencia y detecta cambios en tiempo real
- [Migración de datos](https://docs.firecrawl.dev/es/use-cases/data-migration.md): Transfiere datos web de forma eficiente entre plataformas y sistemas
- [Observabilidad y monitoreo](https://docs.firecrawl.dev/es/use-cases/observability.md): Supervisa sitios web, controla la disponibilidad y detecta cambios en tiempo real

### Otros

- [Descripción general](https://docs.firecrawl.dev/es/dashboard.md): Descripción general del panel de control de Firecrawl y sus funciones clave
- [Depura Firecrawl con Ask](https://docs.firecrawl.dev/es/features/ask.md): Depura un trabajo fallido o cualquier problema de integración de Firecrawl con una API de soporte con agentes

### Contribuciones

- [Código abierto o Firecrawl Cloud](https://docs.firecrawl.dev/es/contributing/open-source-or-cloud.md): Elige entre autogestionar Firecrawl para controlar la infraestructura y Firecrawl Cloud para llegar a producción por la vía gestionada más rápida.
- [Configuración para colaboradores de Firecrawl](https://docs.firecrawl.dev/es/contributing/guide.md): Configura el entorno de desarrollo de la API de Firecrawl, verifica un scraping local y ejecuta el entorno de prueba del repositorio antes de contribuir.
- [Autoalojamiento de Firecrawl](https://docs.firecrawl.dev/es/contributing/self-host.md): Autoaloja Firecrawl con Docker Compose, verifica un scraping local, comprende las limitaciones del código abierto y prepara la infraestructura para producción.
