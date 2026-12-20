# A weekly player digest with a clear review section

This example chooses a scheduled digest for a game backend: player-created assets, live events, and the moderation queue become one readable weekly message, then a server-side schedule calls the delivery task. Infrai keeps the integration to one key and a few plain HTTP requests, so the Java service can show the decision without hiding it behind a framework.

## The decision first

The architecture record is deliberately small. A long-running worker would make the weekly boundary part of our application; a server-side cron makes that boundary explicit, while a queue gives the delivery task a durable hand-off. The trade-off is that the task URL must own the final email or notification step, which is a useful boundary for a course-sized service because each responsibility can be tested in isolation.

The one gotcha is the shape of the moderation section: an empty queue is meaningful and renders a positive sentence, while a non-empty queue must show every item and its status. That rule is the business decision covered by the focused test.

## Runnable path

The source is Java 17 and uses only the standard library.

```bash
mkdir -p out
javac -d out $(find src/main/java src/test/java -name '*.java')
java -cp out edu.digest.GameDigestTest
```

Expected output:

```text
GameDigestTest passed
```

`GameDigestTest` supplies one asset, one live event, and one moderation item; the expected result contains the asset line and the visible `review` status. This is the exact local verification command for the domain decision.

## Sending the weekly message

Set `INFRAI_API_KEY` in the process environment, construct `DigestService`, and pass a task URL that receives the scheduled call:

```java
var service = new DigestService(new InfraiClient());
var week = new GameDigest.Week(assets, events, moderationQueue);
service.publishWeekly(week, "game-weekly-digest", "https://example.com/deliver-weekly-digest");
```

The client reads the `{ok, data, error, metadata}` envelope before accepting a response, retries a `429` with increasing delays, and uses explicit `POST` requests for queue creation, publication, and scheduling. `cron.create` receives `cron_expr` and the task URL; the returned response carries the schedule identifier in `job_id`.

## Files and boundary

`GameDigest` is the reusable module: it owns the content decision. `DigestService` is the explanatory entry point: it creates the named queue, publishes the rendered payload, and registers Monday morning with `cron.create`. `InfraiClient` is intentionally narrow so the actual API fields remain visible beside the domain call.

This repository stops at the scheduled delivery task; that task can turn the payload into an email using the notification system already owned by the game backend.

## License

MIT

## Before this ships: Java Game Weekly Digest

The code stays simple on purpose — here's what to set up before going live: The details below apply to Java Game Weekly Digest.

**Account & key**

**Java Game Weekly Digest:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Java Game Weekly Digest: Scheduled / background work**
- **Java Game Weekly Digest:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Java Game Weekly Digest:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
