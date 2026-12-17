# How ItGrows measures AI visibility

Source: https://www.itgrows.ai/business/how-we-measure-ai-visibility (settings as of November 2026).

Every count of AI answers ItGrows reports, in the detailed report, in the client cabinet, in the growth guarantee and on our own apps, comes from one method: the questions a business's customers ask, put to ChatGPT, Claude, Gemini and Perplexity, counted the same way every two weeks.

## The rules of the count

| Rule | Detail |
|---|---|
| Questions | 20 questions a customer would type, in the customer's language, with the city and country for a business that serves one area. None contains the business's name. They are fixed on day 0 and stay the same for every later count. |
| Assistants | ChatGPT, Claude, Gemini and Perplexity, each through its own API with web search available. Each assistant decides for itself whether to search, as it does for its users. |
| Asks | On a paid plan every question goes to every assistant 3 times: 240 answers per count, every two weeks. The detailed report asks each question once: 80 answers. |
| Named | An answer names the business when its text names the business or one of its links goes to the business's domain or a subdomain of it. A page on someone else's site whose address contains the name does not count. |
| Score | Out of 80 question and assistant pairs (20 × 4). A pair counts when at least one of its answers names the business. An answer that never came back (an API error) is left out, never counted as "not named". |
| Growth | Only like with like: the same questions and the same number of asks. Growth is judged by the average of two counts against day 0, never by one answer. |

## How each assistant is asked

| Assistant | How |
|---|---|
| ChatGPT | OpenAI Responses API with the web search tool. No location is sent unless a site is measured for one country. |
| Claude | Anthropic API with the web search tool, up to 5 searches per answer. |
| Gemini | Gemini API with Google Search grounding. |
| Perplexity | Perplexity API, fast preset. |

Why ChatGPT through its API: a count is only worth something if it can be repeated with the same model and settings, with every answer saved with its links. On 25 November 2026 we asked 15 questions in chatgpt.com in a temporary chat with no memory: whether the business was named matched our API count on 14 of the 15.

## What the count cannot tell you

- The consumer apps can differ from the API: another model behind the same name, the user's memory and history, the user's location.
- Assistants decide whether to search. In our November 2026 counts the ChatGPT model searched the web in 46% of its answers; an answer from memory changes slowly, whatever is published.
- One count is a sample. The same question asked twice can name different businesses.
- Named is not the same as recommended first. The count records whether the business is in the answer, not its position.
- The count measures names, not visits. Assistants answer in place, so an answer that names a business often sends no click.

## What is read next to the count

Not part of the score, but read every two weeks: impressions in Google's AI features (Google Search Console), how often Microsoft Copilot cites the site (Bing Webmaster Tools, AI Performance), whether the site's pages are in Bing's and Google's indexes, and, on blogs ItGrows hosts, which AI crawlers fetched which pages.
