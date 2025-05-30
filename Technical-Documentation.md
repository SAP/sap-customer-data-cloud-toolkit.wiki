# Chrome Extension

## Main Features Description
It is a Chrome extension for the SAP Customer Data Cloud console. The design language is the same used in the SAP Customer Data Cloud console, to decrease learning time and to facilitate the add-ons integration in the existing UI.

**Site Deployer:** Easily create big and complex site structures with patterns based on existing best practices instead of creating sites one by one manually.

**Copy Configuration Extended:** The same functionality of "Copy Configuration" but with a "1 to many" approach, adding missing functionalities (copy Site Policies, Social Providers, E-mail Templates).

**Export / Import E-mail Templates:** Export and import e-mail templates in bulk, reducing human error and increasing productivity

**Export / Import SMS Templates:** Export and import SMS templates in bulk, reducing human error and increasing productivity

**Site deployer integration with Copy Configuration:** Integration with “Copy Configuration Extended” using a “Main Template” to deploy sites with custom configurations.

## Architecture

![CDCTOOLBOX Architecture](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Home/CDC%20Toolbox%20Architecture%203.drawio.png?raw=true)

## build

### scripts/postbuild.js
Use the Chrome Extension manifest file `"/public/manifest.json"` to update the `"/build/manifest.json"` file with the generated script files from `"static/js"` and `"static/css"`.




# UI Injection
All functions used to inject the containers and buttons to the SAP Customer Data Cloud Console DOM, as well as managing the browser navigation.



### src/inject/injectMenu.js
Functions necessary to inject the menu buttons into the SAP Customer Data Cloud Console DOM, as well show them and hide them when depending on the state of the app.

![SiteDeployer](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SiteDeployer.png)
    

 
### src/inject/injectAppContainer.js
Functions necessary to inject the main container for the React app.
![SiteDeployerMainContainer](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/d29a5554-cd62-4f95-81a9-4ce318da9e25)



### src/inject/navigation.js
Functions that watch the browser URL hash and show correct containers based on that information, so that the user can not only use the menu buttons but also the back and forward buttons of the browser.
![SiteDeployerURL](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SiteDeployerURL.png)



### src/inject/injectTopBarMenuPlaceholder.js
Functions necessary to inject the placeholder for the menu button on the top bar. The button and popup are injected in React, on the src/App.js file by the element "&lt;CredentialsPopoverButton/&gt;".

![TopBarMenuPlaceholder](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/TopBarMenuPlaceholder.png)
      


### UML Diagram
![UMLDiagram](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/UMLDiagram.png)
      


### src/App.js
The entry point for the React componentes.


### UML Diagram
![src_App](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/src_App.png)      

 


# UI (React)



### .src/routes/site-deployer/site-deployer.component.jsx

This is the root component to site deployment. It defines the entire page layout and contains all necessary input fields and handler functions to create a site structure from a template (Create) or manually (Add Parent Site) and buttons to submit it (Save) or clean the structure (Cancel).
In this component, the required fields are also checked:
* Create button will only be enabled when a Site Domain is set, when a Site Structure is selected and when at least one Data Center is selected.
* Save button will only be enabled when all parent and child sites have a Site Domain set and a Data Center selected.

![SiteDeployerComponent](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SiteDeployerComponent.png)      


#### Data Center selection
The data center selection was implemented using a MultiComboBox whose values are populated from the dataCenters global state property.

![DataCenterSelection](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/DataCenterSelection.png)
      
The supported data centers are specified in the dataCenters.json file.

