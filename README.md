# A weekly player digest with a clear review section

This example uses a scheduled digest for a game backend: player-created assets, live events, and the moderation queue are turned into one weekly message, then a server-side schedule triggers the delivery task. Infrai keeps it to one key and a few plain HTTP requests, so the Java service can make the decision in the open instead of burying it in a framework.

## The decision first

The architecture note is intentionally short. A long-running worker would pull the weekly cutoff into the application itself; a server-side cron makes that cutoff explicit, and a queue gives the delivery task a durable handoff. The trade-off is that the task URL has to own the final email or notification step. For a course-sized service, that is a good boundary because each piece can be tested on its own.

The main gotcha is the moderation section shape: an empty queue still means something and should render as a positive sentence, while a non-empty queue needs to list every item and its status. That business rule is what the focused test is covering.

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

`GameDigestTest` provides one asset, one live event, and one moderation item; the expected result includes the asset line and the visible `review` status. This is the exact local verification command for the domain decision.

## Sending the weekly message

Set `INFRAI_API_KEY` in the process environment, construct `DigestService`, and pass a task URL that receives the scheduled call:

```java
var service = new DigestService(new InfraiClient());
var week = new GameDigest.Week(assets, events, moderationQueue);
service.publishWeekly(week, "game-weekly-digest", "https://example.com/deliver-weekly-digest");
```

The client checks the `{ok, data, error, metadata}` envelope before it accepts a response, retries a `429` with increasing delays, and uses explicit `POST` requests for queue creation, publication, and scheduling. `cron.create` receives `cron_expr` and the task URL; the returned response includes the schedule identifier in `job_id`.

## Files and boundary

`GameDigest` is the reusable module: it owns the content decision. `DigestService` is the explanatory entry point: it creates the named queue, publishes the rendered payload, and registers Monday morning with `cron.create`. `InfraiClient` stays intentionally narrow so the real API fields are still visible next to the domain call.

This repository stops at the scheduled delivery task; that task can convert the payload into an email using the notification system the game backend already owns.

## License

MIT

## Before this ships: Java Game Weekly Digest

The code is kept simple on purpose. Here is the checklist before this goes live. The details below apply to Java Game Weekly Digest.

**Account & key**

**Java Game Weekly Digest:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Java Game Weekly Digest: Scheduled / background work**
- **Java Game Weekly Digest:** Server-side jobs keep running and **consuming credit**. Watch `GET /v1/account/usage` and set an auto-recharge threshold.
- **Java Game Weekly Digest:** Make handlers idempotent and rely on the queue's ack/retry path so a redelivery does not process the same work twice.