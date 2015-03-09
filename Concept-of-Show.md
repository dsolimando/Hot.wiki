A show is an **execution unit**. Like a browser tab, each show is **single threaded** meaning code insight cannot be blocking. Show code is a script file with one of the following extensions:
* `.show.groovy` for a groovy show
* `.show.js` for a javascript show
* `.show.py` for a python show 

A show can do multiple things like 
* exposing **REST** services
* exposing **Web Sockets**
* running scheduled or delayed tasks

##show variable

Like a browser app having the `window` var, a show has the `show` variable that exposes framework functionalities to the developper
* `show.rest()` lets you create a **REST endpoint**
* `show.db`expose a Database object that lets you querying configured databases
* `show.websocket()`lets you create a **web socket** endpoint
* `show.eventbus` exposes an **event bus** for cross-show communication
* `show.http` exposes JQuery like **HTTP client**  