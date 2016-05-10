Include the [latest release of jQuery][jquery] before your NOTY files. The Google AJAX Libraries API can be used for this, but you could also host the library yourself.

Download NOTY from GitHub and upload the files to your server.

Include noty/packaged/jquery.noty.packaged.min.js and its dependancies below jQuery.

NOTY is currently compatible with jQuery 1.6+. If you are using an older version, you can add promise.js to your header (thanks to [Maksim Pecherskiy][user-MrMaksimize]).

Your code should then be similar to this:

    <script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.7/jquery.min.js"></script>
    <script type="text/javascript" src="js/noty/packaged/jquery.noty.packaged.min.js"></script>

### Install via Bower

    bower install noty

### Install via NPM

    npm install noty

[jquery]: http://jquery.com/download/#Current_Release
[user-MrMaksimize]: https://github.com/MrMaksimize