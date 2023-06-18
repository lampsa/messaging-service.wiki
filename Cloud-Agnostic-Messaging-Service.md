# Library Design

## The Cloud Agnostic Interface
The cloud agnostic API aims to provide a unified and consistent interface for interacting with messaging services across multiple cloud providers. It abstracts away the specific details and differences of each provider, allowing developers to write code that is independent of the underlying cloud messaging service. The goal is to provide a "least common denominator" feature set that is supported by all the prospective cloud providers, ensuring portability and flexibility. The classes for the API are presented in the class diagrams below: first for message sender API and then for message receiver API. A short synopsis of the classes is also given below the diagrams.

### Message Sender API

|![](https://github.com/lampsa/messaging-service/blob/main/assets/sender_api_class_diagram.svg)|
|:--:|
| *The Cloud Agnostic Message Sender API Class diagram* |

- `MessageSender` interface serves as an universal entry point for sending a message to any of the cloud messaging services in scope
  - `void sendMessage(String queueName, SendMessageWrapper message)` sends a message to the specified queue
  - `Builder` is a static subclass that can be used to create cloud provider specific instance of `MessageSender`
    - The interface does not offer many configuration options as they are expected to come from an external source, e.g. environment variables. This is to avoid coupling the application code to a particular provider
    - The protected method `provider(String)` can be use to override the configuration and is meant to be used for testing only
- `SendMessageWrapper` is a data transfer object (DTO) for a generic queueable message. It has the following fields (getters are omitted from the diagram):
  - `String id` is the unique identifier of the message
  - `Map<String, String> attributes` contains the message attributes
  - `String payload` contains the payload of the message as a String
  - `String partitionKey` is used to determine to which queue partition the message is send
  - `Builder` is a static subclass that can be used to create a `SendMessageWrapper` DTO

:grey_exclamation: Note that asynchronous messaging is not currently supported. It would require its own `AsyncMessageSender` interface.

### Message Receiver API
|![](https://github.com/lampsa/messaging-service/blob/main/assets/receiver_api_class_diagram.svg)|
|:--:|
| *The Cloud Agnostic Message Receiver API Class diagram* |
- `MessageReceiver` interface serves as an universal entry point for receiving message from any of the cloud messaging services in scope
  - `receiveMessages(String queueName, MessageHandler handler)` registers a `MessageHandler` (see below) instance, which is called as messages are received from the specified queue
  - `stop()` method stops the messages being directed to the handler (used for testing)
- `ReceivedMessageWrapper` is a data transfer object (DTO) for a generic item read from a queue and it can be create by using its static `Builder` class. It has the following fields (getters are omitted from the diagram):
  - `String id` is the unique identifier of the message
  - `Map<String, String> attributes` are the message attributes
  - `String payload` contains the payload of the message as a String
- `MessageHandler` is the interface that the client should implement to process messages
  - `ProcessingState onMessageReceived(ReceivedMessageWrapper message)` method is called every time a message is received from the queue the client is listening.
     - The client should return `ProcessingState` (defined below) based on its processing of the message
- `ProcessingState` is used to indicate the following states:
  - `PROCESSED`: the consumer processed the message
  - `SKIPPED`: the consumer skipped the message
  - `ABANDONED`: the consumer abandoned the message and it should be placed to DLQ (not implemented)

## AWS SQS Support
Both Sender and Receiver implementations for SQS extend a common base class `AbstractSqsClient`. It has the following methods, which can be accessed by its subclasses (and tests):
- `SqsClient` is the AWS implementation of the SQS client library
 - `getSqsClient()` allows subclasses to access the client
 - `setSqsClient(SqsClient)` allows tests to mock the client library implementation
- `queueUrlCache` caches the queue locations retrieved from the SQS server
 - `getQueueUrlForQueue(String)` fetch the queue url for queue name either from the cache or the SQS service
 - `setQueueUrlForQueue(String, String)` allows unit tests to set a bogus url into the cache, when mocked `SqsClient` is used

The AWS implemented `SqsClient` has a `getQueueUrl(GetQueueUrlRequest)` method, which returns in `GetQueueUrlResponse` that contains the queue url. This functionality is encapsulated to `AbstractSqsClient` along with caching results.

Another piece of shared functionality for both the sender and the receiver implementations is `SqsExceptionMapper`, which maps the SQS specific exceptions to cloud agnostic ones (see [Exception Handling](https://github.com/lampsa/messaging-service/wiki/Cloud-Agnostic-Messaging-Service#exception-handling)). It has a method for each exception type, which is mapped to throw a suitable cloud agnostic exception
:
- `mapToCloudAgnosticException(SqsException e)`
- `mapToCloudAgnosticException(SdkClientException e)`

### Message Sender Implementation
The SQS specific parts of the library for message sending are highlighted in blue in the class diagram below.
|![](https://github.com/lampsa/messaging-service/blob/main/assets/sender_sqs_class_diagram.svg)|
|:--:|
| *The SQS Support for Message Sending Class Diagram* |
- `SqsMessageSender` implements the cloud agnostic `MessageSender` interface to send messages to the SQS service using AWS implemented `SqsClient`. It also uses the `SqsExceptionHandler` to map potentially resulting exceptions to cloud agnostic ones
- `SqsClient` has `sendMessage(SendMessageRequest)` method, which `SqsMessageSender` uses to send requests to the SQS service, which result in `SendMessageResponse` to be sent back

### Message Receiver Implementation
The SQS specific parts of the library for message receiving are highlighted in blue in the class diagram below.
|![](https://github.com/lampsa/messaging-service/blob/main/assets/receiver_sqs_class_diagram.svg)|
|:--:|
| *The SQS Support for Receiving Messages Class Diagram* |
- `SqsMessageReceiver` implements the cloud agnostic `MessageReceiver` interface to receive messages from the SQS service using AWS implemented `SqsClient`. It also uses the `SqsExceptionHandler` to map potentially resulting exceptions to cloud agnostic ones
- `SqsClient` has `receiveMessages(ReceiveMessagesRequest)` method, which `SqsMessageReceiver` uses to send requests to the SQS service, which result in `ReceiveMessagesResponse` to be sent back

## Exception Handling
The exception handling is perhaps the most challenging part of the implementation. There are so many different types of exceptions that can arise, while interacting with the cloud messaging services. Yet, leaking these exceptions to application code would couple the code to the underlying platform. It was not possible for me to go through all the possible exceptions in all of the platforms, but I would suggest to use the following strategy for exception handling:

1. Identify and categorize the exceptions that can be thrown from any of the cloud platforms
2. Identify overlap between those exceptions and exceptions categories
3. Identify exceptions and/or exceptions categories that the client can reasonably do anything about beside logging
4. Implement centralized logging for exceptions the client cannot do anything about
5. Identify the set of exceptions that should always be handled in same way and implement client library functionality to cover that (e.g. put faulty/tampered requests to a DLQ)
6. Pass the rest of the exceptions to the client in a cloud agnostic representation to be dealt with

In the following subsections, I will demonstrate exception categorization for AWS SQS related exceptions. This represents the step 1 in the list and it should be repeated for other platforms.

### SQS Exceptions
We start the journey to cloud agnostic exceptions with [SqsException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/SqsException.html) and its subtypes. Notably, the specification talks about "Publishing **a message** to a queue, which would indicate that the batch functionality with the corresponding exception types are not needed. This excludes the following subtypes: 
[~~BatchEntryIdsNotDistinctException~~](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/BatchEntryIdsNotDistinctException.html), [~~BatchRequestTooLongException~~](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/BatchRequestTooLongException.html), [~~EmptyBatchRequestException~~](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/EmptyBatchRequestException.html), 
[~~InvalidBatchEntryIdException~~](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/InvalidBatchEntryIdException.html), and
[~~TooManyEntriesInBatchRequestException~~](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/TooManyEntriesInBatchRequestException.html). Similarly, queues are not created through the library, which makes [~~QueueNameExistsException~~](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/QueueNameExistsException.html) something that can be omitted.

- **Message Publishing Exceptions:**
[InvalidAttributeNameException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/InvalidAttributeNameException.html), [InvalidIdFormatException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/InvalidIdFormatException.html), [InvalidMessageContentsException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/InvalidMessageContentsException.html)

- **Message Processing Exceptions:** [MessageNotInflightException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/MessageNotInflightException.html), [ReceiptHandleIsInvalidException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/ReceiptHandleIsInvalidException.html) 
- **Throttling and Rate Limiting Exceptions:** [OverLimitException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/OverLimitException.html)
 
- **Queue Management Exceptions:** [PurgeQueueInProgressException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/PurgeQueueInProgressException.html), [QueueDeletedRecentlyException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/QueueDeletedRecentlyException.html)

- **Resource Management Exceptions:** [QueueDoesNotExistException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/QueueDoesNotExistException.html), 
[ResourceNotFoundException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/ResourceNotFoundException.html), [UnsupportedOperationException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sqs/model/UnsupportedOperationException.html)

Unfortunately, the queue operations also throw a generic [AwsServiceException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/awscore/exception/AwsServiceException.html), which has a vast amount (298) of subtypes. It is safe to say that most of the subtypes are utterly irrelevant to the service and will never be thrown. Sadly, I don't have time to comb them through as part of this exercise.

### SQS SDK Exceptions
The SQS SDK also defines a set of client side exceptions that are categorized below: 

- **Interrupt Exception:** [AbortedException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/core/exception/AbortedException.html)
- **Timeout Exceptions:** [ApiCallAttemptTimeoutException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/core/exception/ApiCallAttemptTimeoutException.html), [ApiCallTimeoutException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/core/exception/ApiCallTimeoutException.html)
- **Message Integrity Exception:** [Crc32MismatchException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/core/exception/Crc32MismatchException.html)
- **Endpoint Discovery Exception:** [EndpointDiscoveryFailedException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/core/endpointdiscovery/EndpointDiscoveryFailedException.html)
- **Security Token Exception:** [ExpiredTokenException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/sso/auth/ExpiredTokenException.html)
- **JSON Processing Exception:** [SdkJsonGenerator.JsonGenerationException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/protocols/json/SdkJsonGenerator.JsonGenerationException.html)

The SDK also defines two categories of exceptions based on the perceived permanence of the error condition. Azure [EventHubException](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.eventhubs.eventhubexception?view=azure-java-stable) has a similar concept in `isTransient` attribute.
- [NonRetryableException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/core/exception/NonRetryableException.html)
  - This exception is thrown when an error occurs that is considered non-retryable
  - It usually indicates an error that cannot be resolved by retrying the operation, such as an invalid request or insufficient permissions
- [RetryableException](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/core/exception/RetryableException.html)
  - This exception is thrown when an error occurs that is considered retryable
  - It indicates that the operation failed temporarily due to various reasons, such as network issues or service throttling
  - Retrying the operation may lead to successful completion

# Considerations for Supporting Other Cloud Providers
## Partitioning
Partitioning is an important consideration in supporting multiple cloud platforms. For example, consider ordering and parallelism in [High throughput for FIFO queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/high-throughput-fifo.html). Messages within the same message group are processed sequentially, while messages from different groups can be processed in parallel. This behaviour is  pretty similar to using partition keys in systems like Azure Event Hub. On the producer side, the client can be certain that events send with the same message group id or partition key are processed sequentially.

But on the consumer side, these systems differ significantly. In AWS SQS, there is very little control over, which partitions the client consumes as the platform can, for example, scale the number partitions up or down. Therefore, it is not really possible to consume just one partition at the time in AWS SQS. On the other hand, in systems like Azure Event Hub, you must consume a partition or multiple partitions per client. One potential approach could involve utilizing message group ids to represent logical partitions, although they are closer to partition keys conceptually. There is also no built-in support, such as consumer groups, available for this approach.

The partitioning/ordering problem may or may not be significant depending on the use case, but the semantic differences between message group id and partition id are something to consider.

## Acknowledging Messages
Another potential point of friction for supporting multiple cloud providers is how acknowledging messages work in them. For example, AWS SQS doesn't really have such a mechanism beyond deleting the message from the queue (see [SQS message operations](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-sqs-messages.html)). This approach does not natively support fan-out delivery of messages to multiple consumers. The fan-out delivery of messages is, however, supported by both Azure Event Hub and GCP pub/sub, which both offer consumer specific views to the event stream. This again may or may not matter depending on the use case.
