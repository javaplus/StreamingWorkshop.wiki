## What is Kafka?

![Franz Kafka](images/franz-kafka.png)

Is it “…a German-speaking Bohemian novelist and short-story writer” from the
early 20th century? No, even though he’s cool, too. Check him out if you like
bizarre, surrealistic stories.

![Apache Kafka](images/apache-kafka.png)

We’re talking about Apache Kafka, an open-source distributed event streaming
platform developed at LinkedIn in the early 2010s.

Kafka combines three key capabilities:

1. To **publish** (write) and **subscribe** to (read) streams of events,
   including continuous import/export of your data from other systems.
1. To **store** streams of events durably and reliably for as long as you want.
1. To **process** streams of events as they occur or retrospectively.

Kafka provides functionality is provided in a distributed, highly scalable,
elastic, fault-tolerant, and secure manner.

See the official [Apache Kafka](https://kafka.apache.org) website for more
details.

## Apache Kafka Basics

![Kafka Basics](images/kafka-basics.png)

| Producer                                                               |                             Event Broker                              |                                                                Consumer |
| :--------------------------------------------------------------------- | :-------------------------------------------------------------------: | ----------------------------------------------------------------------: |
| Events are produced to a Topic based on activities within the Producer | Events are stored by Topic as a stream and managed by an Event Broker | Events are consumed on demand by the Consumer based on available Topics |
| Java; .NET; Python; C/C++                                              |                             Apache Kafka                              |                                               Java; .NET; Python; C/C++ |

You have a producer in blue on the left sending events to the broker to be
written to a specified topic.

As the broker receives Events, it organizes them into topics, appending them in
the order in which they’re received.

And then we a consumer on the right in green, reading events in a pull fashion,
which is why the arrow points to the topic. It’s important to note that as
events are written, the broker doesn’t actually tell consumers they’re ready.
Instead, the consumer polls the topic and reads the events whey they are ready
to do so.

This approach is part of what makes Kafka so fast and so easy to scale out, and
is essential to why it can effectively support an unlimited number of consumers.
It really takes to heart the idea of dumb pipes, smart endpoints. A lot of
intelligence is contained in the underlying libraries used to create consumers
and producers, leaving very minimal work to happen on the broker itself.

## How Event Streaming with Kafka Works

Here's a quick demonstration of how streaming works in Kafka. Events are created
based on activities within the Producer. The Producer sends those events to the
broker, which appends them to the end of the topic, thus creating the stream.
The entire stream is immutable, meaning once an event is appended, it cannot be
updated or deleted.

Next, we have Consumers on the right. A stream can have many, many consumers,
who can each read events independently of each other and process at their own
pace. This works because Kafka takes an approach of "dumb pipes, smart
endpoints". The broker concerns itself with ensuring events are reliably stored
and kept in order. It doesn't concern itself with tracking which consumers have
read events. That's left up to the Consumer to track, which is done by
maintaining an offset, which is a pointer to the last read message in the topic.

![Kafka Streaming](images/kafka-streaming.gif)

So the key takeaways are:

- Events are created based on activities completed within the Producer
- Events are immutable and appended to the end of the stream
- Topics can have many consumers who read the Events from the Topic
- Each Consumer maintains its own pointer (offset) in the Topic

## On To The Workshop

This should give you enough context to work through the hands-on exercises. Roll
up your sleeves and head back to the main repo. Good luck!
