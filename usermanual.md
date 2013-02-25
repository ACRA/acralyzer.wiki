# Acralyzer user manual

This page describes the usage of the Acralyzer user interface.

## Connect and login

When you first connect to your Acralyzer instance, you get an empty dashboard:

[[img/emptydashboard.png]]

First thing to do is login, by clicking on the `login` button in the right end of the navigation bar.

[[img/credentials.png]]

Use your CouchDB admin login or a dedicated `reader` user if you created one. Once logged in, your username is
displayed in the navigation bar with a button allowing to close your session.

[[img/loggedin.png]]

## Dashboard

[[img/dashboard.png]]

The dashboard is split in 3 parts:
* timeline chart: you can chose the time unit (per year/month/day/hour/minute/second)
* pie chart: see the distribution of reports depending on several reports attributes (android version, app version,
api level, device)
* 10 latest reports: you can click on the magnifier button to display the details of one report

[[img/dashboard-reportdetails.png]]

A direct link on the top right of the report summary allows you to book mark or share this specific report.

## RSS Stream

You can get an RSS stream of your crashes by copying the link of the RSS icon [[img/rss.png]].

This RSS stream requires a login. You can use either your CouchDB credentials or those of a user you have defined as a
user for this application database.

## Background polling

In the navigation bar, an indicator shows the state of background polling:
* [[img/polling.gif]] background polling is activated, you will be notified immediately when new reports are received.
* [[img/not-polling.gif]] background polling is disabled, you have to refresh the browser manually.

Clicking on the polling indicator switches between its 2 possible states.


## Reports Browser

The `Reports Browser` tab is dedicated to exploring your reports database. It displays a list of reports in descending
chronological order:

[[img/reportsbrowser.png]]

The upper toolbar gives you some control:
* number of reports per page
* select a filter per android version or per app version
* if a filter is selected, choose one possible value for this filter
* a search box which can refine the results by displaying only the reports in this results set which contain some
  specific text
* the checkbox "All reports attributes" performs the text search filtering on the full content of the reports retrieved
  in the current page

Below the list of reports, you have two buttons `Newer` and `Older` allowing you to browse the database for more
reports.

Clicking on the magnifier button of a report line displays the full contents of this report.

## Report Details

Report Details view displays all report fields as a detailed hierarchical table.

A summary is displayed first with the most used fields:

[[img/reportdetails-summary.png]]

All attributes are then listed:

[[img/reportdetails-full.png]]

Attributes containing array of values are listed as a condensed view. You just have to click on a condensed view to
display its whole content.