Different data centers are supported on different consoles:
* the console [console.gigya.com](http://console.gigya.com) supports all of them
* the console [console.eu2.gigya.com](http://console.eu2.gigya.com) only supports the EU data center
* the console [console.cn1.gigya.com](http://console.cn1.gigya.com) only supports the CN data center
  

#### Site Structure selection
The Site Structure selection was implemented using a Dropdown whose values are loaded from the file `src/redux/siteStructures/siteStructures.json` into the Redux siteStructuresSlice that exposes them.

![SiteStructureSelection](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SiteStructureSelection.png)
      

#### UML Diagram

![SiteUMLDiagram](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SiteUMLDiagram.png)
   

   
### src/components/sites-table/sites-table.component.jsx
This component is embedded into the Site Deployer component and consists of a Table that is populated with both Parent and Child row components.



### src/components/sites-table-parent-row/sites-table-parent-row.component.jsx
This component contains the fields that are needed to define a Parent Site in the structure and also the necessary functions to update them, to add Child Sites and to delete the Parent Site with its Child Sites.
To implement these last two features an ActionSheet was introduced:


![CreateParentChildRow](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/CreateParentChildRow.png)
     


### src/components/show-hide-child-list-button/show-hide-child-list-button.component.jsx
This component is used in the sites-table-parent-row component to show/hide its Child Site list using Arrow Buttons:


![ShowHideButtonList](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/ShowHideButtonList.png)



### src/components/sites-table-child-row/sites-table-child-row.component.jsx
This component contains the fields that are needed to define a Child Site in the structure and also the necessary functions to update them and to delete the Child Site.
To implement this feature an ActionSheet was also used:


![DeleteButton](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/DeleteButton.png)



### src/redux/sites/siteSlice.js
Used to manage application’s Site Deployer global state and export functions (reducers) to update it.
Also exports the function sitesAsyncThunk where the call to SiteManager create function is performed.
The global state consists in:

  * A Sites array, the structure that stores the page input values;
  * An isLoading boolean property, used to monitor when the creation process is getting executed and show or hide a BusyIndicator accordingly;
  * An Error array, that is used to store error messages when they occur;
  * A showSuccessDialog boolean property, used to detect when Site Deployment creation occurred without errors and show a success message dialog.



### src/redux/dataCenters/dataCentersSlice.js
Used to store and expose application’s Data Centers global state.
The global state consists in:

  * A Data Centers array, loaded with the configured data centers stored in the file src/redux/dataCenters/dataCenters.json and filtered by the correspondent Gigya console present in the current hostname.



### src/redux/siteStructures/siteStructures.js
Used to store and expose application’s Site Structures global state.
The global state consists in:

  * A Site Structures array, loaded with the configured site structures stored in the file src/redux/siteStructures/siteStructures.json.



### src/redux/credentials/credentialsSlice.js
Used to manage application’s Credentials global state and export functions (reducers) to update it.
Also exports the function updateCredentialsAsync that triggers (from the useEffect hook) the update of the state credentials object properties.
The global state consists in:

  * The Credentials object, that consists of two properties - user key and secret key;
  * An isPopUpOpen boolean property, used to detect if the credentials pop up is open for manual credentials input.



### src/redux/emails/emailSlice.js
Used to manage application’s Email templates global state and export functions (reducers) to update it.
Also exports the functions getEmailTemplatesArrayBuffer and sendEmailTemplatesArrayBuffer (called in email-templates-component.jsx and in emails-import-popup.component.jsx respectively) where the call to EmailManager export and import functions are performed.
The global state consists in:

  * An exportFile property, to store the file that is exported from the EmailManager export function;
  * An isLoading boolean property, used to monitor when the creation process is getting executed and show or hide a BusyIndicator accordingly;
  * An errors array, used to store import or export errors if the occur;
  * An isImportPopupOpen boolean property, used to control the emails-import-popup.component.jsx open/close functionality;
  * A showSuccessDialog boolean property, used to control the show success dialog on import.



### src/redux/sms/smsSlice.js
Used to manage application’s SMS templates global state and export functions (reducers) to update it.
Also exports the functions getSmsTemplatesArrayBuffer and sendSmsTemplatesArrayBuffer (called in sms-templates-component.jsx and in sms-import-popup.component.jsx respectively) where the call to SmsManager export and import functions are performed.
The global state consists in:

  * An exportFile property, to store the file that is exported from the SmsManager export function;
  * An isLoading boolean property, used to monitor when the creation process is getting executed and show or hide a BusyIndicator accordingly;
  * An errors array, used to store import or export errors if the occur;
  * An isImportPopupOpen boolean property, used to control the sms-import-popup.component.jsx open/close functionality;
  * A showSuccessDialog boolean property, used to control the show success dialog on import.



### src/redux/version/versionSlice.js
Used to manage application’s version information as global state. Exports the function checkNewVersion, used to update the version information from the back-end.
When a new version is detected, a badge is displayed on the credentials popover button and a message is displayed on the credentials popup.



### src/redux/copyConfigurationExtended/copyConfigurationExtendedSlice.js
Used to manage application’s copy configuration extended information as global state and export functions (reducers) to update it.
Also exports the functions below that are called in the copyConfigurationExtended component:

  * getConfigurations and setConfigurations, where ConfiManager getConfigurations and copy functions are performed;
  * getAvailableTargetSites, where siteFinderPaginated getFirstPage and getNextPage functions are performed;
  * getCurrentSiteInformation and getTargetSiteInformation, where ConfigManager getSiteInformation function is performed.




The global state consists in:

  * A currentSiteApiKey property, that is initialised from the current api key present in the URL when the component loads;
  * A configurations array, used to populate the configuration trees and update their checkboxes state;
  * An errors array, used to store errors that may occur while getting or copying the configurations;
  * An apiCardError, used to store errors related to the getTargetSiteInformation requests;
  * An isLoading boolean property, used to monitor when the creation process is getting executed and show or hide a BusyIndicator accordingly;
  * A targetSites array, used to store the site api keys to where the configurations should get copied;
  * A showSuccessMessage boolean property, used to control the show success dialog on copy;
  * An availableTargetSites array, used to store the list with the information of the available target sites used in input suggestions;
  * A currentSiteInformation object, that is used to store the api key and base domain of the current site;
  * An isTargetInfoLoading boolean property, used to monitor if the the request to obtain information about a target site is getting performed.

### src/redux/importAccounts/importAccountsSlice.js:
Used to manage applications's import accounts information as a global stae and export functions (reducers) to update it. Also exports the functions below that are called in the importAccounts component:

  * getConfigurationTree, setConfigurations, where importAccounts getConfigurationTree and export options are performed;

The global state consists in:

  * A currentSiteApiKey property, that is initialised from the current api key present in the URL when the component loads;
  * A configurations array, used to populate the configuration trees and update their checkboxes state;
  * A parent node, used to get the node hier in the tree hierarchy;
  * An errors array, used to store errors that may occur while getting or copying the configurations;
  * An isLoading boolean property, used to monitor when the creation process is getting executed;
  * A showSuccessMessage boolean property, used to control the show success dialog on exporting;
  * A currentSiteInformation object, that is used to store the api key and base domain of the current site;
  * A selectedConfiguration array, used to populate the configuration tree and update their checkboxes statate from the search input;

### src/redux/siteDeployerCopyConfiguration/siteDeployerCopyConfigurationSlice.js
Used to manage application’s site deployer copy configuration information as global state and export functions (reducers) to update it.
Also exports the functions below that are called in the copyConfigurationDialog component:

  * getSourceSiteInformation, where ConfigManager getSiteInformation function is performed;
  * getSourceSiteConfigurations, where ConfiManager getConfigurations function is performed.

The global state consists in:

  * A sitesConfigurations array, used to populate the configuration trees and update their checkboxes state;
  * An isLoading boolean property, used to monitor when the getSourceSiteConfigurations function is getting executed and show or hide a BusyIndicator accordingly;
  * An isSourceInfoLoading boolean property, used to monitor when the getSourceSiteInformation function is getting executed and show or hide a BusyIndicator accordingly;
  * An errors array, used to store errors that may occur while getting the configurations;
  * An apiCardError, used to store errors related to the getSourceSiteInformation requests;
  * A siteId string, used to store the id of the site associated to the current configuration setting;
  * An edit boolean property, used to identify if the copyConfigurationDialog is being executed in edit mode (i.e., changing an already set configuration);
  * An isCopyConfigurationDialogOpen boolean property, used to identify when the copyConfigurationDialog is open or not; 
  * A sourceSiteAdded boolean property, used to flag when a new source site is selected.



### src/redux/targetSiteTooltipIcon/targetSiteTooltipIconSlice.js
Used to manage application’s target site tooltip icon information as global state and export functions (reducers) to update it.
The global state consists in an isMouseOverIcon boolean property, used to trigger the display of the information popover.



### src/redux/store.js
Used to configure the reducers exported from all *Slice.js files into the React Redux engine.



### src/components/message-popover-button/message-popover-button.component.jsx
This component is used to quickly inform the user that an error occurred on a specific Site Deployment creation. It is shown in an additional table column in both sites-table-parent-row and sites-table-child-row components:

![ErrorSiteDeployer](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/ErrorSiteDeployer.png)

On button click, a ResponsivePopover is shown with the error message details:

![SiteDeployerHoverError](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SiteDeployerHoverError.png)



### src/components/message-list-item/message-list-item.component.jsx
This component is used to show in detail each error that occurred when the user tried to perform a Site Deployment creation:

![ErrorDetails](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/ErrorDetails.png)



### src/components/message-list/message-list.component.jsx
Used to show a list of message-list-item components with multiple error messages corresponding to all errors that occurred for all Site Deployments. If error with different severities occurred, it is possible to filter the list by severity type.



### src/components/dialog-message-inform/dialog-message-inform.component.jsx
This component is used to show a success message when Site Deployment creation was successful in the Site Deployer component.
After clicking "Ok", a redirect to the Site Selector page is performed.

![SuccessMessageAllSitesHaveBeenCreated](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SuccessMessageAllSitesHaveBeenCreated.png)

It is also used to show when Email and SMS templates are imported without errors. For Email Templates, the count of the imported templates is also calculated and part of the message:

![SuccessMessageEmailTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SuccessMessageEmailTemplates.png)

![SuccessMessageSMSTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SuccessMessageSMSTemplates.png)

In the Email Templates tab and in the SMS Templates tab, it is also used to display Import and Export Errors:

![EmailTemplatesErrorMessage](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/EmailTemplatesErrorMessage.png)

![SMSTemplatesErrorMessage](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SMSTemplatesErrorMessage.png)

When only some Email templates were imported, the count of the imported templates is also calculated and part of the message:

![ErrorMessageSomeEmailTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/ErrorMessageSomeEmailTemplates.png)



### src/components/dialog-message-confim/dialog-message-confim.component.jsx
This component is used to display HTML validation erros when importing HTML Email Templates. The user still has the option to continue the import anyway:


![ErrorEmailTemplatesImportingEmail](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/ErrorEmailTemplatesImportingEmail.png)



### src/routes/email-templates/email-templates-component.jsx
This component is used to define the Email templates Export All and Import All buttons that are injected into the standard SAP Customer Data Cloud Email Templates page.


#### UML Diagram

![Email TemplatesUML](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/Email%20TemplatesUML.png)



### src/routes/sms-templates/sms-templates-component.jsx
This component is used to define the SMS templates Export All and Import All buttons that are injected into the standard SAP Customer Data Cloud Email Templates page.


#### UML Diagram

![SMS TemplatesUMLDiagram](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SMS%20TemplatesUMLDiagram.png)



### src/components/emails-import-popup/emails-import-popup.component.jx
In this component, it was implemented the popup used to select a zip file containing the HTML email templates to import, open when the Import All button is clicked:

![EmailTemplatesImport](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/EmailTemplatesImport.png)

### src/components/sms-import-popup/sms-import-popup.component.jx
In this component, it was implemented the popup used to select a zip file containing the HTML SMS templates to import, open when the Import All button is clicked:

![SMSTemplatesImport](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SMSTemplatesImport.png)



### src/components/credentials-error-dialog/credentials-error-dialog.component.jsx
This component is used to display an error message when the user is performing an action that requires its credentials but these are empty.
It consists of a wrapper for the dialog-message-dialog.component.jsx specifically parametrised to show this particular error case.

![ErrorPleaseInsertCredentials](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/ErrorPleaseInsertCredentials.png)



### src/components/manual-removal-popup/manual-removal-popup.component.jsx
This component is used to show a confirmation Popup when the rollback action failed and some sites that were created need to be manually removed.
The popup locks the screen until the user checks the acceptance Checkbox which will enable the Confirm button. On checking the Checkbox, the site list is automatically copied to the clipboard with a Toast getting shown informing that that action was performed.


![RemovingSitesError](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/RemovingSitesError.png)

### src/routes/copyConfigurationExtended/copy-configuration-extended.component.jsx
This is the Copy Configuration Extended page main component.
It consists of a container for displaying the current site information and an input to search for the target api keys, a container to display the configuration tree and their checkboxes and a bar with the Save and Cancel buttons. Also makes available to the user a checkbox to select or unselect all configuration checkboxes and a button to unselect all links and credentials' configuration, more specifically Social Identities, some email links and some policies' links:


![CopyConfigurationExtended](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/CopyConfigurationExtended.png)

#### UML Diagram
![Copy Config Extended](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/Copy%20Config%20Extended.png)


### src/components/configuration-tree/configuration-tree.component.jsx
This component is used to recursively display a configuration tree and its branches. It is used in the site-configurations.component.jsx.



### src/components/site-configurations/site-configurations.component.jsx
This component is used to display all configuration trees for a given site. It was meant to be re-used in both copy-configuration-extended.component,jsx and copy-configuration-dialog.component.jsx.



### src/components/search-sites-input/search-sites-input.component.jsx
This component is used to allow the search for sites. It was meant to be re-used in both copy-configuration-extended.component,jsx and copy-configuration-dialog.component.jsx. In the first component, the input is used to search for target sites to where the source configurations will be copied to. In the second component, the input is used to search for the source site, from where the configurations are going to be copied from to the new site that will be created.



### src/components/target-sites-tooltip-icon/target-sites-tooltip-icon.component.jsx
Since the list of available target sites may not always be updated with recently created sites, this component was introduced to display an icon with a pop over when hovered on, to inform the user about that. It is re-used in both copy-configuration-extended.component,jsx and copy-configuration-dialog.component.jsx.



### src/components/target-api-key-list/target-api-key-list.component.jsx
This component is used to display the list of target-api-key-item.components.js. It is re-used in both copy-configuration-extended.component,jsx and copy-configuration-dialog.component.jsx.




### src/components/target-api-key-item/target-api-key-item.component.jsx
This component is used to display the details of each site obtained with the search-sites-input.component.jsx.



### src/components/copy-configuration-dialog/copy-configuration-dialog.component.jsx
To integrate the copy configuration feature with the site deployer feature, this component was introduced. It allows the user to select a source site and its configurations so they can be copied to the new site when it is created. It is called in the sites-copy-configuration-button-pannel.component.jsx.



### src/components/sites-copy-configuration-button-pannel/sites-copy-configuration-button-pannel.component.jsx
To integrate the copy configuration feature with the site deployer feature, this component was introduced. It makes available three new buttons on the sites-table-parent-row.component.jsx and on sites-table-child-row.component.jsx to open the copy-configuration-dialog.component.jsx to create or edit the new sites configurations, and another to dismiss the configurations from the site.



### src/components/dataflow-settings/dataflow-settings.component.jsx
This component was implemented to allow the definition of new values for Dataflows variables when these are copied both in copy-configuration-extended.component.jsx and in copy-configuration-dialog.component.jsx. This component is rendered in the configuration-tree.component.jsx, when the configuration tree contains a node for a root configuration with at least one of its branches containing an array called "variables" and has its checkbox checked. 

### src/routes/import-accounts/import-accounts.component.jsx
This is the Import Accounts page main CompositionEvent. It consists of a container for displaying the schemas, preferences and communications information, an input to search those configurations and a dropdown container to select the account type. 
Inside the Schema nodes ( profile, data, internal) there are dropdowns to select the property the schema will have when exporting. 
It also has a button to export the selected configurations and a dialog to show the success message after exporting.

### src/components/import-accounts-configuration-tree/import-accounts-configuration-tree.component.jsx
This component is used to recursively display a configuration tree and its branches. It is used in the import-accounts-configuration-tree.component.jsx.

### src/components/search-schena-input/search-schema-input.component.jsx
This component is used to allow the search for specific configurations.

### src/components/schema-property-type/schema-property-type.component.jsx
This component is used to change the property of the parent node and the children node.

### src/routes/version-control/version-control.component.jsx

This is the main component for the Version Control page. It provides a user interface for managing version control operations such as creating backups, reverting changes, and synchronizing configurations. The page includes:

* Input Fields: For entering GitHub credentials (owner, token, and repository name).

* Backup Button: Allows users to create a backup of the current site configurations.

* Version List Table: Displays a list of commits with options to revert changes.

* Dialogs: Includes a dialog for confirming backups and displaying success or error messages.


### src/redux/versionControl/versionControlSlice.js

This Redux slice manages the state for the Version Control feature. It includes:

* State Management: Tracks commits, GitHub credentials, repository details, and errors.
* Reducers: Handles actions such as setting credentials, clearing commits, and updating the state during operations.
* Async Thunks: Implements asynchronous operations for fetching commits, preparing files for updates, and validating credentials.

### src/services/versionControl/versionControlService.js

This service acts as the main logic layer for the Version Control feature. It provides methods to:

* Fetch Configurations: Retrieve the current configurations from CDC.
* Apply Commit Configurations: Apply configurations from a specific commit to CDC.
* Prepare Files for Update: Prepare configuration files for updates by comparing them with the GitHub repository.
* Backup Configurations: Store CDC configurations in the GitHub repository.

### src/services/versionControl/versionControlManager/versionControlManager.js

This is the base class for version control managers. It defines the structure for interacting with version control systems and includes abstract methods such as:

* getCommitFiles(): Retrieve files from a specific commit.
* storeCdcDataInVersionControl(): Store CDC configurations in the version control system.
* validateCredentials(): Validate the credentials for the version control system.

### src/services/versionControl/versionControlManager/github.js

This class extends VersionControlManager to implement GitHub-specific functionality. It includes:

* Branch Management: Methods to list branches, create branches, and check branch existence.
* Commit Management: Methods to fetch commits, retrieve commit files, and update files in a single commit.
* File Content Management: Methods to fetch and update file content in the GitHub repository.

### src/services/versionControl/versionControlManager/versionControlProviderFactory.js

This factory class provides instances of version control providers based on the specified type. For example:

* Returns an instance of Octokit for GitHub.
* Throws an error for unsupported version control systems.

### src/services/versionControl/versionControlManager/versionControlFactory.js

This factory class creates instances of version control managers based on the specified type. For example:

* Returns an instance of GitHub for GitHub-based version control.
* Throws an error for unsupported version control systems.

src/services/versionControl/dataSanitization.js

This utility module provides functions to sanitize configuration data before storing it in the version control system. It includes:

* removeIgnoredFields(): Removes specified fields from an object.
* cleanEmailResponse(): Cleans unnecessary fields from email configuration responses.
* cleanResponse(): Cleans unnecessary fields from general configuration responses.

### src/services/versionControl/utils.js

This utility module provides helper functions for version control operations. It includes:

* createOptions(): Creates options for version control operations.
* extractConsentIdsAndLanguages(): Extracts consent IDs and languages from preferences.
* generateFileObjects(): Generates file objects from configuration data.
* skipForChildSite(): Determines whether a file can be copied for a child site.

### src/routes/version-control/version-control.styles.js

This file contains the styles for the Version Control page. It defines the CSS-in-JS styles used in the VersionControlComponent to ensure consistent design and layout.

### src/services/versionControl/cdcService.js

This service interacts with the CDC to fetch and apply configurations. It includes:

* Fetching Configurations: Retrieves configurations such as schemas, policies, and consents from the CDC.
* Applying Configurations: Applies configurations from a commit to CDC.
* Error Handling: Logs and handles errors during configuration operations.

### cypress/component/<a href="http://component_site_deployer_tests.cy">componentSiteDeployerTests.cy</a>.js
Cypress file with Site Deployer component tests implementation.



### cypress/e2e/s<a href="http://e2e_site_deployer_tests.cy">iteDeployerTests.cy</a>.js
Cypress file with Site Deployer end-to-end tests implementation.



### cypress/e2e/<a href="http://e2e_site_deployer_tests.cy">e2eFullTesting.cy</a>.js
This cypress file is used to demonstrate all the features that were built.
To run this file, first you will need to comment the line '*excludeSpecPattern : ['cypress/e2e/e2e_full_testing.cy.js']* ' that is in located on the file *cypress.config.js* on the root of project.

![CypressConfigFile](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/CypressConfigFile.png)

This will enable you to run the cypress spec when you run the command *npm run cypress:open*

The next step is adding your gigya credentials on the .env file.

![EnvFile](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/EnvFile.png)

The credentials will be used to log-in on gigya when you run the tests.
After the credentials are inserted on gigya during the test, there will be the need to insert an authentication code that will be send to the user that matches the credentials, this is required to continue the testing. 

![AutenticationGigya](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/AutenticationGigya.png)


The flow that will be tested in this file is:
Creating a Site using *Site Deployer:*

![CreateSiteSiteDeployer](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/CreateSiteSiteDeployer.png)

Exporting and importing templates from *Email Templates*:

![ImportEmailTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/ImportEmailTemplates.png)

Exporting and importing templates from *SMS Templates*:

![ImportSMSTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/ImportSMSTemplates.png)

  Lastly, deleting the site that was created for testing purposes

![DeleteSites](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/DeleteSites.png)


### cypress/e2e/e<a href="http://e2e_site_deployer_tests.cy">mailTemplatesTests.cy</a>.js
Cypress file with Email templates end-to-end tests implementation.

### cypress/e2e/<a href="http://e2e_site_deployer_tests.cy">smsTemplatesTests.cy</a>.js
Cypress file with SMS templates end-to-end tests implementation.

### cypress/e2e/copyConfigifurationExtended<a href="http://e2e_site_deployer_tests.cy">Tests.cy</a>.js
Cypress file with copy configuration extended tests implementation.

### src/i18n.js
File where the react-18next (<a href="https://react.i18next.com/">https://react.i18next.com/</a>) internationalisation library is configured

### src/locales/en/translation.json
File that stores the key-value pairs for the english translated strings, used as the default idiom.




# Automated Tests
 These are all the automated tests that are in the file `e2e_full_testing.cy.js`:

Site Deployer:
* Single parent site Creation with the name *e2e_testing*
* Validate if it was a success

Email Templates:
* Exporting and importing the default email templates
* Validate if the import was successful
* Importing email templates with more languages on *Account Deletion Confirmation*
*Validate if the import was successful and validate if the new languages were imported correctly

SMS Templates:
* Exporting and importing the default SMS templates
* Validate if the import was successful
* Importing SMS templates with more languages on *OTP*
* Validate if the import was successful and validate if the new languages were imported correctly




# Services
The services layer is decoupled from the UI layer and contains the business logic of the different services. It is also responsible for interacting with the Gigya's rest API server.


### Prettier
The prettier is responsible for formatting the code that is inside the UI Builder, on the Javascript tab.
There is two buttons that split the functionality of the prettier service.
When the user is on the UI Builder tab there is a button that is named "Prettify All Screen-Sets’ Javascript.", when the user presses that button the Javascript inside all the Screen-Sets will be formatted, showing a success popUp with a list of all the screen-sets that contain javascript and were prettified.
When the user enters a specific screen-set the button will change it's name to "Prettify Javascript", and when clicked it will format only the Javascript inside that screen-set.
If there is no Javascript on this screen-set, a popUp will show the user that there were no changes in the Javascript.

#### PrettierFormatter
The PrettierFormatter class is responsible for formatting the code inside a screen-set using prettier.

It has a public method that receives all the screen-sets given the apikey the site the user is currently, and if the user is inside a screen-set, the method will also receive the screen-set he is currently in.


### Site Deployer
The site deployer service is responsible for handling the site-related features, e.g. site creation, site removal, and site configuration.


#### Architecture
![Site DeployerArchitectureToolkit](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/Site%20DeployerArchitectureToolkit.png)


#### Site Manager
The *Site Manager* class is the service facade, that serves all the calls from the UI.

It has a *public* method "create" that creates an entire site hierarchy. This method receives, as an argument, an object with a json payload explained in the next section.

It returns a list of responses, one for each site creation. Each response list item is a gigya's response, for more details see gigya's documentation for *admin.createSite* endpoint.

The *Site Manager* will try to create all the sites' hierarchies, provided in the argument, but if one site creation fails the request stops and all the sites that were already created will be deleted.

Each response contains a boolean attribute called "deleted" that will have the value *true* if the correspondent site was rollbacked and deleted and *false* otherwise.

Each response also contains a string attribute called "siteUiId" that will contains the request id, so each response can be linked to each request and a string attribute called "endpoint" that will have the gigya's endpoint name that was called, so similar responses can be linked to the each operation. 


##### Create argument payload
![SiteManagerPayload](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SiteManagerPayload.png)

The json payload contains an array of sites to be created and some authentication/identification attributes: partner id is the identifier of the partner where the sites will be created; the userKey and secret are the data used to perform the authentication to use the gigya's rest API. These attributes are mandatory.

Each sites array instance contains the information of the parent site (baseDomain, description, dataCenter and *tempId*) and also a list of child sites, each one containing the same information as the parent site. All these attributes are mandatory to be provided, except *description* and *tempId*.

The attribute *tempId* is a request id generated by the UI, it will be used to link a response to each request.
The data center attribute can have one of the following values: *au1* (Australia), *eu1* (Europe) and *us1 *(United States).


##### Delete sites
The delete functionality receives a list of the target sites' identifiers to be deleted.

For each target site, will be retrieved his configuration to get his data center and site members using gigya *admin.getSiteConfig*, then using his data center will be called gigya endpoint *admin.deleteSite for the first time to get the delete token and a second time to delete the site. *The site members are deleted first and then the parent site.

Will be returned a list of responses for each attempt to delete a site.


#### Site
The *Site* class performs an operation on a site, e.g creation or removal and returns the operation response to the "Site Manager" to group and track for each request.


#### Site Configurator
The *Site Configurator* class configures a site, e.g. connects a child site to a parent site to create a site hierarchy or get site's configurations.



### Gigya Client
The client module is responsible to use the gigya's rest API. All the requests are made using this module.
It corresponds to the yellow box on the architecture diagram.


### Email Templates
The email templates service is responsible to export all the email templates and create a zip file for the user to download.

The zip file will have a directory for each email template that will contain an html file for each template language. If an email template is not created for any language an empty directory is created inside the zip file, during the export, to make it easy for an user to import several new templates, the user just needs to add one or more html files inside that empty directory.

The following image shows an example of the content of the zip file:

<img width="267" alt="Screenshot 2023-11-15 at 14 04 41" src="https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/139251295/13e5a24a-7f2d-418e-a6b1-ee8eeda0f6ad">


The email templates service is also responsible for importing all the email templates from a zip file uploaded by the user.

Additionally, the email templates are validated to the check if they are syntactically well-formed, during the import.

A common use case for this service is when a user needs to change or add a sentence in several template files for a specific language, it can export all the templates, unzip them, find and replace the sentence on the files of the language, zip the root directory and import the zip file; instead of using the UI to navigate to each template, find the sentence to change, change it and then save it.


#### Architecture
![emailTemplatesArchitecture](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/emailTemplatesArchitecture.png)


#### Email Manager
The *Email Manager* class is the service facade, that serves all the calls from the UI.

It has a *public* method "export" that exports all email templates of a site. This method receives, as an argument, an api key that references a site.

It returns a rejected promise with the gigya server response in case of an error or otherwise a zip stream of data containing all the templates.

The zip stream contains a directory for each email template; each directory contains an html file for each language supported by the template.
When exporting all the templates will be exported, there is no option to export partial content.

It has a *public* method "import" that imports all email templates of a site. This method receives, as an argument, an api key that references a site and a zip file content.

It returns a rejected promise with the errors related with the import of the email templates, or a list of the gigya server response for each email template imported. The user will have the option to proceed with the import even in the presence of syntactic errors on the templates or to cancel the operation to fix the "errors".

It has a public method "validateEmailTemplates" that parses the email templates searching for syntactic errors. It returns a rejected promise with the parsing errors of the email templates, or a resolved promise indicating no errors.

When importing, the templates inside the zip file will be imported, existing templates that are not in the zip file will not be modified. To delete a template language it's necessary to add an empty language file inside the imported zip.


#### Email Template Name Translator
The *EmailTemplateNameTranslator* class translates the templates internal names, used by gigya, to the names that can be seen in the UI, to allow the user to easily identify them. The templates' internal names are translated to the following names:


![EmailTemplateEmailList](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/EmailTemplateEmailList.png)

It also translates the template's name, that can be seen in the UI, to the template's internal name used by gigya.


#### Email
The Email class is the gigya client to get and set all the email templates of a site.



### Zip Manager
The *ZipManager* class is responsible to compress/uncompress the email templates language files into/from zip format.



### XmlValidator
The *XmlValidator* class is responsible to validate the xml/html syntax of the email templates.



### SMS Templates
The SMS templates service is responsible to export and import all the SMS templates of a site.

When exporting all the templates will be exported, there is no option to export partial content.

When exporting will be created a zip file for the user to download. The zip file will have a directory for each SMS template that will contain a txt file for each template language. If an SMS template is not created for any language an empty directory is created inside the zip file, during the export, to make it easy for an user to import several new templates, the user just needs to add one or more txt files inside that empty directory.

The following image shows an example of the content of the zip file:

    <ri:attachment ri:filename="image2022-12-23_11-6-50.png"/>

When importing, all the templates inside the zip file will be imported, and existing templates that are not in the zip file will be removed.


#### Architecture
![SmsTemplatesArchitecture](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/SmsTemplatesArchitecture.png)


#### SMS Manager
The *SMS Manager* class is the service facade, that serves all the calls from the UI.

It has a *public* method "export" that exports all SMS templates of a site. This method receives, as an argument, an api key that references a site.

It returns a rejected promise with the gigya server response in case of an error or otherwise a zip stream of data containing all the templates.

The zip stream contains a directory for each template group: Two Factor Authentication (tfa) and One Time Password (otp); each directory contains another directory for each template subgroup: Global Default Content and Country Specific Content; Each template subgroup directory contains a txt file for each language supported by the template.

The files have the following name pattern:

  * language_code - is the code of the language, e.g: 'en', 'de'
  * .default - is optional in the pattern, when appears on the file name it means that language will be chosen as the default language for the template group. **Note:** One file per template sub-group must be selected as the default language. E.g. 'en.default.txt'

It has a *public* method "import" that imports all SMS templates of a site at once. This method receives, as an argument, an api key that references a site and a zip file content.

It returns a promise with the gigya server response.

#### SMS
The *SMS* class is the gigya client to get and set all the SMS templates of a site.


### Copy Configuration Extended
The copy configuration extended service is an extension to the already existing gygia's copy configuration feature. It copies the same data and more.


#### Architecture

![CopyConfigArchitecture](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/Technical_Documentation/CopyConfigArchitecture.png)


#### Config Manager
The *ConfigManager* class is the service facade, that serves all the calls from the UI.

This class can copy several properties from a source site to a list of destination sites. The user can select which properties to copy.
It contains a list of configuration classes that know how to copy several site's properties.

It has a *public* method "getConfiguration" that reads the "copiable" properties from the source site and returns a structure with the existing properties. This structure is used by the UI to draw the checkboxes tree, to allow the user to choose which properties wants to copy.
It has a *public* method "copy" that calls the configuration classes to copy the properties they are responsible for, for each destination api key. This method also receives as an argument a structure with the properties selected by the user in the checkboxes tree, only those properties will be copied by the configuration classes.

It has a *public* method "getSiteInformation" that retrieves the information of a site according to gygia's endpoint admin.getSiteConfig.


#### Schema
The *Schema* class handles the copy of the schema related data. It copies the properties of the following objects:

  * dataSchema - all properties, except the property subType.
  * profileSchema - all properties, except any allowNull and any dynamicSchema. Also is not copied the properties fields.gender.format and fields.lastLoginLocation.coordinates.*.type.
  * subscriptionsSchema - all properties
  * internalSchema - all properties
  * addressesSchema - all properties

It has a *public* method "copy" that copies the schema data for a destination api key. This method receives an argument that can filter the data to be copied.


#### Screen Sets
The *ScreenSet* class handles the copy of the screen sets related data. It copies the following properties of a screen set:
* screenSetID
* html
* css
* javascript
* translations
* metadata

It has a *public* method "copy" that copies the screen set data for a destination api key. This method receives an argument that can filter the data to be copied.


#### Policies
The Policy class handles the copy of the policies related data. It copies the properties of the following objects:
  * registration
  * gigyaPlugins
  * accountOptions
  * passwordComplexity
  * emailVerification
  * emailNotifications
  * passwordReset
  * profilePhoto
  * security - except the properties accountLockout, captcha and ipLockout
  * twoFactorAuth
  * federation

  It has a public method "copy" that copies the policies data for a destination api key. This method receives an argument that can filter the data to be copied.


#### Social Identities
The *Social* class handles the copy of all social identities related data.

It has a *public* method "copy" that copies the social identities data for a destination api key. This method receives an argument that can filter the data to be copied.


#### Emails
The *EmailConfiguration* class handles the copy of the email templates related data. It copies the properties of the following objects:
* codeVerification
* emailNotifications
* emailVerification
* magicLink
* preferencesCenter  
* doubleOptIn
* passwordReset  
* twoFactorAuth - except providers property when copying for a child site
* impossibleTraveler
  
It has a *public* method "copy" that copies the email templates' data, one by one, for a destination api key. This method receives an argument that can filter the data to be copied.


#### SMS
The *SmsConfiguration* class handles the copy of the SMS templates related data.
It has a *public* method "copy" that copies the SMS templates' data, in one step, for a destination api key. This method receives an argument that can filter the data to be copied.


#### Web SDK
The *WebSdk* class handles the copy of the web SDK related data.
It has a *public* method "copy" that copies the web SDK data for a destination api key. This method receives an argument that can filter the data to be copied.


#### Consents
The *ConsentConfiguration* class handles the copy of the consent statements and the legal statements related data.
It has a *public* method "copy" that copies the consents data, one by one, for a destination api key. This method receives an argument that can filter the data to be copied.

When copying the consent statement to a parent site all the data is copied; but when copying the consent to a child site only the property *isActive* can be copied if the consent already exists on its parent site otherwise a warning will be returned because it's not possible to change consents on a child site if it do not exists on its parent. 

When copying the legal statement to a parent site all the data is copied, except the statements with the status *Historic*; no legal statements are copied to child sites. 

Copying consents using copy configuration extended only works with the new consent solution.

#### Communication topics
The *Communication* class handles the copy of the channels and topics related data.

It has a *public* method "copy" that copies the communication data, one by one, for a destination api key. This method receives an argument that can filter the data to be copied.

When copying the channels to a parent site all the data is copied; no channels are copied to a child site. 

When copying the topics to a parent site all the data is copied, but when copying the topics to a child site no data is copied.
 

#### Webhooks
The *Webhook* class handles the copy of the webhooks related data.
It has a *public* method "copy" that copies the webhook's data, one by one, for a destination api key. This method receives an argument that can filter the webhooks to be copied.


#### Extensions
The *Extension* class handles the copy of the extensions related data.

It has a *public* method "copy" that copies the extension's data, one by one, for a destination api key. This method receives an argument that can filter the extensions to be copied.

When copying an extension to a parent site all the data is copied; but when copying an extension to a child site only the properties *enabled* and *extensionFuncUrl* can be copied. 


#### Dataflows
The *Dataflow* class handles the copy of the dataflows related data.

It has a *public* method "copy" that copies the dataflow's data (published and draft), one by one, for a destination api key. This method receives an argument that can filter the dataflows to be copied and, optionally, for each dataflow a list of pairs containing a variable name and value.

This feature supports the existence of variables in a dataflow. Any name that appears in the source site dataflow, between the symbols '{{' and '}}', will be treated as a variable.

During the copy, when a variable is detected its placeholder is replaced with the variable's value. It's possible to copy a dataflow template to several destination sites and each one will have its specific values.


#### Rule Based Authentication
The *Rba* class handles the copy of the rule based authentication related data.

It has a *public* method "copy" that copies the rule based authentication data, for a destination api key that corresponds to a parent site. It is not possible to copy rule based authentication data to a child site.
This data is composed by 3 parts:
* Account Takeover Protection - Obtained from the method accounts.rba.riskAssessment.getConfig
* Unknown Location Notification - Obtained from the method accounts.getPolicies, it is used the property security.sendUnknownLocationNotification of the response
* RBA Rules and Settings - Obtained from the method accounts.rba.getPolicy

The copy is done sending a separate request for each data part.
This method receives an argument that can filter the rule based authentication data to be copied.


#### Recaptcha 

The RecaptchaConfiguration class is responsible for managing the copying of reCAPTCHA-related data between sites.

The copy method is designed to copy reCAPTCHA configurations from one site (parent site) to another.

The data copied is divided into three main parts:
1. reCAPTCHA Configuration:
    * This part of the data is obtained using the admin.captcha.getConfig method. The configuration defines how reCAPTCHA is enabled and set up on the parent site.
2. Security and Registration Policies:
    * These policies are retrieved using the accounts.getPolicies method. Specifically, the method retrieves security configurations such as CAPTCHA enforcement during registration and security questions.
3. Risk Providers Configuration:
    * This data is obtained using the admin.riskProviders.getConfig method. It deals with providers that assess the security risks associated with the site, allowing the configuration of external providers for enhanced risk assessment.

Each of these data parts is copied separately to the target site via individual API requests.

Example of Copy Operations:
* reCAPTCHA Config: The reCAPTCHA settings (like API keys, secret, and configuration details) are copied from the source site to the destination using admin.captcha.setConfig.
* Security Policies: Policies related to CAPTCHA enforcement and other registration-related security settings are set on the target site using accounts.setPolicies.
* Risk Providers: Configuration for risk providers (such as external services that evaluate risk) is copied using admin.riskProviders.setConfig.


#### Info
The *Info* class reads all the "copiable" properties of a site.
It has a *public* method "get" that calls all the configuration classes to read the "copiable" properties they are responsible for and returns a structure with the existing properties. This structure will be used by the UI to generate the configurations checkboxes tree.


### Import Data

The Import Data is responsible for allowing users to effortlessly generate CSV files based on schema fields for lite or full accounts through a user-friendly interface. Once the CSV is populated with the data to be imported, use the second section of the feature, choose the Azure repository and import accounts based on the CSV file and account type.

#### Deploy And Import

Deploy and import feature is responsible for deploying the pre-built dataflow using the CSV generated previously and stored in your Azure Blob Storage. These dataflows are built to use the CSV, make the necessary transformations and create the accounts in CDC.
Azure Blob Storage serves as the file server for this phase, with plans to incorporate support for additional file servers in future phases. 
The dataflow is fully compatible with CSV file templates from the CDC toolkit, enabling IT administrators to import accounts seamlessly without requiring coding. Data must adhere to the formatting specifications outlined by CDC for successful integration.

##### Dataflow for Full Account Creation in CDC from CSV File

This will outline the dataflow designed for importing Full Accounts into a CDC (Customer Data Cloud) system. The solution reads CSV files from a File Server, processes the data, and upsert Full Accounts in the CDC system using the accounts.importFullAccount endpoint.

Steps:
<details>
<summary> Read CSV files stored on Azure Blob Storage. </summary>

##### Ingest File from Azure Blob Storage
* Step ID: azure.blob.
* Type: datasource.read.azure.blob.
* Purpose: Reads CSV files containing account data from Azure Blob Storage.
* Parameters:	
        * accountName: Azure Storage account name.
	* accountKey: Securely stored access key.
	* container: Storage container name.
	* fileNameRegex: Regex to match relevant CSV files.
	* blobPrefix: Blob path prefix.

* Output: Pass the blob to the file parsing step.
</details>
<details>
<summary> Transform the raw data into CDC-compatible structures. </summary>

##### Parse CSV File
* Step ID: file.parse.dsv
* Type: file.parse.dsv
* Purpose: Reads CSV files containing account data from Azure Blob Storage.
* Parameters:	
        * columnSeparator
	* fileCharset: UTF-8.
	* inferTypes: false
	* Gigya.importaccount writer doesn’t support internal, address and custom identifiers as of Nov’24. So, a separate set account is used to update it after the import account.
	* log responses

* Error Handling: Redirect errored records to error handling steps.
</details>
<details>
<summary> Check for existing accounts in CDC using unique identifier UID present in the file. </summary>

##### Subscription Processing

* Step ID: Transform to CDC Structure
* Type: record.evaluate
* Logic: A custom script transforms incoming data into CDC-compatible objects.
* Output: Prepared records.
* Key Functionalities:	
        * Takes structured input and builds nested objects dynamically based on property paths
	* Uses helper functions (buildNestedObject, mergeDeep) to handle nested data and array transformations.
	* Outputs transformed payload for further processing.

</details>
<details>
<summary> Create or update accounts as needed. </summary>

##### Login ID Processing

* Type: record.evaluate
* Purpose:	
      *	Process login identifiers within the record payload.
      *	This step ensures that login identifiers are extracted, validated, and logged for further processing.
* Script:
      *	Parses login identifiers in the record.
      *	Returns an updated record object.



</details>
<details>
<summary>  Throw error if the match is not found for the UID. </summary>

##### If UID is [Not] Present

* Type: conditional.branch
* Purpose:	
      *	Evaluate if the record contains a UID (Unique Identifier).
      * Direct processing to appropriate steps based on the presence of the UID.

* Parameters:
      *	Condition:
        * Checks if the field UID exists and is not null in the current record payload.
      * If true:
        * Next Step(s):
        * Performs Account lookup.
      * If false:
        * Next Step(s): 
        * Generates UID using Handle UID step.
* Decision Points:
      * Acts as a gateway for bifurcating records based on the presence of UID.

</details>
<details>
<summary> Log and handle errors in account processing. </summary>

##### Handle UID 

* ID: Handle UID
* Type: record.evaluate
* Purpose: Ensures that each record is assigned a unique identifier (UID).
* Key Functionalities:	
       * Generates a UID if absent, using a custom hashing mechanism.
       * Updates the record payload with the UID.
</details>

<details>
<summary> Write failed records to an error file. </summary>

##### Error Handling 
* Error File Creation
  * Step ID: Error File
  * Write invalid records to a CSV file for debugging.
* Azure Blob Writing
   * Step ID: Write to Azure Blobs
   * Save the error file to Azure Blob Storage for later analysis.
</details>

<details>
<summary> Save successful or errored records to designated storage. </summary> 

##### Account Creation/Update

* Step ID: gigya.importaccount
* Type: datasource.write.gigya.importaccount
* Logic:
  * Use the upsert import policy for creation or update.
  * Gigya.importaccount writer doesn’t support internal, address and custom identifiers as of Nov’24. So, a separate set account is used to update it after the import account.
  * Log responses.
  * Error Handling: Redirect errored records to error handling steps.
</details>

##### Dataflow for Lite Account Creation in CDC from CSV File
This will outline the dataflow designed for importing Lite Accounts into a CDC (Customer Data Cloud) system. The solution reads CSV files from an Azure File Server, processes the data, and creates Lite Accounts in the CDC system using the accounts.importLiteAccount endpoint.

Steps:
<details>
<summary> JSON files containing Lite Account details are hosted on a file server.</summary>

##### Azure Blob Storage Read
* Action: Reads the CSV files matching the specified regex pattern from Azure Blob Storage.
* Params:
  * accountName: Azure account name.
  * accountKey: Authentication key.
  * container: Azure Blob container name.
  * fileNameRegex: Regular expression for matching file names.

</details>
<details>
<summary> The CDC solution retrieves the files based on a predefined schedule or event trigger.</summary>

##### Parse CSV

* Action: Parses the CSV file.
* Params:
  * columnSeparator: ,.
  * fileCharset: UTF-8.

</details>
<details>
<summary> Validate the JSON structure and required fields to ensure completeness.</summary>

##### Transform to CDC Structure

* Action: Transforms the parsed records to match the CDC schema.
* Logic:
  * Recursive function processes keys and builds nested objects if required.
  * Ensures keys and values conform to CDC's expected structure.

</details>
<details>
<summary> Map the Lite Account attributes from the JSON file to the CDC platform schema. </summary>

##### Subscription Processing

* ID: Subscriptions
* Type: record.evaluate
* Purpose: Processes subscription details for records, ensuring subscription status and metadata are updated.
* Key Functionalities:
  * Transforms input subscription objects by adding isSubscribed flags based on conditions.

</details>

<details>
<summary> Create a new Lite Account if it does not exist in the CDC platform.</summary> 

##### Build Payload

* Action: Constructs a JSON payload for each input parameter for the accounts.importLiteAccount API.
* Payload Fields:
  * email: Extracted from the profile.email field.
  * profile: User profile data.
  * data: Custom user data.
  * subscriptions: Subscription preferences.
  * context: Additional contextual data, if present.


</details>

<details>
<summary> Update existing Lite Account records (identified by email) with changes from the JSON file.</summary> 

##### Api Call to CDC

* API Endpoint: accounts.importLiteAccount.
* Concurrency: Supports up to 10 concurrent API connections.
* Params Mapping:
  * Dynamically maps source fields to API parameters (e.g., email, profile, etc.).
* Purpose: Create/ Update lite account in CDC.

##### Success and Error Handling

* Success Records:
  * Transformed into a CSV file named Success_importLiteAccount_${now}.csv.
  * Stored back into Azure Blob Storage.
* Error Records:
  * Captured into a CSV file named Error_LiteAccount_Upload_${now}.csv.
  * Contains details for troubleshooting.
  * Stored in Azure Blob Storage.

</details>
<details>
<summary> Log errors encountered during ingestion, validation, or upsert operations.</summary> 

##### Logging

* Logs:
  * Import request and response for success and failure scenarios.
  * Transformations and intermediate steps for debugging.

</details>

### Version Control

The version control service enables to manage and track CDC configuration changes using Github. Any changes made on the features of the Gigya product are recorded and backed up on the github by creating a branch with the apikey of the specific site and that way the user can then revert to the previous changes or can create more backups with the changes made in Gigya.
It backs up all the features that are already being copied or used in the copy configuration feature.

#### Version Control Manager

The Version Control Manager class is an interface that servers all the calls related to the version control tool that the user decides to use (ex: Github, bitbucket...).

The class is responsible for the calls, read/write made to the version control that are used to connect the data that comes from the CDC and vice-versa.

The method validateVersionControlCredentials() is responsible checking if the user is authenticated in the respected version control, meaning it will check the owner, the developer key for that version control and if the repository exists.
After the user passes that verification the method getCommits(apiKey) will read the commits that exits in the repository. If there are none, a message will be displayed saying that there are no commits, if they exist the commits will be displayed in a table with the time and message of the commit with a button for the user to revert to the previous version of that commit.
When the user decides to create a backup, the public method storeCdcDataInVersionControl will create a branch with the site apikey as the branch name and will check the changes made by the user, if it's the first commit it will backup all the features if not it will only backup the features that suffered changes by the user.

##### Features that are being backed up on the Version Control

* WebSdk
* Dataflow
* Emails
* Policies
* Rba
* RiskAssessment
* Schema
* ScreenSets
* Sms
* Channel
* Topic
* Webhook
* Consent
* Social
* Recaptcha

Backup Process

1. Fetch Configurations:
* The system retrieves the current configurations from CDC using the fetchCDCConfigs method.

2. Prepare Files:
* The configurations are converted into JSON files and sanitized to remove unnecessary fields.

3. Commit to GitHub:
* The files are committed to the GitHub repository with a user-defined commit message.

Revert Process

1. Select Commit:
* The user selects a specific commit from the GitHub repository.

2. Fetch Files:
* The system retrieves the files from the selected commit using the getCommitFiles method.

3. Apply Configurations:
* The configurations are applied to CDC using the applyCommitConfig method.

Error Handling

* Validation Errors: The system validates the GitHub credentials and repository details before performing any operations.

* Commit Errors: If an error occurs during the commit process, the system logs the error and provides detailed feedback to the user.

* Revert Errors: If an error occurs during the revert process, the system logs the error and provides detailed feedback to the user.

### Site Finder Paginated

The Site Finder Paginated service is responsible to get all the sites the user have access to. The user can have access to a big number of sites, so this service will get them in pages, a portion of data each time.

It has a *public* method "getFirstPage" that will read all the partners the user have access to and returns the first page of data.
It has a *public* method "getNextPage" that will read the next page of data. This method should be called successively until it returns undefined, which means all the data was read.

The service will keep track of the data already returned to know how to read the next page.


 

### Tracker
The Tracker module is responsible for collecting anonymous usage data. It uses the `@sap_oss/automated-usage-tracking-tool` library to track various features within the application.

#### How It Works

1. **Tracker Initialization**: The tracker is initialized based on the environment variables specified in the `.env` file.
2. **Consent Confirmation**: Upon loading the application, a consent confirmation is requested from the user. This is done with the `requestConsentConfirmation` method. The tracker will show a message requesting consent, where the user needs to press a button to confirm.
3. **Usage Tracking**: The tracker provides a `trackUsage` method, which is used throughout the app to track the usage of specific features.

#### Affected Files

- `/src/lib/tracker.js`: Contains the core logic to integrate the automated usage tracking tool, including initialization, consent confirmation request, and usage tracking functions.
- `/src/App.js`: The initial call for consent confirmation is included in the App component.
- **Usage Throughout the Application**: Calls to the `trackUsage` function are used in various components to track feature usage.
- `.release-it.json`: The `REACT_APP_RELEASE_BUILD=true` variable was added to the release-it configuration to enable API key switching during the build phase.

#### Usage Example

The `trackUsage` function is used throughout different parts of the code to track feature usage. Ensure it is called as shown in the example below:

```javascript
import { trackUsage } from './lib/tracker';

// ... in some feature file
await trackUsage({ featureName: <your-feature-name> });
```
#### API Key and Data Center Switching

Because the tracker is initialized based on the environment settings, it requires API keys and data center configurations specified in the `.env` file. The application reads different keys and data centers based on whether it is in production or development mode.

In addition, the API keys and data center required for the tracker will be changed automatically when releasing a new version. The release script will set a build-time environment variable (`REACT_APP_RELEASE_BUILD`), which will automatically use the production API key and data center for the build. Other builds, where this environment variable is not set, will use the development API key and data center.

#### Configuration

Create or update the `.env` file with the following variables for the configurations:

```plaintext
# Configuration for Development
REACT_APP_TRACKER_API_KEY_DEV=<your-development-api-key>
REACT_APP_TRACKER_DATA_CENTER_DEV=<your-development-data-center>

# Configuration for Production
REACT_APP_TRACKER_API_KEY_PROD=<your-production-api-key>
REACT_APP_TRACKER_DATA_CENTER_PROD=<your-production-data-center>
```




## Application release
To release a new application version was decided that, as pre-requisite, the code should be committed on the dev branch, then do a PR so that the main branch is updated with the latest changes.
The first step is to remove the main branch protection to allow the release to go through, to do that:

1. Click on the "Settings" option next to the "Insights".
2. Go to the "Branches" option and edit the "main" branch
3. Check the option "Require a pull request before merging" and verify that it's not checked.
4. Save the changes

To start the release process the user should have a GITHUB_TOKEN, to create one follow these steps (if the user already has one he can skip the step):

1. Go to your github.com account
2. Click on the account avatar and go to the "Settings" option
3. Click on the last option "Developer Settings"
4. Click on the "Personal access tokens" and choose "Tokens (classic)"
5. Select the "Generate new token" dropBox and select the "Generate new token (classic)" option
6. Select the expiration date of the token and select the "repo" checkBox then hit the "Generate Token" button
7. Copy the Github token and open a terminal window to write "export GITHUB_TOKEN=<GITHUB_TOKEN>" if you are using a windows OS change the export to set so that the command is like this "set GITHUB_TOKEN=<GITHUB_TOKEN>"
8. To check if the GITHUB_TOKEN is properly set write on the terminal window "echo $GITHUB_TOKEN"

After you check that the GITHUB_TOKEN is properly set, checkout the main branch and execute the following command:
<pre>npm run release -- &lt;version&gt;</pre>
Where &lt;version&gt; can have one of the following values:

* major - it will increment the version to the next major version. E.g. if the current version has the value "1.2.3", using this argument will change the version to "2.0.0"
* minor - it will increment the version to the next minor version. E.g. if the current version has the value "1.2.3", using this argument will change the version to "1.3.0"
* patch - it will increment the version to the next patch version. E.g. if the current version has the value "1.2.3", using this argument will change the version to "1.2.4"
* "5.6.7" - it will set the version to the number provided. 

The release process will perform the following steps:

* execute eslint code analysis
* execute unit tests
* set the new version on package.json, package-lock.json and manifest files
* execute a new build
* zip the build folder
* commit the changes on git hub
* create a git hub tag with the version as name
* push the data to the git hub
* create a release on the git hub and upload the release assets

If a step fails, for example due to a unit test not passing, the process stops and all the changes are reverted.
If the process executes successfully should be seen a message on the terminal window like the following one:
<pre class="p1">echo Successfully released sap-customer-data-cloud-toolkit v1.0.1 to cx-servicesautomation/cdc-tools-chrome-extension.</pre>
<p class="p1">
  <span class="s1">Additionally, the new release should appear on <a href="https://github.com/SAP/sap-customer-data-cloud-toolkit/releases/" rel="nofollow">https://github.com/SAP/sap-customer-data-cloud-toolkit/releases/</a>
  


> Note
> Because the "release" npm script interacts with the git hub, it expects the user to have an environment variable
>  `GITHUB_TOKEN`
>  set with the token that the user uses to access the github. The token needs to have the "repo" permissions only.
>        *E.g. export GITHUB_TOKEN="&lt;token_value&gt;"*
   
# Test Release Installation
The steps below describe how to download and install the SAP Customer Data Cloud toolkit Chrome extension.

1. Navigate to the releases page to download the latest release:
[https://github.com/SAP/sap-customer-data-cloud-toolkit/releases/](https://github.com/SAP/sap-customer-data-cloud-toolkit/releases/)

2. Expand the **`Assets`** and click **sap-customer-data-cloud-toolkit-&lt;version&gt;.zip** to download the file

![release](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/Installation/release.png)

3. Unzip the **sap-customer-data-cloud-toolkit-&lt;version&gt;.zip** file
4. Navigate to Google Chrome extensions [chrome://extensions/](https://chrome://extensions/)
5. Enable the **`Developer mode`** by clicking the switch in the top right of the window


![developer_mode](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/Installation/developer_mode.png)


6. If you are already using the SAP Customer Data Cloud toolkit chrome extension then click the
**`Remove`** button; otherwise, ignore this step


![chromeExtension](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/Installation/chromeExtension.png)

7. Click the **`Load unpacked`** button in top left of the window


![ExtensionsLoadUnpacked](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UpgradeChromeExtension/UpgradeChrome_LoadUnpacked.png)

8. Go to the **sap-customer-data-cloud-toolkit-&lt;version&gt;.zip** file in the step 3 and select the **`build`** directory to load the extension


![buildDirectory](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/Installation/buildDirectory.png)

9. Navigate to [https://console.gigya.com/](https://console.gigya.com/) and login, then check if the SAP Customer Data Cloud toolkit Chrome extension was loaded successfully

10. Check if all the features are working properly

11. See if the usage tracker is working and is saved on localStorage.

12.To check, inspect the gigya page, click on the "Application" tab then go to the "LocalStorage" dropbox and click on "https://console.gigya.com" option and see if the "usageTracker" is saved.

