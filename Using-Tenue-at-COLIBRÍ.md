1. You need access to the COLIBRÍ VPN, access to the data.colibri-obs.org server, and a login account on this server. To verify access, try:

        ping data.colibri-obs.org

2. Open [`http://data.colibri-obs.org:8000/`](http://data.colibri-obs.org:8000/) in a browser. Sign in with your login username and password. This will connect you to the Jupyter Hub server, in which you can use file browsers and Jupyter notebooks. (Terminals are also offered, but they don't seem to work.)

3. Use the file browser to navigate to a subdirectory. Create a subdirectory if necessary.

4. Open an a notebook. Create a new notebook if appropriate.

5. A stable version of Tenue is installed in `/usr/local/lib/tenue`. To import it, use:

        import sys
        sys.path.append("/usr/local/lib/tenue")
        import tenue
