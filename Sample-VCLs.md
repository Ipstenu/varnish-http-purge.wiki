## DreamHost VCLs

[DreamHost's Varnish VCL Collection](https://github.com/dreamhost/varnish-vcl-collection)

## Varnish 6

```
# WordPress Varnish VCL

# Marker to tell the VCL compiler that this VCL has been adapted to the new 4.0 format
vcl 4.0;

# Imports
import std;

# Default backend definition. Set this to point to your content server.
backend default {
	.host = "MACHINE.IP.ADDRESS";
	.port = "PORT";
}

acl purge {
	"localhost";
	"127.0.0.1";
	"IP OF MACHINE";
}

# We just received the request from the site visitor.
sub vcl_recv {

	# Allow purging
	if (req.method == "PURGE") {
		if (!client.ip ~ purge) { # purge is the ACL defined at the beginning
			# Not from an allowed IP? Then die with an error.
			return (synth(405, "This IP is not allowed to send PURGE requests."));
		}
		# If you got this stage (and didn't error out above), purge the cached result
		return (purge);
	}

/*
	# Blocks no user-agents
	if (req.http.user-agent ~ "^$" && req.http.referer ~ "^$") {
		return (synth(204, "No content"));
	}

	# Blocks Bots
	if (req.http.user-agent ~ "(ahrefs|bingbot|domaincrawler|dotbot|mj12bot|semrush)") {
		return (synth(204, "Bot blocked"));
	}
*/

	# We don't want to cache on stage.site
	if (
		req.http.host ~ ".stage.site"
	) {
		return (pass);
	}

	# LetsEncrypt Certbot passthrough
	if (req.url ~ "^/\.well-known/acme-challenge/") {
		return (pass);
	}

	# httproxy
	unset req.http.proxy;

	# Normalize the query arguments (but exclude for WordPress' backend)
	if (req.url !~ "wp-admin") {
		set req.url = std.querysort(req.url);
	}

	# Non-RFC2616 or CONNECT which is weird.
	if (
		req.method != "GET" &&
		req.method != "HEAD" &&
		req.method != "PUT" &&
		req.method != "POST" &&
		req.method != "TRACE" &&
		req.method != "OPTIONS" &&
		req.method != "DELETE"
	) {
		return (pipe);
	}

	# === URL manipulation ===
	# First remove the Google Analytics added parameters, useless for our backend
	if (req.url ~ "(\?|&)(utm_source|utm_medium|utm_campaign|utm_content|gclid|cx|ie|cof|siteurl)=") {
		set req.url = regsuball(req.url, "&(utm_source|utm_medium|utm_campaign|utm_content|gclid|cx|ie|cof|siteurl)=([A-z0-9_\-\.%25]+)", "");
		set req.url = regsuball(req.url, "\?(utm_source|utm_medium|utm_campaign|utm_content|gclid|cx|ie|cof|siteurl)=([A-z0-9_\-\.%25]+)", "?");
		set req.url = regsub(req.url, "\?&", "?");
		set req.url = regsub(req.url, "\?$", "");
	}

	# Strip hash, server doesn't need it.
	if (req.url ~ "\#") {
		set req.url = regsub(req.url, "\#.*$", "");
	}

	# Strip a trailing ? if it exists
	#if (req.url ~ "\?$") {
	#	set req.url = regsub(req.url, "\?$", "");
	#}

	# === Generic cookie manipulation ===
	# Remove the "has_js" cookie
	set req.http.Cookie = regsuball(req.http.Cookie, "has_js=[^;]+(; )?", "");

	# Remove any Google Analytics based cookies
	set req.http.Cookie = regsuball(req.http.Cookie, "__utm.=[^;]+(; )?", "");
	set req.http.Cookie = regsuball(req.http.Cookie, "_ga=[^;]+(; )?", "");
	set req.http.Cookie = regsuball(req.http.Cookie, "_gat=[^;]+(; )?", "");
	set req.http.Cookie = regsuball(req.http.Cookie, "utmctr=[^;]+(; )?", "");
	set req.http.Cookie = regsuball(req.http.Cookie, "utmcmd.=[^;]+(; )?", "");
	set req.http.Cookie = regsuball(req.http.Cookie, "utmccn.=[^;]+(; )?", "");

	# Remove DoubleClick offensive cookies
	set req.http.Cookie = regsuball(req.http.Cookie, "__gads=[^;]+(; )?", "");

	# Remove the Quant Capital cookies (added by some plugin, all __qca)
	set req.http.Cookie = regsuball(req.http.Cookie, "__qc.=[^;]+(; )?", "");

	# Remove the AddThis cookies
	set req.http.Cookie = regsuball(req.http.Cookie, "__atuv.=[^;]+(; )?", "");

	# Remove the wp-settings-1 cookie
	set req.http.Cookie = regsuball(req.http.Cookie, "wp-settings-1=[^;]+(; )?", "");

	# Remove the wp-settings-time-1 cookie
	set req.http.Cookie = regsuball(req.http.Cookie, "wp-settings-time-1=[^;]+(; )?", "");

	# Remove the wp test cookie
	set req.http.Cookie = regsuball(req.http.Cookie, "wordpress_test_cookie=[^;]+(; )?", "");

	# Remove a ";" prefix in the cookie if present
	set req.http.Cookie = regsuball(req.http.Cookie, "^;\s*", "");

	# Remove cookies from common plugins
	set req.http.Cookie = regsuball(req.http.Cookie, "wooTracker=[^;]+(; )?", "");
	set req.http.Cookie = regsuball(req.http.Cookie, "edd=[^;]+(; )?", "");
	set req.http.Cookie = regsuball(req.http.Cookie, "wfvt_[0-9]+=[^;]+(; )?", "");
	set req.http.Cookie = regsuball(req.http.Cookie, "wordfence_verifiedHuman=[^;]+(; )?", "");

	# Are there cookies left with only spaces or that are empty?
	if (req.http.cookie ~ "^\s*$") {
		unset req.http.cookie;
	}

	# Check for the custom "X-Logged-In" header (used by K2 and other apps) to identify
	# if the visitor is a guest, then unset any cookie (including session cookies) provided
	# it's not a POST request.
	if(req.http.X-Logged-In == "False" && req.method != "POST") {
		unset req.http.Cookie;
	}

	# === DO NOT CACHE ===

	# never cache anything except GET/HEAD
	if (req.method != "GET" && req.method != "HEAD") {
		return(pass);
	}

	# Don't cache HTTP authorization/authentication pages and pages with certain headers or cookies
	if (
		req.http.Authorization ||
		req.http.Authenticate ||
		req.http.X-Logged-In == "True" ||
		req.http.Cookie ~ "wordpress_(?!test_)[a-zA-Z0-9_]+|wp-postpass|comment_author_[a-zA-Z0-9_]+|woocommerce_cart_hash|woocommerce_items_in_cart|wp_woocommerce_session_[a-zA-Z0-9]+|wordpress_logged_in_|comment_author|PHPSESSID"
	) {
		return(pass);
	}

	# Exclude the following paths (e.g. backend admins, user pages or ad URLs that require tracking)
	if (
		req.url ~ "add_to_cart" ||
		req.url ~ "edd_action" ||
		req.url ~ "nocache" ||
		req.url ~ "^/addons" ||
		req.url ~ "^/bb-admin" ||
		req.url ~ "^/bb-login.php" ||
		req.url ~ "^/bb-reset-password.php" ||
		req.url ~ "^/cart" ||
		req.url ~ "^/checkout" ||
		req.url ~ "^/control.php" ||
		req.url ~ "^/login" ||
		req.url ~ "^/logout" ||
		req.url ~ "^/lost-password" ||
		req.url ~ "^/my-account" ||
		req.url ~ "^/product" ||
		req.url ~ "^/register" ||
		req.url ~ "^/register.php" ||
		req.url ~ "^/server-status" ||
		req.url ~ "^/signin" ||
		req.url ~ "^/signup" ||
		req.url ~ "^/stats" ||
		req.url ~ "^/wc-api" ||
		req.url ~ "^/wp-admin" ||
		req.url ~ "^/wp-comments-post.php" ||
		req.url ~ "^/wp-cron.php" ||
		req.url ~ "^/wp-login.php" ||
		req.url ~ "^/wp-activate.php" ||
		req.url ~ "^/wp-mail.php" ||
		req.url ~ "^/wp-login.php" ||
		req.url ~ "^\?add-to-cart=" ||
		req.url ~ "^\?wc-api="
	) {
		return(pass);
	}

	# never cache ajax requests
	if (req.http.X-Requested-With == "XMLHttpRequest") {
		return(pass);
	}


	# === STATIC FILES ===
	# Properly handle different encoding types
	if (req.http.Accept-Encoding) {
		if (req.url ~ "\.(jpg|jpeg|png|gif|gz|tgz|bz2|tbz|mp3|ogg|swf)$") {
			# No point in compressing these
			unset req.http.Accept-Encoding;
		} elseif (req.http.Accept-Encoding ~ "gzip") {
			set req.http.Accept-Encoding = "gzip";
		} elseif (req.http.Accept-Encoding ~ "deflate") {
			set req.http.Accept-Encoding = "deflate";
		} else {
			# unknown algorithm (aka crappy browser)
			unset req.http.Accept-Encoding;
		}
	}

	# Remove all cookies for static files & deliver directly
	if (req.url ~ "^[^?]*\.(7z|avi|bmp|bz2|css|csv|doc|docx|eot|flac|flv|gif|gz|ico|jpeg|jpg|js|less|mka|mkv|mov|mp3|mp4|mpeg|mpg|odt|ogg|ogm|opus|otf|pdf|png|ppt|pptx|rar|rtf|svg|svgz|swf|tar|tbz|tgz|ttf|txt|txz|wav|webm|webp|woff|woff2|xls|xlsx|xml|xz|zip)(\?.*)?$") {
		unset req.http.Cookie;
		return (hash);
	}

	### looks like we might actually cache it!
	# fix up the request
	set req.grace = 2m;

	return(hash);
}

sub vcl_backend_response {

	# We don't catch staging sites
	# The first check matches both naked & "www" subdomains. Use the second for non generic subdomains.
	if (
		bereq.http.host ~ ".stage.site"
	) {
		set beresp.uncacheable = true;
		return (deliver);
	}

	# Don't cache 50x responses
	if (
		beresp.status == 500 ||
		beresp.status == 502 ||
		beresp.status == 503 ||
		beresp.status == 504
	) {
		return (abandon);
	}

	# === DO NOT CACHE ===
	# Exclude the following paths (e.g. backend admins, user pages or ad URLs that require tracking)
	if(
		bereq.url ~ "add_to_cart" ||
		bereq.url ~ "edd_action" ||
		bereq.url ~ "nocache" ||
		bereq.url ~ "^/addons" ||
		bereq.url ~ "^/bb-admin" ||
		bereq.url ~ "^/bb-login.php" ||
		bereq.url ~ "^/bb-reset-password.php" ||
		bereq.url ~ "^/cart" ||
		bereq.url ~ "^/checkout" ||
		bereq.url ~ "^/control.php" ||
		bereq.url ~ "^/login" ||
		bereq.url ~ "^/logout" ||
		bereq.url ~ "^/lost-password" ||
		bereq.url ~ "^/my-account" ||
		bereq.url ~ "^/product" ||
		bereq.url ~ "^/register" ||
		bereq.url ~ "^/register.php" ||
		bereq.url ~ "^/server-status" ||
		bereq.url ~ "^/signin" ||
		bereq.url ~ "^/signup" ||
		bereq.url ~ "^/stats" ||
		bereq.url ~ "^/wc-api" ||
		bereq.url ~ "^/wp-admin" ||
		bereq.url ~ "^/wp-comments-post.php" ||
		bereq.url ~ "^/wp-cron.php" ||
		bereq.url ~ "^/wp-login.php" ||
		bereq.url ~ "^/wp-activate.php" ||
		bereq.url ~ "^/wp-mail.php" ||
		bereq.url ~ "^/wp-login.php" ||
		bereq.url ~ "^\?add-to-cart=" ||
		bereq.url ~ "^\?wc-api="
	) {
		set beresp.uncacheable = true;
		return (deliver);
	}

	# Don't cache HTTP authorization/authentication pages and pages with certain headers or cookies
	if (
		bereq.http.Authorization ||
		bereq.http.Authenticate ||
		bereq.http.X-Logged-In == "True" ||
		bereq.http.Cookie ~ "userID" ||
		bereq.http.Cookie ~ "wordpress_(?!test_)[a-zA-Z0-9_]+|wp-postpass|comment_author_[a-zA-Z0-9_]+|woocommerce_cart_hash|woocommerce_items_in_cart|wp_woocommerce_session_[a-zA-Z0-9]+|wordpress_logged_in_|comment_author|PHPSESSID"
	) {
		set beresp.uncacheable = true;
		return (deliver);
	}

	# Don't cache ajax requests
	if(beresp.http.X-Requested-With == "XMLHttpRequest" || bereq.url ~ "nocache") {
		set beresp.uncacheable = true;
		return (deliver);
	}

	# Don't cache backend response to posted requests
	if (bereq.method == "POST") {
		set beresp.uncacheable = true;
		return (deliver);
	}

	# Ok, we're cool & ready to cache things
	# so let's clean up some headers and cookies
	# to maximize caching.

	# Check for the custom "X-Logged-In" header to identify if the visitor is a guest,
	# then unset any cookie (including session cookies) provided it's not a POST request.
	if(beresp.http.X-Logged-In == "False" && bereq.method != "POST") {
		unset beresp.http.Set-Cookie;
	}

	# Unset the "pragma" header (suggested)
	unset beresp.http.Pragma;

	# Unset the "vary" header (suggested)
	unset beresp.http.Vary;

	# Unset the "etag" header (optional)
	#unset beresp.http.etag;

	# Allow stale content, in case the backend goes down
	set beresp.grace = 24h;

	# Enforce your own cache TTL (optional)
	#set beresp.ttl = 180s;

	# Modify "expires" header - https://www.varnish-cache.org/trac/wiki/VCLExampleSetExpires (optional)
	#set beresp.http.Expires = "" + (now + beresp.ttl);

	# If your backend server does not set the right caching headers for static assets,
	# you can set them below (uncomment first and change 604800 - which 1 week - to whatever you
	# want (in seconds)
	#if (bereq.url ~ "\.(ico|jpg|jpeg|gif|png|bmp|webp|tiff|svg|svgz|pdf|mp3|flac|ogg|mid|midi|wav|mp4|webm|mkv|ogv|wmv|eot|otf|woff|ttf|rss|atom|zip|7z|tgz|gz|rar|bz2|tar|exe|doc|docx|xls|xlsx|ppt|pptx|rtf|odt|ods|odp)(\?[a-zA-Z0-9=]+)$") {
	#	set beresp.http.Cache-Control = "public, max-age=604800";
	#}

	if (bereq.url ~ "^[^?]*\.(7z|avi|bmp|bz2|css|csv|doc|docx|eot|flac|flv|gif|gz|ico|jpeg|jpg|js|less|mka|mkv|mov|mp3|mp4|mpeg|mpg|odt|ogg|ogm|opus|otf|pdf|png|ppt|pptx|rar|rtf|svg|svgz|swf|tar|tbz|tgz|ttf|txt|txz|wav|webm|webp|woff|woff2|xls|xlsx|xml|xz|zip)(\?.*)?$") {
		unset beresp.http.set-cookie;
		set beresp.do_stream = true;
	}

	# We have content to cache, but it's got no-cache or other Cache-Control values sent
	# So let's reset it to our main caching time (180s as used in this example configuration)
	# The additional parameters specified (stale-while-revalidate & stale-if-error) are used
	# by modern browsers to better control caching. Set these to twice & four times your main
	# cache time respectively.
	# This final setting will normalize cache-control headers for CMSs like Joomla
	# which set max-age=0 even when the CMS' cache is enabled.
	if (beresp.http.Cache-Control !~ "max-age" || beresp.http.Cache-Control ~ "max-age=0") {
		set beresp.http.Cache-Control = "public, max-age=180, stale-while-revalidate=360, stale-if-error=43200";
	}

	# Optionally set a larger TTL for pages with less than 180s of cache TTL
	#if (beresp.ttl < 180s) {
	#	set beresp.http.Cache-Control = "public, max-age=180, stale-while-revalidate=360, stale-if-error=43200";
	#}

	return (deliver);

}

sub vcl_deliver {

	# Send a special header for excluded domains only
	if (
		req.http.host ~ ".stage.site"
	) {
		set resp.http.X-Domain-Status = "EXCLUDED";
	}

/*
	# Enforce redirect to HTTPS for specified domains only
	# We would need to pass all the domains to this.
	if (
		req.http.host ~ "(subdomain.domain4.tld|othersubdomain.domain5.tld)" &&
		req.http.X-Forwarded-Proto !~ "(?i)https"
	) {
		set resp.http.Location = "https://" + req.http.host + req.url;
		set resp.status = 302;
	}
*/

	# Send special headers that indicate the cache status of each web page
	if (obj.hits > 0) {
		set resp.http.X-Cache = "HIT";
		set resp.http.X-Cache-Hits = obj.hits;
	} else {
		set resp.http.X-Cache = "MISS";
	}

	return (deliver);

}
```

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