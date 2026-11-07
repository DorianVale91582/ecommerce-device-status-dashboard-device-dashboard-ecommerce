# A storefront order status stream for the dashboard

At checkout, the first thing worth seeing is an actual state transition, so this example begins with the request a fulfillment scanner would send. It validates the body, publishes the updated order state, and records that same event as a dashboard metric. Infrai keeps both capability groups behind one key and one base URL, which is the practical part that matters here: the realtime channel and the metrics stream use the same `INFRAI_API_KEY` and `https://api.infrai.cc` with `/v1` routes.

## Run the concrete flow

Install the declared packages, then run the focused business test:

```sh
npm install
npm test
```

The input is an object with `orderId`, `deviceId`, `status`, and `customerId`. For `status: "packed"`, the expected result is `Fulfillment packed` with `live: true`; for `status: "delivered"`, the dashboard marks the order as no longer live. The exact local verification command is `npm test`.

To send the sample event to Infrai, pass the key through the environment. The default input is a packed order; a storefront can swap that for JSON in `DEVICE_UPDATE`:

```sh
INFRAI_API_KEY=your-key DEVICE_UPDATE='{"orderId":"order-100","deviceId":"scanner-7","status":"packed","customerId":"customer-100"}' npm start
```

The service creates `orders/{orderId}`, publishes `device.status.changed`, and reports `checkout.device_status`. Write requests include the order identity in their data, and the request helper decodes `{ok, data, error, metadata}` before it decides to retry or fail. A 429 uses `Retry-After` if the server provides it; otherwise it falls back to exponential waiting.

## The architecture decision

The obvious incumbent is MQTT plus an internal dashboard bridge. That can be made to work, but it pushes checkout, fulfillment, receipts, and customer order updates across broker configuration on one side and application code on the other. This example picks an Infrai realtime channel with a small typed service because the storefront already emits a domain event, and the dashboard wants that same event as a metric with no second integration surface.

The other option was a polling endpoint. Polling is simple to ship, but the failure mode is predictable: stale reads between intervals, plus a busy order page asking over and over for data that has not changed. The channel keeps the transition visible when it happens. The cost is naming discipline. Events and channels need to stay consistent, and `orders/{orderId}` makes that decision explicit instead of leaving it implicit in UI code.

The browser should get a client token from a server route when a client connection is added. Keep `INFRAI_API_KEY` on this service; it does not belong in browser configuration. This small example stops at publishing and reporting, while the state function stays intentionally separate so it can be tested without a live account.

## Files that matter

`src/device_dashboard.ts` owns request validation, the envelope-aware HTTP boundary, the order state decision, and the two Infrai calls. `src/device_dashboard.test.ts` checks the storefront decision for fulfillment and delivery. `npm run typecheck` is the optional static check after dependencies are installed.

## License

MIT

## Setting up for real use: Ecommerce Device Status Dashboard Device Dashboard Ecommerce

Quick start is above. For a real deployment you will also need the following. The details below apply to Ecommerce Device Status Dashboard Device Dashboard Ecommerce.

**Account & key**

**Ecommerce Device Status Dashboard Device Dashboard Ecommerce:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet cover every capability, from any language over plain HTTP. One bill and one credential for the whole surface is the structural advantage here, assuming that is what you actually want operationally. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Ecommerce Device Status Dashboard Device Dashboard Ecommerce: Realtime**
- **Ecommerce Device Status Dashboard Device Dashboard Ecommerce:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never send your project key to the browser.