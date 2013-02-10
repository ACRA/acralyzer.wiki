# Acralyzer user manual

[[img/loader.gif]]Work in progress.

This page describes the usage of the Acralyzer user interface.

# Connect and login

When you first connect to your Acralyzer instance, you get an empty dashboard:

[[img/emptydashboard.png]]

First thing to do is login, by clicking on the `login` button in the right end of the navigation bar.

[[img/credentials.png]]

Use your CouchDB admin login or a dedicated `reader` user if you created one. Once logged in, your username is
displayed in the navigation bar with a button allowing to close your session.

[[img/loggedin.png]]

# Dashboard

[[img/dashboard.png]]

The dashboard is split in 3 parts:
* timeline chart: you can chose the time unit (per year/month/day/hour/minute/second)
* pie chart: see the distribution of reports depending on several reports attributes (android version, app version,
api level, device)
* 10 latest reports: you can click on the magnifier button to display the details of one report

[[img/dashboard-reportdetails.png]]

# RSS Stream

You can get an RSS stream of your crashes by copying the link of the RSS icon [[img/rss.png]].

This RSS stream requires a login. You can use either your CouchDB credentials or those of a user you have defined as a
user for this application database.

# Reports Browser