```
# purge.vcl -- Cache Purge Library for Varnish
#
# Copyright (C) 2013-2020 DreamHost (New Dream Network, LLC)
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 2 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <http://www.gnu.org/licenses/>.

sub vcl_recv {
	if (req.method == "PURGE" || req.method == "BAN") {

		# If the IP isn't a match, we can't flush cache.
		if (!client.ip ~ purge) {
			return (synth(405, "This IP is not allowed to send PURGE requests."));
		}

		# If we're trying to regex, then we need to use the ban calls:
		if (req.http.X-Purge-Method == "regex") {
			ban("obj.http.x-url ~ " + req.url + " && obj.http.x-host ~ " + req.http.host);
			return (synth(200, "Purged"));
		}

		# Backported catch for exact cache flush calls:
		if (req.http.X-Purge-Method == "exact") {
			ban("obj.http.x-url == " + req.url + " && obj.http.X-Req-Host == " + req.http.host);
			return (synth(200, "Purged"));
		}

		# Otherwise, we strip the query params and flush as is:
		set req.url = regsub(req.url, "\?.*$", "");
		return (purge);
	}
}

sub vcl_purge {
	set req.method = "GET";
	set req.http.X-Purger = "Purged";
	set req.http.X-Purge = "Yes";
	return (restart);
}

sub vcl_backend_response {
	set beresp.http.x-url = bereq.url;
	set beresp.http.x-host = bereq.http.host;
}

sub vcl_deliver {
	unset resp.http.x-url;
	unset resp.http.x-host;
}
```