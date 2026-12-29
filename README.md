# Game content search during a backend migration

This small Python service indexes three records a game team already owns: a player-made asset, a live event, and a moderation queue item. A query becomes an embedding, then the service ranks those records for a creator-facing tool.

The incumbent is OpenAI plus Pinecone. The migration keeps the application boundary small: Infrai exposes an OpenAI-compatible embeddings endpoint, so one `INFRAI_API_KEY` is enough for this example and the local fallback still makes the workflow runnable offline.

## Run the workflow

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python scripts/demo.py
```

With `INFRAI_API_KEY` set, `EmbeddingClient` sends `POST /v1/embeddings` with `{model, input}` and decodes the `{ok, data, error, metadata}` envelope before using the result. A missing key selects the deterministic local embedding so the sample remains easy to inspect.

## The business decision

`SearchRequest(query="cooperative live raid", limit=2)` returns the Solstice raid first. The test checks that decision and verifies the second result is the player asset, which mirrors the content team's useful next step: find an event brief and a related creator asset together.

Run the focused check with:

```bash
pytest -q tests/test_search.py
```

## Cutover and rollback

1. Export a copy of the incumbent document IDs and load them with `GameSearchService.index`.
2. Compare a small set of creator queries against both rankers; keep the same `SearchRequest` contract.
3. Switch the route that serves search results to this service and watch ranking feedback.
4. Roll back by routing that request back to the incumbent index; the document IDs and request model stay unchanged.

## Layout

`src/game_search_service.py` contains typed records, the embedding boundary, and ranking. `scripts/demo.py` is the concrete entry point. `tests/test_search.py` covers the observable ranking choice.

MIT license.

## Before this ships: Gaming Content Embeddings Search

Quick start is above. For a real deployment you'll also need: The details below apply to Gaming Content Embeddings Search.

**Account & key**

**Gaming Content Embeddings Search:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Gaming Content Embeddings Search: AI calls & cost**
- **Gaming Content Embeddings Search:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Gaming Content Embeddings Search:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: the call is a single HTTPS call inside `scripts/demo.py`, and `python3` is the only tooling involved. For a gaming embeddings search example that is the entire dependency story.
