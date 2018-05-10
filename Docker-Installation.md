We strongly recommend installing and using AzuraCast via Docker. All of the necessary software packages are built by our automated tools, so installation is as easy as just pulling down the pre-compiled images. There's no need to worry about compatibility with your host operating system, so any host (including Windows and MacOS) will work great out of the box.

You can use the AzuraCast Docker utility script to check for (and install, if necessary) the latest version of Docker and Docker Compose, then pull the necessary files and get your instance running.

If you're on a Linux server, you will need `sudo` and `curl` installed, if they aren't already, before running the installer scripts.

```bash
curl -L https://raw.githubusercontent.com/AzuraCast/AzuraCast/master/docker.sh > docker.sh
chmod a+x docker.sh
./docker.sh install
```

## Updating

Using the Docker utility script:

```bash
./docker.sh update
```

To manually update, from inside the base directory where AzuraCast is copied, run the following commands:

```bash
docker-compose down
docker-compose pull
docker-compose run --rm cli azuracast_update
docker-compose up -d
```

## Setting up HTTPS with LetsEncrypt:

AzuraCast now supports full encryption with LetsEncrypt. LetsEncrypt offers free SSL certificates with easy validation and renewal.

First, make sure your AzuraCast instance is set up and serving from the domain you want to use. 

Using the Docker utility script, you can run:

```bash
./docker.sh letsencrypt-create
```

Otherwise, you can use the following manual commands:

```bash
docker-compose run --rm letsencrypt certonly --webroot -w /var/www/letsencrypt
docker-compose run --rm nginx letsencrypt_connect YOURDOMAIN.example.com
docker-compose kill -s SIGHUP nginx
``` 

Your LetsEncrypt certificate is valid for 3 months. To renew the certificates using the Docker utility script, run:

```bash
./docker.sh letsencrypt-renew
```

Or manually run this command:

```bash
docker-compose run --rm letsencrypt renew --webroot -w /var/www/letsencrypt
```

## Backup and Restore

Using the Docker utility script, you can backup and restore your Docker volumes to a .tar.gz file. You can also restore from an existing .tar.gz backup file:

```bash
# Back up the current volumes
./docker.sh backup /path/to/backup.tar.gz

# Restore from an existing backup
./docker.sh restore /path/to/backup.tar.gz
```

Note that the restoration process will replace any existing AzuraCast database or media that exists inside the Docker volumes.