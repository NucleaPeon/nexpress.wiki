# Creating Routes

Very few web applications only contain an `index.html`, so let's add more routes to our site.

    http.get.route("/", "./index.html");
    http.get.route("/second", "./second.html");
    http.get.route("/third", "./third.html");

Navigating to `localhost:8080/second` wlil present the user with `./second.html`. `route()` uses the parameters `route` (web application address), `page` (can be the path to an image, multimedia or text/html file) and an optional `cache time` setting (enables faster retrieval, skips reading the file off the filesystem).

_Setting a route that already has a set route and path on it will overwrite the previous path._