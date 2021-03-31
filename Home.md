Proxy Cache Purge sends a PURGE request to the URL of a page or post every time it it modified. This occurs when editing, publishing, commenting or deleting an item, and when changing themes.

The plugin is, _intentionally_, simple. It simply runs.

## Varnish

To manually purge a page: `curl -X PURGE https://example.com`

To purge wildcard: `curl -X PURGE https://example.com/.*`

If you're using a proxy (like Cloudflare or Sucuri), you'll need some variant of this: `curl -X PURGE "https://123.45.67.89/" -H "host:www.example.com"`

### Debuggging 

If you want to test if Varnish is working, go to Tools -> Varnish Status for a very simple test.

If you're command line savvy, you can monitor the interactions between the plugin and Varnish. This can help you understand what's not working quite right, but it can very confusing.

First find the relevant log entries in varnishlog. That will probably give you a clue. Since varnishlog logs a lot of data it might be hard to track the entries down. You can set varnishlog to log all your 503 errors by issuing the following command:

`$ varnishlog -q 'RespStatus == 503' -g request`

If the error happened just a short time ago the transaction might still be in the shared memory log segment. To get varnishlog to process the whole shared memory log just add the ‘-d’ parameter:

`$ varnishlog -d -q 'RespStatus == 503' -g request`

Please see the vsl-query and varnishlog man pages for elaborations on further filtering capabilities and explanation of the various options.

To see every request made to varnish, use this:
`varnishncsa -F "%m %U"`

A full Varnish flush looks like this:
`PURGE /.*`

It's just a matter of poking at things from then on.