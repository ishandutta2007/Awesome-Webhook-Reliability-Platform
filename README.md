# Awesome-Webhook-Reliability-Platform

# Top Webhook Reliability Platforms Ecosystem
**Curated List of SaaS Products & Open-Source GitHub Projects**
*Focused on Reliable Webhook Delivery, Event Gateways, Retries, Observability & Durable Execution*
**Last updated: August 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Webhook Reliability**. These tools handle inbound and outbound webhooks with durable queuing, automatic retries, signature verification, transformations, fan-out, replay, observability, and failure recovery — so events from Stripe, GitHub, Shopify, and custom systems never get lost.

**Examples** include Hookdeck, Svix, Convoy, Integrate.io, Pipedream, Latenode, Trigger.dev, Novu, Inngest, and Temporal Cloud (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full data ownership, custom retry logic, and open webhook infrastructure — ideal for platform teams, SaaS builders, developers, and companies that need transparent, vendor-lock-in-free event delivery.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms
- **[Hookdeck](https://hookdeck.com/)**  
  Leading event gateway for reliable inbound webhook handling (Event Gateway) plus outbound delivery (Outpost). Features durable queuing, 160+ source integrations, filtering, deduplication, transformations, visual tracing, bulk replay, and issue management.
- **[Svix](https://www.svix.com/)**  
  Enterprise-ready webhooks-as-a-service focused on outbound delivery (Dispatch) and inbound ingestion (Ingest). Offers embeddable customer portals, FIFO ordering, payload transformations, endpoint throttling, multi-region compliance (SOC 2, HIPAA, PCI-DSS), and measured ultra-high uptime.
- **[Convoy](https://www.getconvoy.io/)**  
  High-performance multi-tenant webhooks gateway supporting both sending and receiving, with retries, rate limiting, circuit breaking, and customer-facing dashboards (open-source core available).
- **[Integrate.io](https://www.integrate.io/)**  
  Data integration and ETL platform with robust webhook and event-driven capabilities for reliable data movement and transformations across systems.
- **[Pipedream](https://pipedream.com/)**  
  Workflow automation and event-driven platform that treats webhooks as first-class triggers, with serverless steps, retries, and extensive integrations.
- **[Latenode](https://latenode.com/)**  
  Low-code / no-code automation platform with strong webhook support, visual builders, and reliable event processing for business workflows.
- **[Trigger.dev](https://trigger.dev/)**  
  Open-source-friendly durable background jobs and workflow platform (TypeScript-first) with long-running tasks, retries, and excellent developer experience for event-driven work.
- **[Novu](https://novu.co/)**  
  Open-source notification infrastructure that includes webhook-triggered multi-channel workflows (in-app, email, SMS, push, chat) with unified delivery and observability.
- **[Inngest](https://www.inngest.com/)**  
  Event-driven durable execution platform with step functions, automatic retries, concurrency controls, and serverless-friendly design for reliable background workflows.
- **[Temporal Cloud](https://temporal.io/)**  
  Managed durable workflow orchestration platform (built on the open-source Temporal engine) for mission-critical, long-running processes with strong reliability guarantees.

## Open-Source GitHub Projects
- **[Svix Webhooks](https://github.com/svix/svix-webhooks)**  
  MIT-licensed open-source webhook server (Rust) that powers the Svix SaaS. Supports retries with exponential backoff, durable replay, payload transformations, FIFO ordering, endpoint throttling, Standard Webhooks compatibility, broad destination matrix, and multi-language SDKs. Fully compatible with the hosted service.
- **[Hook0](https://github.com/hook0/hook0)**  
  Fully open-source (SSPL-1.0) webhook server written in Rust. Provides event ingestion, automatic retries, HMAC signatures, dead-letter queues, delivery logs, subscriber management, and a modern dashboard. Same codebase for self-hosted (Docker/K8s) and cloud; strong focus on data ownership and EU hosting options.
- **[Convoy](https://github.com/frain-dev/convoy)**  
  High-performance open-source (source-available) multi-tenant webhooks gateway in Go. Handles both inbound and outbound webhooks with retries, rate limiting, circuit breaking, fan-out, and customer dashboards. Designed for self-hosting at scale.
- **[Hookdeck Outpost](https://github.com/hookdeck)** (Outpost component)  
  Apache 2.0 open-source outbound webhook delivery server from Hookdeck. Includes retries, replay, OpenTelemetry streaming, and multi-destination support with full feature parity between self-hosted and managed versions.
- **[Temporal](https://github.com/temporalio/temporal)**  
  Industry-standard open-source durable workflow engine (MIT). Provides deterministic replay, long-running orchestration, strong failure recovery, and multi-language SDKs. Temporal Cloud is the managed offering built on this core.
- **[Inngest](https://github.com/inngest/inngest)**  
  Open-source event-driven durable execution platform. Supports step functions, automatic retries, event matching, concurrency controls, and self-hosting alongside the managed cloud product.
- **[Trigger.dev](https://github.com/triggerdotdev/trigger.dev)**  
  Fully open-source (Apache 2.0 / MIT) TypeScript-first platform for background jobs, long-running tasks, and AI workflows. Self-hostable with durable runs, retries, scheduling, and excellent local development experience.
- **[Novu](https://github.com/novuhq/novu)**  
  Open-source notification infrastructure supporting webhook-triggered multi-channel delivery (in-app, email, SMS, push, chat). Includes workflow orchestration, provider integrations, and self-hosting options.

### Additional Strong Open-Source Options
- **[Standard Webhooks](https://github.com/standard-webhooks)** specifications and verification libraries for consistent signing and verification across providers.
- **Queue & event libraries** such as BullMQ, NATS, or custom Redis/Postgres-backed workers for building lightweight reliable webhook handlers.
- **Self-hosted event gateways and proxy tools** for local development tunneling, signature verification, and simple retry layers.
- **Community webhook receivers, transformers, and observability plugins** for popular frameworks (Next.js, Express, FastAPI, etc.).
- Many smaller **Go/Rust/TypeScript webhook servers**, **replay tools**, and **idempotency helpers** available on GitHub.

**Frameworks for building custom systems**: Combine **Svix / Hook0 / Convoy** cores for delivery reliability with **Temporal / Inngest / Trigger.dev** for durable workflow orchestration, plus standard queues (Redis, Postgres, Kafka) and observability stacks (OpenTelemetry + Grafana). Ideal for full control over event infrastructure with zero recurring SaaS fees where self-hosting is preferred.

## How to Contribute
1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer
- This is a **community-curated** list — not exhaustive and not an endorsement.
- Webhook systems handle sensitive payloads and must comply with security, privacy, and data-residency requirements (GDPR, SOC 2, HIPAA, etc. where applicable).
- Self-hosted open-source solutions require proper security hardening, monitoring, backups, and operational practices for production reliability.

---
**Made for platform engineers, SaaS builders, DevOps teams, and developers.**  
Let's make webhook delivery more reliable, observable, and open.
