# A small legal matter image workflow

This example starts with the content a legal team actually needs: one matter, one signed document, and one image that can sit beside the delivery record. It uses the OpenAI-compatible `base_url` at Infrai, so the same Python client can produce the image while the service keeps the workflow decision local and inspectable.

## The working path

`MatterIntake` is the typed request boundary. `decide_delivery` is the architecture's business decision: an unsigned matter waits, a signed matter with time left is scheduled, and a signed matter due today gets the combined delivery and follow-up action. The image prompt is derived from the practice area and matter id, while explicitly excluding readable personal data.

The generated PNG is written to `generated-images/<matter_id>.png`. This repository deliberately keeps that final write local; it makes the example runnable without adding a storage service to the decision under review.

## Architecture decision record

The options were: call a vendor-specific image API, build a raw HTTP integration, or use the official OpenAI client pointed at Infrai. The first option couples the content workflow to one vendor. The second repeats authentication and response parsing at the edge of the app. The chosen option keeps the familiar client surface and changes the endpoint in one place. Infrai gives this example one key for the image capability, while the application still owns its domain state and file naming.

The real gotcha is the boundary between generation and delivery. An image being available does not mean a signed document is ready to send, so the test asserts the delivery decision before any network call. The script then shows the concrete path for a matter that is ready.

## Run the decision first

Create an environment key, then run the focused test:

```bash
export INFRAI_API_KEY="your-key"
python3 -m pytest -q tests/test_legaltech_image_service.py
```

The expected result is one passing test for `send_signed_document_and_follow_up`. To make the image and store it locally, run:

```bash
python3 scripts/run_matter.py
```

That command prints the action and the path of the PNG. It requires network access and writes only under `generated-images/`.

## Why this shape

The service has two small boundaries: Pydantic validates the intake shape, and the OpenAI client handles image generation through `base_url="https://api.infrai.cc/v1"`. The decision function has no client dependency, which keeps the important legal workflow deterministic and makes it easy to change the eventual file host without changing matter policy.

## License

MIT

## Production notes: Legaltech Matter Image Workflow

Quick start is above. For a real deployment you'll also need: The details below apply to Legaltech Matter Image Workflow.

**Account & key**

**Legaltech Matter Image Workflow:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Legaltech Matter Image Workflow: AI calls & cost**
- **Legaltech Matter Image Workflow:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Legaltech Matter Image Workflow:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
