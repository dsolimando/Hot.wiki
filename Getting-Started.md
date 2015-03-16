The starting point of any Hot application is the ``hot`` command line tool provided in the Hot binary distribution.

To start programming with Hot, just follow these steps:

1. Download the Hot distribution here
1. Untar it somewhere on your hard drive
1. Add the following entry to your``.profile`` file 
    ``export PATH=</path/to/hot/distribution>/bin:$PATH``
1. Have fun!

Now you are ready to start you first Hot project

## Creating a project

To create a project just enter the following command

    hot create -n myproject

You now have a folder called ``my project``with the following directory structure:

    +myproject
    |\-www
    |\-shows

to start your app, just tap

     hot run

open you preferred web browser and go to ``http://locahost:8080``

### The ``www`` directory

the ``www``directory is where you can put all your static web resources and assets. Each asset is exposed by the Hot web server.

### The ``show`` directory

This folder is where you put the ``show``scripts (see [Show Concept](https://github.com/dsolimando/Hot/wiki/Basic-concepts))