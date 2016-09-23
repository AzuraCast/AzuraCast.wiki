# AzuraCast Wiki

AzuraCast is a turnkey radio broadcast and station management tool, whose primary web application is built in PHP with the Phalcon framework. The radio backend is primarily powered by IceCast for streaming and LiquidSoap for playlist management.

## The Platform

AzuraCast is a standalone web application that you install on your own dedicated or virtual server. It is optimized for high performance even on economy hosting providers (even working on devices as small as the Raspberry Pi 3!).

The web application uses the following tools:

* [Vagrant](https://www.vagrantup.com/) for local development.
* [Ansible](https://www.ansible.com/) for local and production deployment and updates.
* [Composer](https://getcomposer.org/) for common code libraries.
* [Grunt](http://gruntjs.com/) for CSS compilation and optimization.

The web application's code is powered by the following frameworks:

* [Slim 3](http://www.slimframework.com/) for dependency injection and routing.
* [Plates](http://platesphp.com/) for templates.
* [Doctrine](http://www.doctrine-project.org/) for database and schema management.
* ...and other smaller tools, visible in `composer.json` in the project's root.

### Screenshots

Want to see AzuraCast in action? Visit the [[Screenshots]] page.

## Developing with AzuraCast

This section will be migrated in from the project's readme.md document.

## Deploying AzuraCast to a Server

This section will be migrated in from the project's readme.md document.

## Help & Resources

* [[Frequently Asked Questions]]
* [[Known Issues]]