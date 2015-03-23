## The ``show.rest``object

In a ``show``, this object is accessible directly as the ``rest``variable. It let you create [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) HTTP endpoints.

### ``GET`` method

``show.get(path)`` allow the creation of ``GET`` methods. It takes the URL path as parameter. It returns a rest object. This object has a ``then``method that takes a closure as parameter. This closure contains the code that handle the corresponding HTTP request.

Groovy example:

    rest.get("/hello").then { request ->
        'GET response from Groovy'
    } 

Javascript example:

    rest.get('/hello').then(function(request) {
         return 'GET response from JS'
    })

Python example:

    def handleHello(request):
        return 'GET response from Python'

    rest.get('/hello').then(handleHello)

### ``POST`` method

``show.post(path)`` allow the creation of ``POST`` methods. It takes the URL path as parameter. It returns a rest object. This object has a ``then``method that takes a closure as parameter. This closure contains the code that handle the corresponding HTTP request.

Groovy example:

    rest.post("/pet").then { request ->
        'POST response from Groovy'
    } 

Javascript example:

    rest.post('/pet').then(function(request) {
         return 'POST response from JS'
    })

Python example:

    def handleHello(request):
        return 'POST response from Python'

    rest.post('/pet').then(handleHello)