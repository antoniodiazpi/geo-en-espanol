# Qué dice la investigación sobre GEO (diciembre de 2026)

Resumen de lo que dicen los papers académicos y los estudios con datos publicados entre 2023 y diciembre de 2026. Cada afirmación lleva su fuente. Aquí solo entra lo que se ha podido comprobar en la fuente original o en su ficha de arXiv. Si algo no se pudo confirmar, se ha dejado fuera.

## Antes de leer: cuánto fiarse

- **Papers.** Muchos son preprints de arXiv, todavía sin revisión por pares. Varios prueban motores simulados, en inglés o con páginas de software B2B. Cuando un paper sí se ha publicado en un congreso, se indica.
- **Estudios de empresas** (Ahrefs, Seer, SparkToro…). Usan muestras enormes, pero quien los firma vende herramientas de SEO o GEO, y casi todos miden **correlaciones**, no causas.
- **Los motores cambian cada mes.** Un resultado de 2024 puede no valer hoy: en ChatGPT, cada versión del modelo busca y elige fuentes de forma distinta (Jiang et al., 2026).

## Las ocho conclusiones más sólidas

### 1. Sin recuperación no hay cita

Antes de citarte, la IA tiene que encontrar tu página con sus propias búsquedas. En un análisis de 468.037 citas, lo que buscaba el motor explicaba en torno al 32 % de la variación en las citas, frente al 2,8 % de los rasgos de la página. Todas las páginas citadas las había recuperado antes la propia búsqueda del modelo (Chen y Koudas, 2026).

C-SEO Bench, presentado en NeurIPS 2025, llegó a lo mismo por otro camino: las técnicas de SEO clásico, que mejoran la posición de un documento en la búsqueda, funcionaron mejor que las de "SEO conversacional".

- En ChatGPT, las páginas que su búsqueda recupera más a menudo son también las que más cita. Desde fuera es difícil saber qué recupera: los resultados de Google y los de la API de OpenAI, juntos, solo coincidían con una cuarta parte de las URL que citaba (Jiang et al., 2026).
- ChatGPT tiene su propio índice, y es más pequeño que el de Google. En unas 770 webs, Googlebot hizo unas diez veces más peticiones que OAI-SearchBot entre abril y octubre de 2026 (Ahrefs).
- Ser citado tarda. De unas 220.000 páginas nuevas en inglés, seguidas durante 220 días, ChatGPT citó el 0,87 %, con una mediana de 76 días hasta la primera cita. En el mismo tiempo, el 6,26 % entró en el top 100 de Google, con una mediana de 28 días (Ahrefs, 2026).
- Bloquear a los bots de búsqueda es raro, pero pasa: alrededor del 5,5 % de unos 140 millones de webs bloquea OAI-SearchBot en su robots.txt (Ahrefs, datos de 2026). En 569 webs de startups, solo el 0,5 % bloqueaba algún bot de búsqueda con IA, y el 82 % no nombraba a ningún bot de IA (Mehri et al., 2026).

**Qué hacer:** acceso para los bots, HTML limpio y contenido que responda a las preguntas concretas en que la IA desglosa una búsqueda (ver [glosario](../glosario.md)). Y paciencia: una página nueva puede tardar meses en recibir su primera cita.

### 2. Ningún truco de GEO ha demostrado un efecto estable

Una revisión de 45 estudios publicados hasta julio de 2026 concluye que ninguna técnica ha mostrado un efecto causal estable en el tiempo y en varios motores a la vez, ni sobre la visibilidad ni sobre los clics (Martinez, 2026).

En C-SEO Bench, la mayoría de los métodos de "SEO conversacional" fueron ineficaces y muchos empeoraron la posición. Además, la ganancia se reduce a medida que más competidores aplican el mismo truco.

- **En la web real, lo de laboratorio se diluye.** LIVE-GEO publicó como páginas reales las descripciones de 80 marcas ficticias, reescritas con cinco técnicas de GEO. ChatGPT, Gemini y Grok coincidieron en qué producto recomendar primero solo en el 49–66 % de las marcas. Y ChatGPT cambiaba de favorito según el orden en que le llegaban las URL (Kong et al., 2026).
- **Si todos optimizan, nadie gana.** Cuando los huecos de cita de una respuesta ya están ocupados, el GEO no crea visibilidad: la reparte entre quienes compiten (Zhang, Wang y Li, 2026; es un resultado teórico).

