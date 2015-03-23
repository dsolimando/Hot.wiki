## The ``show.rest``object

In a ``show``, this object is accessible directly as the ``rest``variable. It let you create [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) HTTP endpoints.

### ``GET``/``POST``/``PUT``/``DELETE`` methods

The ``rest`` object allow the creation of the principal REST methods via his ``get``,``post``,``put`` and ``delete`` methods. They all take one or more URL paths as arguments. 

The ``rest`` object is returned back and his ``then``method is called. This method takes a closure as only argument. The closure code handle the corresponding HTTP request.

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