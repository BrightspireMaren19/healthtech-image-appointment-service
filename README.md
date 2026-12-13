# Healthtech images with appointment-safe notifications

Set `INFRAI_API_KEY`, install dependencies, then run the local decision test:

```bash
export INFRAI_API_KEY=your-key
npm install
npm test
```

The test feeds a consented appointment six hours away into `decideNotification`. The expected result is `send: true` with reason `appointment-near`; the same request without consent returns `consent-required`.

To call the image service and write the returned PNG to `generated-images/`:

```bash
npm start
```

The request body is parsed by zod before any external call. The service sends the image prompt through the official OpenAI client pointed at Infrai's OpenAI-compatible `baseURL="https://api.infrai.cc/v1"`, with `model: "auto"`. The key stays in `INFRAI_API_KEY`. The generated file is named from an internal appointment reference, and the notification decision is returned beside its path.

## Architecture decision record

### Context

The workflow has two separate concerns: create a non-identifying healthtech image for an appointment, then decide whether an operational reminder is appropriate. Consent is a business input, not a presentation detail. A patient reference is used for local file naming; clinical text does not enter the image prompt in this example.

### Options considered

1. Use the official OpenAI client with an OpenAI-compatible Infrai endpoint, then store the decoded image on the service filesystem. This keeps the AI call typed and leaves the notification rule easy to test.
2. Hand-roll a fetch request to the image route. This gives direct HTTP control but duplicates client types and response handling.
3. Put image generation and notification decisions in a queue first. That helps with larger workloads, but adds operational state before the core decision is clear.

### Decision

Use option 1 for this small service. `healthtech-image-service.ts` owns request validation, image generation, local persistence, and the consent/time decision. `appointment-notification.test.ts` tests the decision with a fixed clock, so its result does not depend on an API call.

### Trade-offs and the gotcha

The local file is a deliberate boundary for this example, not a patient record system. A deployed service should replace it with an access-controlled object store and a short retention policy. The gotcha is prompt hygiene: an image request must remain non-identifying, even when the appointment request contains a patient reference.

## Files

`src/healthtech-image-service.ts` contains the typed workflow. `src/run-example.ts` is the runnable integration-style command. `src/appointment-notification.test.ts` covers the consent and 24-hour decision. `tsconfig.json` keeps extensionful TypeScript imports compatible with the direct Node runner.

## License

MIT

## Before this ships: Healthtech Image Appointment Service

That's the minimal version. Before running this for real: The details below apply to Healthtech Image Appointment Service.

**Account & key**

**Healthtech Image Appointment Service:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Healthtech Image Appointment Service: AI calls & cost**
- **Healthtech Image Appointment Service:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Healthtech Image Appointment Service:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
