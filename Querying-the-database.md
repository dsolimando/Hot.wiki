Once datasource(s) has been [added](https://github.com/dsolimando/Hot/wiki/Accessing-databases#adding-datasources-to-a-project) to your project, It's time to access it in your [shows](https://github.com/dsolimando/Hot/wiki/Concept-of-Show).

As mentioned earlier, database access is done through the datasources added to your project. Datasources are accessible through the `show.db(dbname)` method or directly through the `show.db` object if only one datasource has been added. 

### Example

If you add the following datasource 
```bash
$ hot mysql -n my1 -db petclinic -u dsolimando
```

You will be able to access that database whether through `show.db` or `show.db('my1')`

#### Warning

Adding more than one datasource and using `show.db`object will raise an exception.

The `show.db` object expose a powerful API for retrieving data of your database. This API is unique and portable across all your datasources independently of the SGBD system. 

The API is highly inspired by the [Mongo CRUD API](http://docs.mongodb.org/manual/applications/crud/). It let your operate the vast majority of CRUD tasks needed for developing modern REST (micro)services.

### Targeting a table or a collection

Querying databases is done through tables or collections depending of the database system. Targeting a table or a collection in a `show` is done through the `show.db` object via the table/collection name. Each table/collection is a collection object of the db object.

#### Examples
```groovy
show.db.pets.find()                         // Access the pets table
```
```javascript
show.db.getCollection('owners').find()      // Access the owners table
```
```python
show.db.vets.find()                         #  Access the vets table
```

### Querying the database

In order to execute queries to the database, just call one of the following querying methods on the collection object:
* `find()`
* `count()`
* `update()`
* `remove()`
* `insert()`
* `drop()`

Excepted find(), All query methods are non blocking and returns a Promise object.   

#### Retrieving data

In Hot, the db.collection.find() method retrieves documents from a table/collection. The `db.collection.find()` method returns a cursor to the retrieved data.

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

#### Handling the promise

Like explained int the Promise section, the Promise object implements the following methods `done()`,`fail()`,`then()` ,... 

In order to handle the query results, just pass a callback to either the `done()`method or the `then()` method depending of what you are going to to with it.

##### Examples

```groovy
db.owners.find([name:'John']).promise().done { results ->
  print results.size()       // Number of results
  print results[0].name      // John
}
```

#### The promise callback object

Depending of the kind of query, the promise callback object will change. 

##### `