# Class design

## The Cloud Agnostic Interface
The class diagram below presents the basic cloud agnostic API for the messaging client. The idea is to provide the thinnest viable wrapper for the services that provides the least common delimiter feature, i.e. features that are supported by all the prospective cloud providers.

|![](https://github.com/lampsa/messaging-service/blob/main/assets/api.svg)|
|:--:|
| *The Cloud Agnostic API Class diagram* |

Api synopsis:
- `MessagingService` interface serves as an universal entry point for any of the cloud messaging services in scope
  - `void sendMessage(String queueName, SendMessageWrapper message)` sends a message
  - `List<ReceivedMessageWrapper> receiveMessages(String queueName, int maxMessages)` received at most `maxMessages` message from the queue denoted by `queueName`
  - `void completeMessage(String queueName, String handle)` marks the message to be processed in the queue. The semantics of this may vary between the cloud providers.
    - abandoning the message, e.g. placing it to dead letter queue is not supported at this stage
  - `void close()` closes the underlying client
- `MessagingServiceBuilder` can be used to create cloud provider specific instance of `MessagingService`
  - The interface does not offer many configuration options as they are expected to come an external source, e.g. environment variables. This is to avoid coupling the application code to a particular provider
    - The protected method `provider(String)` can be use to override the configuration and is meant to be used for testing only
- `SendMessageWrapper` is a data transfer object for a generic queueable message and it can be create by using `SendMessageBuilder`. It has the following fields (getters are omitted from the diagram):
  - `Map<String, String> attributes`
- `ReceivedMessageWrapper` is a data transfer object for a generic item read from a queue and it can be create by using `ReceivedMessageBuilder`

## Exception Handling
The exception handling is perhaps the most challenging part of the implementation.There are so many different types of exceptions that can arise, while interacting with the cloud messaging services.

## AWS SQS Support

|![](https://github.com/lampsa/messaging-service/blob/main/assets/class_diagram.svg)|
|:--:|
| *The SQS Support Class Diagram* |

# Considerations for Supporting Other Cloud Providers

