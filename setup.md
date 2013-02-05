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
* A CouchApp deployment tool, for example:
  * CouchApp: the original python command line tool. [Instructions are provided](http://couchapp.org/page/installing) to install it on Linux, Mac OS X, Windows (there is a [simple installer](https://github.com/downloads/couchapp/couchapp/couchapp-0.8.1-win.zip))
  * [Erica](https://github.com/benoitc/erica): the future of CouchApp deployment. Available only on Linux for the moment.
* A CouchDB instance:
  * You can install one on your own server or your workstation for testing purposes, [instructions are provided for various OSes](http://wiki.apache.org/couchdb/Installation).
  * The easiest way is to subscribe to a dedicated CouchDB hosting like [IrisCouch](http://www.iriscouch.com) or [Cloudant](http://www.cloudant.com). Both provide free service for low usage.