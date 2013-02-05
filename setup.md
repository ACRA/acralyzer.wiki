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
* Git to fetch the projects repositories from Github.
* A CouchApp deployment tool, for example:
  * CouchApp: the original python command line tool. [Instructions are provided](http://couchapp.org/page/installing) to install it on Linux, Mac OS X, Windows (there is a [simple installer](https://github.com/downloads/couchapp/couchapp/couchapp-0.8.1-win.zip))
  * [Erica](https://github.com/benoitc/erica): the new generation of CouchApp deployment. Available only on Linux for the moment.
* A CouchDB instance:
  * You can install one on your own server or your workstation for testing purposes, [instructions are provided for various OSes](http://wiki.apache.org/couchdb/Installation).
  * The easiest way is to subscribe to a dedicated CouchDB hosting like [IrisCouch](http://www.iriscouch.com) or [Cloudant](http://www.cloudant.com). Both provide free service for low usage.

## Get acra-storage and acralyzer projects from Github

Create a directory on your filesystem where you want to store these 2 projects. In this directory, execute the commands:

```shell
$ git clone http://github.com/ACRA/acra-storage
```

```shell
$ git clone http://github.com/ACRA/acralyzer
```

This creates to directories `acra-storage` and `acralyzer` with each project's contents.

## Deploy acra-storage

Deploy the first couchapp using the following command lines:

```shell
$ cd acra-storage
$ couchapp push http://[login]:[password]@[your.couchdb.host]:[port]/acra-storage
```

## Deploy acralyzer

Deploy the second couchapp using the following command lines:

```shell
$ cd ../acralyzer
$ couchapp push http://[login]:[password]@[your.couchdb.host]:[port]/acralyzer
```

Replace all the [parameters] with the values for your couchdb instance.

As a result, a message should be displayed guiding you to the home page of your acralyzer instance.



```shell
2013-02-05 23:44:15 [INFO] Visit your CouchApp here:
http://your.couchdb.host/acralyzer/_design/acralyzer/index.html
```

You can already visit this link and see an empty dashboard layout.

## Create a 'reporter' user

The acra-storage database is configured to let only identified users insert data (reports).
You need to create such a new user in your couchdb database and give him the role 'reporter'.

### CouchDB 1.2 and later (including IrisCouch)

Use `curl` (Windows users can get it [here](http://curl.haxx.se/dlwiz/?type=bin&os=Win32&flav=-&ver=2000%2FXP) to create a new user:

```shell
$ curl -X PUT http://[adminlogin]:[adminpassword]@[your.couchdb.host]:[port]/_users/org.couchdb.user:[newuserid] -d '{"name":"[newusername]", "password":"[newuserpassword]", "roles":["reporter"], "type":"user"}' -H "Content-Type: application/json"
```

### Prior to CouchDB 1.2 (including Cloudant at the time of this writing)

