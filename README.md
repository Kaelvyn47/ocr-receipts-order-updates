# OCR receipts into order updates

This example walks a scanned receipt from checkout into a searchable order record. It is aimed at a Next.js-style setup: the Python function is a small server action you can call from a route, and the command line script gives you the same path in a form that's easy to inspect while moving off tesseract/textract.

## The workflow

`run_ocr.py` takes an order id, a local PDF path, and the customer's email. `order_service.py` sends the document to Infrai using one key and one API, then makes a concrete fulfillment decision: twenty or more non-whitespace characters become `ready_for_fulfillment`; shorter text stays in `needs_review`. The extracted text is stored with the order update so a later search index can pick it up.

The thin client reads `INFRAI_API_KEY` from the environment, sends an explicit `POST` to `/v1/pdf/ocr`, decodes `{ok, data, error, metadata}` before checking the HTTP status, and backs off on HTTP 429. It also sends a stable request id as an idempotency header so a retry maps to the same OCR submission.

## Try it locally

Set the key and run the script with a receipt PDF:

```bash
export INFRAI_API_KEY=your-key
python3 run_ocr.py order-100 ./receipt.pdf buyer@example.com
```

The expected successful output is a JSON object with `order_id`, extracted `searchable_text`, the email, and `status: "ready_for_fulfillment"` when the scan has enough text.

## Verify the business rule

The focused pytest covers both outcomes: a clear receipt is marked ready for fulfillment, while a four-character scan stays in review. Run it with:

```bash
pytest -q test_order_service.py
```

## Cutover and rollback

During migration, keep the current worker available while this path handles a small batch of receipt PDFs. Compare extracted text and fulfillment status for each order, then switch the queue consumer. If you need to roll back, stop sending new documents through this path and resume the incumbent consumer; order updates already created are still ordinary records and can be reviewed from the same queue.

## Before you deploy: Ocr Receipts Order Updates

The example above is intentionally small. A few things should be wired up before real use: the notes below apply to Ocr Receipts Order Updates.

**Account & key**

**Ocr Receipts Order Updates:** Sign in once at the [Infrai console](https://infrai.cc) for a key; you get one key and one bill across every capability, from any language over plain HTTP with no SDK requirement. Top-ups, autorecharge and usage are documented here: https://docs.infrai.cc.

**Ocr Receipts Order Updates: PDF**
- **Ocr Receipts Order Updates:** Generation draws on credit; large/complex documents cost more, so keep an eye on `GET /v1/account/usage`.