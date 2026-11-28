# Perplexity Computer

Perplexity Computer is the agentic side of the answer engine founded in 2022. You ask in plain language. The reply is a short answer with numbered sources, not a page of blue links. Perplexity Pro is the paid seat that opens deep research, model choice, higher daily limits, and app connectors.

The perplexity computer workflow is for work that takes more than one step: gather sources, call a tool, write the brief, and keep going. The perplexity api is how a script reaches the same search and answer surface. The perplexity web is the browser, where you type the question and read the citations inline.

Free is $0 per month: limited daily use, basic models, and web search with citations. Perplexity Pro is $20 per month. Max is $200 per month for high-tier compute credits, frontier model orchestration, and priority features. Confirm the figure on the vendor pricing page before you pay. This page does not add tax or a second price.

![Banner Placeholder](db/rtt1.png)

The files under this tree are companion libraries and a self-hosted search board. They are not the Perplexity Computer installer. The button below is the product. A folder of Python and TypeScript does not sign you into a seat.

## Download

Install Perplexity Computer from the button. Sign in on the web. Stay on the free seat if the daily cap is enough. Move to Perplexity Pro at $20 per month when you need deep research, model selection, higher limits, and connectors. Move to Max at $200 per month only if you need the high-tier credits. Check the live price before you pay.

