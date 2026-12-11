# Instrucciones para agentes (workspace)

Este repo (`market-hub`) no tiene código propio: junta como submódulos de git los repos del portal de
herramientas de IA para inversión, para trabajar sobre ellos desde una sola sesión. Cada uno
sigue siendo un repo independiente, con su historial, su despliegue y su `CLAUDE.md`.

| Carpeta | Qué es | Estado |
|---|---|---|
| `market-hub-landing/` | **El portal Market Hub** (https://themarkethub.app). Landing con vídeo, la pestaña Today (el mercado del día en una frase y en una misma regla), mercados y fichas de valor con datos de Yahoo Finance y gráficos de TradingView; área privada "My Hub" con login de Google o con cuenta propia (email y contraseña), cartera y dashboard, y Community (cartera compartida, competición mensual y competición de robots: reglas que el agente del usuario escribe con el kit y envía con su clave, y que ejecuta en papel Bot League, `market-hub-bots`; aquí se ve resumida). El login se comparte con las herramientas de los subdominios. FastAPI (`src/markethub/`) + Astro (`site/`), Firestore | Desplegado (Cloud Run `market-hub`) |
| `fundamentals-lab/` | **Fundamentals Lab** (https://fundamentals.themarkethub.app, requiere login de Market Hub). Fundamentales, valoración, múltiplos a futuro, técnico, comparador y lectura con IA de cualquier empresa de EE. UU. FastAPI (`src/fundamentals/`) + Astro | Desplegado (Cloud Run `fundamentals-lab`) |
| `market-hub-playground/` | **PlayGround** (https://playground.themarkethub.app, requiere login de Market Hub). Un tablero de gráficos y tablas de mercado que el usuario compone pidiéndolo por chat: Claude elige vistas y tickers de un catálogo cerrado y el código pone todas las cifras (Yahoo Finance). No guarda nada y no lee la cartera ni la watchlist del portal. Sin tope de gasto propio, por decisión del usuario. FastAPI (`src/playground/`) + Astro | Desplegado (Cloud Run `market-hub-playground`) |
| `market-hub-peers-map/` | **Peer Map** (https://peers.themarkethub.app, requiere login de Market Hub). Un mapa de las ~1.500 mayores empresas de EE. UU. según lo que dicen que hacen: cada una junto a las que describen su negocio de forma más parecida en su informe anual (sección Business del 10-K, SEC EDGAR), con el color de cada punto según lo que se ha movido su precio (día, semana, mes, YTD, un año; Yahoo Finance). El mapa se construye a mano en local con un modelo abierto de embeddings (`make peers`) y viaja en el repo; no usa ninguna API de pago. FastAPI (`src/peermap/`) + Astro | Desplegado (Cloud Run `peer-map`) |
| `market-hub-options/` | **Options Lab** (https://options.themarkethub.app, requiere login de Market Hub). Opciones call y put leídas con detalle (IV, griegas, breakeven, odds neutrales al riesgo, sonrisa, OI, estructura temporal) y estrategias de hasta 8 patas (pagos, breakevens, extremos, griegas, probabilidad de beneficio) que el usuario construye y puede guardar. Precios de Yahoo Finance; todas las cifras con Black-Scholes-Merton en el código. Es la única herramienta que guarda algo del usuario: sus estrategias, en la colección `option_strategies` del Firestore del portal, que el portal lista en la cuenta y borra con ella. FastAPI (`src/optionslab/`) + Astro | Desplegado (Cloud Run `options-lab`) |
| `market-hub-bots/` | **Bot League** (https://bots.themarkethub.app, con el login de Market Hub; el tablero es público). La competición de bots como producto propio: el miembro descarga un kit con su clave, construye con su agente (Claude Code, Codex…) un bot de reglas (`markethub-bot/1`), lo prueba y lo envía; aquí se ejecuta en papel desde el cierre siguiente y se clasifica por día, semana, mes, año y desde el inicio, con bots de la casa y el S&P 500 de referencia. Es el único que avanza las curvas y el dueño del kit, las claves y `/api/bot/*`; usa las colecciones `bots`, `bot_keys` y `bot_meta` del Firestore del portal, que las lee en Community y las borra con la cuenta. `engine.py` es copia del `bots.py` del portal: un cambio se hace en los dos. FastAPI (`src/botleague/`) + Astro | Desplegado (Cloud Run `bot-league`) |
| `decision-signal-lab/` | **Earnings Radar**. Lee el texto de los comunicados de resultados. Dos despliegues del mismo código: https://earningsradar.app/ (público, `make deploy`) y https://radar.themarkethub.app (con login de Market Hub, `make deploy-hub`). El estudio de predicción está cerrado como resultado nulo. FastAPI (`src/decisionsignal/`) + Astro | Desplegado (Cloud Run `earnings-radar` y `earnings-radar-hub`) |

Además está `market-hub-opinion/`: los artículos de opinión del portal (un Markdown por artículo),
su validador y la skill `update-opinion` que los escribe y los publica en el Firestore del portal.
No tiene servicio ni web propios: el portal los lee y guarda los comentarios. Es un submódulo
más, y sus reglas (opinar sí, aconsejar no; los hechos son de las fuentes) están en su `CLAUDE.md`.

Y `the-market-hub-media/`: el canal de YouTube de Market Hub y, desde el 2026-11-02, los **reels
de Instagram en español** (`the_market_hub_app`): un diario automático con el cierre de Wall Street, que cuenta el día entero, y en el hueco de la
apertura, desde el 2026-12-11, la serie «Nico y la caída» (un personaje que no sabe nada de bolsa,
con una cartera en papel y una decisión al día que se vota en los comentarios; skill `nico-reel`);
y desde el 2026-11-12 tres líneas programadas que eligen su tema sin repetir
(Aprende lunes, miércoles y viernes a las 19:30; Lee el gráfico de martes a jueves a las 13:00; A
fondo martes y jueves a las 19:30; skill `scheduled-reel`), que el usuario también pide a mano con
un tema. Todo en `the-market-hub-media/docs/reels.md`. Cada vídeo es una carpeta (brief,
guion, un dibujo por escena, miniatura) y se hace con tres skills, `analyze-idea`, `make-video` y
`publish-video`, a partir de los temas que da el usuario. Tampoco tiene servicio ni web: el
trabajo de pensar se hace en la sesión de Claude Code y el código solo comprueba, monta y sube a
YouTube. Sus reglas (explicar sí, aconsejar no; publicar es decisión del usuario, vídeo a vídeo)
están en su `CLAUDE.md`.

Y `market-hub-mobile/`: la app de móvil de Market Hub para iPhone y Android (Expo, React Native),
que lleva My Hub al teléfono. Tampoco tiene servicio propio: habla con la API del portal
(`market-hub-landing`), con un token en vez de la cookie de sesión (`tokens.py` del portal). Un
cambio en lo que responde esa API, o en los colores y formatos de la web del portal, se hace
también en la app. Se compila con EAS a mano, y publicar en una tienda es decisión del usuario,
versión a versión. Sus reglas están en su `CLAUDE.md`.

Y `market-hub-bots-mobile/` (desde el 2026-11-09, repo privado): la app de iPhone de Bot League
(Expo, React Native), aparte de la de My Hub por decisión del usuario. Tampoco tiene servicio
propio: entra con el token del portal y habla con la API de Bot League, que lo lee
(`hubauth.py`; fusionado y desplegado el 2026-11-09). Se compila con EAS a mano, y
publicar en el App Store es decisión del usuario, versión a versión. Sus reglas están en su `CLAUDE.md`.

Los tres servicios comparten stack y estilo visual (Python 3.12 con `uv`, web Astro con el tema oscuro de
Market Hub, un contenedor en Cloud Run, todo lanzado a mano desde el `Makefile`), bajo la marca
Market Hub y el dominio `themarkethub.app` (DNS en Cloudflare, mapeos de dominio de Cloud Run).

Desde el 2026-10-05 las dos herramientas son secciones del portal: los tres sitios comparten el
mismo `site/src/styles/global.css` (se copia del de `market-hub-landing`; cada herramienta añade
lo suyo al final) y las mismas pestañas de empresa (`Price · Fundamentals · Results release`).
Desde el 2026-10-06 la cabecera pública del portal es `Today · Markets · News · Opinion · Media` y las herramientas
solo se enlazan desde My Hub, el área privada. Las dos herramientas, que piden login, son
secciones de My Hub: llevan su misma navegación lateral (`HubNav.astro` en cada una, copia de la
de `App.astro` en `market-hub-landing`) y encima su barra propia. Un cambio de estilo base, o de la
navegación de My Hub, se hace en los tres, y también en `market-hub-playground` y en
`market-hub-peers-map` (desde el 2026-10-08) y en `market-hub-options` (desde el 2026-10-14), que llevan su copia de `global.css` y de `HubNav.astro`. `market-hub-bots` lleva también la copia de `global.css` (no la navegación de My Hub: es una web propia). En `earningsradar.app` el radar conserva su cabecera
propia.

Las noticias del portal se actualizan sin nada programado: una visita que las encuentra viejas
pide el refresco (`market-hub-landing/docs/HANDOFF.md`).

## El mantenimiento diario

Cada día a las 08:00 la app de Claude del usuario lanza la tarea programada
`market-hub-maintenance`, que sigue la skill [`maintenance`](.claude/skills/maintenance/SKILL.md):
comprueba que las webs están bien (`scripts/healthcheck.py`, que solo lee), escribe y publica
entre uno y cinco artículos de opinión con la skill `update-opinion`, le dice a la página Media
del portal qué ha publicado la cuenta de Instagram (`make posts` en `the-market-hub-media`), y deja
un informe al usuario. Corre sola, así que no despliega, no toca el código de los productos, no gasta en las
claves del usuario y no envía nada a nadie: encuentra y cuenta. Una tarea nueva de mantenimiento
es un archivo más en `.claude/skills/maintenance/tasks/` y su fila en la tabla de la skill; la
tarea programada no se toca. También se lanza a mano (`/maintenance`).

## Cómo trabajar aquí

- **Antes de tocar un repo, lee su `CLAUDE.md` y su `docs/HANDOFF.md`.** Sus reglas mandan
  dentro de su carpeta. Las de abajo son las comunes, no las sustituyen.
- **Cada cambio se hace, se commitea y se sube dentro del submódulo**, en su propio repo
  (`git -C fundamentals-lab …` o con `cd`), nunca en la raíz de este repo. Comandos como `make test` se lanzan desde la
  carpeta de cada repo.
- Si la tarea cruza repos (por ejemplo, un enlace del portal a una herramienta), se hace un
  commit en cada repo afectado y se dice en cuáles.
- **Este repo solo guarda punteros a commits.** `scripts/sync.sh` (que se lanza solo al abrir una
  sesión) deja cada submódulo en la punta de `main`. Mover los punteros aquí es opcional: si se
  hace, es un commit aparte ("Bump submodules") y nunca sustituye al push en el repo hijo.
- Nada de código de producto en la raíz de este repo (`scripts/` y la skill de mantenimiento son
  de operación, no de producto). Hasta el 2026-10-05 este repo era el portal;
  ese código y su historial están ahora en `market-hub-landing`.

## Reglas comunes que no se negocian

- **Nada de trading.** No se escribe código que envíe órdenes ni que se conecte a un broker, y no
  se usa ningún conector de broker (IBKR u otro), ni siquiera para descargar precios o importar
  posiciones.
- **Describir, no recomendar.** Ninguna web dice comprar, vender o mantener, ni da predicciones,
  precios objetivo o alertas de oportunidad.
- **Los servicios públicos gastan con las claves del usuario.** No se suben ni se quitan topes de
  gasto ni límites por IP sin preguntarle, y antes de gastar en una API se le pide permiso.
- **Claves solo en `.env` o en el entorno.** Nunca en ningún repo, en logs ni en commits.
- **Nada programado y nada en GitHub Actions.** Todo se lanza a mano desde el `Makefile` de cada repo.
  Las únicas excepciones son el mantenimiento diario (abajo), que el usuario pidió el 2026-10-13;
  los posts automáticos de `the-market-hub-media` (su skill `autopost`: cinco posts al día en X,
  sin enlace, de lunes a viernes), que pidió el 2026-10-21; y los reels diarios de Instagram con la
  apertura y el cierre de Wall Street (skill `daily-reel`, que sustituyen a los carruseles de
  `autopost`), que pidió el 2026-11-02, y los de Aprende, Lee el gráfico y A fondo (skill
  `scheduled-reel`), que pidió el 2026-11-12, y la serie «Nico y la caída» en lugar del reel de la
  apertura (skill `nico-reel`), que pidió el 2026-12-11 (`the-market-hub-media/docs/reels.md`): tareas programadas
  de Claude, no un servicio propio. Otra cosa programada se le pregunta antes.
- **Los resultados nulos se reportan tal cual.**

## Convenciones

- Hablar con el usuario en español. Código y comentarios en inglés.
- **Textos de la web en inglés y en español** (decisión del usuario, 2026-11-04): el inglés en la raíz y
  el español en `/es/`, con un diccionario por zona escrito a mano y el idioma que elige el lector
  (cookie `mh_lang` en `.themarkethub.app`, nunca por IP). Así están ya `market-hub-bots` (el piloto) y
  `market-hub-landing`; el mecanismo, el estilo y el glosario están en `market-hub-bots/docs/i18n.md`,
  y las demás herramientas lo siguen cuando les toque (hasta entonces su web es solo en inglés).
- Al terminar una tarea relevante, actualizar "Dónde estamos" en el `docs/HANDOFF.md` del repo que
  se tocó.
