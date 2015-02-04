#Your First Web Server

Nexpress prides itself in being simple and straightfoward whenever possible.

In order to set up your web server, import this module and create the http object.

    var nexus = require('nexpress');
    var http = nexus.http();
    http.listen();

By default, Nexpress will assume the following:

    port: 8080
      / : ./index.html

When you navigate to `http://localhost:8080`, you will be met with the current directory's `index.html` page if it exists, otherwise you will be presented with a basic html `404` message.

    404 Page Not Found: ./index.htmlError: ENOENT, open './index.html'

If you want to change the default route to the index page, just re-route the `/` route using the `http.get.route` method. We will get into GET/POST differences later.

    var nexus = require('nexpress');
    var http = nexus.http();
    http.get.route("/", "/var/www/index.html"); // Debian example
    http.listen();

Each http object has both a `get` module and a `post` module.