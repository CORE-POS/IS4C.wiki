### Check the log
Problems are logging in `log/core_debug.log`. The **Debug** tab of the install/configuration page will provide information about whether the log file has appropriate permissions. If you're unsure whether logging is working, add the line `$warn = 1/0;` to the page you're viewing and then refresh the page. This should log a warning about dividing by zero.

There are currently two known, expected log messages:
* A warning that permission was denied trying to read a file from `ss-output`. This is a timing issue with PHP and the driver trying to access a given file simultaneously. The exact details probably vary by OS and filesystem but it's an issue that resolves itself in microseconds.
* A warning that `stream_socket_client` failed to connect. The lane uses this function to check whether certain non-vital network services are available. It's fine if it determine a service isn't available; PHP just happens to emit a warning in that case.

Other messages indicate an actual problem of some kind although severity can vary.

### Blank white screen
There's a fatal PHP error happening somewhere. Check the log to figure out where.

### Command does nothing
There are a couple options. In the `test` subdirectory there's an Input Parsing option to view the raw output from a given command. The two most common problems are a blank white screen (see above) or output that isn't valid JSON. [JSONLint](http://jsonlint.com/) is helpful if you're unsure what might be wrong, but often it's a pretty obvious extra echo or var_dump that doesn't belong.

Alternately, you can enable *Show AJAX errors* on the Debug tab of the install/config page. This will show information about problems directly on the POS screen when an input is entered. This is not available in versions < 2.3.