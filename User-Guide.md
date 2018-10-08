# Contents
* [Installation](#installation)
* [Run UFT tests in a Bamboo server build](#run-uft-tests-in-a-bamboo-server-build)
    * [Run local UFT tests](#run-local-uft-tests)
    * [Run UFT tests from ALM](#run-uft-tests-from-alm)
    * [Run UFT tests from the ALM Test Lab](#run-uft-tests-from-the-alm-test-lab)
* [Set up server builds with Mobile Center](#set-up-server-builds-with-mobile-center)
   * [Configure the Mobile Center server settings](#configure-the-mobile-center-server-settings)
   * [Run the Mobile Center wizard](#run-the-mobile-center-wizard)
   * [Upload Mobile Center apps](#upload-mobile-center-apps)
* [Configure the application environment](#configure-the-application-environment)
* [Known issues](#known-issues) 

## Installation
Before you can run UFT tests as part of your build processes, you have to install the add-on on your
Bamboo server machine. To install the add-on, do the following:
1. Install UFT on the machine that hosts the Bamboo server.
2. From the main Bamboo page (Build Dashboard), in the upper right corner of the window, click the
Administration button and select Add-ons. The add-ons list is displayed in the <b>Administration</b>
screen.
3. <b>Upload the add-on:</b>
    1. In the <b>Manage Add-ons</b> section of the Administration window, click <b>Upload add-on</b>. A dialog
opens enabling you to select the location of the .jar file for the add-on.
    2. In the Upload Add-on window, in the <b>From my computer section</b>, do one of the following:
        * Click the <b>Browse</b> button and navigate to the location of your .jar file.
        * Enter the URL of your .jar file.

            > <b>Note:</b> This URL must be an absolute URL.
    3. Click <b>Upload.</b> Bamboo uploads and displays the installation progress in the Administration
window.
After the installation is finished, Bamboo displays a message describing the add-ons.
    4. Close the installation window, and you are ready to set up build tasks to run UFT tests.
After you successfully install the add-on, UFT-related tasks are available in the <b>Tests</b> tab of the
<b>Tasks types</b> window.
4. <b>Enable the Agent.</b>
    1. From the main Bamboo page (Build Dashboard), in the upper right corner of the window, click
the <b>Administration</b> button and select Agents. The <b>Agents</b> list is displayed.
    2. From the right column of the Agents list, click the <b>Server capabilities</b> link. The list of currently
active server capabilities are displayed.
    3. From the right side of the server capabilities list, click the <b>Detect server capabilities</b> button.
The server pauses for a moment and detects the ability to work with UFT. When the detection
is finished, UFT should be displayed in the list of executables:

        > <b>Note:</b> UFT is displayed in the list of executables only if UFT is installed on the server
  machine.
  
         If you plan on running a test on a remote host, you must restart the Bamboo remote agent on
  the remote computer after installing UFT to detect the new capabilities of the remote agent on the machine.
  
## Run UFT tests in a Bamboo server build
Add UFT tests to a Bamboo server build process by adding them as build tasks from the build job.
Before you start you must have a build project, plan, and job already created.

This topic includes:
* [Run local UFT tests](#run-local-uft-tests)
* [Run UFT tests from ALM](#run-uft-tests-from-alm)
* [Run UFT tests from the ALM Test Lab](#run-uft-tests-from-the-alm-test-lab)

### Run local UFT tests
1. In your build plan, add an additional task.
2. From the <b>Tasks</b> pane, select the <b>UFT File System Execution task.</b> A new, empty task is added
   as part of your build plan.
3. Provide the following information for your task:

    |<b>Task description (optional)</b>|A description to understand the purpose of the task.|
    |---------------------------|----------------------------------------------------|
    |<b>Tests</b>|The tests, test batch file, or folder containing tests to run. Each line in this field should contain the path to a test, test batch file(.MTB file name), or folder on the machine where the tests are to be run. You can enter multiple tests as needed.|
    |<b>Timeout</b>|The amount of time (in seconds) to wait if there is a problem opening or running the test. If the field is left blank, there is no timeout.|
    |<b>Archive and publish test results</b>| Instructs the server what to do with the test results after the test run is complete. Select one of the following: <ul><li><b>Always archive test reports.</b> Saves all test results, both for passed and failed tests.</li><li><b>Do not archive test reports:</b> No test results are saved, regardless of the test status.</li><li><b>Archive test reports for failed tests:</b> Only results for failed tests are saved.</li></ul>|
4. If you are running tests via Mobile Center (supported from Mobile Center versions 1.50), set up the
    integration as described in [Set up server builds with Mobile Center](#set-up-server-builds-with-mobile-center).

    > <b>Note:</b> If you need to use the Mobile Center wizard to select devices, apps, and test options, Mobile Center version 2.0 is required. For details, see [Run the Mobile Center Wizard](#run-the-mobile-center-wizard)

5. Save the configuration.
   When the build runs, the test will run as a build task with the specified settings. A new artifact is
   added in the <b>Artifacts</b> tab of the build project.
   After the test run, the relevant build logs are saved in the <b>Logs</b> tab of the build execution results.
   You can view details about the test run and links to test results.
6. View the test results.

   After a test run, UFT automatically saves the run results to a selected location. Specify run results
   specific settings in the <b>Run Sessions</b> pane of the UFT Options dialog box (<b>Tools > Options >
   General</b> tab > <b>Run Sessions</b> node).
   
   To view the run results, do the following
   1. In the <b>Artifacts</b> tab, click the appropriate artifact link to download the report.
   2. Unzip and open the run results file, then do one of the following options:
        * Open the <b>run_results.html</b> file to view the run results.
        * In the Run Results Viewer select and open the <b>Results.xml</b> file.
   If you added multiple test tasks, the different tasks are differentiated by their 3-digit ID at the beginning
 of the task. You can see these when you view the artifacts in the Artifacts tab. For
   example:

### Run UFT tests from ALM
1. In your build plan, add an additional task.
2. From the <b>Tests</b> pane, select the <b>UFT ALM Execution</b> task. A new, empty task is added
   as part of your build plan.
3. Provide the following information for your task:

    |Task description (optional)|A description to understand the purpose of the task.|
    |---------------------------|----------------------------------------------------|    
    | <b>ALM Server</b> | The ALM server from which to run the test. The ALM server address must be in the format: http://\<ALM server name or IP>:\<port>/qcbin |
    | <b>User Name</b> | The ALM user name to use to access the server. Ensure that the ALM user specified in this task has the correct permissions to open and run the UFT tests. For details on permissions, see the <i> Application Lifecycle Management Administrator Guide.</i>|
    | <b>Password</b> | The password for the ALM user specified above. |
    | <b>Domain</b> | The domain in the ALM server where the project containing the tests is stored. |
    | <b>Project</b> | The project containing the tests. |
    | <b>Test sets</b>| The test sets to run with this build task. You should provide a full ALM path to these test sets. Each line in this field can contain a test name or folder. |
    | <b>Timeout</b> | The amount of time (in seconds) to wait if there is a problem opening or running the test. If the field is left blank, there is no timeout. |
    | <b>Advanced Settings</b>| You can specify the <b>Run mode</b> in one of the following locations:<ul><li><b>Run locally</b>: Runs the test on the same computer as the build</li><b>Run on planned host</b>: Runs the test (as part of a scheduled test run) on a remote UFT computer</li><li><b>Run remotely</b>: Runs the test on a remote UFT computer (not a scheduled run)</li></ul>  If you select one of the remote computer options, specify the host on which you want to run the test. In order to run on the remote computer, you must set the <b>Allow other products to run tests and components</b> option in the <b>Test Runs</b> pane of the Options dialog box (<b>Tools > Options > GUI Testing</b> tab > <b>Test Runs</b> tab). |
4. <b> Save the existing configuration.</b>

    When the build runs, the test will run as a build task with the specified settings.
    
   After the test run, the build logs relevant to the test run task can be found in the <b>Logs</b> tab of the build execution results. You can view details about the test run and links to test results.
5. <b>View the test results.</b>
    After a test run, UFT automatically saves the run results to your Bamboo server. In the Build
    Artifacts, you can view a html file with a link to the test run in your ALM project.
    
### Run UFT tests from the ALM Test Lab
> <b>Note:</b> If you want to set the environment configuration for the application being tested before
  this task, you can add an additional build task to your build plan. For details on how to do this,
  see "Configure the application environment". [Configure the application environment](#configure-the-application-environment)
1. In your build plan, add an additional task.
2. From the <b>Tests</b> pane, select the <b>UFT ALM Lab Management</b> task. A new, empty task is added
   as part of your build plan.
3. Provide the following information for your task:

    |Task description (optional)|A description to understand the purpose of the task.|
    |---------------------------|----------------------------------------------------|    
    | <b>ALM Server</b> | The ALM server from which to run the test. The ALM server address must be in the format: http://\<ALM server name or IP>:\<port>/qcbin |
    | <b>User Name</b> | The ALM user name to use to access the server. Ensure that the ALM user specified in this task has the correct permissions to open and run the UFT tests. For details on permissions, see the <i> Application Lifecycle Management Administrator Guide.</i>|
    | <b>Password</b> | The password for the ALM user specified above. |
    | <b>Domain</b> | The domain in the ALM server where the project containing the tests is stored. |
    | <b>Project</b> | The project containing the tests. |
    | <b>Run type</b> | Select one of the following types of runs: <ul><li><b>Test set</b></li><li><b>Build verification suite</b></li></ul> For more details about test steps and build verification suites, see the <i> Application Lifecycle Management User Guide.</i>|
    | <b>Test Set/Build Verification Suite ID</b> | The ALM ID of the selected test set or the build verification suite ID. If you select a test set, your test set should be a functional test set, and must be prepared for Server Side Execution. For details, see the <i> Application Lifecycle Management User Guide.</i>|
    | <b>Description</b> | The description of the test set or build verification suite (as entered in ALM). |
    | <b>Timeslot Duration</b> | The duration of the slot reserved for a scheduled run of the test set or build verification suite. |
    | <b>Environment Configuration ID</b> | The ID of your application environment configuration, as entered in ALM. To find this ID, in ALM, right-click the entity, copy the URL, and paste it to a text editor. Use the number associated with the EntityID at the end of the URL.|
4. <b> Save the existing configuration.</b>

    When the build runs, the test will run as a build task with the specified settings.
    
   After the test run, the build logs relevant to the test run task can be found in the <b>Logs</b> tab of the build execution results. You can view details about the test run and links to test results.
## Set up server builds with Mobile Center
You can integrate your server builds with Mobile Center. This integration lets you access devices and
apps residing on the Mobile Center server.

Integration is supported for Mobile Center versions 1.50 and later. Integrations with the Mobile Center wizard, as described below, is supported for Mobile Center version 2.0 and later.

This topic includes:    
* [Configure the Mobile Center server settings](#configure-the-mobile-center-server-settings)
* [Run the Mobile Center wizard](#run-the-mobile-center-wizard)
* [Upload Mobile Center apps](#upload-mobile-center-apps)

### Configure the Mobile Center server settings
1. Create an UFT File System Execution task as described in [Run UFT tests in a Bamboo server
build](#run-uft-tests-in-a-bamboo-server-build).
2. In the tasks configuration page, select Mobile Center Settings.
3. Enter the following:
    
    |Mobile Center URL| The URL of your Mobile Center server. <br/> This information is also saved in the Mobile pane of the UFT Options dialog (Tools > Options > GUI Testing tab > Mobile node).|
    |-----------------|---------------------------------------------------------------------------------------|
    |Mobile Center User Name and Password| The user name and password used to access Mobile Center. <br/>This information is also saved in the Mobile pane of the UFT Options dialog (Tools > Options > GUI Testing tab > Mobile node).|

4. If your connection to the Mobile Center server is secure, enable the Use SSL option.
5. If your connection to the Mobile Center server is through a proxy, select Use Proxy and provide
the proxy information.

### Run the Mobile Center wizard
1. Set up your Bamboo build for Mobile Center integration as described in [Configure the Mobile
Center server settings](#configure-the-mobile-center-server-settings) above.
2. On the configuration page, click the <b>Open Wizard</b> button. The Mobile Center windows opens, as
long as you have provided the correct server credentials in the previous step.
3. When prompted, enter your credentials and click Login. The wizard opens to the <b>Device</b> tab.
4. <b>To select a specific device:</b> If you want to run your test on a specific device, select <b>Choose Specific
Device</b> in the left panel, to view the filter. For details about using the filters, see View and Manage
Devices.
5. <b>To select a device by its capabilities:</b> If you do not need to test a specific device, you create a rule
that finds devices that meet your criteria. For example, if you need to test Android version 4.1 and
higher, on any device, you create a rule that only requires 4.1 and higher. Mobile Center will only
show the devices that match the criteria.
In the left panel, select <b>Choose Capabilities</b> to access the <b>Create Rule</b> page. Choose the desired
capabilities. You can use a wildcard (\*) to specify an OS subversion, when using the "Equals"
enumerator, for example, <b>4.\*</b>.
Click the More information button in a device's row to access the auto-fill option, create a
reservation, or see device information. For details, see View and Manage Devices.
6. Click the <b>Apps</b> tab to view the available apps. Select one or more apps. If the app you want to test is
not visible, make sure your filter is not hiding it. You can also add new apps with the <b>Upload app</b>
button.
    > Tip: It is best to upload at least one app manually, as described in [Upload Mobile Center
  apps](#upload-mobile-center-apps) on the next page.
  
### Upload Mobile Center apps
To select apps to run during your test, you can upload the app package files directly to the Mobile
Center server, instead of using the wizard.
1. Copy the app package files, for example, a file with an .apk extension, to the Bamboo server
machine.
2. Set up your Bamboo build for Mobile Center integration as described in [Configure the Mobile
Center server settings](#configure-the-mobile-center-server-settings).
3. On the <b>Tests</b> pane of the <b>Tasks type</b> page, click the <b>Mobile Center Application Upload</b> task.
4. For each application, you want to add, specify the full path of the app package file on the Bamboo
server.
5. Save the configuration.

### Configure the application environment
1. In your build plan, add an additional task.
2. From the <b>Tests</b> pane, select the <b>UFT ALM Lab Management Environment Preparation</b> task. A new, empty task is added
   as part of your build plan.
3. If necessary, add a task description for the task.
4. Enter the ALM login credentials for the ALM server, including:
    * ALM server
    * User name

    > <b>Note:</b> Ensure that the ALM user specified in this task has the correct permissions to
      open and run the UFT tests. For details on permissions, see the Application Lifecycle
      Management Administrator Guide.
      * Password
      * Domain in which the project containing the tests is saved
      * Project in which the tests are saved

      > <b>Note:</b> The selected project should be enabled for Server Side Execution of UFT tests.
        For details on Server Side Execution, see the Application Lifecycle Management
        User Guide.
5. Enter the ID of the environment for which you want to create/update a configuration. To find this
ID, in ALM, right-click the entity, copy the URL, and paste it to a text editor. Use the number
associated with the EntityID at the end of the URL.
6. Select one of the following options:
    * <b>Create a new configuration named:</b> Enter a name for the new configuration.
If you select this option, enter a string variable in the <b>Assign AUT Environment Configuration
ID to:</b> field. (Bamboo will save an ID for this variable for use in future tasks.)
    * <b>Use an existing configuration with ID:</b> Enter the ID of your AUT Environment Configuration in
ALM.
8. (Optional) Enter a path for a JSON file that contains values for the AUT Environment parameters
for the relevant configuration.
9. Add the AUT Environment parameters that you want to update for the configuration.
    1. Click the <b>Add Parameters</b> button.
    2. For each parameter, select the type of the parameter from the drop-down menu (<b>Manual,
Environment</b>, or <b>From JSON</b>).
    3. Enter the full path of the parameter as it appears in ALM. For example, you could enter
<i>Parameters/my_param1</i>.
    4. Enter the value you want to assign to this parameter.
10. Save the existing configuration.
This configuration will be applied as build step when building the entire build process.

## Known issues
If you have trouble with the Micro Focus Bamboo plugin, see the following
details for troubleshooting and limitations:

* In the Security and Permission options for the server, you must clear the <b>Enable XSRF protection
option</b> before running tests on your Bamboo server.
* If you are using the<b> ALM Lab Management Environment Preparation Configuration</b> task, the
ALM server should be accessible from the server machine.
* <b>When using the ALM Execution task:</b>
    * If you receive an error the first time you run a test with this task, you need to install the TD
connectivity tool. The link to install this tool can be found in the build log.
    * If the same error occurs on subsequent test runs, you must reregister the ALM client on the server
machine.

For details on how to install the TD connectivity tool or register the ALM client, see your ALM
documentation.

* If you are running a test on a remote host, you must restart the Bamboo remote agent on the remote
computer after installing UFT to detect new capabilities of the remote agent machine.
* If your build failed to create the <b>UFT File System Execution</b> or <b>MC Application Upload</b> tasks,
try to disable the XSRF protection in the following way:
    * Click the <b>Administration</b> button and select <b>Overview</b>.
    * Select <b>Security Settings</b> under the <b>SECURITY</b> section.
    * Click <b>Edit</b> and clear the <b>Enable XSRF protection</b> option.