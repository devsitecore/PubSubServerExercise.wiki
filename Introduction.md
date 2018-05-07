# Topic Based Publish-Subscribe Pattern 

Publish–subscribe is a messaging pattern where senders of messages, called publishers, do not program the messages to be sent directly to specific receivers, called subscribers, but instead categorize published messages into classes without knowledge of which subscribers, if any, there may be. Similarly, subscribers express interest in one or more classes and only receive messages that are of interest, without knowledge of which publishers, if any, there are. [1](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern)

* Publish-subscribe is a messaging pattern
* A network oriented architectural pattern
* Which describes how two different parts of a message passing system connect and communicate with each other.
* There are three actors in this pattern
1. Publisher
** I publishes messages to the communication infrastructure tagged with topic

2. Subscriber
** Subscribes to a topic
** Un-subscribe to a topic
** Receive messages from the communication infrastructure

3. Communication Infrastructure (PubSubServer)
** It maintains a list of subscribers and topics 
** Receives messages from publishers
** Transport the messages over to subscribers based on topics 

![PubSubPattern](https://github.com/devsitecore/PubSubServerExercise/raw/master/Documentation/pubsub-block.png?raw=true)

![PubSubPattern](https://github.com/devsitecore/PubSubServerExercise/raw/master/Documentation/pub-sub.png?raw=true)

**Benefits**
* Lowered coupling.
* The publisher is not aware of the number of subscribers, of the identities of the subscribers, or of the message types that the subscribers are subscribed to.
* Improved security. The communication infrastructure transports the published messages only to the applications that are subscribed to the corresponding topic.
* Specific applications can exchange messages directly, excluding other applications from the message exchange.
* Improved test-ability. Topics usually reduce the number of messages that are required for testing.

**Liabilities**
* Increased complexity. Publish/Subscribe requires you to address the following:
* You have to design a message classification scheme for topic implementation.
* You have to implement the subscription mechanism.
* Decreased performance. Subscription management adds overhead. This overhead increases the latency of message exchange, and this latency decreases performance.
[2](https://msdn.microsoft.com/en-us/library/ff649664.aspx)
