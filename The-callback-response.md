The callback return object will be the response sent to the client. Multiple return types are supported and automatic response conversion will be performed.

Response conversion will be performed if content negotiation is realized by the client using the `Accept` HTTP header. In absence of header, a basic `toString` transformation will be applied by the framework.

For more details, go [there](https://github.com/dsolimando/Hot/wiki/The-callback-response) 

## `Accept application/json`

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

## `Accept application/xml`

The response will be converted to XML. The returned object must have one of the following types:

* [Map](http://www.groovy-lang.org/groovy-dev-kit.html#_map_property_notation)/[Object](http://www.w3schools.com/js/js_objects.asp)/[Dictionary](http://www.jython.org/jythonbook/en/1.0/DataTypes.html#dictionaries)
* a JAXB2 [annoted](https://jaxb.java.net/nonav/2.2.3u1/docs/api/javax/xml/bind/annotation/XmlRootElement.html) Java object
* a plain String object
* a [E4X XML](https://en.wikipedia.org/wiki/ECMAScript_for_XML) object instance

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

### JAXB2 object

The same client call and the following Groovy show

```groovy
@XmlRootElement
@XmlAccessorType( XmlAccessType.FIELD )
class Album {
  String band
  String name
}

rest.get('/albums').then {
  new Album(band:'Depenche Mode',name:'Violator')
}
```

will output the following HTTP response body

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<album>
  <band>Depenche Mode</band>
  <name>Violator</name>
</album>
```
### A plain String value

The same client call and the following Python show

```python
def handleDomXml(req):
        document = getDOMImplementation().createDocument(EMPTY_NAMESPACE,'Album',None)
        name = document.createElement('name')
        name.appendChild(document.createTextNode('Pornography'))
        band = document.createElement('band')
        band.appendChild(document.createTextNode('The cure'))
        bband = band.firstChild.nodeValue
        document.documentElement.appendChild(name)
        document.documentElement.appendChild(band)

        return document.toxml()

rest.get('/albums').then(handleDomXml)
```

will return this HTTP response body

```xml
<?xml version="1.0" ?>
<Album><name>Pornography</name><band>The cure</band></Album>
```

### E4X XML

And finally the following Javascript code snippet

```javascript
rest.get('/albums').then(function(request) {
  var album = "La folie"
  var band = "The Stranglers"

  return <albums><album name={album} band={band}/></albums>
})
```

will return the following response

```xml
<albums>
  <album band="The Stranglers" name="La folie"/>
</albums>
``` 