**Qué hacer:** desconfía de quien venda una técnica de GEO con resultados garantizados.

### 3. Lo que mejor funciona en laboratorio: aportar pruebas

El paper que acuñó el término GEO (Aggarwal et al., KDD 2024) probó nueve formas de reescribir una página. Las tres mejores fueron citar fuentes, añadir citas textuales y añadir estadísticas: entre un 30 % y un 40 % más de visibilidad en la respuesta. Repetir palabras clave no funcionó, y las webs peor posicionadas fueron las que más ganaron.

Ojo: se probó con los motores de 2023, en parte simulados.

- Un paper de diciembre de 2026 llega a lo mismo con otro método: añadir material de apoyo funcionó un 7 % mejor que cambiar solo la presentación, y ganó en todos los motores probados (Zhang, Wang y Li, 2026).
- **Las pruebas tienen que ser reales.** En LIVE-GEO, un verificador automático encontró cifras que los datos del producto no respaldaban en todas las descripciones reescritas con la técnica de "añadir estadísticas" (Kong et al., 2026). Si una IA te ayuda a reescribir, revisa cada número.
- En ChatGPT, el 54 % de las páginas citadas tenía un pasaje que respondía la pregunta exacta, frente al 22 % de las que encontró y no citó (Ahrefs, 2026, unas 760 preguntas). Es una correlación.

**Qué hacer:** datos propios y verificables, citas de expertos con nombre, enlaces a tus fuentes y un pasaje que responda la pregunta exacta.

### 4. Lo que dicen de ti fuera de tu web pesa más que tu web

- Las IA citan sobre todo **medios ganados**, es decir, lo que terceros publican sobre una marca, y mucho menos la web de la propia marca (Chen, Wang, Chen y Koudas, 2025).
- En 75.000 marcas, las menciones de marca en otras webs se relacionaban con la visibilidad en AI Overviews tres veces más que los enlaces: 0,66 frente a 0,22 de correlación (Ahrefs, 2025).
- Las IA favorecen a las marcas que ya dominan su mercado: las del quintil superior se citan entre 1,4 y 2,8 veces más que la media. El sesgo ya está en la memoria del modelo, y buscar en la web no lo corrige del todo (Monaco, Lenti y Pierri, 2026).
- ChatGPT incluso añade a sus búsquedas las marcas que ya conoce (Chen y Koudas, 2026).
- **La excepción: cuando preguntan por ti.** En 4.000 preguntas sobre marcas, el 83 % de las respuestas de ChatGPT citaba la web de la propia marca, y el 70 % la citaba en primer lugar (Ahrefs, octubre de 2026).
- Google ya lo dice abiertamente: sus respuestas de IA recogen lo que se comenta en foros, reseñas, redes sociales y vídeos, y recomienda participar en esas conversaciones de forma auténtica. Pagar a gente para que hable bien de ti sin decirlo no lo es (Google, diciembre de 2026).

**Qué hacer:** prensa, reseñas, foros y vídeos de terceros; para una marca pequeña, es la única forma de entrar en la lista. Y que tu web responda con claridad a todo lo que se pregunta sobre ti: precios, condiciones, políticas.

### 5. Schema y llms.txt: sin efecto medible

- **Schema.** Ahrefs (2026) siguió 1.885 páginas que añadieron JSON-LD y las comparó con otras parecidas que no lo hicieron. Las citas en AI Mode y ChatGPT no cambiaron de forma apreciable. En una prueba de lectura directa, ChatGPT, Claude, Perplexity, Gemini y AI Mode extrajeron solo el texto visible e ignoraron el JSON-LD.
- **llms.txt.** El 97 % de los llms.txt publicados no recibió ni una petición en mayo de 2026 (Ahrefs). Google dice que su buscador no lo usa.
- **Lo que Google dice que puedes ignorar** (guía actualizada en diciembre de 2026): llms.txt y otros archivos "para IA", trocear el contenido en fragmentos pequeños (*chunking*), reescribir para la IA, buscar menciones artificiales y el schema especial.

**Qué hacer:** pon schema por el buscador, no por las IA. El llms.txt es opcional.

### 6. La frescura ayuda poco, y falsearla es manipulación

