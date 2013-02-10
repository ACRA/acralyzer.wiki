# Installing Acralyzer

## Components

Acralyzer is built with 2 components:
* a storage database (acra-storage)
* an analysis web application (Acralyzer)

These 2 components are GPLv3 licensed open source [CouchApp](http://couchapp.org) projects.

CouchApps are web applications made of HTML/Javascript files and served directly by a [CouchDB](http://couchdb.apache.org).

This allows you to deploy Acralyzer with simple command line instructions to a single CouchDB instance.

CouchDB is all you need to have Acralyzer running. No server-side PHP/Java/Ruby/Python is involved.


## CouchDB admin with Futon

Futon is the CouchDB admin application. It is usually available at the URL http://your.couchdb.instance/_utils.

Some hosting services such as Cloudant host Futon on a different URL. For Cloudant, you have to connect to the Cloudant
dashboard and select a database. An option to

## Requirements

* Git to fetch the projects repositories from Github.
* A CouchApp deployment tool, for example:
  * CouchApp: the original python command line tool. [Instructions are provided](http://couchapp.org/page/installing) to install it on Linux, Mac OS X, Windows (there is a [simple installer for Windows](https://github.com/downloads/couchapp/couchapp/couchapp-0.8.1-win.zip))
  * [Erica](https://github.com/benoitc/erica): the new generation of CouchApp deployment. Available only on Linux for the moment.
* A CouchDB instance:
  * You can install one on your own server or your workstation for testing purposes, [instructions are provided for various OSes](http://wiki.apache.org/couchdb/Installation).
  * The easiest way is to subscribe to a dedicated CouchDB hosting like [IrisCouch](http://www.iriscouch.com) or [Cloudant](http://www.cloudant.com). Both provide free service for low usage.

## Get acra-storage and acralyzer projects from Github

Create a directory on your filesystem where you want to store these 2 projects. In this directory, execute the commands:

```shell
$ git clone http://github.com/ACRA/acra-storage.git
```

```shell
$ git clone http://github.com/ACRA/acralyzer.git
```

This creates to directories `acra-storage` and `acralyzer` with each project's contents.

## Turn off Admin Party

You can read [a more detailed description of the security model of CouchDB adapted to Acralyzer](security).

Unless you don't care about your whole database being writable/destroyable by anyone, you should turn the 'Admin
Party' mode off by creating an admin user.

After this is done, only your admin users can create/delete database and update application design documents.

## Deploy acra-storage

Deploy the first couchapp using the following command lines:

```shell
$ cd acra-storage
$ couchapp push http://[login]:[password]@[your.couchdb.host]:[port]/acra-[yourappname]
```

Replace all `[parameters]` with the correct values for your situation, for example, let's imagine I work for the company ACME and we develop an Android application called GreatApp. We have subscribed to an IrisCouch hosting with a hostname `acme.iriscouch.com`. The couchapp push command would look like:

```shell
$ couchapp push http://kevingaudin:l33tP4ssw0rd@acme.iriscouch.com/acra-greatapp
```

## Configure and deploy acralyzer

Edit the file `acralyzer/_attachments/config/config.js` and update the variable `acralyzerConfig.defaultApp` with the name of your app. With the previous example, you have to change:

```javascript
    // Update this variable with the name of your app:
    acralyzerConfig.defaultApp = "storage";
```

into:

```javascript
    // Update this variable with the name of your app:
    acralyzerConfig.defaultApp = "greatapp";
```

Deploy the second couchapp using the following command lines:

```shell
$ cd ../acralyzer
$ couchapp push http://[login]:[password]@[your.couchdb.host]:[port]/acralyzer
```

Replace all the `[parameters]` with the values for your couchdb instance. With the same example as above, it looks like:
```shell
$ couchapp push http://kevingaudin:l33tP4ssw0rd@acme.iriscouch.com/acralyzer
```

As a result, a message should be displayed guiding you to the home page of your acralyzer instance.

```shell
2013-02-05 23:44:15 [INFO] Visit your CouchApp here:
http://acme.iriscouch.com/acralyzer/_design/acralyzer/index.html
```

You can already visit this link and see an empty dashboard layout.

## Create a 'reporter' user

The acra-storage database is configured to let only identified users insert data (reports).
You need to create such a new user in your couchdb database and give him the role 'reporter'.

### CouchDB 1.2 and later (including IrisCouch)

Use `curl` (Windows users can get it [here](http://curl.haxx.se/dlwiz/?type=bin&os=Win32&flav=-&ver=2000%2FXP ) to create a new user:

```shell
$ curl -X PUT -u [adminuser]:[adminpassword] http://[your.couchdb.host]:[port]/_users/org.couchdb.user:[newuserid] -d '{"name":"[newusername]", "password":"[newuserpassword]", "roles":["reporter"], "type":"user"}' -H "Content-Type: application/json"
```

### Prior to CouchDB 1.2 (including Cloudant at the time of this writing)

_Inspired from the [Cloudant support page](http://support.cloudant.com/customer/portal/articles/359311-users-authorization-on-cloudant)_

#### Creating a _users DB

To start using application-specific users, simply create a database called _users.

```shell
$ curl -X PUT -u [adminuser]:[adminpassword] -p https://[your.couchdb.host]:[port]/_users
```

#### Creating a User Record

Then, you need to create a salt & hashed password for your first user. In UNIX systems (Linux, Mac OS X), you can do this with command-line utilities

The following command will generate a random salt:

```shell
$ SALT=`openssl rand 16 | openssl md5` 
```

And this one will take the salt you just generated and use it to hash the provided password (replace "password" in the command below with the password your want:

```shell
$ echo -n "password$SALT" | openssl sha1
```

Next, we can create a user record. In your favorite text editor, create a JSON document that looks like this

```json
{
    "_id": "org.couchdb.user:[newuserid]",
    "name": "[newusername]",
    "type": "user",
    "roles": ["reporter"],
    "password_sha": "[hashed_password]",
    "salt": "[generated_salt]"
}
```

POST this document to the _users db to create a record:

```shell
$ curl --header "Content-Type: application/json" -X POST -u [adminuser]:[adminpassword] -p https://[your.couchdb.host]:[port]/_users -d '{ "_id": "org.couchdb.user:[newuserid]", "name": "[newusername]", "type": "user", "roles": ["reporter"], "password_sha": "[hashed_password]", "salt": "[generated_salt]" }' 
```

## Optional: create a 'reader' user

If you want to give access to Acralyzer to people who you don't want to give admin access to your couchdb, use the same
method to create a second user which will receive the "reader" role.

You can set who is allowed to read one databse in Futon:
* From your Futon root, select a database
* Click on `Security`
* set `["reader"]` in the Members Roles input and click `Update`
[[img/futon-setdbroles.png]]

If your host is Cloudant, you can grant permissions to your users by following
[these instructions](http://support.cloudant.com/customer/portal/articles/359311-users-authorization-on-cloudant).

## Configure your application to send reports to your acra-storage

You need ACRA v4.5.x to send reports to Acralyzer.
There is no official release for this version for the moment, but you can get a [SNAPSHOT build from the Maven central repository](https://oss.sonatype.org/content/repositories/snapshots/ch/acra/acra/4.5.0-SNAPSHOT/).

In your Android Application class, update your ACRA configuration to look like the following:

```java
@ReportsCrashes(
        formKey = "",
        formUri = "https://[your.couchdb.host]/acra-[yourappname]/_design/acra-storage/_update/report",
        reportType = Type.JSON,
        httpMethod = Method.PUT,
        formUriBasicAuthLogin="[reporteruser]",
        formUriBasicAuthPassword="[reporterpassword]",
        // Your usual ACRA configuration
        mode = ReportingInteractionMode.NOTIFICATION,
        resToastText = com.example.android.touchexample.R.string.crash_toast_text,
        resNotifTickerText = R.string.crash_notif_ticker_text,
        resNotifTitle = R.string.crash_notif_title,
        resNotifText = R.string.crash_notif_text,
        resDialogText = R.string.crash_dialog_text,
        ...
        )
public class [YourApplication] extends Application {
    ...
```

## Handling more Android apps

You can create several `acra-[yourappname]` databases to handle reports from different apps.

All you have to do is `couchapp push` the acra-storage instance and setup its users.

Acralyzer discovers automatically all `acra-*` databases as application crashes reports repositories.
