## What is an Event?

> “…an event represents a fact, something happened; it is immutable and
> therefore changes how we think about our domain model.”
>
> \- >
> [Event-Driven Architectures: Why Event-First Thinking Changes Everything](https://www.confluent.io/blog/journey-to-event-driven-part-1-why-event-first-thinking-changes-everything/)

So events are something that happened in the past. And by "immutable", we mean
they cannot be changed. Events can seem pretty simple, but they are also
extremely powerful in that they provide an indisputable record of what happened,
and provide the opportunity for others (people, processes, systems) to respond
on their own time and in their own way.

What do events look like? In their simplest, they're usually a 2-word thing, a
noun and a verb in the past tense. For example:

- Order Cancelled
- Customer Notified
- Refund Issued

Events can become more complex by including additional information for setting
context. For instance:

- Order Cancelled
  - by Seller
  - due to Lack of Inventory
- Customer Notified
  - of Order Cancellation
- Refund Issued

And if that last one didn't happen, we might eventually see an event like:

- Lawsuit Filed

## What is Event-Drive Architecture?

> Event-Driven Architecture “…revolve[s] around the notion of real-time events.
> These events drive actions and reactions, and transform between different
> streams, splitting, merging, and evolving like the pathways of your brain.”
>
> \- >
> [Event-Driven Architectures: Why Event-First Thinking Changes Everything](https://www.confluent.io/blog/journey-to-event-driven-part-1-why-event-first-thinking-changes-everything/)

So event-driven focuses first on understanding the significant events taking
place within a problem domain and ensuring those events are handled
appropriately. And by appropriately, I mean they are treated as immutable, and
instead of consumers trying to "update" the events, they simply respond to
events by performing their own actions, which in turn will create new events.

To do this, we need to keep some considerations in mind. Event-Drive
Architecture:

- Captures facts
- Captures behavior
- Provide a representation of the real world
- Models use cases of how we think
- Supports repeated evaluation and processing (a time machine)
- Provides horizontal scaling
- Speaks the same language as the business

## How Are Events Different Than Commands?

In a nutshell, **events** are information about something that has happened in
the past, but **commands** are requests for somthing to happen in the future.

| Events                                                | Commands                                                             |
| :---------------------------------------------------- | :------------------------------------------------------------------- |
| Inform about something that happened in the past.     | Request for something to happen in the future                        |
| Asynchronous                                          | Synchronous                                                          |
| Producer knows nothing of Consumers (loosely coupled) | Consumer and Provider directly aware of each other (tightly coupled) |
| Streaming                                             | APIs                                                                 |
