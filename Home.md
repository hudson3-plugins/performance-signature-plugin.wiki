all information can be found on: [https://community.dynatrace.com/community/display/DL/Performance+Signature+Plugin](https://community.dynatrace.com/community/display/DL/Performance+Signature+Plugin)

## Installation
1. Download the right .hpi file from above
1. Open the „Manage <Jenkins/Hudson“ section inside the CI-Servers web interface
1. Open the „Plugin Manager’, select the „Advanced Settings“ and upload the Dynatrace Performance Signature HPI file that you have downloaded in step 1
1. The Plugin will be installed automatically and depending on the CI-Server tool and version a restart is required. The configuration of the plugin has to be applied inside the build job configuration. 
1. install attached Dynatrace FastPack (including Dynatrace sample dashboards)

The steps above are required until the plugin gets published in the Hudson public plugin repositories.

## Usage

For each kind of test, whether it’s a performance, unit test or anything else, the following build steps have to be added in the section “Build Procedure”:

1. Start Dynatrace Session Recording
1. Add a Test Step with a unique name
1. Stop Dynatrace Session Recording

It is possible to add more test cases to a single build job. The test in step 2 can be performed by custom build steps, e.g. via shell script, batch, Ant or Maven.

![sample build steps](https://community.dynatrace.com/community/download/attachments/199344653/image2015-9-23%2013%3A54%3A52.png?version=1&modificationDate=1443009293437&api=v2)

In the section „Post Build Actions“ you have to configure the following parameters:

1. Select „Dynatrace Performance Signature Configuration’
1. Configure connection parameters to the Dynatrace server
1. Configure the test cases and assign the Dynatrace Report Dashboards

![sample post build step](https://community.dynatrace.com/community/download/attachments/199344653/image2015-9-23%2013%3A55%3A11.png?version=1&modificationDate=1443009311507&api=v2)

Make sure to assign the same names to the test cases like in the “Build Procedure“ section. This post build step configures the Dynatrace connection parameters.

With “Add Test Case”, the various test cases can be configured. There are many test case types. The Unit test case is used to evaluate unit tests using Dynatrace test automation interfaces. The test case names must match the previous configured test case names (see build step start session recording à Test Case Name).

![sample test case dashboard mapping](https://community.dynatrace.com/community/download/attachments/199344653/image2015-9-23%2013%3A58%3A34.png?version=1&modificationDate=1443009514837&api=v2)

## User Guide
The user guide will be provided on this page: [https://community.dynatrace.com/community/display/DL/Performance+Signature+Plugin](https://community.dynatrace.com/community/display/DL/Performance+Signature+Plugin)

## Feedback
Please provide feedback on this plugin by creating issues or pull requests

## Contribution
Feel free to contribute any changes on Github

## Screenshots

![performance signature overview](https://community.dynatrace.com/community/download/attachments/199344653/perfsig_overview.png?version=1&modificationDate=1442928626777&api=v2)

![sample job overview](https://community.dynatrace.com/community/download/attachments/199344653/perfsig_front.png?version=1&modificationDate=1442928651007&api=v2)