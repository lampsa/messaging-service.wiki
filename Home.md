# Class design

## The Cloud Agnostic Interface
The class diagram below presents the basic cloud agnostic API for the messaging client. The idea is to provide the thinnest viable wrapper for the services that provides the least common delimiter feature, i.e. features that are supported by all the prospective cloud providers.

|![](https://github.com/lampsa/messaging-service/blob/main/assets/api.svg)|
|:--:|
| *The Cloud Agnostic API Class diagram* |

- `MessagingService` interface serves as an universal entry point for any of the cloud messaging services in scope
  - `void sendMessage(String queueName, SendMessageWrapper message)` sends a message
  - `List<ReceivedMessageWrapper> receiveMessages(String queueName, int maxMessages)` received at most `maxMessages` message from `queueName`

## AWS SQS Support

|![](https://github.com/lampsa/messaging-service/blob/main/assets/class_diagram.svg)|
|:--:|
| *Class diagram* |


