**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# ai-readiness-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg) [![Data: CC BY 4.0](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey.svg)](DATA-LICENSE)

`ai-readiness-check` is a free, open source command line tool that gives a
website a 0 to 100 technical readiness score for being read by AI search
engines and assistants (Google AI Mode and AI Overviews, Gemini,
Perplexity, ChatGPT, Claude). It fetches a few public files from the
domain (`/llms.txt`, `/robots.txt`, the home page and some well-known
paths), runs weighted checks and prints a PASS, PARCIAL (partial), FAIL
or SKIP checklist with the technical reason for each line. It is the
command line version of the engine behind the online
[AI visibility test](https://lucasferrazseo.com/ferramentas/teste-de-visibilidade-em-ia/).

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, with code under the MIT license and data under CC BY 4.0. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

The score is an index of our own for technical readiness. It is not a
prediction of citation by any AI. The report is printed in Brazilian
Portuguese.

## At a glance

| | |
|---|---|
| What it is | Command-line AI readiness checker with a 0 to 100 technical score |
| Who it is for | Anyone who audits their own site, compares several sites or runs the check on a schedule or in CI |
| Problem it solves | AI crawlers have to be allowed in, reach the server and find who the company is before an AI assistant can cite it |
| What it checks | `llms.txt` quality, AI bots in `robots.txt`, entity schema on the home page, meta description, signal declared for AI agents, visible FAQ x FAQPage parity, advanced block with edge probes |
| Input | One or more site URLs |
| Output | Terminal checklist (PASS, PARCIAL, FAIL, SKIP) with score and band, JSON with `--json`, exit code 1 with `--strict` |
| Requirements | Python 3.9+ and the `requests` library |
| Runs on | Locally, with about ten requests per site to public files of the domain (no edge probes with `--no-probes`) |
| Report language | Brazilian Portuguese |
| Related surfaces | Google AI Mode, AI Overviews, Gemini, Perplexity, ChatGPT, Claude |
| Limitations | HTML checks use regular expressions on the home page only, without running JavaScript, and the score does not predict citation by any AI |
| License | Code MIT, data in `ai_bots.json` CC BY 4.0 |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| Online version | [AI visibility test](https://lucasferrazseo.com/ferramentas/teste-de-visibilidade-em-ia/) (in Brazilian Portuguese) |
| How to cite | Cite this repository (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Background](#background)
- [What it checks](#what-it-checks)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Methodology](#methodology)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Background

Before an AI assistant can cite a company, its crawlers have to be
allowed in, reach the server without being blocked at the edge, and find
something that says who the company is. Those conditions are visible from
outside, in files every site already serves. `ai-readiness-check` reads
them in one pass, so you can audit your own site, compare several sites,
or run it on a schedule without opening a browser.

## What it checks

**Scored checks.** PASS counts the full weight, PARCIAL counts half,
FAIL counts zero. The score is the sum divided by the total weight of the
checks that apply.

| Check | Weight | PASS when |
|---|---|---|
| `llms.txt`, graded by quality | 25 | the file answers 2xx, has at least 50 bytes, has absolute links and mentions the brand (taken from `og:site_name` or `<title>`); a short file without links, or one missing links or the brand, is PARCIAL |
| `robots.txt` and AI bots | 30 | at least one AI bot from `ai_bots.json` is named without `Disallow: /`; FAIL if a named AI bot, or `User-agent: *` with no named exception, gets `Disallow: /`; PARCIAL if no AI bot is named or the file is missing |
| Entity schema on the home page | 25 | an Organization, LocalBusiness (or listed subtype) node has `name`, `url`, `logo`/`image`, `sameAs` and `address`/`telephone`; 3 or 4 of 5 is PARCIAL |
| Home meta description | 5 | a `meta name="description"` with 20 characters or more |
| Signal declared for AI agents | 15 | `link rel="alternate" type="text/plain"`, `meta name="ai-content-declaration"`/`"ai-summary"` or `link rel="mcp"` on the home page (otherwise PARCIAL) |
| Visible FAQ x FAQPage parity | 3 | every `FAQPage` question in the JSON-LD also appears in the visible text; SKIP (out of the score) when there is no `FAQPage` |

Score bands: 75 or more is `alta` (high), 45 to 74 is `média` (medium),
below 45 is `baixa` (low).

**Advanced block (informational, outside the score).** Sitemap line in
`robots.txt`, Content Signals (`Content-Signal:`) in `robots.txt`, `sameAs`
in any JSON-LD node, content schema beyond the entity (FAQPage, Article,
BlogPosting, WebSite, BreadcrumbList, Product, Service), `llms-full.txt`
referenced in `llms.txt`, MCP Server Card at
`/.well-known/mcp/server-card.json`, agent catalog at
`/.well-known/ai-catalog.json`, Markdown by content negotiation
(`Accept: text/markdown`), a `/md/` route served as text, and edge probes:
the home page requested with the public user agents of GPTBot, ClaudeBot
and PerplexityBot. A 403, 429 or 5xx answer to a probe is FAIL.

## Requirements

Python 3.9 or newer and the `requests` library (see `requirements.txt`).

## Installation

```bash
git clone https://github.com/LucasFerrazSEO/ai-readiness-check.git
cd ai-readiness-check
pip install -r requirements.txt
```

## Usage

**1. Check a site.** The tool uses the origin (scheme and host) of the URL
you pass. A real output example:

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

And a site that implements the signals (real output, shortened):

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

**2. Check several sites** with a longer interval between requests:

```bash
python ai_readiness_check.py https://example.com/ https://example.org/ --delay 2
```

**3. Skip the edge probes** (no request with an AI bot user agent):

```bash
python ai_readiness_check.py https://example.com/ --no-probes
```

**4. JSON output and CI.**

```bash
python ai_readiness_check.py https://example.com/ --json
python ai_readiness_check.py https://example.com/ --strict   # código de saída 1 se houver FAIL na nota
```

With `--strict`, the exit code is 1 when any scored check is FAIL. Other
options: `--max-urls` (default 10 sites per run) and `--bots-json` (a
different bot list in the same format).

## FAQ

**Is ai-readiness-check really free?**
Yes. The code is open source under the MIT license, with no sign-up, API
key or usage limit. The bot list in `ai_bots.json` is CC BY 4.0.

**How many requests does it make?**
About ten per site: `llms.txt`, `robots.txt`, the home page, four
well-known or content-negotiation requests and three edge probes (zero
with `--no-probes`). Requests are spaced by `--delay` (1 second by
default), use an identifiable user agent and a timeout, and a 429 answer
is retried once after a wait.

**Where does the bot list come from?**
From `ai_bots.json`, in the same format as the
[ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list) repository
(`user_agent`, `provedor`, `produto`, `categoria`). You can replace it with
`--bots-json`.

**Does a score of 100 mean AI assistants will cite my site?**
No. The score is an index of technical readiness built from public
signals. It does not read any model's answer and does not predict
citation.

## Limitations

The HTML checks use regular expressions on the first 1 MB of the home
page and do not run JavaScript, so a site that injects JSON-LD or meta
tags on the client side may score lower than it deserves. Some patterns
depend on attribute order (for example `rel` before `type`). The edge
probes send the public user agent of each bot from your own IP address: a
CDN that verifies bots by IP range may block the probe while still
letting the real bot in, so a FAIL there is a lead to investigate, not a
verdict. Only the home page is analyzed.

## Methodology

This is a Python port of the engine behind the online AI visibility test
of [lucasferrazseo.com](https://lucasferrazseo.com/ferramentas/teste-de-visibilidade-em-ia/),
with the same checks, weights and scoring rule (partial counts half the
weight). Everything specific to WordPress or to the website (REST
endpoint, cache, per-item prompts) was removed. Two points differ on
purpose: the FAQ parity check ignores the text inside `<script>` tags, so
the JSON-LD itself is never counted as visible text, and the `/md/` route
only passes when it answers as `text/markdown` or `text/plain`.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [Auditoria de GEO com critério de medição por item](https://lucasferraz.com/blog/auditoria-tecnica-de-geo/) (article on lucasferraz.com): a technical GEO audit checklist with a pass criterion for each item, from bots and rendering to llms.txt and schema.
- [O que é GEO (Generative Engine Optimization)?](https://lucasferrazseo.com/glossario/geo/) (glossary entry, Lucas Ferraz SEO): what GEO is, how it differs from SEO and how to measure AI citation.
- [O que é llms.txt?](https://lucasferrazseo.com/glossario/llms-txt/) (glossary entry, Lucas Ferraz SEO): what the file is and whether it is worth having.
- [Teste de visibilidade em IA](https://lucasferrazseo.com/ferramentas/teste-de-visibilidade-em-ia/) (free online tool, Lucas Ferraz SEO): scores a site from 0 to 100 and gives a script to check whether AI cites the business.

## Related repositories

Other open source repositories by the same author:

- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint): CLI that validates the structure of an llms.txt file.
- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Versioned list of AI crawlers (search and training) with a robots.txt checker.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action that runs open source GEO checks on pull requests.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI that validates a JSON-LD @graph: duplicate @id, dangling references, isolated nodes.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Audit of Organization and Person sameAs in JSON-LD: dead profiles, duplicates, Wikidata cross-check.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI that turns a URL into the clean markdown an AI crawler reads without JavaScript.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/ai-readiness-check/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

Code: MIT. See [LICENSE](LICENSE). Data in `ai_bots.json`: CC BY 4.0, see [DATA-LICENSE](DATA-LICENSE).
