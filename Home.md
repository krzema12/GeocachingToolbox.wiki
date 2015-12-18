If you want to start contributing to the project, it's a good place to start.

## What it's all about
Very briefly: we want to create a powerful .NET library for easy interfacing various geocaching services.

## OK, give me a short example

Here you go:

    Client client = new GCClient();
    client.Login("Peter", "PA55w0rd");
    Console.WriteLine("Hello {0}! So far you've found {1} geocaches.", client.User.Name, client.User.FoundGeocachesCount);

    Console.WriteLine("Here are some geocaches you've recently found:");
    var foundLogsNewestTen = client.GetFoundGeocaches<GCLog>().Take(10);
    foreach (var log in foundLogsNewestTen)
    {
        var cache = log.Thing as GCGeocache;
        Console.WriteLine("({0}) {1}", cache.Status, cache.Name);
    }

## History
Let me tell you a bit about the origin of this project. I created it as the core part of my master thesis (subject: _"Integration of communities concentrated around geocaching and automation of chosen
aspects of this form of social games"_). Along with [GTGUI project](https://github.com/krzema12/GTGUI), it was meant to be a proof of concept of some ideas that were living in my head. After finishing the thesis, I figured that the projects have some potential for further development, so I decided to give it a try and publish it. That's it. And here we are, working on the project on Github :)

## Basic tenets
* **Portability** in terms of working on multiple platforms. Also development should be possible on various platforms.
* **Unified interface** for various geocaching services and ease of adding support for new services.
* **A complete, stand-alone library**, not coupled with any GUI. Please note that [GTGUI](https://github.com/krzema12/GTGUI) just uses Geocaching Toolbox (is a client of GT) - they're not tightly connected with each other.