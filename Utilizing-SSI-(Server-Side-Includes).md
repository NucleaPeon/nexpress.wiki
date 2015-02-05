# Setting up SSI

Server Side Includes enable a file to be built out of other files. It's basically a templating system that reuses code throughout multiple pages.

For instance, if you are using the same html, css and images on multiple pages, they can be placed into their own file and imported into others. Variables can be set and echoed so paths are set once and used throughout.

The command to compile SSI is this:

    http.ssi("./ssi/", "./www/templates/", "*.shtml");

It takes parameters: `input` folder, `output` folder and `regex` for the files to take from `input` and compile to `output`.

In the example, all the `*.shtml` files in `./ssi/` will be read and any ssi tags (`<!--#include [command]="..." -->`) will be compiled and placed into the `output` folder with the same names.

    ./ssi/header.shtml ---> ./www/templates/header.shtml
