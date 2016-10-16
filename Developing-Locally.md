Whether you're running Windows, MacOS or Linux on your local computer, you can set up a virtual machine running a full installation of AzuraCast on your computer. Using two tools (Vagrant and VirtualBox), AzuraCast will set up a local instance of Ubuntu 16.04 with all radio software and the web panel preinstalled and ready to go.

To set up AzuraCast for local development, follow these instructions:

1. Clone this repository to your hard drive. You can use your favorite Git client, including [GitHub Desktop](https://desktop.github.com/) or [SourceTree](https://www.sourcetreeapp.com/). To see the URL to clone, visit the AzuraCast project homepage and click "Clone or Download". For most people, HTTPS is recommended as the cloning method.
2. Install [Vagrant](https://www.vagrantup.com/downloads.html) for your operating system. We also recommend downloading the [Vagrant Manager](http://vagrantmanager.com/) to more easily manage Vagrant boxes on Windows or MacOS.
3. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) for your computer's operating system.
4. Open a command line prompt at the base folder of your newly cloned repository.
5. Type `vagrant up` in the command line.

Vagrant will automatically download a lightweight copy of Ubuntu 16.04 and begin the installation process. The first time you do this, it may take several minutes to download, depending on your bandwidth, but future installations will be faster.

If your installation process fails for any reason, please create an issue in this repository's "Issues" section and our team will look at it as soon as possible. In the meantime, you should retry installation by running `vagrant destroy` and then `vagrant up` again in the AzuraCast directory.

## Accessing the AzuraCast Web Panel

By default, you can access your virtual machine's copy of AzuraCast by visiting [http://localhost:8080](http://localhost:8080). You will initially be asked to complete the basic setup and configure your station.

## Developer Access

### SSH

Connect to your vagrant VM by using the following credentials in a local terminal:

* Host: `localhost`
* Port: `2222`
* Username: `azuracast`
* Password: `azuracast`

You can also use this same information to connect via SFTP (FileZilla, etc) to perform file management on the server if needed.

### File Structure

By default, AzuraCast creates the following directory structure on the virtual server:

```
/var/azuracast...
 |- /build                   # CSS and JS preprocessing tools
 |- /stations                # Radio station media, playlists and configuration
 |  |- /station_name         # The programmatic name of the station
 |  |  |- /config            # IceCast/LiquidSoap/etc configuration
 |  |  |- /media             # AutoDJ Songs
 |  |  |- /playlists         # AutoDJ Playlists (PLS)
 |- /www                     # The AzuraCast web application root
 |- /wwW_tmp                 # Temporary/cache files
```

### Database

AzuraCast runs MariaDB, a modern fork of the MySQL database. You can log in to MariaDB either directly through SSH on the virtual machine, or via an SSH tunnel if your MySQL client supports it.

The default MySQL `root` password is `password`.

### CSS/JS Preprocessing

The Vagrant virtual machine is automatically configured with Composer (PHP dependencies), NPM (Grunt and Bower) and other important tools pre-installed.

Stylesheets are managed by Grunt, which is installed on the Vagrant VM by default. To make changes to stylesheets:

* Connect to the server via SSH.
* `cd /var/azuracast/build`
* To combine and minify JavaScript, type `grunt js`.
* To compile LESS files into CSS, type `grunt less`.

Do not directly make changes to the compiled CSS or JS files, as they will automatically be overwritten by this automated system.