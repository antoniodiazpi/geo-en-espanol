# Novedades

Qué ha cambiado en el GEO desde la revisión anterior del repositorio. Cada punto enlaza a su fuente oficial; los cambios ya están aplicados en la checklist, las plantillas y el resumen de la investigación.

## Diciembre de 2026 (revisiones del 9 y del 19 de diciembre)

### Google

- **Search Console ya da clics de las respuestas de IA** (1 de diciembre). Los informes de IA generativa muestran clics y CTR, además de impresiones, para AI Overviews y AI Mode. El informe Insights añade, de forma gradual, grupos de consultas y tu cuota de impresiones en cada tema. Hay también informes de IA para tus cuentas de YouTube, Instagram, TikTok y X, y una vista conjunta de la web y esas cuentas. [Fuente](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)
- **Favoritos** (1 de diciembre). Sustituye a las "fuentes preferidas" y al "seguir" de Discover. Si un usuario marca tu web como favorita, tu contenido tiene más opciones de salir para esa persona, también como enlace destacado en AI Overviews y AI Mode. Puedes poner en tu web un botón para que te añadan, y para salir así en las funciones de IA tienes que estar incluido en ellas en Search Console. [Fuente](https://developers.google.com/search/docs/appearance/favorites)
- **Consejos oficiales para la búsqueda con IA** (1 de diciembre). Contenido que no sea "de manual", imágenes y vídeos, presencia en redes y participación auténtica en foros y reseñas. Google repite que sus funciones de IA se basan en los mismos sistemas que el buscador, así que el SEO de siempre sigue valiendo, se llame AEO, GEO o SEO. [Fuente](https://developers.google.com/search/blog/2026/12/the-ai-search-conversation)
- **Marca en los clics desde la IA, solo en el Reino Unido.** Allí, los enlaces de las funciones de IA llevan `googsrc=ai-uk`. En España y Latinoamérica esos clics siguen llegando como búsqueda normal. [Fuente](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic)
- **Actualizaciones.** Actualización principal de noviembre (del 10 al 24 de noviembre); otra anunciada para diciembre, centrada en preguntas largas y complejas y en resultados personalizados; y actualización contra el spam del 8 y 9 de diciembre. [Fuente](https://status.search.google.com/summary)

### OpenAI

- **Business Hub.** Puedes reclamar tu negocio en ChatGPT, corregir sus datos y ver, de los últimos 7 o 28 días, cuántas veces ChatGPT enlaza o cita tu web y cuántos clics te manda. Que puedas reclamarlo depende del país y del tipo de negocio. [Fuente](https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt)
- **Navegador en la nube.** El navegador con el que ChatGPT hace tareas por el usuario firma sus peticiones con Web Bot Auth. OpenAI explica cómo dejarlo pasar en Akamai, Cloudflare, HUMAN, Vercel y otros firewalls. [Fuente](https://developers.openai.com/commerce/agent-access)
- **Índice propio.** Un piloto con Cloudflare llevó cientos de millones de páginas nuevas al índice de búsqueda de OpenAI (15 de octubre). [Fuente](https://blog.cloudflare.com/cloudflare-openai-discovery-agentic-web/)

### Anthropic

- **Claude-Agent** (4 de noviembre). Es el navegador que Anthropic aloja para que Claude haga tareas por el usuario. Se identifica con el token Claude-Agent y sale de IP publicadas. Se gestiona aparte de los bots (ClaudeBot, Claude-User, Claude-SearchBot). [Fuente](https://support.claude.com/en/articles/18234133)

### Microsoft

- **Guía de GEO de Microsoft** (9 de diciembre). Lo básico del SEO sigue siendo la base: rastreo, indexación, sitemaps y enlaces. Los tres fallos que Microsoft ve una y otra vez son un robots.txt que bloquea lo que no debe, un CDN o un firewall que frena a Bingbot y un `noindex` puesto por error. Los agentes deciden con datos que puedan comprobar: pon cada afirmación con su condición al lado, deja lo importante en texto HTML y no solo en imágenes o PDF, y mantén al día precio, disponibilidad y plazo de entrega (IndexNow ayuda). Ya aplicado en la [checklist](checklist-geo.md). [Fuente](https://about.ads.microsoft.com/en/blog/post/december-2026/geo-in-2026-whats-changed-what-still-works)
- **Panel de citas de Microsoft Clarity.** Disponible desde mayo, pero no estaba en el repositorio. Es gratis y muestra cuántas veces citan tus páginas las respuestas que se apoyan en la búsqueda de Microsoft, qué páginas, con qué consultas y qué parte de tus visitas llega desde la IA. [Fuente](https://clarity.microsoft.com/blog/citations-now-generally-available/)
- **Transición de NOARCHIVE y NOCACHE** (15 de diciembre). Si los usas, Bing Webmaster Tools te deja fijar una preferencia temporal de grounding mientras pones las nuevas metaetiquetas. Plazo: 1 de marzo de 2027. [Fuente](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/)
- **Web IQ** (17 de noviembre). Es el servicio con el que Microsoft da búsqueda web a agentes de terceros, y ya está disponible para todos los clientes de Azure. Con `ai-grounding:disallowextended` te quedas fuera de él, pero sigues en Copilot. [Fuente](https://blogs.bing.com/webiq/2026/11/web-iq-is-now-broadly-available-build-better-agents-that-keep-up-with-the-world/)

### Estándares

- **Señal común de no entrenamiento.** El borrador del IETF tiene nueva versión (16 de noviembre). La sintaxis no cambia. [Fuente](https://datatracker.ietf.org/doc/draft-kelley-aipref-training-preference-signal/)

### Investigación y datos

- Nueve papers que no estaban en el repositorio (de octubre a diciembre), entre ellos uno que publica páginas reales para ver si el GEO de laboratorio funciona en la web real (LIVE-GEO) y otro sobre cómo la ubicación cambia lo que citan ChatGPT y Gemini. Resumidos en [datos/estado-de-la-investigacion.md](datos/estado-de-la-investigacion.md).
- **Francia, tres meses después:** las búsquedas con AI Overview pierden un 24,4 % neto de CTR (Ahrefs).
- **Tráfico de IA:** el 0,60 % de las visitas en noviembre, frente al 26,57 % de los buscadores (Ahrefs).
- **Pero convierte mejor:** en las tiendas online de EE. UU., las visitas desde la IA convirtieron un 72 % mejor que el resto en el Cyber Monday de 2026, frente al 17 % de 2025 (Adobe). [Fuente](https://news.adobe.com/news/2026/12/us-cyber-monday-hits-record)

## Noviembre de 2026 (revisión del 10 de noviembre)

- Señal común de no entrenamiento en robots.txt (`__usage_ai-training`), presentada el 30 de octubre.
- Bing separa el permiso de entrenamiento del de grounding a partir del 1 de febrero de 2027.
- Nuevos bots: Amzn-SearchBot (búsqueda de Amazon) y Google-Agent (el agente de Google).
- Anuncios de ChatGPT en España y en buena parte de Latinoamérica.
- Primer resumen de la investigación sobre GEO: [datos/estado-de-la-investigacion.md](datos/estado-de-la-investigacion.md).
