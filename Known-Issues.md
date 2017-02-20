## Initial install fails when not running as root user

Unfortunately, due to a quirk in the way that Ubuntu 16.04 handles the MySQL root account, you must run the initial installation process as the root user, not just a sudo-enabled user.

Once the initial installation has been finished, updates can be run as any sudo-enabled user.

## Issues with localhost port 9001 (Supervisord)

Some users have reported issues with supervisord not starting properly on reboot. If your radio station isn't broadcasting after a reboot, or you encounter issues with port 9001 (the port supervisord uses), log in to your AzuraCast SSH terminal as a sudo-enabled user and execute `sudo service supervisor restart`. This should resolve the issue.