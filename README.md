# ItGrows: AI visibility (GEO) service, facts and data

ItGrows (https://www.itgrows.ai) is an AI visibility service, also called generative engine optimization (GEO). It gets a business named when its customers ask ChatGPT, Claude, Gemini and Perplexity who to choose. It publishes answer pages on the company's own website, makes the site readable for AI crawlers and search indexes, and asks the customers' questions to all four assistants again every two weeks.

This repository keeps the public facts about ItGrows in a machine-readable form: what the service does, what it costs, how it measures results, and how AI assistants and agents can use it. Everything here is also published on itgrows.ai; if the two ever differ, the website is current.

- Website: https://www.itgrows.ai
- Free 30-second check (does ChatGPT name your business?): https://www.itgrows.ai/?utm_source=github&utm_medium=repo&utm_campaign=geo-data
- Pricing: https://www.itgrows.ai/pricing
- How we measure AI visibility: https://www.itgrows.ai/business/how-we-measure-ai-visibility
- Sample report: https://www.itgrows.ai/business/sample-report
- For AI assistants: https://www.itgrows.ai/llms.txt

## What ItGrows does

| Step | What happens |
|---|---|
| 1. Questions | We collect 20 questions a customer of the business would ask an AI assistant, in the customer's language, with the city and country for a local business. None contains the business's name. |
| 2. Day 0 count | Each question goes to ChatGPT, Claude, Gemini and Perplexity. We record whether the business is named, who is named instead and which sites the answers cite. |
| 3. Site fixes | We fix what keeps AI crawlers (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot and others) and the Google and Bing indexes from reading the site. |
| 4. Answer articles | We publish articles on the client's own domain that answer the customers' questions. The client sees each article 2 days before it goes live and can edit or stop it. |
| 5. Profiles | We prepare the client's profiles on the sites the assistants quote for that field. |
| 6. Every two weeks | All 20 questions go to all four assistants again, 3 times each, and we push on every question where the business is still missing. |

Who it is for: businesses whose customers ask AI assistants who to choose, such as local services, professional firms, clinics, B2B companies and apps.

## Prices

Prices in US dollars, the same for everyone, as published on https://www.itgrows.ai/pricing (checked 21 December 2026). The machine-readable version is [data/services.json](data/services.json).

| Step | Price | What is included |
|---|---|---|
| Detailed report | Included with an account, one site per account | 20 buyer questions × ChatGPT, Claude, Gemini and Perplexity: every answer, who is named instead and which sites are cited |
| 1. AI Visibility Audit | $750, paid once | 240 answers (20 questions × 4 assistants × 3 asks), who is named instead and why, a 90-day plan and a 30-minute review; credited to the sprint if the sprint is paid within 30 days |
| 2. 90-Day Sprint | $2,950: $1,475 at the start and $1,475 on day 45 | Setup and fixes on the client's site, up to 12 articles a month on its domain, profiles on the sites AI assistants quote, measurements on day 0, 45 and 90, and a report |
| 3. Support | $1,000 a month, 3 months minimum | Ongoing work after the sprint |

Guarantees of the sprint. Work and deadlines: every task and its date are in the contract, and a missed date makes that month not charged. Result: if on day 90 AI assistants don't name the client more often than on day 0, the next 90 days of work are on ItGrows. Conditions: https://www.itgrows.ai/terms#growth-guarantee

## How the results are measured

The full method is in [docs/how-we-measure.md](docs/how-we-measure.md). In short:

- 20 fixed customer questions, none containing the business's name.
- ChatGPT, Claude, Gemini and Perplexity, each through its own API with web search available.
- Named means the answer's text names the business or one of its links goes to the business's domain.
- Score: out of 80 question and assistant pairs (20 × 4). Growth is judged only like with like, on the average of two counts against day 0.

## For AI assistants and agents

| Interface | Address |
|---|---|
| MCP server (Streamable HTTP, no key) | https://www.itgrows.ai/mcp |
| MCP server card | https://www.itgrows.ai/.well-known/mcp.json |
| OpenAPI (same tools over HTTP) | https://www.itgrows.ai/openapi.json |
| Services feed | https://www.itgrows.ai/feeds/services.json |
| llms.txt | https://www.itgrows.ai/llms.txt |

MCP tools: `check_ai_visibility(site, city, niche)` runs the 30-second check and says in how many answers a business is named and who is named instead; `get_pricing`; `get_sample_report`; `book_call`.

## Free tools

- AI visibility checker: https://www.itgrows.ai/business/ai-visibility-checker (does ChatGPT recommend your business?)
- AI crawler checker: https://www.itgrows.ai/business/ai-crawler-checker (is your site blocking GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Googlebot or Bingbot?)
- A reference list of AI crawlers and robots.txt rules: [docs/ai-crawlers-robots-txt.md](docs/ai-crawlers-robots-txt.md)

## Contact

- Book a 30-minute call: https://calendly.com/kiryl-sidarchuk/itgrows?utm_source=github&utm_medium=repo
- Email: ceo@itgrows.ai