- Las páginas que citan los asistentes de IA son, de media, un 25,7 % más recientes que los resultados orgánicos. Aun así, la página citada media tiene casi tres años (Ahrefs).
- En ChatGPT, el 64 % de las páginas citadas que mostraban fecha se había publicado o actualizado en los últimos 12 meses, frente al 50 % de las que no citó (Ahrefs, 2026). Puede que las recientes, sencillamente, cubran mejor el tema.
- En un experimento, cambiar solo la fecha de publicación de un texto bastó para subirlo hasta 95 puestos en los rankings que hacen siete modelos de IA (Fang et al., SIGIR-AP 2025). Precisamente por eso, falsear fechas es manipulación.

**Qué hacer:** actualiza de verdad las páginas que ya te traen citas, y cambia la fecha solo cuando cambies el contenido.

### 7. Que te citen no es que te visiten

- Con un resumen de IA en pantalla, la gente hizo clic en un resultado en el 8 % de las visitas, frente al 15 % sin resumen. En el enlace citado dentro del resumen solo clicó el 1 % (Pew Research Center, 2025, 68.879 búsquedas).
- El CTR de la primera posición fue un 58 % menor con AI Overview (Ahrefs, diciembre de 2025 frente a diciembre de 2023).
- En Francia, las AI Overviews llegaron el 22 de julio de 2026. Tres meses después, las búsquedas con AI Overview habían perdido un 24,4 % neto de CTR frente a las que no la tenían, y ninguna posición se libró (Ahrefs, 31.612 palabras clave, de junio a octubre de 2026). En los primeros nueve días, la caída ya era del 23,1 %. Es lo más parecido que hay a lo que vivió España, donde llegaron en marzo de 2025.
- Aun así, aparecer dentro del resumen ayuda: las marcas citadas en la AI Overview tuvieron más del doble de CTR que las no citadas (Seer Interactive, 2026).
- El tráfico que mandan los asistentes de IA sigue siendo pequeño: el 0,60 % de las visitas en noviembre de 2026, frente al 26,57 % de los buscadores (Ahrefs, 126.535 webs).
- Pero esas pocas visitas pueden valer más. En las tiendas online de EE. UU., las visitas que llegaban desde una IA convirtieron un 72 % mejor que el resto en el Cyber Monday de 2026, frente al 17 % de ventaja de un año antes. Y el tráfico desde la IA creció un 91 % (Adobe, más de un billón de visitas a tiendas de EE. UU.). Adobe vende herramientas de analítica, y son datos de comercio en EE. UU.: no tienen por qué valer para otros sectores ni para España.
- Desde diciembre de 2026 puedes comprobarlo con tus propios datos: Search Console muestra clics y CTR de las AI Overviews y del AI Mode.

### 8. Medir una vez no sirve

- La misma pregunta casi nunca recibe la misma respuesta. La probabilidad de que dos respuestas de ChatGPT, Claude o Google AI recomienden la misma lista de marcas fue inferior a 1 entre 100 (SparkToro y Gumshoe, 2026, 2.961 consultas).
- La Universidad de St. Gallen recomienda tratar la visibilidad como una distribución. Su recomendación: al menos 7 repeticiones por prompt y día para medir marcas, y 8 para medir qué fuentes se citan (Schulte, Bleeker y Kaufmann, 2026).
- Las citas van y vienen. Según la herramienta de IA, entre el 50 % y el 83 % de las citas había desaparecido al día siguiente, pero unas tres cuartas partes de las perdidas volvieron en un plazo de 20 días (Ahrefs, octubre de 2026, unas 37.500 citas en cinco herramientas). Su consejo: cuenta en cuántos de los últimos siete días te citaron.
- Las cifras de herramientas distintas casi nunca se pueden comparar: cada una promedia sobre prompts, días, motores y repeticiones distintos. Para separar el ruido de un cambio real hacen falta al menos dos repeticiones de cada prompt en cada medición (Mehri et al., 2026).

**Qué hacer:** sigue el [método de medición](../prompts/medicion-citas-ia.md), que ya pide repetir cada prompt.

## En español: lo que sabemos

No se ha encontrado ningún paper de GEO centrado en el español. Es un hueco: si investigas en esto, hay sitio. Lo que sí hay son estudios multilingües con el español dentro.

