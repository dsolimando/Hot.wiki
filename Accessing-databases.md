The Hot framework make database access easy. Each show expose a `show.db` object in case a database was defined in the project. 

Accessing multiple databases in the same project is supported. If multiple databases are defined, a `show.db` map is defined. Each map entry targeting a previously defined database.

## Supported databases

Hot framework actually supports some relational databases and `mongodb` databases 

The following relational databases are currently supported:

* [Mysql](https://www.mysql.com/) and all his flavors
* [Postgresql](http://www.postgresql.org/)
* [Oracle DB](https://www.oracle.com/database/index.html)
* [DB2](http://www-01.ibm.com/software/data/db2/)
* [HSQLDB](http://hsqldb.org/)

## Adding databases to a project

In order to add a database to your project, just use the `hot`command line tool

```bash
$ hot <dbtype> -n <db_identifier> 
```

where `dbtype` is one of the above RDBM's and `db_identifier` is a unique key that identify the datasource in your project


```bash
$ hot mysql -n db_mysql    # will add a mysql database to the project identified by the db_mysql id
```

```bash
$ hot pgsql -n db_pg       # will add a postgresql database to the project
```

```bash
$ hot oracle    # will add a oracle database to the project
```

```bash
$ hot db2       # will add a db2 database to the project
```

```bash
$ hot hsqldb    # will add a hsqldb database to the project
```
