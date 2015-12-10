Hot allows the creation of WebSockets endpoints in shows through the `show.websocket` object.

### Groovy example

```groovy 
websocket.addHandler([path:"/chatroom"]).connect { connection ->
   // Do something with the connection
}
```

The `addHandler([path1,path2,...,pathN])` take a collection of paths clients will be able to connect to.

The `connect(callback)` method take a callback function as only parameter. That callback receives a `connection` object as only parameter.

The `connection` object allows the binding of callbacks for various events like data reception, connection close,...

## React to incoming data

The `data` method of the `connection` object allow to bind a callback to incoming data events.

### Example in Javascript

```javascript
connection.data ( function (data) {
    // Do something with incoming data
}	
```