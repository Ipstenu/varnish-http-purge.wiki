```
# bigfiles_pipe.vcl -- Pipe for Large Files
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
#
# https://github.com/varnishcache/varnish-cache/issues/2964#issuecomment-612172374

sub vcl_backend_response {
	# Check for 10 megs.
	if (std.integer(beresp.http.content-length, 0) > 10485760) {
		std.log("DEBUG: Fail this error request, as Transient storage might be insufficient.");
		set bereq.http.x-error-reason = "oversize";
		return (error);
	}
}

sub vcl_backend_error {
	if (bereq.http.x-error-reason == "oversize") {
		set beresp.status = 599;
		return (deliver);
	}
}

sub vcl_deliver {
	if (resp.status == 599) {
		std.log("DEBUG: restarting, backend fetch failed due to oversize");
		set req.http.x-pipe-request = "1";
		return (restart);
	}
}

sub vcl_recv {
	# If we have a restart from vcl_deliver, then we immediately go into pipe
	if (req.http.x-pipe-request && req.restarts > 0) {
		return(pipe);
	}
}
```