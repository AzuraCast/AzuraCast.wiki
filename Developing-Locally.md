This application supports **Vagrant** for local development and testing before launching a production station.

* Clone this repository to your hard drive.
* Install [Vagrant](http://www.vagrantup.com/) for your OS.
* Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) for your OS.
* Open a command line prompt at the root of this repo.
* Type `vagrant up` in the command line.

If you don't already have the Vagrant box downloaded, this process may take several minutes (or even hours, depending on your bandwidth). The box image is cached locally, though, making future vagrant runs easy.

### SSH

You can connect to the Vagrant VM by typing `vagrant ssh` into the command line of the host computer. By default, the server is also available at `localhost:2222`.

### Web Server

The web server is configured by default to respond to `http://localhost:8080`.

The web application resides by default in the `/var/azuracast/www` directory inside the Vagrant virtual machine.

### Database

MySQL can be accessed directly by connecting to the VirtualBox instance via SSH tunnel, using the SSH username `vagrant` and password `vagrant`.

The default MySQL `root` password is `password`.

### Common Tasks

The Vagrant virtual machine is automatically configured with Composer (PHP dependencies), NPM (Grunt and Bower) and other important tools pre-installed.

Stylesheets are managed by Grunt, which is installed on the Vagrant VM by default. To make changes to stylesheets:

* Connect to the server via SSH.
* `cd /var/azuracast/build`
* `grunt watch`
* Make changes to LESS files in the `web/static/less` directory.

Do not directly make changes to the compiled CSS files, as they will automatically be overwritten by this automated system.