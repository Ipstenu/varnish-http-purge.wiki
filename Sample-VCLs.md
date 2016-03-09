## DreamHost VCLs

[DreamHost's Varnish VCL Collection](https://github.com/dreamhost/varnish-vcl-collection)

## Varnish 4

This VCL is untested.

```
acl invalidators {
        "127.0.0.1"
        "localhost";
        "<servers_hostname>";
        "<servers_ip>";
}
sub vcl_recv {
        if (req.method == "PURGE") {
               if (!client.ip ~ invalidators) {
                        return (synth(405, "Not allowed"));
               }
        return (purge);
        }
}
```

You will also need to add your servers public IP in the authorized client list. 