- **El idioma de la pregunta manda.** Los sistemas que buscan y citan prefieren documentos en el idioma de la pregunta y, además, en inglés. A veces citan un documento en inglés menos relevante antes que uno relevante en otro idioma (Ki et al., 2025; Park y Lee, 2025).
- **ChatGPT puede buscar en inglés aunque le preguntes en otro idioma.** Con preguntas en chino, las versiones Instant 5.3 y 5.5 de ChatGPT buscaron solo en inglés en el 67–70 % de los casos; la versión 5.2 buscaba casi siempre en los dos idiomas (Jiang et al., 2026). No se ha medido en español, pero es otra razón para medir en lugar de suponer.
- **El idioma elige el mercado.** En un estudio piloto con ChatGPT, el idioma de la pregunta decidía qué proveedores nacionales aparecían, y el país desde el que se preguntaba decidía de qué mercado. Los dos efectos eran independientes (Zatuchin, 2026; pocas pruebas, tómalo como indicio).
- **Dónde preguntas cambia la respuesta.** En 31.200 respuestas, ChatGPT adaptaba sus fuentes a la ubicación que le daba la aplicación, hasta el nivel de ciudad, e ignoraba desde qué red se preguntaba. Gemini hacía lo contrario: seguía el país de la conexión y cambiaba la mayoría de sus fuentes, incluso en preguntas que no dependían del lugar. Las empresas recomendadas cambiaban con las fuentes (Chen y Koudas, 2026; probado con ciudades de EE. UU. y de otros países de habla inglesa).
- **Las webs de países hispanohablantes salen poco.** En una auditoría de 15.942 citas de ChatGPT, Perplexity y AI Overviews sobre salud mental, solo el 11,3 % de las citas para preguntas en español procedía de países donde el español es lengua oficial (Nguyen et al., 2026).
- **México va muy por delante de España en AI Overviews:** aparecen en el 49,4 % de las búsquedas analizadas en México y en el 24,7 % en España (Ahrefs, 2026, 217 millones de consultas).
- **Las IA se equivocan también en español.** En el estudio de la UER y la BBC con 22 medios públicos de 18 países, el 45 % de las respuestas sobre noticias tenía al menos un problema importante y el 31 % fallaba en las fuentes. El resultado fue parecido en los 14 idiomas (octubre de 2025).

**Qué hacer:** publica en español, consigue menciones en medios en español de cada país al que te diriges y mide con prompts en español, desde ese país.

## Lo que la evidencia no respalda

- Que el llms.txt aumente la visibilidad.
- Que el schema haga que las IA te citen.
- Que el contenido largo se cite más: la correlación entre número de palabras y citas fue de 0,04 (Ahrefs).
- Que poner la respuesta en la primera frase te dé más citas en ChatGPT: en una muestra de octubre y noviembre de 2026, las páginas citadas y las descartadas empezaban sus secciones con la respuesta igual de a menudo (Ahrefs). Hazlo por tus lectores, no por la cita.
- Que estar en el top 10 de Google garantice la cita. Solo el 38 % de las citas de las AI Overviews vino del top 10 en 2026 (Ahrefs, con un método distinto al de 2025).
- Que una "posición en ChatGPT" sacada de una sola respuesta signifique algo.
- Que el tráfico de IA esté sustituyendo al de Google.
- Que haya una técnica de GEO que funcione siempre y en todos los motores.

## Funcionan, pero no las uses

Varios papers demuestran que se puede manipular a los buscadores con IA, y algunos lo han visto ya fuera del laboratorio:

- texto oculto optimizado para que un producto salga primero (Kumar y Lakkaraju, 2024);
- instrucciones inyectadas en la página (Pfrommer et al., EMNLP 2024);
- desacreditar a la competencia (Nestaas, Debenedetti y Tramèr, ICLR 2025);
- fechas falsas (Fang et al., 2025);
- una sola mención de marca camuflada dentro de un artículo ajeno (Kriplani y Wang, 2026);
- publicar en plataformas abiertas que las IA citan mucho: 8 de 10 buscadores con IA citaron un concepto inventado en siete días o menos, y un servicio de GEO de 14 dólares logró que uno de ellos citara sus publicaciones en una hora (Liu et al., 2026);
- redes de pago que publican artículos promocionales en webs de contenido de usuarios: una sola red, en China, estaba detrás de entre el 4,5 % y el 20 % de las páginas citadas por nueve motores de EE. UU. y China (Tang et al., 2026).

