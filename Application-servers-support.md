You can deploy your Hot apps in some JEE7 application servers and Servlet containers (must support Servlet 3.1 spec).

Here is the list of the supported applications servers:

* Apache Tomcat (tested on 8.0.24)
* Glassfish (tested on 4.1)

In order to deploy your Hot app, just create a `war` file using the Hot cli

```bash
$ hot war
```

This will generate a `war` file into your project `.build` directory that you can deploy into your application server of choice.