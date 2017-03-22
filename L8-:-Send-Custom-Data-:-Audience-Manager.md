## Enabling the AAM integration in the JSON config file
AAM and server-side forwarding was enabled for you when you AGS Sandbox was provisioned.
However, the code changes necessary to account for that forwarding were configured back in
Exercise #1 when you configured your SDK. For informational purposes it's important to note
that the following settings in the JSON config are for AAM.

    "audienceManager": {
    "server": "ags179.demdex.com",
    "analyticsForwardingEnabled": true,
    "timeout": 5
    },

With server-side forwarding enabled, it is possible to create a couple of traits and segments
without any further implementation.

## Create AAM Data Sources for Mobile Data
1. If necessary, log into your Marketing Cloud Org
1. Use the solution switcher in the top nav to move to Audience Manager.
1. In the AAM interface, click on 'Manage Data' in the left nav.
1. Create a new data source to house Mobile App Analytics data by doing the following:
  5. Click on 'Data Sources' in the left nav.
  4. Click '+ Add New' on the 'Data Sources' screen.
  3. Name the data source 'MSA Bootcamp Analytics Data' and provide a description if you'd like.
  2. Leave all other settings as default and click the blue 'Save' button at the bottom of the screen.
  1. Note the new data source you just created.

Create AAM Traits and Segments
1. Click on 'Traits' in the left nav (if necessary, access the AAM interface and click on
'Manage Data' first).
2. On the Traits screen, create a new folder to house your traits created from Analytics
data by doing the following:
a. Hover over the 'All Traits' folder and click the '+' sign right next to it.aam