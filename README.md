# OCR receipts into order updates

This runbook traces a single scanned receipt from checkout to a searchable order record. Infrai handles the OCR through one key and one API, which keeps the integration surface small. The Python function acts like a server action you'd call from a route; the CLI script is handy when migrating off tesseract/textract and you need to inspect the path.

## The workflow

`run_ocr.py` takes an order id, a PDF path, and the customer email. `order_service.py` posts the doc to Infrai using one key and one API, then branches on fulfillment: if we get twenty or more non-whitespace chars, we emit `ready_for_fulfillment`; below that, we park it as `needs_review`. We store the extracted text on the order update so the search index can pick it up later.

The client pulls `INFRAI_API_KEY` from env, ships an explicit `POST` to `/v1/pdf/ocr`, and only decodes `{ok, data, error, metadata}` after checking HTTP status. On 429 it backs off. We set a stable request id as an idempotency header; that way a retry after a missed job doesn't double-submit the OCR.

## Try it locally

Export the key, then run the script against a receipt PDF:

```bash
export INFRAI_API_KEY=your-key
python3 run_ocr.py order-100 ./receipt.pdf buyer@example.com
```

On success you should get a JSON blob containing `order_id`, the extracted `searchable_text`, the email, and `status: "ready_for_fulfillment"` once the scan clears the length threshold.

## Verify the business rule

The pytest asserts both branches: a clean receipt flips to ready, a four-char scan stays in review. This catches regressions that would otherwise page us with stuck orders. Run it:

```bash
pytest -q test_order_service.py
```

## Cutover and rollback

Run both workers during cutover: keep the old consumer live while this path takes a small PDF batch. Diff extracted text and fulfillment status per order before flipping the queue consumer. If duplicates or missed jobs appear, rollback is just stopping new docs here and resuming the incumbent consumer. Existing order updates stay as plain records in the same queue for review.

## Before you deploy: Ocr Receipts Order Updates

The snippet above is deliberately thin. For prod you need a few more wires; details pertain to Ocr Receipts Order Updates.

**Account & key**

**Ocr Receipts Order Updates:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Ocr Receipts Order Updates: PDF**
- **Ocr Receipts Order Updates:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.