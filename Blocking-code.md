Sometimes you have to call blocking API's from your show (Most of existing API's in the java world are blocking). In that case you can call the `show.blocking(Closure closure)` method.

This will execute the function in a separated thread pool avoiding the blocking of the show event loop.

### Example in Javascript

```Javascript
show.blocking(function() {
   java.lang.Thread.sleep(10000)
})
``` 

### Example in Groovy
```Groovy
show.blocking {
   sleep 10000
}
```