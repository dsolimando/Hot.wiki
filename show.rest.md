## The ``show.rest``object

In a ``show``, this object is accessible directly as the ``rest``variable. It let you create [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) HTTP endpoints.

Each endpoint is hidden behind the `/rest/` path

#### Example of endpoints URL's

```bash
    $ curl http://localhost:8080/rest/companies
    $ curl http://localhost:8080/rest/bands
    $ curl http://localhost:8080/rest/banks
```

### ``GET``/``POST``/``PUT``/``DELETE`` methods

The ``rest`` object allow the creation **REST HTTP endpoints**. The major REST operations are supported via the ``get``,``post``,``put`` and ``delete`` methods. They all take one or more **URL paths** as arguments. 

To handle the corresponding HTTP request, we call the ``then``method on the ``rest``object. It takes a closure as only argument.

Groovy ``GET`` example:

```groovy
    rest.get("/hello").then { request ->
        'GET response from Groovy'
    } 
```

Javascript ``POST`` example:

```javascript
    rest.post('/pet').then(function(request) {
         return 'POST response from JS'
    })
```

Python ``PUT`` example:

```python
    def handleHello(request):
        return 'PUT response from Python'

    rest.put('/pet').then(handleHello)
```

Groovy ``DELETE`` example:

```groovy
    rest.delete("/pet").then { request ->
        'DELETE response from Groovy'
    } 
```

### The request callback

The **closure** handling the HTTP request is the only argument passed to the ``then`` method. This closure receives a ``request``object as only argument.

This object has the following fields:

* ``headers`` a map containing HTTP headers sent by the client
* ``pathParams`` a map containing substitution variables from the URL
* ``requestParams`` a map containing URL parameters sent by the client
* ``requestBody`` an object containing the request body

More details on the request object can be found [here](https://github.com/dsolimando/Hot/wiki/The-Request-object)

### The callback response

The callback return object will be the response returned to the client. Multiple return types are supported and automatic response conversion can be performed.

Response conversion will be performed if content negotiation is realized by the client using the `Accept` HTTP header. In absence of header, a basic `toString` transformation will be applied by the framework.

#### `Accept application/json`

The response will be converted to JSON. Conversion only succeed if a [Map](http://www.groovy-lang.org/groovy-dev-kit.html#_map_property_notation)/[Object](http://www.w3schools.com/js/js_objects.asp)/[Dictionary](http://www.jython.org/jythonbook/en/1.0/DataTypes.html#dictionaries) is returned from the Groovy/Javascript/Python closure.

Given the following client call

    $ curl -H 'Accept application/json' http://localhost/rest/albums

and this Groovy show:

```groovy
    rest.get('/albums').then { req ->
        [ [ name: 'La folie', band: 'The Stranglers'],
          [ name: 'Movement', band: 'New Order']]
    }
```

The HTTP response body will be 

```json
    [{"name":"La folie","band":"The Stranglers"},{"name":"Movement","band":"New Order"}]
```

#### `Accept application/xml`

The response will be converted to XML. The returned object must have one of the following types:

* [Map](http://www.groovy-lang.org/groovy-dev-kit.html#_map_property_notation)/[Object](http://www.w3schools.com/js/js_objects.asp)/[Dictionary](http://www.jython.org/jythonbook/en/1.0/DataTypes.html#dictionaries)
* a JAXB2 [annoted](https://jaxb.java.net/nonav/2.2.3u1/docs/api/javax/xml/bind/annotation/XmlRootElement.html) Java object
* a [Document](https://docs.oracle.com/javase/7/docs/api/org/w3c/dom/Document.html) Java object
* a plain String object
* a E4X XML object instance
* a Groovy [XmlSlurper](http://www.groovy-lang.org/processing-xml.html#_xmlparser_and_xmlslurper) instance

Given the following client call

    $ curl -H 'Accept application/xml' http://localhost/rest/albums

and this Javascript show:

```javascript
    rest.get('/albums').then(function (request) { 
         return { album: [
              { name: 'La folie', band: 'The Stranglers'},
              { name: 'Movement', band: 'New Order'}
          ]}
    })
```

The HTTP response body will be 

```xml
<albums>
  <album>
    <name>La folie</name>
    <band>The Stranglers</band>
  </album>
  <album>
    <name>Movement</name>
    <band>New Order</band>
  </album>
</albums>
```

##### JAXB2 object

For the same client call and the following Groovy show

```groovy
@XmlRootElement
@XmlAccessorType( XmlAccessType.FIELD )
class Album {
  def band
  def name
}

rest.get('/albums_jaxb').then {
  new Album(band:'Depenche Mode',name:'Violator')
}
```

will output the following HTTP response body

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<album>
   <band xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" xsi:type="xs:string">Depenche Mode</band>
   <name xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" xsi:type="xs:string">Violator</name>
</album>
```