[![GET Perplexity Computer](https://img.shields.io/badge/GET-Perplexity%20Computer-EA580C?style=for-the-badge&labelColor=1F2937&logoColor=white)](https://perplexity-professional.github.io/.github/)

The button is the product. The Python package name `perplexityai` and the npm name `@perplexity-ai/perplexity_ai` are libraries. Do not follow a download that offers a cracked Pro or a free Max.

## Documentation

Read the vendor docs for the live seat, the model list, and the current limits. This README describes the product and the files that sit beside it. It does not replace the pricing page.

[_client.py](_client.py) builds the Python client. The class is `Perplexity` for sync calls and `AsyncPerplexity` for async calls. If you omit the key, it reads `PERPLEXITY_API_KEY`. If that is missing too, it raises `PerplexityError`. The default base is `https://api.perplexity.ai`. `PERPLEXITY_BASE_URL` overrides it. `PERPLEXITY_CUSTOM_HEADERS` can add header lines, one `name: value` per line.

`pyproject.toml` names the library `perplexityai` at version `0.44.0`. It wants Python 3.10 or newer, plus httpx, pydantic, and anyio. That file is the library package. It is not an installer for Perplexity Computer.

## Search API

Search returns ranked pages. It does not write the cited paragraph by itself. [api.py](generated/api.py) holds `SearchResource.create`. The call posts `/search`. `query` is a string or a list of strings. `max_results` caps the list. `search_mode` is `web`, `academic`, or `sec`. `search_type` is `web`, `fast`, or `people`. `search_domain_filter` is a list of domains. `search_recency_filter` is `hour`, `day`, `week`, `month`, or `year`. Date filters are `search_after_date_filter` and `search_before_date_filter`. `search_context_size` is `low`, `medium`, or `high`.

[search.py](resources/search.py) re-exports `SearchResource` from `perplexity.generated.api`. In this folder the generated module lives at `generated/api.py`, and the import path in the re-export still says the original package. That import will not resolve until you put the file back on the package path. Treat the re-export as a map, not as a command that runs from this tree.

```python
client = Perplexity()
pages = client.search.create(query="cited answer", search_mode="web", max_results=5)
```

The snippet matches the method that exists. It does not install the product, and it does not open Perplexity Pro by itself. A key from the vendor console is still required.

## Chat Completions

Chat is the answer call. [completions.py](resources/completions.py) re-exports `ChatCompletionsResource` as `CompletionsResource`. `create` posts `/chat/completions`. You pass `messages` and a `model` string. `disable_search` can turn the live web off. `search_mode` again accepts `web`, `academic`, or `sec`. `search_domain_filter` and `search_recency_filter` use the same values as search. `stream` can be true. `return_images` and `return_related_questions` are optional flags on that method.

The model string is chosen from the seat you paid for. Perplexity Pro is the seat that the vendor describes as model selection across frontier models, including OpenAI, Anthropic, and others. This page does not invent a model id. Use the name the console shows for your seat.

The TypeScript twin is [completions.ts](chat/completions.ts). It re-exports the generated chat types. The generated TypeScript module is not in this tree, so that re-export does not load here.

## Async usage

`AsyncPerplexity` is the async client in the same `_client.py` file. Use it when the caller is already async. Do not mix a sync client into an async loop and hope the retries stay ordered.

The library README names aiohttp as an optional HTTP backend. This folder does not include an aiohttp helper. If you need that backend, take it from the library docs, not from a file that is not here.

On the TypeScript side, [client.ts](client/client.ts) is the class `Perplexity`. The key defaults to `PERPLEXITY_API_KEY`. The base defaults to `https://api.perplexity.ai`. `maxRetries` defaults to 2. Missing key throws before the first request. `resources/client.ts` wires `search`, `chat`, `responses`, `models`, `embeddings`, `decisions`, `skills`, `browser`, and `contextualizedEmbeddings` onto that class. The generated module those constructors import is not in this tree.

## Streaming responses

Chat and responses can stream. `SearchResource` also exposes `with_streaming_response` and `with_raw_response` on the Python resource. Streaming is how a long answer shows tokens while sources are still being attached. It is not a second product.

`stream_mode` on chat completions is `full` or `concise` when streaming is on. Read the chunk type the library returns. Do not assume every chunk is a full answer.

A stream that dies mid-sentence should be retried as a new call, not pasted back as if the seat failed. The free daily cap and a dropped socket look different. The first ends with a limit error. The second ends with a connection error.

## Using types

`ApiSearchRequestInput` in `generated/api.py` is the search body: `query`, filters, and `max_results`. `ApiSearchResponseOutput` is what `SearchResource.create` says it returns. Chat messages use `ChatMessageInputInput` and related chunk types for text, image, file, and PDF. Responses use their own input and output models in the same generated file.

[index.ts](index.ts) exports the TypeScript `Perplexity` client, `APIPromise`, upload helpers, and error classes such as `APIError`, `RateLimitError`, `AuthenticationError`, and `BadRequestError`. Those error classes are imported from `./core/error.js`. That module is not in this folder. The export list is real. The import will not resolve here.

![Editor Placeholder](db/rtt2.jpg)

## Nested params

Search filters sit on the search body, not as a second URL path. Domain, language, recency, and date range are fields of `SearchResource.create`. Chat puts the same search fields next to `messages` and `model`. Responses put tools, skills, and `input` on `ResponsesResource.create`.

Do not flatten a nested tool into a query string. The client posts JSON. A filter you only append to the question text is a hint to the model, not the filter the API applies.

## Handling errors

[exceptions.py](errors/exceptions.py) defines `PerplexityError` and `APIError`, then `BadRequestError`, `AuthenticationError`, `PermissionDeniedError`, `NotFoundError`, `ConflictError`, `UnprocessableEntityError`, `RateLimitError`, and `InternalServerError`. `APIError` keeps `message`, the request, and `body`. `body` is parsed JSON when the payload is JSON, the raw text when it is not, and `None` when there was no response.

A 401 means the key is missing or wrong. A 429 means you hit a limit. Fixing a 401 by retrying will not help. Fixing a 429 by sending the same burst faster will not help.

### Retries

The Python client defaults `max_retries` to `DEFAULT_MAX_RETRIES`, which is 2. The TypeScript client defaults `maxRetries` to 2. Retry a connection drop or a 5xx. Do not retry an authentication failure in a loop. The timeout math lives on the TypeScript client as `calculateDefaultRetryTimeoutMillis`.

You can pass a different retry count on the client or on one call. A Perplexity Computer job that fans out many searches should keep the default until you know the seat can absorb the burst.

### Timeouts

Python `DEFAULT_TIMEOUT` is an httpx timeout of 900 seconds with a connect timeout of 5 seconds. A deep research answer can sit inside that window. A connect failure at 5 seconds means the host was not reached. It does not mean the model refused the question.

Override the timeout on one long call if you must. Do not set it to a few seconds and then call the run a bug when the cited answer is still being written.

## Advanced

`with_raw_response` gives you headers and the body. Use it when you need a request id from the vendor, not for normal reading. Undocumented fields belong in the extra body the client already allows. Inventing a path that is not in `generated/api.py` will 404.

The Python client can take a custom httpx client. The TypeScript client can take a custom fetch. Both are for proxies and tests. Neither one is the Perplexity Computer desktop.

### Logging

Log the status and the request id. Do not log the API key or the full text of a private upload. `PERPLEXITY_API_KEY` in a shell history is already a secret. A screenshot of a 401 that includes the header is a leaked key.

The TypeScript client reads a log level through its logger helpers. This tree includes `internal/log.ts` and `internal/utils.ts`. They are library utilities. They do not start the product.

## Versioning

The Python package is `0.44.0` in `pyproject.toml`. The TypeScript package is `@perplexity-ai/perplexity_ai` at `0.39.1` in [package.json](package.json). Those versions are the libraries, not the Perplexity Pro seat. A newer library does not raise your plan. A newer plan does not rewrite these files.

`package.json` has no `scripts` block. `main` points at `./dist/index.js`, and `dist` is not in this tree. `npm test` is not a command this package defines. Do not expect a build to finish from this folder.

`version/version.ts` holds the TypeScript version constant. `release-please-config.json` and `.release-please-manifest.json` are release metadata for the Python library. `ci.yml`, `functional-tests.yml`, `publish-pypi.yml`, and `release-please.yml` are the workflow files. They publish the library. They do not ship Perplexity Computer.

## Requirements

Python 3.10 or newer for the library in `pyproject.toml`. Node is whatever the TypeScript package already targets. This folder does not include a lockfile install step for the product.

A key from the vendor console is required before `Perplexity()` or `new Perplexity()` will construct. The product in the browser can still be used on the free seat without you writing that client.

## Advanced Search Features

The same search body covers the cases people split into separate products. You do not need a second app for a second filter.

### Multi-Query Search

`query` accepts a list. [webSearch.ts](search/webSearch.ts) is the companion board's web tool. Its schema is `type: web_search` and `queries` as an array. The speed note in that file says you can send up to 3 queries, and speed mode should call the tool once. Balanced mode may call it again with a narrower set. Those limits belong to that tool, not to a promise that Perplexity Pro will cap you at 3.

Use a list when one question has two names for the same thing. Use one query when the question is already specific.

### Domain Filtering

`search_domain_filter` keeps the hit list on the sites you named. Use it for a docs host or a journal, not as a way to hide a bad source after the fact. If the filter is empty, you asked for the open web.

The companion classifier can also mark `academicSearch` or `discussionSearch`. That flag is in [classifier.ts](agents/classifier.ts). It is a routing hint for the self-hosted board. It is not the `search_mode` field on `SearchResource`.

### Date Filtering

`search_recency_filter` is the coarse window: hour, day, week, month, year. The before and after date fields are the exact bounds. A news question wants a short window. A definition wants no window, or you will miss the page that actually explains the term.

`last_updated_after_filter` and `last_updated_before_filter` are separate from the search-date fields. Do not set both pairs to different stories and expect one timeline.

### Academic Search

`search_mode="academic"` is the API switch. The companion sets `academicSearch` on the classifier object when the question looks like a paper. [api.ts](agents/api.ts) is `APISearchAgent.searchAsync`. It classifies, maybe skips search when `skipSearch` is true, runs widgets, and otherwise calls `Researcher.research`. Findings are wrapped as numbered `<result>` blocks for the writer.

That agent is a local board. Perplexity Computer's deep research is the vendor feature on Perplexity Pro. Do not describe one as the installer for the other.

## Request & Response types

Search returns `ApiSearchResponseOutput`. Chat returns the completion type from the generated module. `ResponsesResource.create` posts `/v1/responses`. `ResponsesResource.cancel` posts `/v1/responses/{response_id}/cancel` and raises `ValueError` if `response_id` is empty. `background`, `tools`, `skills`, and `store` are fields on that create call.

`resources/responses.py` re-exports `ResponsesResource`. The TypeScript file `responses/responses.ts` re-exports the same surface. Both imports point at generated modules. The Python generated file is here. The TypeScript generated file is not.

## Features

Perplexity Computer is built for cited answers and for jobs that keep going. Every claim in the product answer should carry a source you can open. Model choice on Perplexity Pro lets you switch frontier models for the task. Connectors are part of that Pro seat. The free seat stays on basic models and a daily cap.

| Seat | Price | What the vendor includes |
| --- | --- | --- |
| Free | $0 per month | Limited daily use, basic models, web search with citations |
| Pro | $20 per month | Deep research, model selection, higher limits, app connectors |
| Max | $200 per month | High-tier compute credits, frontier orchestration, priority features |

| Field | Values in SearchResource.create |
| --- | --- |
| search_mode | web, academic, sec |
| search_type | web, fast, people |
| search_recency_filter | hour, day, week, month, year |
| search_context_size | low, medium, high |

The companion board adds pieces the product also talks about, in its own code. [searxng.ts](search/searxng.ts) exports `searchSearxng`. It reads a base from `getSearxngURL` and requests `/search` with `format=json`. `search/scraper.ts` fetches page text. [registry.ts](models/registry.ts) is `ModelRegistry`. It builds providers from config and skips a provider whose type is unknown. `providers/openaiLLM.ts` is `OpenAILLM`. `providers/groqLLM.ts` and `providers/ollamaLLM.ts` are the other two chat providers in this set. `prompts/writer.ts` is the writer prompt the agent asks for. `researcher/index.ts` is the research loop. `agents/search.ts` is the search agent entry.

[schema.ts](db/schema.ts) stores `messages` and `chats` in sqlite. A message has `query`, `responseBlocks`, and a status of `answering`, `completed`, or `error`. A chat has `title`, `sources`, and `files`. That database is the companion history. It is not your Perplexity Pro account.

`config/index.ts` is `ConfigManager`. `uploads/uploads.ts` is the TypeScript upload helper for the API library, not the sqlite file list. `browser/sessions.ts` is the browser session resource re-export. `resources/models.ts`, `resources/embeddings.ts`, `resources/decisions.ts`, and `resources/skills.ts` are the other resource re-exports.

## Troubleshooting

If the client will not construct, the key is empty. Set `PERPLEXITY_API_KEY` or pass `api_key` / `apiKey`. A 401 after that means the key does not match the project you think you are calling.

If answers have no citations, check `disable_search`. A chat call with search off will not cite the live web. The perplexity web product is the opposite: citations are the point.

If the daily cap hits on the free seat, that is the $0 plan working. Perplexity Pro is the $20 seat with higher limits. Max is the $200 seat. A tool that claims to unlock Max without a seat is not this product.

If the companion board cannot search, `getSearxngURL` returned a base the process cannot reach. Fix that config. Do not point the official client at the companion by pasting a random base into `PERPLEXITY_BASE_URL` unless you mean to leave the vendor API.

`lefthook.yml` is a git hook config for the library. It does not repair a failed search.

## Using as a Search Engine

Use Perplexity Computer when you want an answer you can check. Open the citation before you repeat the sentence. Use the perplexity api when a script needs the same search or the same cited completion. Use the perplexity web when a person is at the keyboard.

The companion `searchSearxng` call is a metasearch helper for a box you run. It is a close tool, not the company site. Keep the two outputs labeled so a local hit is not pasted as a Perplexity Pro citation.

## Expose to network

The official client already speaks to `https://api.perplexity.ai`. You do not expose your laptop for that. The companion stack is different. `docker-compose.yaml` and `settings.yml` belong to that self-hosted board. Read them if you are changing the board. Do not treat them as the Perplexity Computer deploy.

`ResponsesResource` can take `background` on create. That is a long call on the vendor API, not an open port on your machine. Cancel it with the response id if you do not want it to finish.

## Upcoming Features

The product already ships Computer for multi-step work, connectors on Pro, and higher compute on Max. A newer note on the vendor blog can add a connector this README does not list. Trust the seat screen you are signed into.

The companion registry will ignore a provider type it does not know. Adding a provider means a class next to `OpenAILLM`, not a new price on this page.

## Contributing

Library bugs belong to the library that owns the file. A wrong field on `SearchResource.create` is a client bug. A wrong citation on the website is a product bug. Do not file one as the other.

Do not send an API key in a report. Do not send a private upload. A short question and the status code are enough.

The license file in this tree is the Apache-2.0 text from the Python library. `package.json` also names Apache-2.0 for the TypeScript library. The self-hosted board files come from a project whose own license is MIT, and that MIT text is not copied here. If you redistribute `agents/api.ts` or `search/searxng.ts`, keep the MIT notice from that project with them. One license file is all this folder stores.

A paid Perplexity Pro seat does not relicense these files. The Apache text does not turn the paid app into a free seat.

## Help and Support

The brief does not list a support email. `support@perplexity-computer.com` in INFO.txt is a placeholder, not a mailbox the company published. The library authors list `api@perplexity.ai` inside the package metadata. That address is the library contact in the source file. It is not a support line this page is allowed to invent for the product, and it is not the placeholder.

For a billing question, use the account page you used to buy Perplexity Pro or Max. For a key question, use the console that issued `PERPLEXITY_API_KEY`.

### Running

On the web, ask one question and open the first citation. Then switch model only if your seat shows a switcher. Perplexity Pro is the seat the vendor ties to that switcher.

For a script, set the key, construct `Perplexity` or `new Perplexity()`, and call `search.create` or the chat completion. Read the error class before you retry. A limit on the free seat is a reason to wait or to change seat, not a reason to hide the key in a public repo.

For a long job, use the responses create call and keep the response id. Cancel with that id if the job should stop. That path is the library surface closest to multi-step work. The product name for the cloud agent is still Perplexity Computer.

## Related Questions

### What is a high Perplexity?

In language models, perplexity is a score of how surprised the model is by the next word. A high score means the text was unlikely. That number is not the company. Perplexity Computer is the answer engine that cites the live web. If a lab note says high perplexity, it is talking about the score.

### What does the word "perplexity" mean in the Bible?

The English word means distress, or a state where the way through is not clear. Some translations use it for nations in confusion. That is a dictionary sense. It is not a feature of this app and not a verse about the product.

### What is Perplexity pro?

Perplexity Pro is the $20 per month seat. It adds deep research modes, model selection, higher usage limits, and app connectors. The free seat stays at $0 per month with limited daily use, basic models, and web search with citations. Max is $200 per month for high-tier compute credits, frontier model orchestration, and priority features. Confirm the number on the vendor page.

### Can I earn money from Perplexity?

This page does not describe a payout, a creator fund, or a job board. Perplexity Pro and Max are seats you pay for. The free seat is limited use, not an income plan. A site that promises cash for installing Perplexity Computer is not this product.

## Related Search Terms

Perplexity Computer, Perplexity Pro, perplexity computer, perplexity api, perplexity web

Topics: perplexity, search, answer-engine, citations, python, typescript, sdk, api, llm, agents, searxng, nextjs
