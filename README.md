# Leonardo Cassai Pedani

**Freelance Shopify Plus developer in Italy** — ERP integrations, custom checkout and the middleware between Shopify and the systems a merchant already runs.

[codepunklab.com](https://codepunklab.com) · [LinkedIn](https://www.linkedin.com/in/leonardo-cassai-pedani/) · info@codepunklab.com

---

## What I build

The middleware between Shopify Plus and the systems a merchant already runs: ERPs, warehouses, marketplaces, invoicing platforms, 3PLs.

The hard part is rarely the API call. It is that Shopify and an ERP are two sources of truth with no shared transaction boundary. Webhooks arrive at least once, sometimes out of order. The Admin API throttles on a cost budget, not a request count. And an ERP in a maintenance window looks exactly like an ERP that is merely slow — until you decide which one to assume. Everything below is designed around those three facts.

`Python` · `FastAPI` · `Node.js` · `PostgreSQL` · `Redis` · `Shopify Admin GraphQL & REST` · `Shopify Functions` · `Cloudflare Workers`

```mermaid
flowchart LR
    S[Shopify Plus] -->|webhook| G["Gateway<br/>HMAC · idempotency key<br/>persist before ack"]
    G --> Q[(Event queue)]
    Q --> W["Domain workers<br/>orders · inventory<br/>fulfillment · catalog"]
    W --> E[ERP / WMS / Marketplace]
    W -->|retries exhausted| D[(Dead letter queue)]
    D -->|replay| Q
    G -.-> O["Observability<br/>processing lag · queue depth<br/>DLQ growth · write success rate"]
    W -.-> O
```

---

## Services

- **[Shopify ERP integration](https://codepunklab.com/services/shopify-erp-integration/)** — orders, stock, prices and products in sync with NetSuite, SAP, Dynamics, Odoo, TeamSystem, Zucchetti or a custom ERP
- **[Shopify Plus checkout customization](https://codepunklab.com/services/shopify-plus-checkout-customization/)** — Checkout UI Extensions and Shopify Functions, and migrations off checkout.liquid
- **[WooCommerce to Shopify migration](https://codepunklab.com/services/woocommerce-to-shopify-migration/)** — catalog redesign, order history, 301 redirects, ERP connected
- **[Freelance Shopify Plus developer](https://codepunklab.com/services/freelance-shopify-plus-developer/)** — custom logic, B2B and the work no app really does, for merchants and agencies

In Italian: [servizi](https://codepunklab.com/it/servizi/).

---

## Reference architectures

Public and MIT-licensed. They are written to be read and adapted, not installed: documentation first, with runnable examples where the code is the clearest way to state the point.

### [shopify-integration-architecture](https://github.com/LeoCodeIt/shopify-integration-architecture)

How a Shopify Plus integration platform is put together end to end — the gateway, the queue, the domain workers, the adapter layer, and the instrumentation that tells you it is still working.

<details>
<summary>What's inside</summary>

- **Webhook gateway** — HMAC verification, idempotency on `X-Shopify-Webhook-Id`, persistence *before* acknowledgement, immediate 2xx
- **Queue and domain workers** — orders, inventory, fulfillment and catalog as separate consumers rather than one handler
- **Rate limits as an architectural constraint** — REST at 2/20 req/s and GraphQL at 100/1000 cost points/s are different problems, not the same one
- **Observability** — structured logs, Prometheus metrics, OpenTelemetry traces, and which signals are worth an alert
- Reference implementation with `docker-compose`, `.env.example`, and diagrams

</details>

### [shopify-webhook-reliability](https://github.com/LeoCodeIt/shopify-webhook-reliability)

What happens to a webhook handler after the happy path ends: duplicate deliveries, slow downstreams, restarts mid-processing, and events that will never succeed.

<details>
<summary>What's inside</summary>

- **The delivery model** — why Shopify webhooks must be treated as at-least-once, and what silently corrupts when they are not
- **Idempotency** — two working implementations, Redis and PostgreSQL, with the edge cases each one leaves open
- **Retry strategy** — backoff schedules, and the difference between a failure worth retrying and one that never will be
- **Dead letter queues and replay** — how events leave the pipeline and how they come back into it
- Seven documents, four diagrams, five runnable examples

</details>

---

## From codepunklab.com

Case studies, architecture patterns and Shopify platform updates from codepunklab.com; case studies are from real projects, anonymised. This list is regenerated weekly from the site.

<!-- latest:start -->
- **[Storefront API 2027-01: storeAvailability can also return walk-in shops, not only pickup locations](https://codepunklab.com/shopify-updates/storefront-store-availability-physical-storefront-2027-01/)** · Shopify update · 2026-12-04
- **[Shopify catalog weights: normalize mixed units before import](https://codepunklab.com/patterns/catalog-weight-unit-normalization/)** · Pattern · 2026-11-23
- **[ERP as the Single Source of Truth for Shopify Product Data](https://codepunklab.com/patterns/shopify-erp-single-source-of-truth/)** · Pattern · 2026-10-17
- **[Italian Electronic Invoice Data Collection at Checkout for a Shopify Plus Wine Retailer](https://codepunklab.com/case-studies/italian-electronic-invoice-checkout/)** · Case study · 2026-08-13
- **[Multi-Market Catalog Search Migration for a High-SKU Shopify Plus Wine Retailer](https://codepunklab.com/case-studies/multi-market-catalog-search-migration/)** · Case study · 2026-08-13
<!-- latest:end -->

---

## Contact

Available for Shopify Plus integration work — ERP and marketplace connectors, middleware design, custom checkout, audits. For merchants, and for agencies that need a Shopify Plus specialist.

**How to start:** a free 30-minute call, then a fixed-price assessment (€700 + VAT, delivered in 5 business days, credited against the build if we go ahead). → [How I work](https://codepunklab.com/work-with-us/)

**[codepunklab.com](https://codepunklab.com)** · [versione italiana](https://codepunklab.com/it/) · [LinkedIn](https://www.linkedin.com/in/leonardo-cassai-pedani/) · info@codepunklab.com
