## The ``show.rest``object

In a ``show``, this object is accessible directly as the ``rest``variable. It let you create [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) HTTP endpoints.

Each endpoint is hidden behind the `/rest/` path

#### Example of endpoints URL's

    $ curl http://localhost:8080/rest/companies
    $ curl http://localhost:8080/rest/bands
    $ curl http://localhost:8080/rest/banks
    

### ``GET``/``POST``/``PUT``/``DELETE`` methods

The ``rest`` object allow the creation **REST HTTP endpoints**. The major REST operations are supported via the ``get``,``post``,``put`` and ``delete`` methods. They all take one or more **URL paths** as arguments. 

To handle the corresponding HTTP request, we call the ``then``method on the ``rest``object. It takes a closure as only argument.

Groovy ``GET`` example:

    rest.get("/hello").then { request ->
        'GET response from Groovy'
    } 

Javascript ``POST`` example:

    rest.post('/pet').then(function(request) {
         return 'POST response from JS'
    })

Python ``PUT`` example:

    def handleHello(request):
        return 'PUT response from Python'

    rest.put('/pet').then(handleHello)

Groovy ``DELETE`` example:

    rest.delete("/pet").then { request ->
        'DELETE response from Groovy'
    } 

### The ``closure`` handler

The **closure** handling the HTTP request is the only argument passed to the ``then`` method. This closure receives a ``request``object as only argument.

This object has the following fields:

* ``headers`` a map containing HTTP headers sent by the client
* ``pathParams`` a map containing substitution variables from the URL
* ``requestParams`` a map containing URL parameters sent by the client
* ``requestBody`` a byte array containing the request body

#### ``request.headers``

Depending of the language used Groovy, Javascript or Python, the headers field of the request can be respectively a ``Map`` an ``object`` or a ``dictionary``. 

It contains the HTTP headers sent by the client.

##### Example of client call

    $ curl -H "Accept: application/json" -H "Content-type: application/xml" http://localhost:8080/rest/test

##### Groovy Show

    rest.get('/test').then { request ->
        println request.headers['Accept']         // application/json
        println request.headers['Content-type']   // application/xml
    }

##### Javascript Show

     rest.get('/test').then(function(request) {
        hprint request.headers['Accept']         // application/json
        hprint request.headers['Content-type']   // application/xml
     })

##### Python Show

    def handleGetTest (request):
       print request.headers['Accept']         // application/json
       print request.headers['Content-type']   // application/xml

    rest.get('/test').then(handleGetTest)

#### `pathParams`

The URI defined as `get/post/put/delete` methods param can be a template with substitution variables.
A URI Template is a URI-like string, containing one or more variable names. When you substitute values for these variables, the template becomes a URI.

The `pathParams` field gives a convenient access to these variables.

##### Example of URI template

    rest.get('/records/${band}/songs/${id}')

The `band`and `id` variables will be evaluated at runtime and injected in the `pathParams` map.

##### Example of client call

    $ curl http://localhost:8080/rest/records/stranglers/songs/1

##### Groovy Show

    rest.get('/records/${band}/songs/${id}').then { request ->
         println request.pathParams.band    // stranglers
         println request.pathParams.id      // 1
         
         request.pathParams.band + ' ' + request.pathParams.id
    }

#### `requestParams`

`requestParams` object field contains parameters passed by the client in the URL. 

##### Example of client call

     $ curl http://localhost:8080/rest/records/search?band=neworder&year=1981&year=1982

##### Javascript show

     rest.get('/records/search').then(function(request) {
         hprint (request.requestParams.band[0])    // neworder
         hprint (request.requestParams.year[0])    // 1981
         hprint (request.requestParams.year[1])    // 1982

         return 'Movement, Power, Corruption and lies'
     })

#### `requestBody`

The last field of the `request` object is `requestBody`. It contains the payload sent by the client with the HTTP request. 

Depending of the `Content-Type` HTTP header fixed by the client, the payload will be converted to the appropriate data type

##### `Content-Type: text/plain`

In absence of `Content-Type` or if `text/plain` is defined, the `requestBody` field will have a plain String value

     $ curl -d 'Everything goes green' http://localhost:8080/rest/plain

     rest.post('/plain').then { request ->
         println request.requestBody       // Everything goes green
     }
  
##### `Content-Type: application/json`

If the client define a JSON content type in his request, the payload will be automatically converted to a Map/Object/Dictionary in Groovy/Javascript/Python

     $ curl -d '{"album":"Black And White", "band": "The Stranglers"}' 
           -H 'Content-Type: application/json'
           http://localhost:8080/rest/albums


      def handleAlbumPosts(request):
          data = request.requestBody
          print data['album']        // Black And White
          print data['band']         // The Stranglers

      rest.post('/albums').then(handleAlbumPosts)

#### `Content-Type: application/xml`

`XML` payloads will be converted but in different formats depending of the programming language used.

##### Groovy

In Groovy, an XML payload will be converted to a [XmlSlurper](http://docs.groovy-lang.org/latest/html/api/groovy/util/XmlSlurper.html) 

      $ curl -d '<?xml version="1.0" encoding="utf-8" ?><album name="La folie"></album>'
           -H 'Content-Type: application/xml'
           http://localhost:8080/rest/albums

      rest.post('/albums').then { request ->
          def album = request.requestBody
          print album.@name        // La folie
      }

##### Javascript

In Javascript, XML payloads will be parsed and converted to [E4X](http://en.wikipedia.org/wiki/ECMAScript_for_XML) JS XML extension objects.

      $ curl -d '<?xml version="1.0" encoding="utf-8" ?><album name="La folie"></album>'
           -H 'Content-Type: application/xml'
           http://localhost:8080/rest/albums

      rest.post('/albums').then(function(request){
          var album = request.requestBody
          print album.@name        // La folie
      })