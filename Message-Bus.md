Sometimes you require multiple components to communicate with each other but giving them access to each causes your code to become tangled.

One solution to this is to use a Message Bus pattern with the [minibus](https://github.com/mini2Dx/minibus) library. The library implements a Message Bus, multiple types of message consumers, and, is specifically designed for video game development.

## Set Up

First, add the following to your core project's dependencies in build.gradle. At the time of writing, the current minibus version is 1.0.0-alpha2 so update the line with the latest version.

```gradle
compile "org.mini2Dx:minibus-core:1.0.0-alpha2"
```

## Creating a Message Bus

First, create a MessageBus instance to share across your components and ensure it is updated each frame.

```java
MessageBus messageBus = new MessageBus();
...
messageBus.update(delta);
```

## Creating a Message implementation

Next, create a class to represent a message to send across the bus. Where possible, reuse static instances to improve performance.

```java
public class MessageExample implements Message {
	@Override
	public String getMessageType() {
		return "my-message-type";
	}
}
```

## Create a Message Handler

Next, create a class that will receive messages. We need to ensure that the handler subscribes to the appropriate channel to receive messages. There is a default channel available using ```consumer.subscribeToDefaultChannel()``` but it is also possible to create your own channels with the ```consumer.subscribe(String channel)``` method.

```java
public class MessageHandlerExample implements MessageHandler {
	@Override
	public void afterInitialisation(MessageConsumer consumer) {
		//Subscribe to the default message channel
		consumer.subscribeToDefaultChannel();
	}

	@Override
	public void onMessageReceived(String channel, Message message) {
		System.out.println(message.getMessageType());
	}
}
```

## Connect the Message Handler to a Consumer

Next, connect your message handler to a consumer.

```java
MessageHandlerExample handler = new MessageHandlerExample();
...
messageBus.createOnUpdateConsumer(handler);
```

There are several types of consumers available in minibus. Note that each consumer has its own queue per channel so you can use multiple consumers of different types per message channel.

| Consumer      | Method        | Description  |
| ------------- |:-------------:| ----- |
| ImmediateMessageConsumer     | createImmediateConsumer(handler) | Creates a consumer that will process messages immediately as they are published |
| DelayedMessageConsumer      | createDelayedConsumer(handler, delay);      |   Creates a consumer that will process messages after a specified delay (float value - in seconds) |
| OnUpdateMessageConsumer | createOnUpdateConsumer(handler);      |    Creates a consumer that will process messages each frame |
| ConcurrentMessageConsumer | createConcurrentConsumer(handler);      |    Creates a consumer that will process messages on a separate thread |

## Publish a message

Finally, publish a message to the default channel to be consumed by all consumers subscribed to this channel.

```java
messageBus.publish(new MessageExample());
```

## Troubleshooting

If your messages aren't being received, first check these common problems before reporting an issue:
 * Is messageBus.update(delta) called each frame?
 * Are your handlers subscribed to the correct channel?
 * Have you connected your handlers to a consumer?