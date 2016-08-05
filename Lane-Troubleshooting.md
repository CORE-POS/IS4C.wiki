### Check the log
Problems are logged in `log/core_debug.log`. The **Debug** tab of the install/configuration page will provide information about whether the log file has appropriate permissions. If you're unsure whether logging is working, add the line `$warn = 1/0;` to the page you're viewing and then refresh the page. This should log a warning about dividing by zero.

There are currently two known, expected log messages:
* A warning that permission was denied trying to read a file from `ss-output`. This is a timing issue with PHP and the driver trying to access a given file simultaneously. The exact details probably vary by OS and filesystem but it's an issue that resolves itself in microseconds.
* A warning that `stream_socket_client` failed to connect. The lane uses this function to check whether certain non-vital network services are available. It's fine if it determine a service isn't available; PHP just happens to emit a warning in that case.

Other messages indicate an actual problem of some kind although severity can vary.

### Blank white screen
There's a fatal PHP error happening somewhere. Check the log to figure out where.

### Command does nothing
There are a couple options. In the `test` subdirectory there's an Input Parsing option to view the raw output from a given command. The two most common problems are a blank white screen (see above) or output that isn't valid JSON. [JSONLint](http://jsonlint.com/) is helpful if you're unsure what might be wrong, but often it's a pretty obvious extra echo or var_dump that doesn't belong.

Alternately, you can enable *Show AJAX errors* on the Debug tab of the install/config page. This will show information about problems directly on the POS screen when an input is entered. This is not available in versions < 2.3.

### The scanner/scale won't scan any barcodes
Enable the good read beep on your scanner, if available. This should make the scale beep twice on each scan: the scale will beep once on reading the barcode, and CORE will beep the scale again after the item has been processed. The first beep ensures the scanner is actually reading the barcode.

Try keying a barcode value into POS. If that doesn't work see *Command does nothing* above.

Type a nonsense/invalid sequence into POS. Does the scale beep three times on input unknown? If the scale does not beep verify the driver is running. Look for "pos.exe" or "mono pos.exe" in your system's list of processes. If the driver is running verify that it's configured to manage the scale (see [[New Magellan]]).

Close the browser and look in `scale-drivers/drivers/NewMagellan/ss-output`. Scan a barcode and verify a new file appears in `ss-output`. If it does, open the browser again and look for errors in the javascript console (or, on newer systems, enable *Show AJAX errors* on the Debug tab of the install/config page).

Stop or kill the current instance of the driver and run `pos.exe -v` from the terminal (probably `sudo mono pos.exe -v` on non-Windows systems). On scanning a barcode does `RECV FROM SCALE` have an entry showing your barcode - possibly with an additional prefix or suffix. If `RECV FROM SCALE` is not followed by `PASS TO POS` your scale is not sending scans in the expected format. Datalogic Magellan scales should be in single-cable RS232 mode. Resetting to factory defaults and then switching to single cable may help.

### The scanner/scale scans barcodes inconsistently
If some barcode scans appear on screen but others do not, there's most likely another browser window (or tab) somewhere that's viewing this lane. These additional windows (or tabs) must be closed.

### The scanner/scale won't weigh items
Does the scanner/scale scan barocodes? If not, see *The scanner/scale won't scan any barcodes* above first. This will verify that the hardware driver is communicating with both the scanner scale and the POS web interface.

If you have a remote display or pole display, does it show a valid weight? If not then there's a scale hardware problem and the scale needs to be re-zeroed or rebooted. On newer versions (2.2+) entering `WAKEUP2` into POS may reboot the scale; otherwise you just have to physically unplug it. It's trickier to diagnose whether the scale is actually weighing without a remote display. If POS displays `err -0` the scale probably needs to be re-zeroed or rebooted. Make sure the internals of the scale are reasonably clean and no equipment is leaning or resting on the scale.