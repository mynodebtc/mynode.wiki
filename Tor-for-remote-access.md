## MacOS

1. Download and install Tor browser from https://www.torproject.org/download/
2. Get the onion URL and tor-password from the [myNode Tor page](http://mynode.local/tor)
3. Edit the torrc file at `~/Library/Application Support/TorBrowser-Data/Tor` and add a line at the end in the format: HidServAuth <onion URL> <tor password>
4. Launch the Tor browser and enter the onion URL to reach the myNode web dashboard