Son prácticas engañosas, los motores las persiguen y, si las usa todo el mundo, empeoran las respuestas para todos. Google recuerda que sus funciones de IA usan los mismos sistemas contra el spam que su buscador, y los papers ya proponen defensas (Zhang, Wang y Li, 2026). Se citan aquí para que sepas reconocerlas, no para aplicarlas.

## Fuentes

### Papers

- Aggarwal, P. et al. (2024). *GEO: Generative Engine Optimization*. KDD 2024. https://arxiv.org/abs/2311.09735
- Puerto, H. et al. (2025). *C-SEO Bench: Does Conversational SEO Work?* NeurIPS 2025 (Datasets and Benchmarks). https://arxiv.org/abs/2506.11097
- Chen, M., Wang, X., Chen, K. y Koudas, N. (2025). *Generative Engine Optimization: How to Dominate AI Search*. Preprint. https://arxiv.org/abs/2509.08919
- Chen, M. y Koudas, N. (2026). *What Drives AI Citations? Content, Retrieval and Model Knowledge in Generative Engine Optimization (GEO)*. Preprint. https://arxiv.org/abs/2610.15033
- Chen, M. y Koudas, N. (2026). *Location, Location, Generation: Where You Ask Matters for Generative Engine Optimization*. Preprint. https://arxiv.org/abs/2610.24081
- Jiang, Y. et al. (2026). *Understanding ChatGPT Citations: Evidence from Production Web Search Across Model Generations*. Preprint. https://arxiv.org/abs/2610.15382
- Kong, R. et al. (2026). *Do GEO Gains Survive the Live Web? Evaluating In-the-Wild Visibility Gains of Generative Engine Optimization via LIVE-GEO*. Preprint. https://arxiv.org/abs/2611.01126
- Zhang, L., Wang, J. y Li, B. (2026). *Who Gets Cited? A Game-Theoretic Approach to Generative Engine Optimization*. Preprint. https://arxiv.org/abs/2612.00972
- Martinez, O. (2026). *Optimizing Visibility in Generative Engines: A Critical Survey of Generative Engine Optimization (2023–2026)*. Preprint. https://arxiv.org/abs/2607.14035
- Monaco, G., Lenti, J. y Pierri, F. (2026). *The Popular Get More Popular: Auditing Brand Bias in Generative Search*. Preprint. https://arxiv.org/abs/2611.07614
- Schulte, J., Bleeker, M. y Kaufmann, P. (2026). *Don't Measure Once: Measuring Visibility in AI Search (GEO)*. Preprint. https://arxiv.org/abs/2604.07585
- Mehri, S. et al. (2026). *Measuring AI Search Visibility for AEO and GEO: What Citation Metrics from ChatGPT, Google AI Overviews and Perplexity Measure*. Preprint. https://arxiv.org/abs/2611.36697
- Mehri, S. et al. (2026). *AI Crawler Access for AEO and GEO: How Startup Websites Treat AI Search and AI Training Crawlers in robots.txt*. Preprint. https://arxiv.org/abs/2611.36714
- Fang, H. et al. (2025). *Do Large Language Models Favor Recent Content? A Study on Recency Bias in LLM-Based Reranking*. SIGIR-AP 2025. https://arxiv.org/abs/2509.11353
- Ki et al. (2025). *Linguistic Nepotism: Trading-off Quality for Language Preference in Multilingual RAG*. Preprint. https://arxiv.org/abs/2509.13930
- Park y Lee (2025). *Investigating Language Preference of Multilingual RAG Systems*. Findings of ACL 2025. https://arxiv.org/abs/2502.11175
- Nguyen, P. A. et al. (2026). *Sources of Truth: A Multi-Platform, Multilingual Audit of Citations in AI Mental Health Information Queries*. Preprint. https://arxiv.org/abs/2609.00319
- Zatuchin, D. (2026). *The Language of the Question Selects the Market*. Preprint, estudio piloto. https://arxiv.org/abs/2608.30052
- Kumar, A. y Lakkaraju, H. (2024). *Manipulating Large Language Models to Increase Product Visibility*. Preprint. https://arxiv.org/abs/2404.07981
- Pfrommer, S. et al. (2024). *Ranking Manipulation for Conversational Search Engines*. EMNLP 2024. https://arxiv.org/abs/2406.03589
- Nestaas, F., Debenedetti, E. y Tramèr, F. (2025). *Adversarial Search Engine Optimization for Large Language Models*. ICLR 2025. https://arxiv.org/abs/2406.18382
- Kriplani, S. y Wang, H. (2026). *Characterizing Adversarial GEO via Implicit Brand Injection*. Preprint. https://arxiv.org/abs/2611.04005
- Liu, Q. et al. (2026). *From Public Posts to AI-Search Citations: Measuring the Fragility of AI Search*. Preprint. https://arxiv.org/abs/2610.11932
- Tang, S. et al. (2026). *GEOHunter: Mapping a Generative Engine Optimization Network in the Wild*. Preprint. https://arxiv.org/abs/2611.26564

