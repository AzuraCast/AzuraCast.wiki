### install.sh Fails on First Run on Ubuntu 14.04

Because Ubuntu 14.04 ships with a version of Python that is too old to use some HTTPS URLs, one of the first tasks AzuraCast does when installing on 14.04 is to update Python. Unfortunately, because Ansible itself (the deployment tool) is built in Python, this causes it to break immediately after the install completes.

We are looking into a more elegant way of resolving this problem, but for now, simply re-running `./install.sh` after the failure will allow it to continue as normal with the newly updated version of Python.

### Zombie LiquidSoap Processes

Sometimes, your radio will be broadcasting music, but on your station's profile page, the LiquidSoap AutoDJ service will be red and show as "Not Running". This is often caused by a so-called "zombie" process, an instance of LiquidSoap that is not being actively managed by AzuraCast itself.

Should this problem ever occur, fixing it is very simple: log in to your SSH terminal as a sudo-capable user, and run:
`sudo killall -9 liquidsoap`

Then, from your AzuraCast console, visit your station, expand the "Utilities" menu on the left, and click "Restart Broadcasting".