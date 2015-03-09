A show is an **execution unit**. Like a browser tab, each show is **single threaded** meaning code insight cannot be blocking. Show code is a script file with one of the following extensions:
* `.show.groovy` for a groovy show
* `.show.js` for a javascript show
* `.show.py` for a python show 

A show can do multiple things like 
* exposing **REST** services
* exposing **Web Sockets**
* running scheduled or delayed tasks

##`show` variable

Like any browser app having the `window` var, a show has the `show` variable that exposes framework functionalities to the developper
* `show.rest` object let you create a **REST endpoint**
* `show.websocket` object let you create a **web socket** endpoint
* `show.blocking()` let you run **blocking code** in a dedicated thread pool
* `show.db`expose a object that lets you querying configured databases
* `show.eventbus` exposes an **event bus** for cross-show communication
* `show.http` exposes JQuery like **HTTP client**
* `show.setTimeout()` let you run a code snippet later
* `show.setInterval()` let you run a code snippet repeatedly

In dev mode, just modifying and saving a show script is enough to modify your app. No server restart is needed.

## Single Threaded

Show code is executed by the **same and unique thread** meaning you don't have to take special care of data corruption. Your code must not be synchronised.

A Hot app can obviously be composed of multiple shows. Each show is associated with a single thread. So you capitalize on your multi-core CPU Hardware.

A mentioned early, blocking code can be delayed to a special thread pool with the help of the `show.blocking` method. This avoid the show thread to be blocked in case you use external existing blocking API's 