[Promise/Deferred](https://en.wikipedia.org/wiki/Futures_and_promises) is a central construct in Hot framework. Major Hot API's return promises of results allowing to write synchronous code that will be executed asynchronously and avoid the well known callback hell.

The following API's are concerned:
* [DB API](https://github.com/dsolimando/Hot/wiki/Querying-the-database#querying-the-database)
* HTTP client api
* the `show.blobking()` method

The promise object implement a chainable JQuery like [interface](http://api.jquery.com/category/deferred-object/)
```groovy
Promise then(doneCallback);
Promise then(doneCallback, failCallback);
Promise then(doneCallback, failCallback, progressClosure);
	
Promise done(doneCallback);
Promise fail(failCallback);
	
Promise progress(progressionCallback);
Promise always (alwaysCalledCallback);
	
String state();
```

## Promise in shows