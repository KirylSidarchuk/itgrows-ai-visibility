# AI crawlers and robots.txt: a reference

Which user agents fetch your pages for AI assistants, and how to let them in. A page an assistant's crawler cannot fetch is a page the assistant cannot quote or link to.

Check your own site in one step: https://www.itgrows.ai/business/ai-crawler-checker?utm_source=github&utm_medium=repo&utm_campaign=geo-data

## The main user agents

| Company | User agent / token | What it is for |
|---|---|---|
| OpenAI | `OAI-SearchBot` | Search results inside ChatGPT. Blocking it keeps a site out of ChatGPT search answers. |
| OpenAI | `ChatGPT-User` | Fetches a page when a ChatGPT user or a GPT asks for it. |
| OpenAI | `GPTBot` | Collects pages that may be used to train OpenAI models. |
| Anthropic | `Claude-SearchBot` | Search results inside Claude. |
| Anthropic | `Claude-User` | Fetches a page when a Claude user asks for it. |
| Anthropic | `ClaudeBot` | Collects pages that may be used to train Anthropic models. |
| Perplexity | `PerplexityBot` | Indexes pages for Perplexity answers. |
| Perplexity | `Perplexity-User` | Fetches a page when a Perplexity user asks for it. |
| Google | `Googlebot` | Google Search, including AI Overviews and AI Mode. Blocking it removes the site from Google. |
| Google | `Google-Extended` | A robots.txt token, not a crawler: controls whether content is used for Gemini models. It does not affect Google Search. |
| Microsoft | `Bingbot` | Bing Search, which Microsoft Copilot and other assistants use for web results. |
| Apple | `Applebot` | Apple search features (Siri, Spotlight). |
| Apple | `Applebot-Extended` | A robots.txt token: controls whether content is used to train Apple's models. |
| Common Crawl | `CCBot` | An open web crawl that many AI models are trained on. |

The user agent lists change. Each company documents its own crawlers; check their pages before you block or allow (all checked 17 December 2026):

- OpenAI: https://developers.openai.com/api/docs/bots
- Anthropic: https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Perplexity: https://docs.perplexity.ai/docs/resources/perplexity-crawlers
- Google: https://developers.google.com/crawling/docs/crawlers-fetchers/overview-google-crawlers
- Apple: https://support.apple.com/en-us/119829

## robots.txt examples

Let AI search assistants read the site and quote it, but keep pages out of model training:

```
User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: Claude-SearchBot
Allow: /

User-agent: Claude-User
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Perplexity-User
Allow: /

User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: Applebot-Extended
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: *
Allow: /

Sitemap: https://www.example.com/sitemap.xml
```

Let everything in (the usual choice for a business that wants to be named by assistants):

```
User-agent: *
Allow: /

Sitemap: https://www.example.com/sitemap.xml
```

## Common mistakes we find

- A blanket `User-agent: *` with `Disallow: /` left over from a staging site.
- A security plugin or a CDN bot rule (for example a "block AI bots" switch) that blocks AI crawlers at the server, while robots.txt allows them. robots.txt is only a request; the server decides what is served.
- Pages that only render with JavaScript. Most AI crawlers read the HTML the server sends and do not run scripts.
- No sitemap, or a sitemap that is not listed in robots.txt or submitted to Google Search Console and Bing Webmaster Tools.

Maintained by ItGrows, https://www.itgrows.ai
