# Configure your Web Server

By default, Nexpress uses port 8080 to listen on for web requests.

An easy way to override this is to call the `option` method. Options are a JSON object that affect all http servers spawned from the instantiated `nexus` object.

    var nexus = require('nexpress');
    nexus.option("port", 80);
    var http = nexus.http();
    http.listen();

Right now, the number of options you can manipulate is minimal.

1. "port": integer
2. "timeout": integer 

`timeout` refers to the time in milliseconds before a page produces a timeout error.
Spawning multiple http objects will collide on their port, **so be sure to tweak the port of the additional servers**.