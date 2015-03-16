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

### The ``www`` directory