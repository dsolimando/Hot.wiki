The event bus allows different parts of your application to communicate with each other irrespective of what language they are written in, and whether they’re in the same show, or in a different show.

The event bus forms a publish/subscribe messaging system.

The event bus API is very simple. It basically involves registering handlers, unregistering handlers and sending and publishing messages.

## Behind the scene

The Hot event bus implementation use the reactor pattern and leverage the ultra-performant [LMAX Disruptor RingBuffer](https://github.com/LMAX-Exchange/disruptor)

## Intrashow communication

Different parts of a show can communicate with each other through an internal event bus. Each message sent to that bus will be a received only by subscribers registered in that show.

### Message subscription

In order to register a subscriber to the show's event bus, just use the `show.on(eventName, callback)` method.

That method takes a two parameters

* `eventName`: a string representing the event on which the subscriber will react.
* `callback`: a function callback that will be called each time 'eventName' is sent to the bus.

#### Groovy Example

```Groovy 
show.on('item-created', { message ->
   // Do something with the message
})
```

The callback receives the message sent on the bus as only parameter. It must be a serialisable type. Primitive types, String and Maps/Dictionary/Objects are supported.

### Message publishing

In order to publish a message on the show event bus, use the `show.publish(myEvent, message)` method.

#### Javascript Example
```Javascript
show.publish('item-created', item)
```

### Un-registering Handlers

To unregister a handler, simply call the `show.off(eventName)`.

#### Python example

```Python
show.off('item-created')
```

## Intershow communication

If different shows need to communicate with each others, juste use the `show.eventbus` object the same way you did in intrashow communication scenarios.

#### Registration in Groovy

```Groovy 
show.eventbus.on('item-created', { message ->
   // Do something with the message
})
```

#### Publishing in Javascript

```Javascript
show.eventbus.publish('item-created', item)
```

#### Un-Subscribing in Python
```Python
show.eventbus.off('item-created')
```