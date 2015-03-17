## The ``show.rest``object

In a ``show``, this object is accessible directly as the ``rest``variable. It let you create [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) HTTP endpoints.

### ``GET`` method

``show.get(path)`` Allow the creation of ``GET`` methods. It takes the URL path as parameter. It returns a rest object. This object has a ``then``method that take a closure as parameter. This closure contains the code that handle the corresponding HTTP request.

Groovy example:

    show.get("/books").then {
        'GET response'
    } 