`show.http` method exposes a JQuery like HTTP client ([`$.ajax({...})`](http://api.jquery.com/jquery.ajax/)).

The following parameters are supported:

* `url`
* `data`
* `headers`
* `type`
* `username`
* `password`
* `processData`

It supports an additional parameter `processRequestData` allowing to control the automatic conversion of sent data payloads based on `Content-type` HTTP header.

The returned object is a response [promise](https://github.com/dsolimando/Hot/wiki/Promises-in-Hot). 