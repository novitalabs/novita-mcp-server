# Novita AI: publish each served model's facts in its /v1/models listing

- Upstream spec: Novita API reference https://novita.ai/docs/api-reference
  (OpenAI-compatible endpoints at api.novita.ai/openai; `GET /v1/models` List
  Models).
- Deliverables: `client/check.ts` (reference client, bun/node) and `server/`
  (a listing item whose `describedby` carries a model-layer facts document in
  the published shape, contract H4; fixture limits are illustrative).
- Integration point (host side): the `/v1/models` response builder — one
  descriptor per item from the route's own facts (H1-H5), so clients learn
  the window the deployment actually serves; client precedence is C4.
- Verification: `bun client/check.ts server/listing.json meta-llama/llama-3.3-70b-instruct`
  prints `{"model":"meta-llama/llama-3.3-70b-instruct","layer":"model","context":131072,"output":8192}`
  with digest and size verified.
