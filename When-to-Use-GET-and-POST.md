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


# POST

`POST`s are ways to request information from the server and then hand it off to another process. This can be used in tandem to display dynamic webpages or serve data in various formats based on file mimetype.

It's dynamic strength comes from associating a route with a function which in turn returns a Function reference object with the proper parameters enabling Nexpress to handle it with requests.

Let's say you want to create a web route that upon a `POST` request takes the data you submit with the request and return it in an `application/json` mimetype. Nexpress's `POST` module includes a few methods by default to work with.

    http.post.route("/show_me_the_data", http.post.respond.displayJSON);

`http.post.displayJSON` is a Function reference. It is called when the route is invoked with the `req` request object, the `res` response object, and `data` JSON parameters submitted with the request. (default is `{}`).

`displayJSON` in the Nexpress `POST` module is as follows in the code:

    displayJSON: function(req, res, responsedata) {
        res.writeHead(200, {"Content-Type": "application/json"});
        res.end(JSON.stringify(responsedata));
    }

It uses the required 3 parameters (`responsedata` == `data`) and just writes out when you sent.

The `http.post.respond` portion of the method call is the path to a JSON object with `{name: method}` attributes. The methods as of `0.0.11` are as follows:

* `displayJSON`: Return data sent to the request as JSON
* `page`: Assumes your data has a `{page: "./path/to/page.html"}` key and value from which it can present a webpage to the user. If you don't have data with a `page` attribute, use `http.post.page("path.html");`.
* `error`: This method has a 4th parameter, `e`, which it can output if an error occurs. If no error is submitted to the method, it is undefined. Otherwise, it just outputs some html with the header code 404. This will be expanded later.
* `ping`: Returns the Date in the same format as displayJSON, but just with the `{date: Date() object}` data.

The best part about `POST` method parameters is that it is expandable to do almost anything.

Currently, `nexpress-auth` is an authentication module also in my Github account that manages authorization for such things as logging onto a web page. This is done via POST.

For example:

    http.post.route("/login", auth.formAuth(session,
            {Username: "testuser", Password: "password"},
        http.post.page("./auth/dashboard.html"),
        http.post.respond.error));

It uses `auth.formAuth` as the post method, which contains further Function references. Only a `POST` request with `{Username: "testuser", Password: "password"}` as its data can proceed to the `success()` callback.

More on that later.


The following are `POST` methods in Nexpress:

* `page`: Read and return a filesystem file. It can be an image, html page, or anything.

    `http.post.route("/", http.post.page("./index.html"));`
    Does the same thing as `GET` does by default but with `POST`. 

* `respond`: Default functionality methods are contained here for when `POST` routes are invoked. See above for examples.

* `route`: Sets up the Function call at the alias point.

    `http.post.route("/today", http.post.respond.ping);`

* `create`: Creates a POST signal from Nexpress, pointed at another `host`, `port`, `route` and optionally a `method` for such things as `asmx` services.


# POST Method Design

**It is important to note that in order to set up a success/failure callback, the POST function you add to the route must be able to support it.**

Quite simply, a `POST` route is `route(alias, method);`. Here's where things get tricky. The default `http.post.respond` methods have no parameters. They do one thing without being configured. But what if the page you specify `POST` to read is missing? Let's explore this.

To read a file and give it to the user, this is done:

    http.post.route("/read", http.post.page("./www/mypage.html"));

It assumes `mypage.html` exists and can be read. If `mypage.html` is missing, let's display a message to the user.

    http.post.route("/read", my.own.method(page, or_text));

This is the format we could use. In both cases, `http.post.page` and `my.own.method`, all we are doing is retrieving a Function reference object. However, in order for `my.own.method` to work, it needs parameters it can use. We create a method that allows parameters and stores them in its method. Then when the method is called, it can rely on those parameters to work. The `http.post.page` method is a perfect example of using parameters in your `POST` method:


    this.page = function(page) {
            return Function.create(null, function(req, res) {
                res.writeHead(200, {"Content-Type": "text/html"});
                fs.readFile(page, function(err, data) {
                    if (err) throw err;

                    res.write(data);
                    res.end();
                });
            });
        }

It returns an anonymous function using the npm-based `function.create` module which ignores the `data` portion entirely and takes the `function(page)` `page` attribute as the file to read.

Let's expand that existing function to create our own method for post.

    // Assume that this == my.own module
    this.method = function(page, or_text) {
        return Function.create(null, function(req, res) {
            res.writeHead(200, {"Content-Type": "text/html"});
            fs.readFile(page, function(err, data) {
                if (err) {
                    res.end(or_text);
                }
                else {
                    res.end(data);
                }
            });
        });
    }

Now we can suppliment the `route` with `my.own.method("./my/page.html", "Can't find my page.html")` and it will perform as expected.
