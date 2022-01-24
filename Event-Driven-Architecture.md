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
> \-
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

### APIs are Great for Commands...

Imagine a family on a road trip. Consider the Car as an application, the Driver
the API, and the Navigator as the consumer. The Navigator's job is to command
the Car to go to the right location through communicating with the Driver. It
might look something like this:

![APIs for Commands](images/apis-for-commands.gif)

The Navigator's directions are meant specifically for the Driver, and the Driver
responds accordingly. Feedback is immediate, and directed specifically to the
Navigator so the Navigator knows the Driver got the message. Driver and
Navigator are directly aware of each other and of the interaction.

### ...But Not So Great for Events

Let's take the same setup. The Car is the application, the Driver is the API,
but let's now look at all Passengers as consumers. In this scenario, the
Passengers want to know when they get to their destination. If the only thing
the Passengers have available is an API, then it looks something like this:

![APIs for Events](images/apis-for-events.gif)

This is no good. The Driver (interface) will eventually get tired and implement
some kind of throttle like rate limiting.

### Streams Are AWESOME for Events!

Let's look at the second scenario again. The Car is the application, the
Passengers are consumers, but instead of an API, the Driver now respresents a
Stream. At the start of the journey, the Passengers let the Driver know their
interest (subscribe to the topic). The Driver knows this is important, and so
when they arrive, the Driver announces (publishes to the topic), "We're here!"
Everyone is much happier.

![Streams for Events](images/streams-for-events.gif)

Much better than using an API. The Driver makes a single announcement, and each
consumer is free to respond in their own way and on their own schedule.

## Microservices Need Both

APIs and Streams should not compete with each other. Rather, they complement
each other. Microservices need to both accept commands and communicate events,
so they should use both as the scenario demands. APIs and Streams go together
like Peanut Butter and Jelly!

![APIs and Streams Go Together Like Peanut Butter and Jelly](images/peanut-butter-and-jelly.png)
