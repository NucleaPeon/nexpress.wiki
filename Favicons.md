# Adding a Favicon to Your Site

In all honesty, `http.favicon()` is just a convenience method for a GET `route()` call to `/favicon.ico`.
Set like so:

    http.favicon("./imgs/favicon.ico", 3600000);

Caching time can obviously be omitted.