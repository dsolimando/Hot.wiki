Once datasource(s) has been [added](https://github.com/dsolimando/Hot/wiki/Accessing-databases#adding-datasources-to-a-project) to your project, It's time to access it in your [shows](https://github.com/dsolimando/Hot/wiki/Concept-of-Show).

As mentioned earlier, accessing your databases is done through the datasources added to your project. Datasources are accessible through the `show.db(dbname)` method or directly through the `show.db` object if only one datasource has been added. 

### Example

If you add the following datasource 
```bash
$ hot mysql -n my1 -db petclinic -u dsolimando
```

You will be able to access that database whether through `show.db` or `show.db('my1')`

#### Warning

Adding more than one datasource and using `show.db`object will raise an exception.

# Retrieving data