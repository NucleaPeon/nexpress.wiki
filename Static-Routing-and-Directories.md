# Batch Adding Routes

In the event you have many javascript or css files you want added to your web application, it doesn't make sense to add one route per file. Doing so means an ugly node.js javascript file and that's unacceptable. Instead, Nexpress allows you to add an entire directory's contents (non-recursively and omitting hidden files prefixed with `.`) in one line.

    http.staticDir("./www/js", "/js", 3600000);
    http.staticDir("./www/css", "/css", 3600000);
    http.staticDir("./www/imgs", "/imgs");

Essentially these lines add the contents from the first parameter `path` to the second parameter `route`. The format of the method differes from `http.get.route()` in its order. I feel that when a method applies to the filesystem specifically, it should specify the `path`s first. Whereas when it applies to the web application, `route`s go first.

The hidden files this method ignores are the unix style (Mac/Linux/Unix/Solaris): `.hiddenfile.txt` won't appear in your directory.