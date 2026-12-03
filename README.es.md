[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# ai-readiness-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg) [![Data: CC BY 4.0](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey.svg)](DATA-LICENSE)

`ai-readiness-check` es una herramienta de línea de comandos gratuita y de
código abierto que le da a un sitio web una nota de preparación técnica de
0 a 100 para ser leído por buscadores y asistentes de IA (Google AI Mode y
AI Overviews, Gemini, Perplexity, ChatGPT, Claude). Descarga algunos
archivos públicos del dominio (`/llms.txt`, `/robots.txt`, la página de
inicio y algunas rutas well-known), ejecuta verificaciones ponderadas e
imprime un checklist PASS, PARCIAL (parcial), FAIL o SKIP con el motivo
técnico de cada línea. Es la versión de línea de comandos del motor detrás
de la
[prueba de visibilidad en IA](https://lucasferrazseo.com/ferramentas/teste-de-visibilidade-em-ia/)
en línea.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, con código bajo la licencia MIT y datos bajo CC BY 4.0. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

La nota es un índice propio de preparación técnica. No es una predicción de
citación por ninguna IA. El informe se imprime en portugués de Brasil.

## De un vistazo

| | |
|---|---|
| Qué es | Verificador de preparación para IA en línea de comandos, con una nota técnica de 0 a 100 |
| Para quién es | Quien audita su propio sitio, compara varios sitios o ejecuta la verificación de forma programada o en CI |
| Problema que resuelve | Los crawlers de IA tienen que tener acceso, llegar al servidor y encontrar quién es la empresa antes de que un asistente de IA pueda citarla |
| Qué verifica | Calidad del `llms.txt`, bots de IA en `robots.txt`, schema de entidad en la página de inicio, meta description, señal declarada para agentes de IA, paridad FAQ visible x FAQPage, bloque avanzado con sondas de borde |
| Entrada | Una o más URL de sitios |
| Salida | Checklist en la terminal (PASS, PARCIAL, FAIL, SKIP) con nota y franja, JSON con `--json`, código de salida 1 con `--strict` |
| Requisitos | Python 3.9+ y la biblioteca `requests` |
| Dónde se ejecuta | Localmente, con unas diez solicitudes por sitio a archivos públicos del dominio (sin sondas de borde con `--no-probes`) |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | Google AI Mode, AI Overviews, Gemini, Perplexity, ChatGPT, Claude |
| Limitaciones | Las verificaciones de HTML usan expresiones regulares solo en la página de inicio, sin ejecutar JavaScript, y la nota no predice la citación por ninguna IA |
| Licencia | Código MIT, datos de `ai_bots.json` CC BY 4.0 |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Versión en línea | [Prueba de visibilidad en IA](https://lucasferrazseo.com/ferramentas/teste-de-visibilidade-em-ia/) (en portugués de Brasil) |
| Cómo citar | Cite this repository (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Antes de que un asistente de IA pueda citar a una empresa, sus crawlers
tienen que tener acceso permitido, llegar al servidor sin ser bloqueados en
el borde y encontrar algo que diga quién es la empresa. Esas condiciones son
visibles desde fuera, en archivos que todo sitio ya sirve.
`ai-readiness-check` los lee en una sola pasada, para que puedas auditar tu
propio sitio, comparar varios sitios o ejecutarla de forma programada sin
abrir un navegador.

## Qué verifica

**Verificaciones con puntuación.** PASS cuenta el peso completo, PARCIAL
cuenta la mitad y FAIL cuenta cero. La nota es la suma dividida por el peso
total de las verificaciones que aplican.

| Verificación | Peso | PASS cuando |
|---|---|---|
| `llms.txt`, graduado por calidad | 25 | el archivo responde 2xx, tiene al menos 50 bytes, tiene enlaces absolutos y menciona la marca (tomada de `og:site_name` o `<title>`); un archivo corto sin enlaces, o al que le faltan los enlaces o la marca, es PARCIAL |
| `robots.txt` y bots de IA | 30 | al menos un bot de IA de `ai_bots.json` aparece por nombre sin `Disallow: /`; FAIL si un bot de IA nombrado, o `User-agent: *` sin ninguna excepción nombrada, recibe `Disallow: /`; PARCIAL si no se nombra ningún bot de IA o falta el archivo |
| Schema de entidad en la página de inicio | 25 | un nodo Organization, LocalBusiness (o subtipo listado) tiene `name`, `url`, `logo`/`image`, `sameAs` y `address`/`telephone`; 3 o 4 de 5 es PARCIAL |
| Meta description de la página de inicio | 5 | una `meta name="description"` con 20 caracteres o más |
| Señal declarada para agentes de IA | 15 | `link rel="alternate" type="text/plain"`, `meta name="ai-content-declaration"`/`"ai-summary"` o `link rel="mcp"` en la página de inicio (si no, PARCIAL) |
| Paridad entre FAQ visible y FAQPage | 3 | cada pregunta del `FAQPage` en el JSON-LD también aparece en el texto visible; SKIP (fuera de la nota) cuando no hay `FAQPage` |

Franjas de la nota: 75 o más es `alta` (alta), de 45 a 74 es `média`
(media), por debajo de 45 es `baixa` (baja).

**Bloque avanzado (informativo, fuera de la nota).** Línea Sitemap en
`robots.txt`, Content Signals (`Content-Signal:`) en `robots.txt`, `sameAs`
en cualquier nodo JSON-LD, schema de contenido más allá de la entidad
(FAQPage, Article, BlogPosting, WebSite, BreadcrumbList, Product, Service),
`llms-full.txt` referenciado en `llms.txt`, MCP Server Card en
`/.well-known/mcp/server-card.json`, catálogo de agentes en
`/.well-known/ai-catalog.json`, Markdown por negociación de contenido
(`Accept: text/markdown`), una ruta `/md/` servida como texto y pruebas de
borde: la página de inicio solicitada con los user agents públicos de
GPTBot, ClaudeBot y PerplexityBot. Una respuesta 403, 429 o 5xx a una prueba
es FAIL.

## Requisitos

Python 3.9 o superior y la biblioteca `requests` (consulta `requirements.txt`).

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/ai-readiness-check.git
cd ai-readiness-check
pip install -r requirements.txt
```

## Uso

**1. Verifica un sitio.** La herramienta usa el origen (esquema y host) de
la URL que le pases. Ejemplo de salida real:

```bash
python ai_readiness_check.py https://example.com/
```

```
=== ai-readiness-check: https://example.com ===
Nota de prontidão: 22/100 (faixa baixa) | HTTP da home: 200

Checagens da nota [peso]:
  FAIL    [25] llms.txt (graduado por qualidade): /llms.txt não respondeu com sucesso (HTTP 404).
  PARCIAL [30] robots.txt e robôs de IA: /robots.txt indisponível (HTTP 404); o acesso dos robôs de IA não está declarado.
  FAIL    [25] Schema de entidade na home: A home não tem bloco JSON-LD.
  FAIL    [ 5] Meta description da home: Sem meta description (ou com menos de 20 caracteres).
  PARCIAL [15] Sinal declarado para agentes de IA: Nenhum link rel="alternate" text/plain, meta ai-* ou link rel="mcp" na home.
  SKIP    [ -] Paridade FAQ visível x FAQPage: Sem FAQPage no JSON-LD da home; fora da nota.

Bloco avançado (informativo, fora da nota):
  FAIL    Sitemap declarado no robots.txt: Nenhuma linha Sitemap: no robots.txt.
  PARCIAL Content Signals no robots.txt: Nenhuma diretiva Content-Signal.
  ...
  PARCIAL Markdown por negociação (Accept: text/markdown): Content-Type devolvido: text/html (esperado text/markdown).
  PARCIAL Rota /md/ em texto: HTTP 404, text/html (esperado 2xx em text/markdown ou text/plain).
  PASS    Resposta ao GPTBot (OpenAI): HTTP 200 para este User-Agent.
  PASS    Resposta ao ClaudeBot (Anthropic): HTTP 200 para este User-Agent.
  PASS    Resposta ao PerplexityBot (Perplexity): HTTP 200 para este User-Agent.

(Índice próprio de prontidão técnica. Não prevê citação por nenhuma IA.)
```

Y un sitio que implementa las señales (salida real, abreviada):

```
=== ai-readiness-check: https://lucasferrazseo.com ===
Nota de prontidão: 100/100 (faixa alta) | HTTP da home: 200

Checagens da nota [peso]:
  PASS    [25] llms.txt (graduado por qualidade): /llms.txt com 56099 bytes, links absolutos e menção à marca "Lucas Ferraz SEO".
  PASS    [30] robots.txt e robôs de IA: 37 robô(s) de IA citado(s) por nome sem Disallow: /.
  PASS    [25] Schema de entidade na home: Nó de entidade com name, url, logo, sameAs e address/telephone.
  ...
  PASS    [ 3] Paridade FAQ visível x FAQPage: As 29 pergunta(s) do FAQPage aparecem no texto visível.
```

**2. Verifica varios sitios** con un intervalo mayor entre solicitudes:

```bash
python ai_readiness_check.py https://example.com/ https://example.org/ --delay 2
```

**3. Omite las pruebas de borde** (ninguna solicitud con user agent de bot
de IA):

```bash
python ai_readiness_check.py https://example.com/ --no-probes
```

**4. Salida JSON y CI.**

```bash
python ai_readiness_check.py https://example.com/ --json
python ai_readiness_check.py https://example.com/ --strict   # código de saída 1 se houver FAIL na nota
```

Con `--strict`, el código de salida es 1 cuando alguna verificación con
puntuación es FAIL. Otras opciones: `--max-urls` (por defecto 10 sitios por
ejecución) y `--bots-json` (otra lista de bots en el mismo formato).

## Preguntas frecuentes

**¿ai-readiness-check es realmente gratuito?**
Sí. El código es de código abierto con licencia MIT, sin registro, clave de
API ni límite de uso. La lista de bots en `ai_bots.json` tiene licencia
CC BY 4.0.

**¿Cuántas solicitudes hace?**
Unas diez por sitio: `llms.txt`, `robots.txt`, la página de inicio, cuatro
solicitudes well-known o de negociación de contenido y tres pruebas de borde
(cero con `--no-probes`). Las solicitudes se espacian según `--delay`
(1 segundo por defecto), usan un user agent identificable y un tiempo de
espera, y una respuesta 429 se reintenta una vez tras una pausa.

**¿De dónde viene la lista de bots?**
De `ai_bots.json`, en el mismo formato que el repositorio
[ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list)
(`user_agent`, `provedor`, `produto`, `categoria`). Puedes reemplazarla con
`--bots-json`.

**¿Una nota de 100 significa que los asistentes de IA citarán mi sitio?**
No. La nota es un índice de preparación técnica construido a partir de
señales públicas. No lee la respuesta de ningún modelo y no predice
citaciones.

## Limitaciones

Las verificaciones de HTML usan expresiones regulares sobre el primer 1 MB
de la página de inicio y no ejecutan JavaScript, por lo que un sitio que
inyecta JSON-LD o meta tags en el lado del cliente puede obtener una nota
menor de la que merece. Algunos patrones dependen del orden de los
atributos (por ejemplo, `rel` antes de `type`). Las pruebas de borde envían
el user agent público de cada bot desde tu propia dirección IP: una CDN que
verifica bots por rango de IP puede bloquear la prueba y aun así dejar
entrar al bot real, así que un FAIL ahí es una pista para investigar, no un
veredicto. Solo se analiza la página de inicio.

## Metodología

Es una adaptación a Python del motor detrás de la prueba de visibilidad en
IA en línea de
[lucasferrazseo.com](https://lucasferrazseo.com/ferramentas/teste-de-visibilidade-em-ia/),
con las mismas verificaciones, pesos y regla de puntuación (parcial cuenta
la mitad del peso). Se eliminó todo lo específico de WordPress o del sitio
web (endpoint REST, caché, prompts por ítem). Dos puntos difieren a
propósito: la verificación de paridad de FAQ ignora el texto dentro de las
etiquetas `<script>`, de modo que el propio JSON-LD nunca cuenta como texto
visible, y la ruta `/md/` solo pasa cuando responde como `text/markdown` o
`text/plain`.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [Auditoria de GEO com critério de medição por item](https://lucasferraz.com/blog/auditoria-tecnica-de-geo/) (artículo en lucasferraz.com): checklist técnico de auditoría de GEO con un criterio de aprobación por ítem, de robots y renderizado a llms.txt y schema.
- [O que é GEO (Generative Engine Optimization)?](https://lucasferrazseo.com/glossario/geo/) (entrada del glosario de Lucas Ferraz SEO): qué es GEO, en qué se diferencia del SEO y cómo medir la citación en IA.
- [O que é llms.txt?](https://lucasferrazseo.com/glossario/llms-txt/) (entrada del glosario de Lucas Ferraz SEO): qué es el archivo y si vale la pena tenerlo.
- [Teste de visibilidade em IA](https://lucasferrazseo.com/ferramentas/teste-de-visibilidade-em-ia/) (herramienta en línea gratuita de Lucas Ferraz SEO): da una nota de 0 a 100 al sitio y una guía para ver si la IA cita a la empresa.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint): CLI que valida la estructura de un archivo llms.txt.
- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (búsqueda y entrenamiento) con verificador de robots.txt.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action que ejecuta verificaciones de GEO de código abierto en los pull requests.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI que valida un @graph JSON-LD: @id duplicado, referencias sueltas, nodos aislados.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Auditoría del sameAs de Organization y Person en JSON-LD: perfiles caídos, duplicados, verificación en Wikidata.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que convierte una URL en el markdown limpio que un crawler de IA lee sin JavaScript.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/ai-readiness-check/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

Código: MIT. Consulta [LICENSE](LICENSE). Datos en `ai_bots.json`: CC BY 4.0, consulta [DATA-LICENSE](DATA-LICENSE).
