This is a collection of some very interesting and useful links to write-ups that can help you understand the power of the Log abstraction, and how various organizations rely on them. Most of them originate from the wonderful folks at [Confluent](http://www.confluent.io) (most of them ex-LinkedIn engineers), who have popularized the Log (although, of course, it has been in-use for a long time now and is a core technology of most databases and other various systems).
The linked pages/videos/presentations are not strictly about logs and streams, although they are core to the discussed topic. They are also about stream processing, lambda and kappa architecture, reactive programming, event-sourcing and CQRS, and other related topics.


- https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying : Start Here. Jay Krep's great and highly influential write-up on the Log semantics and its power
- http://www.confluent.io/blog/stream-data-platform-1/ and http://www.confluent.io/blog/stream-data-platform-2/
- https://engineering.linkedin.com/blog/2016/04/kafka-ecosystem-at-linkedin
- http://engineeringblog.yelp.com/2016/07/billions-of-messages-a-day-yelps-real-time-data-pipeline.html and http://engineeringblog.yelp.com/2016/08/streaming-mysql-tables-in-real-time-to-kafka.html
- https://www.oreilly.com/ideas/why-local-state-is-a-fundamental-primitive-in-stream-processing 
- [Kafka, Samza and the Unix Philosophy of Distributed Data](https://martin.kleppmann.com/papers/kafka-debull15.pdf) [pdf]
- https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-101
- https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-102       
- [Dataflow: A Unified Model for Batch and Streaming Data Processing](https://youtu.be/3UfZN59Nsk8) [youtube]
- [Immutability Changes Everything](http://cidrdb.org/cidr2015/Papers/CIDR15_Paper16.pdf) [pdf]
- https://www.oreilly.com/ideas/questioning-the-lambda-architecture
- https://blog.twitter.com/2015/handling-five-billion-sessions-a-day-in-real-time
- https://cloud.google.com/dataflow/
- http://www.confluent.io/product/kafka-streams
- https://aws.amazon.com/kinesis/streams/
- https://cloud.google.com/dataflow/model/windowing
- https://azure.microsoft.com/en-us/services/event-hubs/ (See also https://blogs.msdn.microsoft.com/opensourcemsft/2015/08/08/choosing-between-azure-event-hub-and-kafka-what-you-need-to-know/   -- note that Azure Service Bus attempts to match RabbitMQ, whereas Azure Event Hubs is analogous to Kafka )
- https://github.com/GoogleCloudPlatform/DataflowJavaSDK
- http://www.confluent.io/blog/turning-the-database-inside-out-with-apache-samza/
- [Designing Data-Intensive Applications](http://dataintensive.net) : The book to read to understand those and other concepts
- https://cqrs.wordpress.com/ : 

> This site is an attempt to create a place that you can come to in order to learn about CQRS, Event Sourcing, and lots of other good stuff. There are many documents and videos of training available here.
> The material here is a result of hundreds if not thousands of hours of work being made available to you. If you find it useful check out the donate link on the side bar.

- https://cqrs.wordpress.com/documents/building-event-storage/
- http://githubengineering.com/gh-ost-github-s-online-migration-tool-for-mysql/ (if you want to build something like that yourself, and do not want to use or study any of the many libraries on GH, [ready the Binary Log internals](https://dev.mysql.com/doc/internals/en/binary-log.html))
- [Event Sourcing basics](http://docs.geteventstore.com/introduction/3.8.1/event-sourcing-basics/) - EventStore is an open source, functional database, with Complex Event Processing in Javascript. It stores the data as a series of immutable events over time, making it easy to build event-sourced applications. [Jet.com](http://jet.com/) uses it along with Kafka.  More about the Event Sourcing pattern [here](https://msdn.microsoft.com/en-us/library/dn589792.aspx) and [here](http://martinfowler.com/eaaDev/EventSourcing.html).
- https://github.com/OpenHFT/Chronicle-Queue
- http://www.confluent.io/blog/making-sense-of-stream-processing/
- http://adaptechsolutions.net/cqrs-es-or-is-it/
- https://en.wikipedia.org/wiki/Command–query_separation
- http://squirrel.pl/blog/2015/08/31/introduction-to-event-sourcing-and-command-query-responsibility-segregation/
- [Introducing the Command Query Responsibility Segregation Pattern](https://msdn.microsoft.com/en-us/library/jj591573.aspx)
- [Command and Query Responsibility Segregation (CQRS) Pattern](https://msdn.microsoft.com/en-us/library/dn568103.aspx)
- http://bravenewgeek.com/you-cannot-have-exactly-once-delivery/
- http://concord.io/
- [Introduction to Streaming Data and Stream Processing with Apache Kafka](http://www.confluent.io/apache-kafka-talk-series/introduction-to-stream-processing-with-apache-kafka?aliId=175773): @jaykrep's recording
- https://www.infoq.com/articles/microservices-aggregates-events-cqrs-part-1-richardson
- [Greg Young - CQRS and Event Sourcing - Code on the Beach 2014](https://www.youtube.com/watch?v=JHGkaShoyNs)
- [SMF(smurf)](https://github.com/senior7515/smf) : "Fastest durable log broker in the west." An excellent, high performance, log broker by [@ emaxerrno](https://twitter.com/emaxerrno)
- [Apache Beam: Portable and Parallel Data Processing (Google Cloud Next '17)](https://youtu.be/owTuuVt6Oro)
- [Mike Hanrahan at Microsoft Azure Meetup: The Jet Platform & Lessons Learned](https://www.youtube.com/watch?v=8zWJzOiNZa4&app=desktop): An excellent overview of Jet.com's technology stack. Their core infrastructure is based on event streams, event sourcing and CQRS.
- [The Future of Event Stream Processing](http://pyroclast.io/blog/2017/05/17/the-future-of-event-stream-processing.html): Michael Drogalis's take on the future of event stream processing, and his introduction to Pyroclast.
- [Publishing with Apache Kafka at The New York Times](https://www.confluent.io/blog/publishing-apache-kafka-new-york-times/): Describes how NYT is using Kafka to track all their content, and how the producer/consumer paradigm works in their org. Great read
- [It’s Okay To Store Data In Apache Kafka](https://www.confluent.io/blog/okay-store-data-apache-kafka/): most of what Jay's describing and suggesting in this blog post is also true for Tank, and other such systems.
- [Building a Distributed Log from Scratch](https://bravenewgeek.com/building-a-distributed-log-from-scratch-part-1-storage-mechanics/) and [part 2](https://bravenewgeek.com/building-a-distributed-log-from-scratch-part-2-data-replication/) by Tyler Treat. Part 3 forthcoming.
- [Scaling Slack’s Job Queue](Scaling Slack’s Job Queue) : How slack solved their problem by using Kafka instead of directly feeding tasks to Redis which is used as a queue
- [Event Sourcing is Awesome](https://tech.jet.com/blog/2016/09-07-event-sourcing-awesome/)
- [Ubiq: A Scalable and Fault-tolerant Log Processing Infrastructure](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/45805.pdf) : Google's "geographically distributed framework for processing continuously growing log files in real time with high scalability, high availability and low latency".