# Mis repositorios, ordenados por categoría

Cada programa con su repositorio. Las copias (forks) apuntan al proyecto original.

## 🔍 Ingeniería inversa y clonar apps

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| rea | Hace ingeniería inversa con agentes de IA, desde el comportamiento de una app hasta sus binarios. | [koriano1980/rea](https://github.com/koriano1980/rea) | [morluto/rea](https://github.com/morluto/rea) |
| replica-skill | Once skills gratis de Claude para analizar una app, reconstruirla y probarla. | [koriano1980/replica-skill](https://github.com/koriano1980/replica-skill) | [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) |

## 🛡️ Ciberseguridad

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| AiSOC | Centro de seguridad con IA: junta alertas y las clasifica con agentes. | [koriano1980/AiSOC](https://github.com/koriano1980/AiSOC) | [beenuar/AiSOC](https://github.com/beenuar/AiSOC) |
| geo-recon | Consulta la ubicación aproximada y la reputación de una IP desde la terminal. | [koriano1980/geo-recon](https://github.com/koriano1980/geo-recon) | [radioactivetobi/geo-recon](https://github.com/radioactivetobi/geo-recon) |
| RedTeam-Tools | Catálogo de referencia (no es un paquete instalable: el repo solo trae un README) con 150+ herramientas y recursos de red teaming / hacking ético, organizados por fases. Cada entrada enlaza al proyecto original; el autor lo marca como informativo y educativo. | [koriano1980/RedTeam-Tools](https://github.com/koriano1980/RedTeam-Tools) | [A-poc/RedTeam-Tools](https://github.com/A-poc/RedTeam-Tools) |

## 🌍 Mapas / OSINT

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| gods-eye-view | Globo 3D en el navegador con vuelos, barcos, satélites, cámaras y otros datos públicos en vivo. Se instala en tu Mac y corre en local. | [koriano1980/gods-eye-view](https://github.com/koriano1980/gods-eye-view) | [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) |

## 🔒 Seguridad / Claude Code

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| SkillSpector | Escáner de NVIDIA que revisa skills de agentes de IA (Claude Code y otros) en busca de vulnerabilidades o código malicioso antes de instalarlas. | [koriano1980/SkillSpector](https://github.com/koriano1980/SkillSpector) | [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) |
| Claude-BugHunter | Kit de skills para Claude Code (MIT, de un tercero, no de Anthropic) para bug bounty autorizado: metodología, patrones de reportes públicos ya divulgados y plantillas para redactar informes. El reel de Nino Director lo muestra como "kit abierto" para buscar fallas fáciles en programas que pagan (p. ej. Meta Bug Bounty). Solo se usa en activos en alcance, con cuentas de prueba propias; no garantiza un pago. Corre en la Mac mini M4 porque ya tiene Claude Code. Antes de instalarlo, conviene revisarlo con SkillSpector. | [koriano1980/Claude-BugHunter](https://github.com/koriano1980/Claude-BugHunter) | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) |

## 🗺️ Claude Code / Grafo de código

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| graphify | Convierte un repositorio (código, docs, SQL, configs y PDFs) en un grafo de conocimiento que Claude Code u otro agente consulta en vez de releer todo el proyecto. El código se analiza en local con tree-sitter, sin vector store ni cuenta. Es gratis y open-source (Apache 2.0) y corre en la Mac mini M4 (Python 3.11.5+ y uv). El producto alojado en [graphify.com](https://graphify.com) es aparte (Free hasta 3 repos; Pro desde USD 10/mes anual). | [koriano1980/graphify](https://github.com/koriano1980/graphify) | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) |

## 🧭 Claude Code / Equipo de agentes

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| ECC | Sistema open-source (MIT) de Affaan Mustafa, ganador de un hackathon de Anthropic: convierte Claude Code (y también Codex, Cursor, OpenCode y OpenClaw) en un equipo con 72 agentes, 328 skills, 99 comandos, memoria unificada, instintos que aprenden de cómo trabajas, y AgentShield para revisar la seguridad del harness. El kit local es gratis (`npx ecc-universal@2.2.3 setup`; hace falta Node.js 18+, Git y Claude Code 2.1+). Corre en la Mac mini M4 (macOS es plataforma soportada). ECC Pro / GitHub App para repos privados cuesta USD 19/asiento/mes; no hace falta para usarlo en local. Instálalo solo del repo oficial o de [ecc.tools](https://ecc.tools), hay copias falsas. | [koriano1980/ECC](https://github.com/koriano1980/ECC) | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| agency-agents | Catálogo open-source (MIT, de msitarzewski) de casi 300 agentes especialistas de IA (programadores, diseñadores, marketers, seguridad, etc.), cada uno con su personalidad, proceso y entregables. Se instalan en Claude Code, Cursor, Codex, Gemini CLI, OpenClaw y otros con `./scripts/install.sh --tool claude-code`, o con la app de escritorio (macOS, Linux, Windows): `brew install --cask msitarzewski/agency-agents/agency-agents`. Gratis. Es el que muestra el reel de Conec AI ("comenta Agency"): el recurso es público, no hace falta el DM. Corre en la Mac mini M4 y la MacBook Pro M4; no en el iPhone. | [koriano1980/agency-agents](https://github.com/koriano1980/agency-agents) | [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) |
| paperclip | Plataforma open-source (MIT, de Paperclip Labs) para coordinar un equipo de agentes de IA como si fueran una empresa: un CEO parte la meta, reparte tareas y tú ves el avance, el gasto y apruebas lo importante desde un solo panel. Funciona con OpenClaw, Claude Code, Codex, Cursor y otros. El programa es gratis y se corre en tu Mac (`npx paperclipai onboard --yes`; hace falta Node.js 24.11 o posterior). Los modelos de IA que uses sí pueden costar dinero. Corre en la Mac mini M4 y en la MacBook Pro M4. En el iPhone o el iPad no se instala el programa; puedes ver el panel en el navegador si está corriendo en una Mac. Sitio: [paperclip.ing](https://paperclip.ing). | [koriano1980/paperclip](https://github.com/koriano1980/paperclip) | [paperclipai/paperclip](https://github.com/paperclipai/paperclip) |

## 🛠️ Claude Code / Skills de ingeniería

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| skills | Colección oficial de Matt Pocock (MIT): skills pequeñas y componibles para Claude Code (también Codex, Copilot, Cursor y OpenCode). El flujo es entrevista → spec → tickets → código. La más usada es `/grill-me`: te interroga el plan hasta encontrar agujeros, sin escribir código. También trae `/to-spec`, `/to-tickets`, `/implement`, `/tdd` y `/grill-with-docs` (~27 skills). Gratis y open-source; se instala con `claude plugin install mattpocock-skills@claude-plugins-official` (se actualiza solo). Corre en la Mac mini M4 y en la MacBook Pro M4 porque ya tienen Claude Code. No pisa Graphify ni tu vault de Obsidian; no instales a la vez el plugin oficial y `npx skills` en el mismo agente, porque duplicaría las skills. | [koriano1980/skills](https://github.com/koriano1980/skills) | [mattpocock/skills](https://github.com/mattpocock/skills) |

## 🔌 Claude Code / Plugins del enchufe

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| FreeLLMAPI | Enrutador open-source (MIT) que junta los cupos gratis de 87 proveedores de LLM (1.313 endpoints) detrás de una sola API compatible con OpenAI y Anthropic. Si un proveedor se queda sin cupo, pasa al siguiente. El programa es gratis; tú pegas en el panel las claves de las cuentas gratis de cada proveedor (se quedan cifradas en tu Mac). Según su página, juntos suman unos 10.100 millones de tokens al mes. Hay app de escritorio para Mac Apple Silicon (macOS 12 o posterior): el DMG arm64 de la versión 0.16.64 está en [Releases](https://github.com/tashfeenahmed/freellmapi/releases/latest). Corre en la Mac mini M4 y en la MacBook Pro M4; después se apunta Claude Code (u OpenClaw) al enrutador local del menú de estado. Premium es opcional: USD 19/año o USD 49 de por vida, solo para que el catálogo de modelos se actualice el mismo día en vez de con unos 30 días de retraso. No hay app para iPhone. El autor lo marca para experimentación personal, no para producción. Sitio: [freellmapi.co](https://freellmapi.co). | [koriano1980/freellmapi](https://github.com/koriano1980/freellmapi) | [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) |
| ponytail | Plugin open-source (MIT) para Claude Code (también Codex, Cursor y otros) que hace que el agente escriba solo el código que hace falta: reutiliza lo que ya existe y no recorta validación, seguridad ni pruebas. En la prueba oficial del autor (39 tareas en Claude Code, Opus 5.5): −53 % de código, −41 % de tiempo, −26 % de costo y −45 % de tokens, con más lógica riesgosa cubierta por tests. Gratis; no pide una clave de API extra (usa la de Claude Code). Se instala con dos comandos dentro de Claude Code: `/plugin marketplace add DietrichGebert/ponytail` y `/plugin install ponytail@ponytail`. Hace falta Node.js en el PATH para los hooks. Corre en la Mac mini M4 y en la MacBook Pro M4. No hay app para iPhone. Sitio: [ponytail.dev](https://ponytail.dev). | [koriano1980/ponytail](https://github.com/koriano1980/ponytail) | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| claude-mem | Plugin open-source (Apache 2.0) que guarda lo que hace tu agente en cada sesión (en `~/.claude-mem`, en tu Mac) y se lo recuerda en la siguiente, sin que se lo expliques otra vez. Funciona con Claude Code, OpenClaw, Codex y otros. El motor local es gratis; el instalador abre una página en el navegador para elegir agentes. La generación de resúmenes usa un modelo: tu plan de Anthropic, una clave de OpenRouter o de Gemini, o el observador alojado (CMEM Pro desde USD 30/mes, de pago desde el primer día). Cloud Sync es opcional (USD 12/mes con prueba de 30 días sin tarjeta, o USD 99/año) para llevar la memoria entre dispositivos. Instalación recomendada: `npx claude-mem install` (el instalador comprueba Bun y uv; no uses `npm install -g claude-mem`, eso solo instala la librería). También se puede con `/plugin marketplace add thedotmack/claude-mem` y `/plugin install claude-mem`. Corre en la Mac mini M4 y en la MacBook Pro M4. No hay app nativa para iPhone. Precios: [cmem.ai/pricing](https://cmem.ai/pricing). | [koriano1980/claude-mem](https://github.com/koriano1980/claude-mem) | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) |
| Agent-Reach | CLI open-source (MIT) que le da a Claude Code, OpenClaw u otro agente acceso de solo lectura a YouTube, GitHub, Reddit, LinkedIn, X, Instagram y más, sin pagar la API de esas plataformas. Los canales por defecto (web, YouTube, GitHub, V2EX, Bilibili) no piden clave. Reddit y LinkedIn son opcionales y piden inicio de sesión. X, Facebook e Instagram son experimentales y usan tu sesión: conviene una cuenta aparte, como avisa el reel. Transcribir el audio de YouTube pide una clave de Groq o de OpenAI. Se instala con uv (no hay DMG; no instales el paquete `agent-reach` de PyPI, no es este proyecto): `uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip` y luego `agent-reach setup`. Corre en la Mac mini M4 y en la MacBook Pro M4. No hay app para iPhone. | [koriano1980/Agent-Reach](https://github.com/koriano1980/Agent-Reach) | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) |
| CLI-Anything | Generador open-source (Apache 2.0, del laboratorio HKUDS de la Universidad de Hong Kong) que le da a un agente de IA (Claude Code, OpenClaw, Codex, Cursor y otros) una línea de comandos propia para manejar cualquier programa, aunque no tenga MCP ni conector. Trae CLI-Hub (`pip install cli-anything-hub`), un catálogo de CLIs ya hechas que se instalan con `cli-hub install <nombre>`: GIMP, Blender, LibreOffice, FreeCAD, Audacity, OBS Studio, draw.io, Inkscape, Obsidian, n8n, Ollama y más. Para un programa que no esté en el catálogo, el plugin analiza su código y le arma su CLI (`/cli-anything <programa>` en Claude Code). Es el «CLI-Anything» del reel de Santiago Remedio (santiremedio, «Comenta CONTROL», DgvstMNBToU). Gratis; pide Python 3.10 o posterior. Para OpenClaw (KorianoBot) hay una skill de la comunidad: se copia `openclaw-skill/SKILL.md` a `~/.openclaw/skills/cli-anything/` y luego se usa `@cli-anything build a CLI for ./<programa>`. Ojo: el autor avisa que crear una CLI nueva necesita un modelo fuerte (Claude Opus/Sonnet o similar); los modelos locales chicos de Ollama pueden dar CLIs incompletas. Usar las CLIs ya hechas del catálogo no depende del modelo. Corre en la Mac mini M4 y en la MacBook Pro M4. No hay app para iPhone. Sitio: [hkuds.github.io/CLI-Anything](https://hkuds.github.io/CLI-Anything/). | [koriano1980/CLI-Anything](https://github.com/koriano1980/CLI-Anything) | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) |

## 🕷️ Extracción de datos web

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| Scrapling | Framework para extraer datos de páginas web públicas. | [koriano1980/Scrapling](https://github.com/koriano1980/Scrapling) | [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) |

## 🖥️ Productividad y computadoras

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| TwinDesk | Une tus computadoras y tu teléfono como un solo escritorio: pantallas, apps, archivos y portapapeles. | [koriano1980/TwinDesk](https://github.com/koriano1980/TwinDesk) | [InukaAsith/TwinDesk](https://github.com/InukaAsith/TwinDesk) |
| PhoneBox | Convierte un Android viejo en panel de escritorio personalizable: CPU, GPU, RAM, red, música, clima y botones táctiles para atajos, macros, volumen, micrófono, OBS. 133 widgets y 30 plantillas en editor visual. Ve sesiones de Claude Code y Codex, cuota restante, da permisos desde el celular. USB o Wi-Fi, sin root, sin cuenta, sin nube. Windows, Mac, Linux. Alternativa gratis al Stream Deck. | [koriano1980/phonebox](https://github.com/koriano1980/phonebox) | [ersinkoc/phonebox](https://github.com/ersinkoc/phonebox) |
| dustyPad | App de barra de menús para Mac que convierte un iPad (o un iPhone u otra tablet con navegador) en un macropad y panel de widgets, como un Stream Deck, por el Wi-Fi local. En el iPad no se instala nada: se abre Safari en `dustypad.local:7341` (funciona desde iOS 9 / iPadOS; no está en el App Store). El programa es gratis para siempre; Pro cuesta USD 5 un solo pago en Gumroad (los temas Cockpit y 1984 del reel son Pro; hay prueba de 1 hora en la app). Hace falta macOS 13 Ventura o posterior, así que corre en la Mac mini M4 y en la MacBook Pro M4. El código no es abierto: el repo de GitHub solo guarda los instaladores (.dmg). Sitio: [dustypad.com/es](https://dustypad.com/es). | [koriano1980/dustypad-releases](https://github.com/koriano1980/dustypad-releases) | [mknarciso/dustypad-releases](https://github.com/mknarciso/dustypad-releases) |
| agent-desktop | Programa gratis y de código abierto de Vercel (Apache 2.0) para que un agente de IA use las apps de tu Mac: las abre, hace clic, escribe y revisa que todo salió bien, sin mirar la pantalla ni mover el mouse. Lee la lista de botones de cada app y le pone una etiqueta a cada uno. Corre en la Mac mini M4 y en la MacBook Pro M4 (macOS 13 o posterior). No funciona en iPhone ni iPad. | [koriano1980/agent-desktop](https://github.com/koriano1980/agent-desktop) | [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) |

## 🍏 Utilidades macOS

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| findphone | Localiza un iPhone u otro dispositivo Apple cercano por la señal Bluetooth, desde la terminal de tu Mac, cuando Buscar no está disponible. | [koriano1980/findphone](https://github.com/koriano1980/findphone) | [ben-z/findphone](https://github.com/ben-z/findphone) |

## 📱 iPhone / Widgets

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| att-usage-widget | Widget de Scriptable para ver el consumo de datos de AT&T en Estados Unidos (prepago o pospago). | [koriano1980/att-usage-widget](https://github.com/koriano1980/att-usage-widget) | Propio. AT&T US no tiene API pública; el post de BAIT/AT&T México no publicó repo. Lo más cercano para México es [amaynez/telcel-widget-agy](https://github.com/amaynez/telcel-widget-agy). |

## 📱 Agentes de IA / móvil

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| phone-harness | Deja que Claude Code u otro agente use tu iPhone o Android: toca, escribe y desplaza como tú, sin jailbreak ni app en el teléfono. En la Mac se conecta con iPhone Mirroring (iOS 18+) o con adb para Android. Usar tu propio móvil es gratis (MIT); la nube de iPhones/Androids es de pago. | [koriano1980/phone-harness](https://github.com/koriano1980/phone-harness) | [phone-harness/phone-harness](https://github.com/phone-harness/phone-harness) |
| mobile-mcp | Servidor MCP de Mobile Next (Apache 2.0) para que Claude Code, Codex, Gemini u otro cliente MCP controle un iPhone o Android: abre apps, pulsa, escribe, hace gestos, instala apps y automatiza pruebas. Funciona con simuladores, emuladores y dispositivos reales por USB. El uso local es gratis (`npx @mobilenext/mobile-mcp@latest`); [Mobile Next Cloud](https://mobilenext.ai) es opcional y de pago (Hobby gratis 10 min/día; Starter USD 29/mes). Corre en la Mac mini M4 y en la MacBook Pro M4 (hace falta Node.js 20+; el simulador de iOS necesita Xcode; Android usa adb). No reemplaza ECC, Graphify ni Obsidian: le da a Claude Code un teléfono para probar apps nativas. | [koriano1980/mobile-mcp](https://github.com/koriano1980/mobile-mcp) | [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) |

## 🐋 Agentes de IA / IDE

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| orca | Entorno open-source (MIT, de Stably AI) para correr una flota de agentes de programación (Claude Code, Codex, Grok y cualquier otro CLI) en paralelo, cada uno en su propio worktree de git. Puedes pedirle a un bot en Slack, Linear o GitHub que arregle un error y te devuelve un pull request probado; un agente coordinador reparte una tarea grande entre otros. La app de escritorio es gratis y tiene instalador nativo para Mac Apple Silicon (DMG o `brew install --cask stablyai/orca/orca`). Corre en la Mac mini M4 y en la MacBook Pro M4. En el iPhone, la app compañera «Orca IDE» (gratis en el App Store, exige iOS 16.4+) se empareja con la app de escritorio para avisarte cuando un agente te necesita y contestarle en el chat; el código no corre en el teléfono. Orca no cobra por el software: usas las suscripciones que ya tienes (Claude Code u otras). Sitio: [orca.dev](https://orca.dev). | [koriano1980/orca](https://github.com/koriano1980/orca) | [stablyai/orca](https://github.com/stablyai/orca) |
| kiri | Reemplazo open-source (Apache-2.0 o MIT, de libracoder) de Docker Desktop, escrito en Rust: un contenedor arranca en ~2,5 ms por la API de Docker, la VM se duerme tras 60 s sin uso y usa los mismos comandos `docker`, Compose y buildx. También comparte tu app local por un enlace público gratis, como ngrok (`kiri share <puerto>`). Está en beta; no para producción. macOS 14+ en Apple Silicon: `brew install --cask libracoder/kiri/kiri`. Gratis. Corre en la Mac mini M4 y la MacBook Pro M4; no en el iPhone. | [koriano1980/kiri](https://github.com/koriano1980/kiri) | [libracoder/kiri](https://github.com/libracoder/kiri) |
| obscura | Navegador headless open-source (Apache-2.0, de h4ckf0r0day) hecho para agentes de IA y scraping, en Rust con V8: compatible con Puppeteer y Playwright (CDP), servidor MCP para Claude (`obscura mcp`), modo sigiloso opcional. Según sus autores carga una página en ~85 ms y usa ~30 MB, contra ~500 ms y 200+ MB de Chrome headless (cifras del autor, no verificadas). Binario para macOS Apple Silicon en Releases. Gratis. Respeta los términos de cada sitio. Corre en la Mac mini M4 y la MacBook Pro M4; no en el iPhone. | [koriano1980/obscura](https://github.com/koriano1980/obscura) | [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) |

## 🚗 Autos / Tesla y Android Auto

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| custom-wraps | Plantillas oficiales de Tesla en PNG (512×512 a 1024×1024) para crear wraps personalizados y cargarlos en la vista 3D del carro desde la app de Tesla o por USB (Toybox → Paint Shop → Wraps). | [koriano1980/custom-wraps](https://github.com/koriano1980/custom-wraps) | [teslamotors/custom-wraps](https://github.com/teslamotors/custom-wraps) |
| AA-Experiments | Inspecciona y cambia los experimentos de Android Auto con LSPosed. | [koriano1980/AA-Experiments](https://github.com/koriano1980/AA-Experiments) | [HighwindBR/AA-Experiments](https://github.com/HighwindBR/AA-Experiments) |

## 🧠 IA local / LLM

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| koboldcpp | Corre modelos de IA (GGUF) en tu propia computadora, con chat, imágenes, voz y un agente, en un solo ejecutable. | [koriano1980/koboldcpp](https://github.com/koriano1980/koboldcpp) | [LostRuins/koboldcpp](https://github.com/LostRuins/koboldcpp) |
| Nemotron | Recetas, guías y ejemplos de NVIDIA para entrenar y usar la familia Nemotron. Incluye Nemotron 3 Ultra (550 mil millones de parámetros, 1 millón de tokens de contexto). Se prueba gratis en [build.nvidia.com](https://build.nvidia.com); correr Ultra en local requiere un clúster, no una Mac. | [koriano1980/Nemotron](https://github.com/koriano1980/Nemotron) | [NVIDIA-NeMo/Nemotron](https://github.com/NVIDIA-NeMo/Nemotron) |
| tinker-cookbook (Inkling 2 Mini) | Recetas oficiales de Thinking Machines Lab para usar y entrenar la familia Inkling. Inkling 2 Mini es un modelo open-weight (Apache 2.0) multimodal de 26,4B parámetros (looped transformer) que reutiliza capas para razonar mejor; corre en local en Mac con llama.cpp, MLX u Ollama (GGUF Q4 ~16,6 GB; se recomiendan 32 GB de memoria unificada). Pesas: [Hugging Face](https://huggingface.co/thinkingmachines/Inkling-2-Mini). | [koriano1980/tinker-cookbook](https://github.com/koriano1980/tinker-cookbook) | [thinking-machines-lab/tinker-cookbook](https://github.com/thinking-machines-lab/tinker-cookbook) |
| clover-35b-guia-8gb (Clover 35B-A3B) | Guía en español para correr Clover-35B-A3B-Preview, un modelo open-weight de DiffuSpace (Apache 2.0): MoE de 35B parámetros (~3B activos por token) con 128K de contexto. El reel muestra GLM-5.2 (744B) en CPU, listo en ~32 s con 9,9 GB residentes. El motor es gratis; las pesas se bajan de Hugging Face (GLM-5.2 ~429 GB, licencia MIT de Z.ai). Corre en la Mac mini M4 y en la MacBook Pro M4 (hay binario macos-arm64 v2.2.0 y backend Metal opcional). Con 24 GB de RAM, GLM-5.2 sí arranca (pide 16/24 GB) pero es muy lento: 0,05–0,1 tok/s en frío en un portátil de 25 GB (hasta ~20 s por token) y pelearía por la memoria con Ollama, ARTEX y Claude Code. Para uso diario encajan mejor modelos chicos del mismo motor (p. ej. Qwen3.6-35B ~23 GB o Inkling-2-Mini ~18 GB). Tiene API compatible con OpenAI y Anthropic (`coli serve`) y un servidor MCP. No reemplaza Ollama ni Nemotron en la nube. Sitio: [justvugg.github.io/colibri](https://justvugg.github.io/colibri). | [koriano1980/colibri](https://github.com/koriano1980/colibri) | [JustVugg/colibri](https://github.com/JustVugg/colibri) |
| DeepSeek-V4.1-Flash-1017-UNCENSORED-FP8 | Variante de la comunidad (dealignai) del modelo oficial DeepSeek-V4.1-Flash-1017: le quitaron las negativas a nivel de pesos y la publicaron en FP8, con licencia MIT. Conserva visión, video, herramientas y 1 millón de tokens de contexto. Son 48 archivos y ~510 GB. El autor midió MMLU 83,77 % frente a 87,63 % del original (casi 4 puntos menos). Las pesas son gratis (MIT); el repositorio en Hugging Face está restringido (hay que pedir acceso, 18+). El editor avisa que el modelo puede generar contenido incorrecto, ofensivo, peligroso o ilegal. No corre en la Mac mini M4, ni en la MacBook Pro M4, ni en el iPhone: el autor lo verificó en 4× H200 (564 GB de VRAM) y el motor de referencia exige GPU con FP8, que esas máquinas no tienen. No hay instalador .dmg ni repositorio oficial en GitHub. No lo instales. El modelo oficial (con filtros) se puede usar por la API de DeepSeek (`deepseek-flash`): de pago, USD 0,15 / 1M tokens de entrada y USD 0,60 / 1M de salida en horario valle (el doble en horario pico). Pesas: [variante en Hugging Face](https://huggingface.co/dealignai/DeepSeek-V4.1-Flash-1017-UNCENSORED-FP8) · [oficial](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017). | No hay fork: el original no está en GitHub. | [dealignai/DeepSeek-V4.1-Flash-1017-UNCENSORED-FP8](https://huggingface.co/dealignai/DeepSeek-V4.1-Flash-1017-UNCENSORED-FP8) (Hugging Face) |
| Inkling 2 Mini (pesos) | Modelo open-weight (Apache 2.0) de Thinking Machines Lab (lanzado el 20-nov-2026), multimodal, 26,4B parámetros (3,4B activos), ~20 GB. Es el "IA local de la ex jefa de ChatGPT" del reel de gonzalo_lopezg (Mira Murati). Corre en Mac con 32 GB o más de memoria (vía Ollama, llama.cpp/GGUF o Exo); en la Mac mini/MacBook solo si tienen 32 GB+. No corre en el iPhone. Los pesos están en Hugging Face (no se pueden forkear en GitHub); mi fork de las recetas es tinker-cookbook, más arriba. | Ver fila tinker-cookbook | [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) |
| OGAM (Off Grid AI) | App open-source (MIT, de Wednesday Solutions, autor Mac @alichherawalla) que corre IA en el teléfono sin internet: chat con modelos GGUF (Qwen 3, Llama 3.2, Gemma 3, Phi-4, Mistral y modelos «sin censura»), visión con la cámara, dictado con Whisper, generación de imágenes con Stable Diffusion y lectura de PDF e imágenes. Sin cuenta ni clave de API; todo se queda en el dispositivo. Es la del reel de andresgomez.ia («IA sin censura y sin internet», «comenta IA»). Gratis en el [App Store](https://apps.apple.com/us/app/off-grid-local-ai/id6759299882) (iPhone y iPad, iOS 17+) y APK de Android; en Mac Apple Silicon se puede instalar la versión de iPad desde el App Store. Pro es opcional: USD 119 de por vida o USD 7,99/mes (voz Kokoro, personas, acciones y sincronización en red local). Corre en el iPhone y el iPad; en la Mac mini M4 y la MacBook Pro M4 solo como app de iPad. No reemplaza Ollama ni KorianoBot en la Mac: sirve para tener un chat de IA local y privado en el móvil, incluso en modo avión. La app de escritorio aparte es [Off Grid AI Desktop](https://github.com/off-grid-ai/OGAD). | [koriano1980/OGAM](https://github.com/koriano1980/OGAM) | [off-grid-ai/OGAM](https://github.com/off-grid-ai/OGAM) |
| qwen4-steering-lab | Laboratorio de «activation steering» (de LoGebo, MIT) que vuelve «malvado» (persona Ultron) al modelo Qwen4-35B-A3B en una Mac mini M4 de 16 GB, sin cambiar el prompt ni reentrenar: suma un vector a las activaciones internas mientras responde. Incluye parche de llama.cpp y un simulador 3D (cámara de contención UNIT-04). Es el proyecto del reel de geboou (Dg00tBzM4WQ). | [koriano1980/qwen4-steering-lab](https://github.com/koriano1980/qwen4-steering-lab) | [LoGebo/qwen4-steering-lab](https://github.com/LoGebo/qwen4-steering-lab) |

## 🧪 Simulación social / predicción

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| MiroFish | Simula una red social con miles de agentes de IA para probar una idea y te entrega un informe; luego puedes entrevistar a esos agentes. Se instala en la Mac. Necesita una clave de Zep Cloud y un modelo de lenguaje (Ollama en local o una API). Guía: [INSTALAR-MAC.md](https://github.com/koriano1980/MiroFish/blob/main/INSTALAR-MAC.md). | [koriano1980/MiroFish](https://github.com/koriano1980/MiroFish) | [666ghj/MiroFish](https://github.com/666ghj/MiroFish) |
| Sybil-Swarm | Panel de clientes sintéticos: decenas de personas simuladas con IA evalúan un producto (compra, precio, objeciones) y entregan un informe con puntaje. Instalado en la Mac mini con Ollama local, sin APIs pagas; lo usan los bots de Amazon y Hotmart para buscar productos ganadores. | [koriano1980/Sybil-Swarm](https://github.com/koriano1980/Sybil-Swarm) | [nghiahsgs/Sybil-Swarm](https://github.com/nghiahsgs/Sybil-Swarm) |

## 🎬 Video e IA

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| hyperframes | Editor de video para agentes de IA (HyperFrames Studio): le escribes un mensaje y arma o edita la línea de tiempo; también se edita a mano y se exporta a MP4 en tu Mac. | [koriano1980/hyperframes](https://github.com/koriano1980/hyperframes) | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) |
| AI-Youtube-Shorts-Generator | Convierte un video largo de YouTube en shorts verticales listos para TikTok, Reels y Shorts, con transcripción e IA. | [koriano1980/AI-Youtube-Shorts-Generator](https://github.com/koriano1980/AI-Youtube-Shorts-Generator) | [Anil-matcha/AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) |
| Higgsfield | Servicio para que Claude te haga videos e imágenes con un solo mensaje: planos de cine, anuncios de producto o videos tipo UGC, sin salir del chat. El conector oficial se añade en Claude (Ajustes → Conectores) pegando https://mcp.higgsfield.ai/mcp; no hay que instalar un programa. Hay un plan gratis limitado en [higgsfield.ai](https://higgsfield.ai). En Claude, algunas cuentas nuevas pueden probar el conector 3 días; esa prueba puede pedir tarjeta y luego cobrar si no la cancelas. Los planes de pago empiezan en USD 19/mes. El uso desde Claude gasta créditos (lo ilimitado del plan solo aplica en la web de Higgsfield). El código oficial abierto (MIT) es la CLI y las skills, para Claude Code, Cursor u OpenClaw. Corre en la Mac mini M4 y en la MacBook Pro M4 con Claude en el navegador, Claude Desktop, Claude Code, Cursor u OpenClaw. En el iPhone o el iPad puedes usarlo en la app de Claude (el conector se configura primero en la web) o en el sitio de Higgsfield; no hay app nativa. La copia de las skills se llama skills-1 porque [koriano1980/skills](https://github.com/koriano1980/skills) ya es la de Matt Pocock. Sitio: [higgsfield.ai](https://higgsfield.ai). | [koriano1980/cli](https://github.com/koriano1980/cli) y [koriano1980/skills-1](https://github.com/koriano1980/skills-1) | [higgsfield-ai/cli](https://github.com/higgsfield-ai/cli) y [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) |

## 🎙️ Voz / MCP

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| elevenlabs-mcp | Servidor MCP oficial de ElevenLabs (MIT) para que un agente (Claude Code, Cursor, OpenClaw u otro) genere voz, transcriba audio, diseñe voces, efectos, música, imágenes y video, y administre agentes de ElevenLabs. El repo local está archivado y deprecado: lo actual es el servidor alojado en [api.elevenlabs.io/v1/mcp](https://api.elevenlabs.io/v1/mcp) (OAuth, sin instalar nada ni copiar la clave de API). El conector es gratis de añadir, pero cada generación gasta créditos de una cuenta de ElevenLabs. El plan Free da 10.000 créditos al mes (~10–11 min de voz en v4/v3, o ~18–21 min en Flash/Turbo), no se acumulan, no permite uso comercial y obliga a poner "elevenlabs.io" o "11.ai" en el título. Para YouTube, Hotmart u otro uso comercial hace falta un plan de pago (el más barato es Starter: USD 60/año, ~USD 5/mes, 30.000 créditos). Corre en la Mac mini M4 y en la MacBook Pro M4: Claude Code (`claude mcp add --transport http elevenlabs https://api.elevenlabs.io/v1/mcp`) y OpenClaw (MCP HTTP con OAuth) pueden usar el servidor alojado, sin clonar este repo. Alternativa local y gratis: [mlx-audio](https://github.com/Blaizzy/mlx-audio) con Kokoro-82M (MIT/Apache 2.0, voces en español, corre en Apple Silicon sin créditos). Docs: [elevenlabs.io/docs](https://elevenlabs.io/docs/eleven-api/resources/mcp-server). | [koriano1980/elevenlabs-mcp](https://github.com/koriano1980/elevenlabs-mcp) | [elevenlabs/elevenlabs-mcp](https://github.com/elevenlabs/elevenlabs-mcp) |
| echo-dot-assist | Proyecto open-source (MIT, de Gamer92000) que le quita Alexa a un Amazon Echo viejo y lo convierte en asistente de voz local de Home Assistant, sin que vuelva a hablar con Amazon (un cortafuegos lo bloquea). En Home Assistant se le puede poner Claude, ChatGPT o un modelo local como Ollama para controlar la casa, consultar la agenda o ver el tráfico. Soporta Echo Dot 2.ª gen (por micro-USB, sin soldar), Echo Dot 3.ª gen (hay que abrirlo y poner cables en los puntos de prueba) y varios Echo Show. Hace falta una PC con Linux instalado directo (no macOS ni máquina virtual), Home Assistant y un Echo compatible; el desbloqueo puede dejar el Echo inservible. El proyecto es gratis; Claude o ChatGPT por API cuestan según el uso, y con Ollama en la Mac mini no cuesta nada. No corre en macOS para el desbloqueo. Es el del reel de Fran Pradas IA ("Escribe ALEXA"). | [koriano1980/echo-dot-assist](https://github.com/koriano1980/echo-dot-assist) | [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) |

## 👁️ 3D / Three.js

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| procedural-eye | Demo en three.js de un ojo humano hiperrealista y procedural, con iris, párpados, luz y modo foto. | [koriano1980/procedural-eye](https://github.com/koriano1980/procedural-eye) | [rock-biter/procedural-eye](https://github.com/rock-biter/procedural-eye) |

## 🧩 3D / Simuladores

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| teardown | Skill de Claude Code que arma un simulador 3D desmontable de cualquier máquina en una sola página HTML. | [koriano1980/teardown](https://github.com/koriano1980/teardown) | [elvarofficial/teardown](https://github.com/elvarofficial/teardown) |

## 🎮 Juegos / Mods

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| universal-modder | Skills y herramientas para que un agente de IA cree mods de casi cualquier juego de PC que tengas. | [koriano1980/universal-modder](https://github.com/koriano1980/universal-modder) | [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) |

## 🎨 Gráficos

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| draw-beautiful | Skill de Claude Code que construye un objeto en 3D, lo ilumina y lo convierte en un grabado con líneas, al estilo de un billete. | [koriano1980/draw-beautiful](https://github.com/koriano1980/draw-beautiful) | [bumicodes/draw-beautiful](https://github.com/bumicodes/draw-beautiful) |

## 🖌️ Diseño, PDF y CAD

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| photocraft | Editor de fotos escrito desde cero, alternativa a Photoshop. Gratis y de código abierto; todavía está en desarrollo temprano, así que le pueden faltar funciones. El instalador para Mac (DMG universal) está en Releases. Corre en la Mac mini M4 y en la MacBook Pro M4. No hay app para iPhone. | [koriano1980/photocraft](https://github.com/koriano1980/photocraft) | [storytold/photocraft](https://github.com/storytold/photocraft) |
| pdfcraft | Lector y editor de PDF escrito desde cero, alternativa a Adobe Acrobat. Gratis y de código abierto; todavía está en desarrollo temprano. El instalador para Mac (DMG universal) está en Releases. Corre en la Mac mini M4 y en la MacBook Pro M4. No hay app para iPhone. | [koriano1980/pdfcraft](https://github.com/koriano1980/pdfcraft) | [storytold/pdfcraft](https://github.com/storytold/pdfcraft) |
| filmcraft | Editor de video escrito desde cero, alternativa a Adobe Premiere. Gratis y de código abierto; todavía está en desarrollo temprano. El instalador para Mac (DMG universal) está en Releases. Corre en la Mac mini M4 y en la MacBook Pro M4. No hay app para iPhone. | [koriano1980/filmcraft](https://github.com/koriano1980/filmcraft) | [storytold/filmcraft](https://github.com/storytold/filmcraft) |
| cadcraft | Programa de dibujo técnico (CAD) escrito desde cero, alternativa a AutoCAD. Abre y trabaja archivos DWG y DXF. Gratis y de código abierto; todavía está en desarrollo temprano. El instalador para Mac (DMG universal) está en Releases. Corre en la Mac mini M4 y en la MacBook Pro M4. No hay app para iPhone. | [koriano1980/cadcraft](https://github.com/koriano1980/cadcraft) | [storytold/cadcraft](https://github.com/storytold/cadcraft) |
| wordcraft | Procesador de texto escrito desde cero. Gratis y de código abierto; todavía está en desarrollo temprano. El instalador para Mac (DMG universal) está en Releases. Corre en la Mac mini M4 y en la MacBook Pro M4. No hay app para iPhone. | [koriano1980/wordcraft](https://github.com/koriano1980/wordcraft) | [storytold/wordcraft](https://github.com/storytold/wordcraft) |

## 🌐 Web / Portafolios

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| xikhar.github.io | Sitio de GitHub Pages con compilaciones publicadas (incluye el proyecto Sumiro). | [koriano1980/xikhar.github.io](https://github.com/koriano1980/xikhar.github.io) | [xikhar/xikhar.github.io](https://github.com/xikhar/xikhar.github.io) |

## 💰 Cripto / DeFi

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| Uniswap v3-core | Contratos del exchange descentralizado Uniswap v3: los pools donde pones dos monedas (por ejemplo cbBTC y USDC) y cobras parte de la comisión de cada intercambio. Es código de blockchain, no una app para instalar en la Mac. | [koriano1980/v3-core](https://github.com/koriano1980/v3-core) | [Uniswap/v3-core](https://github.com/Uniswap/v3-core) |

## 📈 Trading / Claude Code

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| day-trader-skill | 11 skills de Claude Code (MIT, de Jake Schincariol) para day trading: escanea gráficos, sigue noticias, cronometra entradas y salidas, y una Time Machine que simula el resto de la sesión 10.000 veces antes de arriesgar un dólar. Gratis, sin registro, Python estándar y datos públicos (Yahoo Finance, SEC). El paper trading es el valor por defecto; `/trader-broker` se conecta al MCP de Alpaca (cuenta paper por defecto) y no envía ninguna orden sin un "sí" explícito. Corre en la Mac mini M4 (ya tiene Claude Code y Python 3.8+). No es consejo financiero ni garantiza ganancias. | [koriano1980/day-trader-skill](https://github.com/koriano1980/day-trader-skill) | [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) |
| kemet-day-trading | 16 skills de Claude (MIT, de Kemet Capital) para day trading de acciones de EE. UU. y futuros: scanner, noticias, niveles, plan, entrada, salida, máquina del tiempo (10.000 simulaciones), tamaño, riesgo, bróker, alertas, diario, resultados, congreso y geometría de riesgo para cuentas de fondeo. Sigue la arquitectura de day-trader-skill, en español, y añade futuros (ES, NQ y otros) y reglas de prop firms (Topstep, Apex, Tradeify, Alpha Futures, Lucid). Gratis, Python 3.8+, datos públicos (Yahoo Finance, SEC), sin clave de API. El paper trading es el valor por defecto; `/kemet-broker` puede usar Alpaca en acciones (cuenta paper) y no envía ninguna orden sin un "sí" explícito. En futuros no hay conector gratuito: la orden la pones tú. Corre en la Mac mini M4 y en la MacBook Pro M4 (ya tienen Claude Code y Python). No es consejo financiero ni garantiza ganancias. Sitio: [kemet-capital.com/skill](https://www.kemet-capital.com/skill). | [koriano1980/kemet-day-trading](https://github.com/koriano1980/kemet-day-trading) | [kemet333/kemet-day-trading](https://github.com/kemet333/kemet-day-trading) |
| python-training | Curso de Python que usa JPMorgan para formar analistas y traders: básico con números, datos en tablas (pandas), gráficos con ejemplos reales (vuelos, datos financieros). 14.000+ estrellas. Se abre en el navegador con "Launch Cloud Instance" (no instala nada). Es una introducción, no un curso completo de informática ni programación. | [koriano1980/python-training](https://github.com/koriano1980/python-training) | [jpmorganchase/python-training](https://github.com/jpmorganchase/python-training) |
| gs-quant | Caja de herramientas de Goldman Sachs para quants: diseña estrategias, valora derivados, mide riesgo. 25+ años de experiencia en mercados, mantenido por quants de Goldman. 13.000+ estrellas, licencia Apache-2.0. Para modelos de precio hace falta clave institucional (client id/secret); cualquiera puede instalarla y leer el código. No te hace rentable; te quita la excusa de que esto es secreto. | [koriano1980/gs-quant](https://github.com/koriano1980/gs-quant) | [goldmansachs/gs-quant](https://github.com/goldmansachs/gs-quant) |

## 🤖 Proyectos propios / Agentes

| Programa | Qué hace | Mi copia | Original |
|---|---|---|---|
| enjambre-agentes-mac | App nativa para Mac: varios agentes locales y en línea que controlan la Mac por voz o a distancia, con cursores animados. | [koriano1980/enjambre-agentes-mac](https://github.com/koriano1980/enjambre-agentes-mac) | Propio. |

## 🧾 Identificados, sin repositorio público

Herramientas vistas en reels cuyo código no está publicado. No hay fork porque no existe un repo oficial.

| Programa | Qué hace | Sitio | Notas |
|---|---|---|---|
| Pazi | Agentes de IA en la web que, a partir de una idea, arman el negocio: sitio, anuncios, correos y redes. | [pazi.ai](https://pazi.ai/) | No hay repositorio oficial público. |
| ARGOS ATLAS | Mapa mundial en el navegador con cámaras, vuelos, barcos e infraestructura, sin instalar nada. | [argosatlas.com](https://argosatlas.com/) | No hay repositorio oficial público. Lo más cercano de código abierto es [gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) (arriba). |
| PagePilot | Constructor de páginas de producto con IA para tiendas de Shopify. | [pagepilot.ai](https://pagepilot.ai/) | No hay repositorio oficial público. |

## 💡 Planes y proyectos propios (privados)

| Proyecto | Qué es |
|---|---|
| [plan-negocio-ia-mac-m4](https://github.com/koriano1980/plan-negocio-ia-mac-m4) | Plan paso a paso para ganar dinero o ahorrar tiempo con IA desde la Mac mini M4. |