### Estudios con datos

- Pew Research Center (2025). Los usuarios de Google hacen menos clic cuando aparece un resumen de IA. https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/
- UER y BBC (2025). *News Integrity in AI Assistants*. https://www.ebu.ch/research/open/report/news-integrity-in-ai-assistants
- Ahrefs (2026). Caída del CTR con AI Overviews, actualización. https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/
- Ahrefs (2026). Impacto de las AI Overviews en Francia, primeros nueve días. https://ahrefs.com/blog/ai-overviews-france-impact/
- Ahrefs (2026). AI Overviews en Francia, tres meses después. https://ahrefs.com/blog/ai-overviews-ctr-france/
- Ahrefs (2026). AI Overviews por país, 217 millones de consultas. https://ahrefs.com/blog/ai-overviews-international/
- Ahrefs (2026). Schema y citas en IA. https://ahrefs.com/blog/schema-ai-citations/
- Ahrefs (2026). Estudio de llms.txt en 137.000 dominios. https://ahrefs.com/blog/llmstxt-study/
- Ahrefs (2025). Correlaciones de visibilidad de marca en IA, 75.000 marcas. https://ahrefs.com/blog/ai-brand-visibility-correlations/
- Ahrefs. Frescura del contenido citado por IA. https://ahrefs.com/blog/fresh-content/
- Ahrefs. Contenido corto frente a largo en AI Overviews. https://ahrefs.com/blog/short-vs-long-content-in-ai-overviews/
- Ahrefs (2026). Citas de AI Overviews y top 10. https://ahrefs.com/blog/ai-overview-citations-top-10/
- Ahrefs (2026). Bots de IA que más bloquean unos 140 millones de webs. https://ahrefs.com/blog/ai-bot-block-rates/
- Ahrefs (2026). De dónde saca ChatGPT su información, 4.000 preguntas. https://ahrefs.com/blog/where-does-chatgpt-get-its-information/
- Ahrefs (2026). Estabilidad de las citas en IA, unas 37.500 citas. https://ahrefs.com/blog/how-stable-are-ai-citations/
- Ahrefs (2026). Cómo conseguir que ChatGPT te cite: índice propio, páginas nuevas, respuestas directas y frescura. https://ahrefs.com/blog/how-to-get-cited-by-chatgpt/
- Ahrefs (2026). Tráfico de IA frente a buscadores (se actualiza cada mes). https://ahrefs.com/benchmarks/ai-vs-search
- Seer Interactive (2026). Impacto de las AI Overviews en el CTR. https://www.seerinteractive.com/insights/aio-impact-on-google-ctr-2026-update
- SparkToro y Gumshoe (2026). Consistencia de las recomendaciones de marcas de las IA. https://sparktoro.com/blog/2026/01/
- Adobe (2026). Cyber Monday 2026: tráfico y conversión desde la IA en tiendas de EE. UU. https://news.adobe.com/news/2026/12/us-cyber-monday-hits-record

### Fuentes oficiales

- Google (diciembre de 2026). *How to be heard within the AI search conversation*. https://developers.google.com/search/blog/2026/12/the-ai-search-conversation
- Google. Guía para optimizar para las funciones de IA generativa de la Búsqueda. https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Microsoft Advertising (diciembre de 2026). *GEO in 2026: What's changed, what still works*. https://about.ads.microsoft.com/en/blog/post/december-2026/geo-in-2026-whats-changed-what-still-works
