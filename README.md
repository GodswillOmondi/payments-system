# PRODUCITION GRADE PAYMENTS SYSTEM
- Five microservices that moves money accross wallets
- never loose a cent
- never charge anyone twice
- survives a crash in the middle of a transfer

> Services talk through Events on jsz Streams

- Events go through a Transactional Outbox ,The Event is saved in the same database transactionans money movement --- so we can never move money without forgeting to tell anyone or announcing money that ever moved

> Events Turn Into emails

> Transfers fail cleanly 
- Every service exposes metrics and prometheus exposes them cleanly which Feeds Grafana dashboards with the numbers the business cares about.


### The Hardest parts of Moving Money
---
1. Fire **200** Transfers at the same wallet all at once

a. **Deadlocks** - postgres Catches it, fix it properly with ***lock ordering*** and then running it *agaiin against the race detector*

2. A Client Tries The **same payment 20 times** at the same moment

 - With Idempotency keys exactly one runs, the Other 19 are refused while its running, nobody is charged twice

3. **A Crash** in the middle of a Transfer: 
Crash the Transfer Service on purpose, Right after the wallet Put a hold on Alices money and before the Transfer service could write it down we restart it and yeager picks up and proceed with the Transfer


4. With the Mailserver Down, Notifications retries with backoff,

### Solution

![](high-level-view.png)


### Five Rules for money

1. **Money is an integer:** cents are stored as an int64, plus currency code, never a float
2. **Money is never created or destroyed:** money only moves. record every movement twice, once when it move and once when It leaves never overwritten - balances are derived
3. **Every Request can arrive Tiwice:** idempotency keys: every request that moves money must carry an idempotency key, a retry replays the answer never payment.
4. **Concurrent requests can't overspend:** lock the rows, always in the same order, two separate request never see the same balance
5. **A crash can happen between any two lines:** multistep work is a saga that resume - A Transactional outbox - idempotent consumers.

### The Stack
1. **Services:** Go(*net/http, log/slog, context*)  |  gRPC(*communication between services, protobuf*)
2. **Data & Events:** postgreSQL(*the ledger, pgx, sqlc*)  |  Redis(*rate limits, idempotency cache*) | NATS JetStream(*durable streams of events*)
3. **Observability:** OpenTelemetry(*traces every hop*) | Jaeger(*explore the traces*) | Prometheus(*metrics, scraped*) | Grafana(*dashboards*)
4. **Shiping:** Docker(*localinfra, Images*) | GithubActions(*CI on every push*) | k6(*load tests*) | Kubernetes(*deploys*)

> No web framework, no ORM

## Project Structure
