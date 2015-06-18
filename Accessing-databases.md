The Hot framework make database access easy. Each show exposes a `show.db` object if a database is defined in the project. 

Accessing multiple databases in the same project is supported. If multiple databases are defined, a `show.db` map is provided in each show, each map entry targeting a previously defined database.

## Supported databases

Hot framework actually supports some relational databases and `mongodb` databases 

The following relational databases are currently supported:

* [Mysql](https://www.mysql.com/) and all his flavors
* [Postgresql](http://www.postgresql.org/)
* [Oracle DB](https://www.oracle.com/database/index.html)
* [DB2](http://www-01.ibm.com/software/data/db2/)
* [HSQLDB](http://hsqldb.org/)

## Adding datasources to a project

In order to add a datasource to your project, just use the `hot`command line tool

```bash
$ hot <dbtype> -n <db_identifier> 
```

where `dbtype` is one of the above RDBM's and `db_identifier` is a unique key that identify the datasource in your project

### Mysql

CLI usage:

```bash
hot mysql -n <datasource_name> -db database -u username [-h host]
           [-port port] [-p password]
 -db,--database <arg>   DB to connect to
 -h,--host <arg>        Hostname or IP address of DB server (default:
                        localhost)
 -n,--name <arg>        Name of the datasource
 -p,--password <arg>    password used for DB connection (default: empty)
 -port,--port <arg>     connection port of DB server (default: 3306)
 -u,--username <arg>    username used for DB connection
```
#### Examples

```bash
$ hot mysql -n db_mysql -db petclinic -u dsolimando
```

will add a datasource named `db_mysql` targeting a `localhost` mysql server. The datasource will connect to the `petclinic` database. Conections will be done with the `dsolimando` mysql user.  

```bash
$ hot mysql -n db_mysql -db petclinic -u dsolimando -h mysql1.hot.be -p 6612
```
will add a datasource named `db_mysql` targeting the remote `mysql1.hot.be` mysql server on the 6612 TCP port. The datasource will connect to the `petclinic` database and conections will be done with the `dsolimando` mysql user.  

### Postgresql

CLI usage

```bash
hot pgsql -n <datasource_name> -db database -u username [-h host]
           [-port port] [-s schema] [-p password]
 -db,--database <arg>   DB to connect to
 -h,--host <arg>        Hostname or IP address of DB server (default:
                        localhost)
 -n,--name <arg>        Name of the datasource
 -p,--password <arg>    password used for DB connection (default: empty)
 -port,--port <arg>     connection port of DB server (default: 5432)
 -s,--schema <arg>      Schema to be set in the search-path
 -u,--username <arg>    username used for DB connection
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
