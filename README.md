# Digital transformation: a written architecture case study

> **What this is.** A design exercise, not client work. There is no running code in this repository: it is the written analysis and the target architecture I would produce before building anything. The figures are illustrative, not measured, and nothing here describes a system I have delivered.

## The situation the design starts from

An order-taking business runs on one application and one database. Orders are entered by hand, approved over email, and followed up manually. At low volume this works. At higher volume the same three things break:

- the approval step becomes a queue in one person's inbox, and nobody can say where an order is;
- one deployment blocks every change, because everything ships together;
- there is no dependable record of what happened to an order, or why it was sent back.

## What the design has to achieve

- the state of any order visible at any moment, with its history;
- approval that moves itself when nothing is unusual;
- parts that can be changed and deployed on their own;
- a route that does not require rewriting the whole system in one go.

## Target architecture

```
┌──────────────────────────────────────────────┐
│              Presentation layer              │
│        React admin · Angular client          │
└───────────────────────┬──────────────────────┘
                        │
┌───────────────────────▼──────────────────────┐
│                 API gateway                  │
│        routing · auth · rate limiting        │
└───┬───────────────┬───────────────┬──────────┘
    │               │               │
┌───▼────┐     ┌────▼───┐      ┌────▼─────┐
│ Orders │     │ Users  │      │ Notifier │
└───┬────┘     └────┬───┘      └────┬─────┘
    │               │               │
┌───▼───────────────▼───────────────▼──────────┐
│           Message bus (events)               │
└───────────────────────┬──────────────────────┘
                        │
┌───────────────────────▼──────────────────────┐
│   SQL Server · Redis cache · blob storage    │
└──────────────────────────────────────────────┘
```

### Why a gateway in front

One place to authenticate a caller, apply a rate limit and route the request, so three services do not each grow their own slightly different copy of those rules. The cost is one more thing to run, and one more hop on every request. At a small scale I would leave it out and let the services sit behind a reverse proxy.

### Why these three services, and not ten

Orders, users and notifications change for different reasons and at different speeds: the order rules change with the business, the user rules change with authentication, notifications change with whatever channel is fashionable. Splitting on that line buys independent deploys. Splitting finer than that buys a distributed monolith, which is the worst of both. In practice I would split users out last, because authentication is the piece everything else depends on.

### Why an event bus instead of service-to-service calls

When an order is placed, three things must happen and none of them is the customer's problem: stock is reserved, a confirmation goes out, the admin view updates. If the order service calls each of those directly, a slow mail provider makes placing an order slow, and a down notification service makes it fail. Publishing one event and letting the consumers work through it decouples those fates. The price is eventual consistency: for a few seconds the notification may not have gone out, so the design has to say what the user sees in that window.

## Worked example: the order-placed event

An illustrative sketch of the shape, not code from a running system:

```csharp
public sealed record OrderPlaced(Guid OrderId, string CustomerId, decimal Total) : IntegrationEvent;

public sealed class SendOrderConfirmation(IMailer mailer) : IIntegrationEventHandler<OrderPlaced>
{
    public Task Handle(OrderPlaced e, CancellationToken ct) =>
        mailer.SendOrderConfirmationAsync(e.CustomerId, e.OrderId, ct);
}
```

Two things this sketch hides that a real implementation must answer: what happens when the handler throws (retry, then a dead-letter queue, then a human), and how the event is published atomically with the database write that caused it (a transactional outbox, rather than publishing inside the same call and hoping).

## Caching: what it buys, what it costs

Product pages are read far more often than products change, which is the case a cache is actually for:

```csharp
public async Task<Product?> GetProductAsync(int id, CancellationToken ct)
{
    var key = $"product:{id}";
    if (await cache.GetStringAsync(key, ct) is { } hit)
        return JsonSerializer.Deserialize<Product>(hit);

    var product = await repository.FindAsync(id, ct);
    if (product is not null)
        await cache.SetStringAsync(key, JsonSerializer.Serialize(product), TimeSpan.FromMinutes(30), ct);

    return product;
}
```

The 30-minute window is a business decision, not a technical one: it says how stale a price may be. The cost is invalidation. A write has to remove the key, and a burst of misses on an expired key sends every request to the database at once, so a real implementation needs a lock or a short jitter on the expiry.

## Redesigning the approval process

**As it is now:** manual entry, email approval, waiting, rework, completion. The order's state lives in an inbox.

**As it should be:** automatic validation, rules-based routing, automatic completion for the standard case, and a human step only where a rule sends it to one.

The change that matters is not the software, it is moving the decision from a person's inbox into a rule the system can state and record. The exception path still has a person in it, because the cases a rule cannot judge are exactly the cases worth a person's time.

**What I would measure to know whether it worked:** cycle time per order, the share of orders that take the exception path, and the rework rate. None of these are measured here, because there is no running system to measure.

## Trade-offs I would argue about before building

- **The bus may be early.** For a first version, one database with a transactional outbox and a background worker gives most of the decoupling without running a broker.
- **Eventual consistency needs a decision per screen.** "Your order is placed" and "your confirmation email exists" are different promises to make to a customer.
- **The cache is a business decision.** Its TTL is how stale a price may be, and that belongs to whoever owns pricing.
- **Migration is the hard part, not the architecture.** The realistic route is the strangler pattern: put the gateway in front of the existing application, move one bounded context at a time, and keep the old path working until the new one is proven.

## What this exercise does not include

- No source code, no tests, no deployment pipeline.
- No measured results, no client, no delivered system.
- No cloud provisioning. The Azure, Kubernetes and Redis labels elsewhere in my work describe tools I am learning, not infrastructure I have run in production.

## Author

**Heba Elsheikh** — Business Solutions | .NET developer
hebaelsheikh32@gmail.com · [linkedin.com/in/hebaelsheikh](https://www.linkedin.com/in/hebaelsheikh)
