Proxy Cache Purge sends a PURGE request to the URL of a page or post every time it it modified. This occurs when editing, publishing, commenting or deleting an item, and when changing themes.

The plugin is, _intentionally_, simple. It simply runs.

Currently this plugin has been tested on:

* nginx cache
* Varnish 3.x and 6.5
* Varnish with nginx as an ssl terminator
* Varnish with hitch as an sll terminator
* All of the above with CloudFlare

