While for the most part, the plugin 'just works' there are rare cases where a more complicated setup can cause issues.

## Domain Mapping

If you've mapped your domains so the backend (where you edit posts etc) uses one domain, but your visitors see another, you may need to add a filter in for the home URL:

```
function secretdomain_filter_home( $theurl ) {
    if ( 'https://secret.domain.com' === $theurl ) {
        $theurl = 'https://realdomain.com';
    }
    return $theurl;
}
add_filter( 'vhp_home_url', 'secretdomain_filter_home' );
```

