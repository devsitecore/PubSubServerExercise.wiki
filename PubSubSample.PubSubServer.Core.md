This project contains implementation for the service contracts defined in the [PubSubSample.Foundation](https://github.com/devsitecore/PubSubServerExercise/wiki/PubSubSample.Foundation) project. 

**Base Classes**
* BaseService: Abstract class which will be a base class for both the publisher and subscriber services.
* PubSubServicesHostingManager: Base class for service hosting manager.

**PubSubServer**
* PubSubFilter: PubSubServer implementation. This contains a map of topics and subscribers. Messages are published from publishers to this and it will be responsible to send these messages to respective subscribers
* PublishingService: A light weight service to just publish the message to the PubSubServer
* SubscriptionService: A service for subscribers to subscribe, un-subscribe and receive messages from the PubSubServer

**Referenced Projects**
[PubSubSample.Common](https://github.com/devsitecore/PubSubServerExercise/wiki/PubSubSample.Common) 
[PubSubSample.Foundation](https://github.com/devsitecore/PubSubServerExercise/wiki/PubSubSample.Foundation)

