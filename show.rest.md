## The ``show.rest``object

In a ``show``, this object is accessible directly as the ``rest``variable. It let you create [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) HTTP endpoints.

### ``GET``/``POST``/``PUT``/``DELETE`` methods

The ``rest`` object allow the creation of the main REST methods via his ``get``,``post``,``put`` and ``delete`` methods. They all take the URL path as parameter. It returns an object having a ``then``method that takes a closure as parameter. This closure contains the code that handle the corresponding HTTP request.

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

    rest.get("/pet").then { request ->
        'DELETE response from Groovy'
    } 
