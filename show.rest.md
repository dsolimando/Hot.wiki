## The ``show.rest``object

In a ``show``, this object is accessible directly as the ``rest``variable. It let you create [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) HTTP endpoints.

### ``GET`` method

``show.get(path)`` Allow the creation of a ``GET`` method. It takes the URL path as parameter.

Ex:

    show.get("/books")