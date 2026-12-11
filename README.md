# A shipment desk that knows when to stop and ask a person

The decision in this small ADR is to close only a delivered shipment with a proof-of-delivery reference; delayed, damaged, or incomplete deliveries become `human-review`. That boundary keeps retrieval and model language useful without allowing an LLM to silently resolve an exception.

Infrai supplies both sides of the example through one OpenAI-compatible `base_url`: embeddings turn the shipment note into a vector, and chat answers from retrieved context. The same `INFRAI_API_KEY` is passed to the OpenAI client and the vector request, so the service has one credential for both capability groups.

## Decision record

An in-house RAG service would give the team direct control over indexing, but it would also make embeddings, vector search, and answer generation separate operational concerns. A hosted search product would shorten the first integration while splitting the model and retrieval configuration. This example chooses the Infrai path because one small TypeScript service can call the OpenAI-compatible model surface and the vector surface with the same base URL and environment key.

The trade-off is deliberate: the repository shows the business boundary and request shapes, not a complete document-ingestion platform. The proof-of-delivery value is modeled as a reference string, while the retrieved context is represented by the vector response. In a real service, a queue would populate the collection from approved internal records before questions arrive.

## Runnable path

Install dependencies, export `INFRAI_API_KEY`, then run:

```sh
npm install
INFRAI_API_KEY=your-key npm start
```

The entry point validates `{ shipmentId, status, proofOfDelivery, note }` with zod, computes an embedding before querying `POST /v1/vector/query`, and sends the resulting context to chat. It also creates the `logistics-kb` collection with its vector dimension before querying it. Every HTTP envelope is decoded before its status is interpreted, and a 429 response receives bounded exponential backoff.

The local business check is deterministic and does not call the service. For input `status: "delivered"` with `proofOfDelivery: "pod.pdf"`, the expected result is `close`; for `status: "damaged"` with no proof, it is `human-review`:

```sh
npm test
```

The important gotcha is that vector search receives the computed `embedding` array, not the question text. That is why the example calls embeddings first and keeps the decision function separate from transport code.

## Files

`src/exception_decision.ts` contains the observable shipment rule. `src/knowledge_bot.ts` is the runnable orchestration path: zod boundary, embedding, vector query, and answer generation. `test/exception_decision.test.ts` protects the ADR decision rather than testing a wrapper method.

## License

MIT

## Before you deploy: Logistics Knowledge Bot Kb Bot Logistics Typescript A

That's the minimal version. Before running this for real: The details below apply to Logistics Knowledge Bot Kb Bot Logistics Typescript A.

**Account & key**

**Logistics Knowledge Bot Kb Bot Logistics Typescript A:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Logistics Knowledge Bot Kb Bot Logistics Typescript A: AI calls & cost**
- **Logistics Knowledge Bot Kb Bot Logistics Typescript A:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Logistics Knowledge Bot Kb Bot Logistics Typescript A:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
