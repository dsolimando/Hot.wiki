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

When implementing [REST endpoints](https://github.com/dsolimando/Hot/wiki/Writing-RESTful-services) in shows, It's possible to return promises of data in place of direct data. This allow you to construct complex asynchronous workflows including DB calls, HTTP calls and data manipulations.

### Example1

The following code implements a search service that aggregate Google data and DB data. This code is single threaded and non blocking.
 
```groovy
rest.get('/search').then { req ->
  def q = req.requestParams.q[0],
  def r = []

  show.http([url: 'https://google.com?q=${q}']).then { results ->
    r.google = extract(results)
  }.then {
     show.db.data.find([description: [$like:'%q%']])
  }.then { dbResults ->
    r.db = dbResults 
    r
  }
}
```

### Example 2

The following code implements a hard blocking computational task exposed as a REST endpoint

```javascript
rest.post('/compute').then(function(request) {
  var data = request.requestBody

  return show.blocking(function(data) {
     return hardBlockingTask(data)
  })
})
```  

