### Zombie LiquidSoap Processes

Sometimes, your radio will be broadcasting music, but on your station's profile page, the LiquidSoap AutoDJ service will be red and show as "Not Running". This is often caused by a so-called "zombie" process, an instance of LiquidSoap that is not being actively managed by AzuraCast itself.

Should this problem ever occur, fixing it is very simple: log in to your SSH terminal as a sudo-capable user, and run:
`sudo killall -9 liquidsoap`

Then, from your AzuraCast console, visit your station, expand the "Utilities" menu on the left, and click "Restart Broadcasting".