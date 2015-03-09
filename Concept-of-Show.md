A show is an **execution unit**. Like a browser tab, each show is **single threaded** meaning code insight cannot be blocking. Show code is a script file with one of the following extensions:
* `.show.groovy` for a groovy show
* `.show.js` for a javascript show
* `.show.py` for a python show 

A show can do multiple things like 
* exposing **REST** services
* exposing **Web Sockets**
* running scheduled or delayed tasks

##show variable

Like a browser app having the `window` var, a show has the `show` variable that exposes framework functionalities to the developper