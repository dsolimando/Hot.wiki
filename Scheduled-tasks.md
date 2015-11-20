Sometimes it's needed to execute delayed tasks or tasks that must be executed repeatedly at a defined interval(like cron jobs).

Hot provide a [browser like API](http://www.w3schools.com/jsref/met_win_setinterval.asp) in order to accomplish such tasks.

## Delayed tasks
In a show you can call the `show.setTimeout(Closure closure)` method in order to execute a delayed task

### Python example 
```python
def delayed():
   show.http({'url':'http://example.com'})

show.setTimeout(delayed)
```

### Groovy Example
```groovy
show.setTimeout {
   show.http [url:'http://example.com']
}
```