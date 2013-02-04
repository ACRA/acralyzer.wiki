# Installing Acralyzer

## Components

Acralyzer is built with 2 components:
* a storage database (acra-storage)
* an analysis web application (Acralyzer)

These 2 components are GPLv3 licensed open source [CouchApp](http://couchapp.org) projects.

CouchApps are web applications made of HTML/Javascript files and served directly by a [CouchDB](http://couchdb.apache.org).

This allows you to deploy Acralyzer with simple command line instructions to a single CouchDB instance.

CouchDB is all you need to have Acralyzer running. No server-side PHP/Java/Ruby/Python is involved.

## Requirements
* A Linux based workstation (even a simple virtual machine hosted on windows) is required in order to install Erlang and the couchapp deplo [Erica](https://github.com/benoitc/erica)