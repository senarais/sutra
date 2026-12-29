# When to use Sutra

Sutra is one of several ways to run work that must survive a crash. This page helps you pick one. Facts about other projects come from their own documentation, checked on 29 December 2026. Follow the links for their current state.

## Choose Sutra when

- Your services are written in Go.
- A process has several steps and may wait for minutes, days or an approval. Examples are order fulfillment, payments with refunds, customer onboarding and document processing.
- You want a separate workflow server with a web console, and PostgreSQL as its only required dependency.
- You can run a beta, and you will test recovery and capacity with your own workload.

## Choose something else when

- You need SDKs for several languages, a managed cloud service or a long production record.
- You need replication across regions. Sutra runs in a single cluster.
- You only need background jobs with retries. A job queue is simpler.
- You need more throughput than one PostgreSQL database can give you. See the [benchmark report](../../benchmarks/results/2026-12-14-15/report.md) for measured results and missed targets.

## Compare the options

| Project | How it runs | Languages | Consider it when |
| --- | --- | --- | --- |
| **Sutra** | One server binary and PostgreSQL. Your workers connect over HTTP. | Go SDK and an HTTP API | You want workflows and a console for Go services, with few parts to operate. |
| [Temporal](https://github.com/temporalio/temporal) | A workflow server with [PostgreSQL, MySQL or Cassandra](https://docs.temporal.io/temporal-service/persistence) (SQLite for development and testing), or [managed cloud](https://docs.temporal.io/evaluate/cloud) | [Go, Java, Python, TypeScript, .NET and more](https://docs.temporal.io/encyclopedia/architecture/temporal-sdks) | You need [workflows in multiple languages or a managed service](https://docs.temporal.io/evaluate/understanding-temporal). |
| [DBOS Transact](https://github.com/dbos-inc/dbos-transact-golang) | A library inside your Go program, with [state in PostgreSQL](https://docs.dbos.dev/golang/integrating-dbos) | [Go and separate libraries for other languages](https://docs.dbos.dev/architecture) | You want [durable steps without running a separate workflow server](https://docs.dbos.dev/golang/integrating-dbos). |
| [Hatchet](https://github.com/hatchet-dev/hatchet) | A [self-hosted control plane or managed cloud](https://docs.hatchet.run/v1/cloud-vs-oss) | [Python, TypeScript, Go and Ruby](https://docs.hatchet.run/v1) | You want [task queues, DAGs and durable tasks](https://docs.hatchet.run/v1) in one platform. |
| [River](https://github.com/riverqueue/river) | A job queue library on PostgreSQL or [experimental SQLite](https://riverqueue.com/docs/sqlite) | [Go, Java, Ruby, Rust and TypeScript](https://riverqueue.com/) | You want [background jobs enqueued in your application database transaction](https://riverqueue.com/). |
| [Restate](https://github.com/restatedev/restate) | A [single server binary with embedded storage](https://docs.restate.dev/installation) and no separate database required for a single node, or [managed cloud](https://docs.restate.dev/hosting/overview). Server: [Business Source License 1.1](https://github.com/restatedev/restate/blob/main/LICENSE) | [Go](https://docs.restate.dev/develop/go/services), TypeScript, Java, Kotlin, Python, Rust and Ruby ([SDKs](https://docs.restate.dev/)) | You want [keyed, stateful service handlers (Virtual Objects)](https://docs.restate.dev/foundations/services) as well as durable workflows. |
| [Inngest](https://github.com/inngest/inngest) | [Single-node server with bundled SQLite and Redis implementation, or external PostgreSQL and Redis for larger installations](https://www.inngest.com/docs/self-hosting); also managed cloud. Server: [SSPL with delayed publication under Apache 2.0](https://github.com/inngest/inngest#license) | [TypeScript, Python and Go SDKs](https://www.inngest.com/docs/sdks) | You want [events or schedules to trigger durable steps in your existing application](https://www.inngest.com/docs/platform-overview). |
| [Trigger.dev](https://github.com/triggerdotdev/trigger.dev) | [Self-hosted webapp and worker containers](https://trigger.dev/docs/self-hosting/overview). The [default Docker setup](https://github.com/triggerdotdev/trigger.dev/blob/main/hosting/docker/webapp/docker-compose.yml) includes PostgreSQL, Redis, ClickHouse, an image registry, object storage and a stream store; also managed cloud. Server: [Apache 2.0](https://github.com/triggerdotdev/trigger.dev/blob/main/LICENSE) | [TypeScript tasks](https://trigger.dev/docs/how-it-works), callable from Go or other languages through the [HTTP API](https://trigger.dev/docs/management/tasks/trigger) | You want [long-running TypeScript tasks packaged into isolated execution environments](https://trigger.dev/docs/how-it-works). |

## Sutra and Temporal

Sutra borrows Temporal's model: deterministic workflows, activities, signals, timers and replay. The main differences are:

- Sutra has one server binary and stores state only in PostgreSQL. Search uses the same database.
- Sutra has no query or update calls. A workflow publishes its state with `SetState`, and your API reads it.
- Sutra has one SDK, for Go. Temporal has a larger feature set, community and production record.
- Temporal histories cannot be imported. Plan to finish old runs on Temporal and start new runs on Sutra.

See [Moving from Temporal](moving-from-temporal.md) for a call-by-call mapping.

## Know the limits first

- Activities can run more than once after a crash. Use [idempotency keys](../concepts/activities.md) for payments, emails and other external effects. This applies to every engine that retries external work.
- Without a Cloud Storage bucket, closed runs stay in PostgreSQL and the database keeps growing. Plan disk space for this.
- Production needs a [highly available PostgreSQL](self-hosting.md#production-database), because workflows stop while the database is down.

## Try it

[Run an order workflow with Docker](getting-started.md), then [stop the worker and watch it recover](service-integration.md).
