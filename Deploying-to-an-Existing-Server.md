**NOTE: This application is in early development stages. Lots of essential features work, but additional features are being added constantly, and things may change rapidly in subsequent updates. Use at your own risk!**

AzuraCast can be deployed to an existing server, but it is highly recommended that it only be installed on a "clean" installation (i.e. no other web or radio software installed previously).

As the `root` user, execute the following commands to begin installation and setup of a fresh AzuraCast server:

```bash
apt-get update && apt-get install -q -y git

mkdir -p /var/azuracast/www
cd /var/azuracast/www
git clone https://github.com/SlvrEagle23/AzuraCast.git .

chmod a+x install.sh
./install.sh
```

**Note for Ubuntu 14.04:** Ansible might fail after installing the latest version of Python. This is normal; just rerun `./install.sh` again to continue.

### Updating

AzuraCast also includes a handy updater script that pulls down the latest copy of the codebase from Git, flushes the site caches and makes any necessary database updates. This script should be run as a user with `sudo` permissions (not necessarily the root user).

```bash
cd /var/azuracast/www

chmod a+x update.sh
./update.sh
```