Hot introduces some concepts a developper should know in order to develop apps with the framework.

#Show

A show is an **execution unit**. Like a browser tab, each show is **single threaded** meaning code insight cannot be blocking. Show code take place in a file with one of the following extensions:
* `.show.groovy` for a groovy show
* `.show.js` for a javascript show
* `.show.py` for a python show 

A show can do multiple things like 
* exposing a **REST** service
* exposing a **Web Socket**
* running scheduled or delayed tasks