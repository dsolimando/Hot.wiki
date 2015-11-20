A show is the Hot **package of code**. Each show is **single threaded** meaning code inside cannot be blocking. See show has a server version of a browser tab in the javascript world. Show code is packaged as a script file with one of the following extensions:
* `.show.groovy` show written in groovy
* `.show.js` show written in javascript
* `.show.py` show written in python 

Shows let you
* expose **REST** services
* create **Web Sockets**
* run scheduled or delayed tasks

## The `show` object

Each show exposes the `show` object that provides diverse framework functionalities to the developper
* `show.rest` object for creating **REST endpoints**
* `show.websocket` object for creating **web sockets**
* `show.db` map of objects for querying pre-configured databases
* `show.eventbus` exposes an **event bus** for cross-show communication
* `show.http` exposes JQuery like **HTTP client**
* `show.blocking()` let you run **blocking code** in a dedicated thread pool
* `show.setTimeout()` let you run a code snippet later
* `show.setInterval()` let you run a code snippet repeatedly

## Single Threaded

Each show is executed by the **same and unique thread** meaning you don't have to worry about data corruption and thread synchronization.

Hot apps can obviously be composed of multiple shows. As each show is associated with a single thread, shows scale naturally on multi-core hardware architectures.

A mentioned early, blocking code can be delegated to a special thread pool with the help of the `show.blocking()` method. This avoid the show thread to be blocked in case you use external existing blocking API's 

## Promises

Shows being single threaded, Hot API's are non blocking. Each api call return a JQuery like [**promise**](http://api.jquery.com/category/deferred-object/) object. Promises are useful because they avoid callback hell specific to async programming.

More on promises [here](https://github.com/dsolimando/Hot/wiki/Promises-in-Hot)

## Closures

Closures are a central concept of Hot applications and are supported by all languages supported by the framework. Code snippets executed asynchronously are written inside a closure.
* deferred resolving functions
* api success and error callbacks
* eventbus event callbacks
* delayed and repeating tasks