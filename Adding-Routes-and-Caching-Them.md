# Creating Routes

Very few web applications only contain an `index.html`, so let's add more routes to our site.

    http.get.route("/", "./index.html");
    http.get.route("/second", "./second.html");
    http.get.route("/third", "./third.html");

Navigating to `localhost:8080/second` wlil present the user with `./second.html`. `route()` uses the parameters `route` (web application address), `page` (can be the path to an image, multimedia or text/html file) and an optional `cache time` setting (enables faster retrieval, skips reading the file off the filesystem).

_Setting a route that already has a set route and path on it will overwrite the previous path._

Caching a route (or later, a directory) is as simple as supplimenting the method call with an additional parameter.

    http.get.route("/", "./index.html", 3600000);

This will enable `index.html` to be stored in memory and accessed more quickly for the next hour. Once the hour is up, it refetches the file and stores it in memory again when accessed.