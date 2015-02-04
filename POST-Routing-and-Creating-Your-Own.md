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
