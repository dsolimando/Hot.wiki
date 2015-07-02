In Hot, the `db.collection.find()` method retrieves documents from a table/collection. It returns a cursor to the retrieved data.

The cursor object has the following methods
* `count()`
* `limit()`
* `skip()`
* `sort()`
* `promise()`

For a detailed description, please read the excellent [MongoDB doc](http://docs.mongodb.org/manual/tutorial/query-documents/)

In order to effectively request the database, the `promise()` method must be called on the `cursor` object. This will trigger the DB request in a non blocking manner and return a [Promise](https://github.com/dsolimando/Hot/wiki/Promises-in-Hot) object.

##### Examples (in Groovy)

```groovy
db.owners.find().promise()          
```
Return a promise for all the data of the 'owners' table

```groovy
db.owners.find([id:6]).promise()
```
Return a promise for owner having id equal to 6

```groovy
db.owners.find([name:'John']).promise()
```
Return a promise for owners having 'John' as name
```groovy
db.owners.find([name:'John'])
         .sort([id:-1])
         .promise()
```
Return a promise for owners having 'John' as name and sort results descending
```groovy
db.owners.find([name:'John'])
         .sort([id:-1])
         .limit(4)
         .promise()
```
Return a promise for owners having 'John' as name and sort results descending and limit the number of results to 4
```groovy
db.owners.find([name:'John'])
         .sort([id:-1])
         .limit(4)
         .skip(2)
         .promise()
```
 Return a promise for owners having 'John' as name and sort results descending and limit the number of results to 4 and skip the first twos

### Handling the promise

Like explained in the [Hot promises](https://github.com/dsolimando/Hot/wiki/Promises-in-Hot), the Promise object implements the `done()`,`fail()`,`then()` methods.

In order to handle the query results, just pass a callback to either the `done()` or the `then()` methods.

##### Example

```groovy
db.owners.find([name:'John']).promise().done { results ->
  print results.size()       // Number of results
  print results[0].name      // John
}
```

### The promise callback argument

The `{ results -> }` callback receives a List/Array/list depending of the used programming language (Groovy/Javascript/Python). That list contains the query results as Map/Object/Dictionary objects. Each object is mapped to a DB row in SGBD systems or a mongodb document.

#### Example

<table>
<th>id</th><th>name</th><th>age</th>
<tr><td>1</td><td>Peter</td><td>Hook</td></tr>
<tr><td>2</td><td>ian</td><td>Curtis</td></tr>
</table>
</table>


 ```groovy
db.owners.find().promise().done { owners ->
   owners.each { owner ->      // Iterate to rown results
     println owner.name        // 'name' column of the row
     println owber.age         // 'age' column of the row
   }
}
```

Each contains