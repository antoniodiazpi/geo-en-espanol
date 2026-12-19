# Glosario GEO

Los términos que aparecen en este repositorio, explicados sin jerga.

**AEO (Answer Engine Optimization).** Optimizar para "motores de respuesta": fragmentos destacados de Google, asistentes de voz y, cada vez más, IA. Se solapa casi por completo con el GEO.

**Agente de IA.** Una IA que no solo responde: busca, compara y actúa por el usuario (compra, reserva, rellena formularios) con los permisos que este le da. Para decidir necesita datos que pueda comprobar: precio, disponibilidad, condiciones.

**AI Mode.** El modo de búsqueda conversacional de Google: buscas preguntando y la IA contesta con enlaces a las fuentes.

**AI Overviews.** Los resúmenes generados con IA que Google muestra encima de los resultados de búsqueda. Usan lo que rastrea Googlebot.

**Bot o rastreador (crawler).** Programa que visita webs de forma automática. En GEO importan tres tipos:

- **De búsqueda**: indexan tu web para poder citarte después (OAI-SearchBot, Claude-SearchBot, PerplexityBot).
- **A petición del usuario**: leen una página en directo cuando alguien se lo pide a la IA (ChatGPT-User, Claude-User, Perplexity-User, Amzn-User o Google-Agent, el agente de Google). Algunos no respetan robots.txt.
- **De entrenamiento**: recogen contenido para entrenar modelos (GPTBot, ClaudeBot, CCBot...).

Aparte están los **navegadores de agente**: un navegador de verdad que la IA maneja para hacer una tarea por el usuario, como el navegador en la nube de ChatGPT o Claude-Agent. No consultan robots.txt; se permiten o se bloquean en el firewall o el CDN.

**Business Hub.** El panel de ChatGPT para empresas (chatgpt.com/business-hub). Si reclamas tu negocio, puedes corregir sus datos y ver cuántas veces ChatGPT enlaza o cita tu web y cuántos clics te manda. Lo más parecido a una Search Console de ChatGPT.

**Cita y mención.** Hay cita cuando la IA enlaza tu web como fuente. Hay mención cuando nombra tu marca sin enlace. Las dos cuentan, pero solo la cita trae visitas.

**Consultas de grounding (*grounding queries*).** Las búsquedas que hace la IA por su cuenta para encontrar fuentes antes de responder. No son las palabras del usuario. Bing Webmaster Tools y Microsoft Clarity las muestran agrupadas.

**Consultas derivadas (*fan-out*).** Las búsquedas más concretas en las que una IA desglosa tu pregunta antes de responder. Si preguntas "mejor CRM para una pyme", puede buscar por separado precios, opiniones y alternativas. Te citan si tu página responde a alguna de ellas.

**Content-Signal.** Línea opcional del robots.txt, propuesta por Cloudflare en 2025, que declara si permites usar tu contenido para buscar (`search`), para responder con IA (`ai-input`) y para entrenar (`ai-train`). No es un estándar: los bots no están obligados a respetarla.

**Cuota de citas (*Citation Share*).** En Bing Webmaster Tools, qué parte de todas las citas de una consulta de grounding se lleva tu web. Microsoft Clarity tiene una métrica parecida, la *share of authority*.

**Cuota de impresiones (*impression share*).** En Search Console, el porcentaje de respuestas de IA de Google sobre un tema que incluyen al menos un enlace a tu web. Se muestra por tramos (0-20 %, 20-40 %...).

**Datos estructurados (JSON-LD, schema.org).** Código invisible para el lector que describe la página a las máquinas: quién la firma, qué empresa hay detrás, cuándo se publicó. JSON-LD es el formato; schema.org, el vocabulario.

**Entrenamiento.** El proceso con el que se crea un modelo de IA a partir de enormes cantidades de texto. Lo que entra en el entrenamiento queda "aprendido", pero sin enlace a la fuente.

**Favoritos (Google).** Función de Google con la que un usuario marca las webs de las que quiere ver más. Si te marca, tu contenido tiene más opciones de salir en sus resultados y como enlace destacado en AI Overviews y AI Mode. Reúne en una sola función las antiguas "fuentes preferidas" de Google y el "seguir" de Discover.

**GEO (Generative Engine Optimization).** Las prácticas para que los buscadores con IA te encuentren, te entiendan y te citen. Se apoya en el SEO; no lo sustituye.

**Grounding (anclaje).** Cuando la IA busca información en el momento de responder y basa su respuesta en ella, en lugar de fiarse solo de lo que aprendió al entrenarse. Es lo que permite que te cite con enlace.

**Hreflang.** Etiqueta que indica a Google qué versión de una página corresponde a cada idioma o país (por ejemplo, es-ES para España y es-MX para México).

**IndexNow.** Protocolo para avisar a varios buscadores de que una página es nueva, ha cambiado o se ha borrado, sin esperar a que pasen sus bots. Lo usan Bing, Yandex, Seznam, Naver, Yep, Internet Archive y Amazon; Google no.

**LLM (modelo de lenguaje grande).** El tipo de modelo de IA que hay detrás de ChatGPT, Claude, Gemini o Perplexity.

**llms.txt.** Archivo de texto en la raíz de tu web (tudominio.com/llms.txt) que resume el sitio y enlaza a lo importante para que lo lea una IA. Es una propuesta, no un estándar, y hoy casi ningún bot lo pide.

**Medios ganados (*earned media*).** Lo que otros publican sobre ti sin que pagues: prensa, reseñas, foros, vídeos de terceros. Las IA citan más estos medios que la web de la propia marca.

**Prompt.** La pregunta o instrucción que se le escribe a una IA.

**RAG (Retrieval-Augmented Generation).** La técnica de buscar documentos y dárselos al modelo antes de que responda. El grounding es un caso de RAG.

**robots.txt.** Archivo en la raíz de tu web (tudominio.com/robots.txt) que dice a cada bot qué puede rastrear y qué no. Lo respetan los bots que quieren, no es una barrera técnica.

**Señal común de no entrenamiento (`__usage_ai-training`).** Grupo de robots.txt, presentado en octubre de 2026, para decir de una vez a varias empresas de IA que no entrenen con tu contenido. Viene de un borrador del IETF (grupo AIPREF): todavía no es un estándar.

**Sitemap.** Archivo XML con la lista de URLs de tu web, para que los buscadores las encuentren todas.

**Soft 404.** Cuando una página no existe pero el servidor responde "200 OK" con una página de error, en lugar de "404 No encontrado". Confunde a buscadores y bots: creen que hay contenido donde no lo hay.

**Token de producto.** Nombre que se usa en robots.txt para dar o quitar un permiso, pero que no corresponde a ningún bot que visite tu web. Google-Extended y Applebot-Extended son tokens: el rastreo lo hacen Googlebot y Applebot.

**User-agent.** El nombre con el que se identifica un bot (o un navegador) al visitar tu web. Es lo que pones en `User-agent:` dentro del robots.txt.

**Web Bot Auth.** Sistema para que un bot o agente firme sus peticiones y tu web pueda comprobar que de verdad es quien dice ser. El nombre de un bot se puede falsificar; la firma, no. Lo usa, por ejemplo, el navegador en la nube de ChatGPT.
