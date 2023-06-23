<h3 align="center">A quick and easy way to join servers or launch specific branches</h3>

<p align="center">
    <img src="https://user-images.githubusercontent.com/13995143/131248369-de520468-a89a-4b95-b698-ffcd7e8e777e.png">
</p>

Using the `Connect with CheatBreaker` feature allows players to connect to servers or specific branches in a faster & easier way


<h2 align="center">Overview</h2>

`Connect with CheatBreaker` consists of a button that links to our launcher's URI: `cheatbreaker://`

And a second button to download CheatBreaker in case the user doesn't have it installed

The URI can take both a server IP and a version (for example: `cheatbreaker://connect/server.ip/1.7`)

If you don't specify a version, the launcher will use the version currently selected in the launch button

<u>As a side note</u>, we're also providing a redirect on our website that can be useful if you want to embed the `Connect with CheatBreaker` button on your Discord server (for example: `https://cheatbreaker.net/connect?ip=server.ip` or `https://cheatbreaker.net/connect?ip=server.ip&ver=1.7`)

`Connect with CheatBreaker` also supports launching a specific branch (for example: `cheatbreaker://launch/<branch name / automatic>/<version> (optional)`, e.g: `cheatbreaker://launch/master/1.7`)

<h2 align="center">Setup - Premade</h2>

- Copy paste the [example below](https://github.com/CheatBreakerNet/Launcher/wiki/Connect-with-CheatBreaker#example) into your website's home page
- Replace the end of the URI (`server.ip`) with your server's IP/domain
- Modify the CSS to place it in the exact spot you want

<h2 align="center">Setup - Custom</h2>

- Place a button/text element on your website
- Add `href="cheatbreaker://connect/server.ip"` to it
- Replace the end of the URI (`server.ip`) with your server's IP/domain
- You may also add a second button/text element below the connect one and link it to our website (just in case the user doesn't have CheatBreaker)

<h2 align="center">Example</h2>

```html
<html>

<head>
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css">
</head>

<style>
    .cheatbreaker {
        display: inline-block;
        font-family: 'Roboto', sans-serif;
        font-weight: 400;
        text-align: center;
        white-space: nowrap;
        vertical-align: middle;
        user-select: none;
        border: 1px solid transparent;
        padding: .375rem .75rem;
        font-size: .875rem;
        line-height: 1.5;
        border-radius: 0;
        transition: color .15s ease-in-out, background-color .15s ease-in-out, border-color .15s ease-in-out, box-shadow .15s ease-in-out;
        border-radius: 6px;
        font-weight: 700;
        font-size: 11px;
        line-height: 15px;
        text-transform: uppercase;
        text-shadow: 0 1px 1px rgba(0, 0, 0, .17);
        box-shadow: 0 0 1px 1px rgba(255, 255, 255, .32) inset;
        border: 1px solid rgba(0, 0, 0, .32);
        padding: 5px 7px;
        color: #fff;
        letter-spacing: 1px;
        text-decoration: none;
        cursor: default
    }
    
    .cheatbreaker-connect {
        background-color: #db4040;
        border-color: #db4040;
        position: absolute;
    }

    .cheatbreaker-connect:hover {
        background-color: #ce2727;
        border-color: #c32525;
        color: #fff
    }

    .cheatbreaker-download {
        font-size: 9px;
        line-height: 1;
        background-color: #25cf4a;
        border-color: #25cf4a;
        position: relative;
        top: 30px;
        margin-left: 22.5px
    }

    .cheatbreaker-download:hover {
        background-color: #38a850;
        border-color: #339949;
        color: #fff
    }

    .fa-globe:before {
        content: "\f0ac"
    }

    .fa-download:before {
        content: "\f019"
    }
</style>

<body>
    <a href="cheatbreaker://connect/server.ip" class="cheatbreaker cheatbreaker-connect"><i class="fa fa-globe"></i><span> Connect with CheatBreaker</span></a>
    <a href="https://cheatbreaker.net" target="_blank"class="cheatbreaker cheatbreaker-download"><i class="fa fa-download"></i><span> Don't have CheatBreaker?</span></a>
</body>

</html>
```

<h2 align="center">Siri Shortcuts</h2>

If you're using macOS Monterey (or newer), you can create custom Siri Shortcuts and pin them to your menu bar or a keyboard shortcut to connect to your favorite servers quickly

- Open the `Shortcuts` app
- Create a new shortcut
- Add a `URL` action and paste `cheatbreaker://connect/server.ip` into it
- Replace the end of the URI (`server.ip`) with your server's IP/domain
- Add an `Open URL` action and make sure that its linked to the `URL` action

Note: The first time you run the shortcut, you'll be asked to allow it to open the CheatBreaker launcher.

<h2 align="center">Advanced usage</h2>

The `Connect with CheatBreaker` feature can also be used from `Terminal`/`CMD` which allows creating quick server connect shortcuts using scripts

- Open `Terminal`/`CMD`
- Type `open "cheatbreaker://connect/server.ip"` (macOS) / `start cheatbreaker://connect/server.ip` (Windows) / `xdg-open "cheatbreaker://connect/server.ip"` (Linux)
- Replace the end of the URI (`server.ip`) with your server's IP/domain
- Hit `Return`/`Enter`