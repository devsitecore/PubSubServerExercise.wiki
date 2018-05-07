Foudnation project mainly contains the data and service contracts and some common implementations related to project.

**Data Contracts**
* PubSubMessage

**Service Contracts**
* IPubSubFilter: Contract for the PubSubServer where we can add/remove subscribers and message can be published to subscribers when messages are received from publishers.
* IPublishing: Contract for publisher to Publish a message to PubSubServer
* ISubscription: Contract for subscriber to subscriber/un-subscribe and receive the message from PubSubServer
* IProxyManager: Contract for a utility class to create a proxy channels to consume services
* IPubSubServerHost: Contract for PubSubServer host in case we need to notify the host for logging etc during different operations
* IPubSubServicesHostingManager: Contract for host application to initialize the hosting

**Referenced Projects**
[PubSubSample.Common](https://github.com/devsitecore/PubSubServerExercise/wiki/PubSubSample.Common)