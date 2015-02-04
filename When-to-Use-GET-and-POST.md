# GET

`GET`s are simple data-retriving requests from a server. Most webpages will have static content accessible through `GET`s. It is possible to add parameters to a `GET` request by adding to the address bar. Nexpress doesn't interact with the parameters so it ignores them when retrieving your files.

The following Nexpress methods are `GET`-based:

* `staticDir`: host a directory of files at an aliased position on your web app:

    `http.staticDir("./www/css", "/css", 360000);`

* `route`: Set a web app alias to a webpage based on a string relative or absolute path.

    `http.get.route("/", "./www/public/login.html", 360000);`

    _While `route` is common between `GET` and `POST`, its function in both is different._

* `favicon`: Set a route quickly to point to your web app's favicon

    `http.favicon("./www/imgs/favicon.ico", 360000);`

* `redirect`: Navigate the user from the alias site to another webpage, external or internal.

    `http.get.redirect('/', 'http://www.google.com');`

    _This will cause the back button, when clicked once, to be redirected back to the target url page._


