The following VCLs are **not supported** here. You can use it and tweak it, but you're on your own.

The default.vcl usually lives in `/etc/varnish/`

* [default.vcl](https://github.com/Ipstenu/varnish-http-purge/wiki/default.vcl)

That file calls the following from `/etc/varnish/libs/` 

* [cloudflare.vcl](https://github.com/Ipstenu/varnish-http-purge/wiki/cloudflare.vcl)
* [xforward.vcl](https://github.com/Ipstenu/varnish-http-purge/wiki/xforward.vcl)
* [purge.vcl](https://github.com/Ipstenu/varnish-http-purge/wiki/purge.vcl)
* [bigfiles_pipe.vcl](https://github.com/Ipstenu/varnish-http-purge/wiki/bigfiles_pipe.vcl)
* [static.vcl](https://github.com/Ipstenu/varnish-http-purge/wiki/static.vcl)
