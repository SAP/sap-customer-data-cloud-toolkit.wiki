<h2>Chrome Extension</h2>
<h3>Build</h3>
<h4>scripts/postbuild.js</h4>
<p>Use the Chrome Extension manifest file <code>"/public/manifest.json"</code> to update the <code>"/build/manifest.json"</code> file with the generated script files from <code>"static/js"</code> and <code>"static/css"</code>.</p>
<p>
  <br/>
</p>
<h3>UI Injection</h3>
<p>All functions used to inject the containers and buttons to the SAP Customer Data Cloud Console DOM, as well as managing the browser navigation.</p>
<h4>src/inject/injectMenu.js</h4>
<p>Functions necessary to inject the menu buttons into the SAP Customer Data Cloud Console DOM, as well show them and hide them when depending on the state of the app.</p>
<p>
  <ac:image ac:height="250" ac:thumbnail="true">
    <ri:attachment ri:filename="Screenshot 2022-10-04 at 16.26.56.png"/>
  </ac:image>
</p>
<h4>src/inject/injectAppContainer.js</h4>
<p>Functions necessary to inject the main container for the React app.</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="Screenshot 2022-10-04 at 16.31.57.png"/>
  </ac:image>
</p>
<h4>src/inject/navigation.js</h4>
<p>Functions that watch the browser URL hash and show correct containers based on that information, so that the user can not only use the menu buttons, but also the back and forward buttons of the browser.</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="Screenshot 2022-10-04 at 16.43.03.png"/>
  </ac:image>
</p>
<h4>src/inject/injectTopBarMenuPlaceholder.js</h4>
<p>Functions necessary to inject the placeholder for the menu button on the top bar. The button and popup are injected in React, on the src/App.js file by the element "&lt;CredentialsPopoverButton/&gt;".</p>
<p>
  <ac:image ac:width="650">
    <ri:attachment ri:filename="Screenshot 2022-11-21 at 11.26.54.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h4>UML Diagram</h4>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="inject.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h4>src/App.js</h4>
<p>The entry point for the React componentes.</p>
<h4>UML Diagram</h4>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="src:App.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h2>UI (React)</h2>
<h3>src/routes/site-deployer/site-deployer.component.jsx</h3>
<p>This is the root component to site deployment. It defines the entire page layout and contains all necessary input fields and handler functions to create a sites structure from a template (Create) or manually (Add Parent Site) and buttons to submit it (Save) or clean the structure (Cancel).</p>
<p>In this component the required fields are also checked:</p>
<ul>
  <li>Create button will only be enabled when a Site Domain is set, when a Site Structure is selected and when at least one Data Center is selected.</li>
  <li>Save button will only be enabled when all parent and child sites have a Site Domain set and a Data Center selected. </li>
</ul>
<p>
  <ac:image>
    <ri:attachment ri:filename="image2022-10-14_13-47-37.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h4>Data Center selection</h4>
<p>The data center selection was implemented using a MultiComboBox whose values are populated from the dataCenters global state property.</p>
<p>
  <ac:image ac:width="600">
    <ri:attachment ri:filename="image2022-10-14_13-49-3.png"/>
  </ac:image>
</p>
<p>The supported data centers are specified in the dataCenters.json file.</p>
<p>Different data centers are supported on different consoles. The console <span style="color: rgb(206,145,120);">
    <span style="color: rgb(0,0,0);">"</span>
    <a href="http://console.gigya.com">console.gigya.com</a>
    <span style="color: rgb(0,0,0);">" supports all of them; the console </span>
  </span>
  <span style="color: rgb(206,145,120);">
    <span style="color: rgb(0,0,0);">"</span>
    <a href="http://console.eu2.gigya.com">console.eu2.gigya.com</a>
    <span style="color: rgb(0,0,0);">" only supports the EU data center; finally the console </span>
  </span>
  <span style="color: rgb(206,145,120);">
    <span style="color: rgb(0,0,0);">"</span>
    <a href="http://console.cn1.gigya.com">console.cn1.gigya.com</a>
    <span style="color: rgb(0,0,0);">" only support the CN data center.</span>
  </span>
</p>
<p>
  <br/>
</p>
<h4>Site Structure selection</h4>
<p>The Site Structure selection was implemented using a Dropdown whose values are loaded from the file <span style="color: rgb(0,0,0);">src/redux/siteStructures/siteStructures.json</span> into the Redux siteStructuresSlice that exposes them.</p>
<p>
  <ac:image ac:height="186">
    <ri:attachment ri:filename="image2022-10-14_13-50-17.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h4>UML Diagram</h4>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="image2023-3-17_14-35-17.png"/>
  </ac:image>
</p>
<h3>src/components/sites-table/sites-table.component.jsx</h3>
<p>This component is embedded into the Site Deployer component and consists of a Table that is populated with both Parent and Child row components.</p>
<p>
  <br/>
</p>
<h3>src/components/sites-table-parent-row/sites-table-parent-row.component.jsx</h3>
<p>This component contains the fields that are needed to define a Parent Site in the structure and also the necessary functions to update them, to add Child Sites and to delete the Parent Site with its Child Sites.</p>
<p>To implement these last two features an ActionSheet was introduced:</p>
<p>
  <ac:image ac:height="150" ac:thumbnail="true">
    <ri:attachment ri:filename="image2022-10-14_13-52-8.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h3>src/components/show-hide-child-list-button/show-hide-child-list-button.component.jsx</h3>
<p>This component is used in the sites-table-parent-row component to show/hide its Child Site list using Arrow Buttons:</p>
<p>
  <ac:image ac:height="98">
    <ri:attachment ri:filename="image2022-10-14_13-53-0.png"/>
  </ac:image>
</p>
<p>
  <ac:image ac:height="66">
    <ri:attachment ri:filename="image2022-10-14_13-53-13.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h3>src/components/sites-table-child-row/sites-table-child-row.component.jsx</h3>
<p>This component contains the fields that are needed to define a Child Site in the structure and also the necessary functions to update them and to delete the Child Site.</p>
<p>To implement this feature an ActionSheet was also used:</p>
<p>
  <ac:image ac:height="150" ac:thumbnail="true">
    <ri:attachment ri:filename="image2022-10-14_13-54-50.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h3>src/redux/sites/siteSlice.js</h3>
<p>Used to manage application’s Site Deployer global state and export functions (reducers) to update it.</p>
<p>Also exports the function sitesAsyncThunk where the call to SiteManager create function is performed.</p>
<p>The global state consists in:</p>
<ul>
  <li>A Sites array, the structure that stores the page input values;</li>
  <li>An isLoading boolean property, used to monitor when the creation process is getting executed and show or hide a BusyIndicator accordingly;</li>
  <li>An Error array, that is used to store error messages when they occur;</li>
  <li>A showSuccessDialog boolean property, used to detect when Site Deployment creation occurred without errors and show a success message dialog.</li>
</ul>
<h3>src/redux/dataCenters/dataCentersSlice.js</h3>
<p>Used to store and expose application’s Data Centers global state.</p>
<p>The global state consists in:</p>
<ul>
  <li>A Data Centers array, loaded with the configured data centers stored in the file src/redux/dataCenters/dataCenters.json and filtered by the correspondent Gigya console present in the current hostname.</li>
</ul>
<h3>src/redux/siteStructures/siteStructures.js</h3>
<p>Used to store and expose application’s Site Structures global state.</p>
<p>The global state consists in:</p>
<ul>
  <li>A Site Structures array, loaded with the configured site structures stored in the file src/redux/siteStructures/siteStructures.json.</li>
</ul>
<h3>src/redux/credentials/credentialsSlice.js</h3>
<p>Used to manage application’s Credentials global state and export functions (reducers) to update it.</p>
<p>Also exports the function updateCredentialsAsync that triggers (from the useEffect hook) the update of the state credentials object properties.</p>
<p>The global state consists in:</p>
<ul>
  <li>The Credentials object, that consists of two properties - user key and secret key;</li>
  <li>An isPopUpOpen boolean property, used to detect if the credentials pop up is open for manual credentials input.</li>
</ul>
<h3>src/redux/emails/emailSlice.js</h3>
<p>Used to manage application’s Email templates global state and export functions (reducers) to update it.</p>
<p>Also exports the functions getEmailTemplatesArrayBuffer and sendEmailTemplatesArrayBuffer (called in email-templates-component.jsx and in emails-import-popup.component.jsx respectively) where the call to EmailManager export and import functions are performed.</p>
<p>The global state consists in:</p>
<ul>
  <li>An exportFile property, to store the file that is exported from the EmailManager export function;</li>
  <li>An isLoading boolean property, used to monitor when the creation process is getting executed and show or hide a BusyIndicator accordingly;</li>
  <li>An errors array, used to store import or export errors if the occur;</li>
  <li>An isImportPopupOpen boolean property, used to control the emails-import-popup.component.jsx open/close functionality;</li>
  <li>A showSuccessDialog boolean property, used to control the show success dialog on import.</li>
</ul>
<h3>src/redux/sms/smsSlice.js</h3>
<p>Used to manage application’s SMS templates global state and export functions (reducers) to update it.</p>
<p>Also exports the functions getSmsTemplatesArrayBuffer and sendSmsTemplatesArrayBuffer (called in sms-templates-component.jsx and in sms-import-popup.component.jsx respectively) where the call to SmsManager export and import functions are performed.</p>
<p>The global state consists in:</p>
<ul>
  <li>An exportFile property, to store the file that is exported from the SmsManager export function;</li>
  <li>An isLoading boolean property, used to monitor when the creation process is getting executed and show or hide a BusyIndicator accordingly;</li>
  <li>An errors array, used to store import or export errors if the occur;</li>
  <li>An isImportPopupOpen boolean property, used to control the sms-import-popup.component.jsx open/close functionality;</li>
  <li>A showSuccessDialog boolean property, used to control the show success dialog on import.</li>
</ul>
<h3>src/redux/version/versionSlice.js</h3>
<p>Used to manage application’s version information as global state. Exports the function checkNewVersion, used to update the version information from the back-end.</p>
<p>When a new version is detected, a badge is displayed on the credentials popover button and a message is displayed on the credentials popup.</p>
<h3>src/redux/copyConfigurationExtended/copyConfigurationExtendedSlice.js</h3>
<p>Used to manage application’s copy configuration extended information as global state and export functions (reducers) to update it.</p>
<p>Also exports the functions below that are called in the copyConfigurationExtended component:</p>
<ul>
  <li>getConfigurations and setConfigurations, where ConfiManager getConfigurations and copy functions are performed;</li>
  <li>getAvailableTargetSites, where siteFinderPaginated getFirstPage and getNextPage functions are performed;</li>
  <li>getCurrentSiteInformation and getTargetSiteInformation, where ConfigManager getSiteInformation function is performed.</li>
</ul>
<p>The global state consists in:</p>
<ul>
  <li>A currentSiteApiKey property, that is initialised from the current api key present in the URL when the component loads;</li>
  <li>A configurations array, used to populate the configuration trees and update their checkboxes state;</li>
  <li>An errors array, used to store errors that may occur while getting or copying the configurations;</li>
  <li>An apiCardError, used to store errors related to the getTargetSiteInformation requests;</li>
  <li>An isLoading boolean property, used to monitor when the creation process is getting executed and show or hide a BusyIndicator accordingly;</li>
  <li>A targetSites array, used to store the site api keys to where the configurations should get copied;</li>
  <li>A showSuccessMessage boolean property, used to control the show success dialog on copy;</li>
  <li>An availableTargetSites array, used to store the list with the information of the available target sites used in input suggestions;</li>
  <li>A currentSiteInformation object, that is used to store the api key and base domain of the current site;</li>
  <li>An isTargetInfoLoading boolean property, used to monitor if the the request to obtain information about a target site is getting performed.</li>
</ul>
<h3>src/redux/siteDeployerCopyConfiguration/siteDeployerCopyConfigurationSlice.js</h3>
<p>Used to manage application’s site deployer copy configuration information as global state and export functions (reducers) to update it.</p>
<p>Also exports the functions below that are called in the copyConfigurationDialog component:</p>
<ul>
  <li>getSourceSiteInformation, where ConfigManager getSiteInformation function is performed;</li>
  <li>getSourceSiteConfigurations, where ConfiManager getConfigurations function is performed.</li>
</ul>
<p>The global state consists in:</p>
<ul>
  <li>A sitesConfigurations array, used to populate the configuration trees and update their checkboxes state;</li>
  <li>An isLoading boolean property, used to monitor when the getSourceSiteConfigurations function is getting executed and show or hide a BusyIndicator accordingly;</li>
  <li>An isSourceInfoLoading boolean property, used to monitor when the getSourceSiteInformation function is getting executed and show or hide a BusyIndicator accordingly;</li>
  <li>An errors array, used to store errors that may occur while getting the configurations;</li>
  <li>An apiCardError, used to store errors related to the getSourceSiteInformation requests;</li>
  <li>A siteId string, used to store the id of the site associated to the current configuration setting;</li>
  <li>An edit boolean property, used to identify if the copyConfigurationDialog is being executed in edit mode (i.e., changing an already set configuration);</li>
  <li>An isCopyConfigurationDialogOpen boolean property, used to identify when the copyConfigurationDialog is open or not; </li>
  <li>A sourceSiteAdded boolean property, used to flag when a new source site is selected.</li>
</ul>
<h3>src/redux/targetSiteTooltipIcon/targetSiteTooltipIconSlice.js</h3>
<p>Used to manage application’s target site tooltip icon information as global state and export functions (reducers) to update it.</p>
<p>The global state consists in an isMouseOverIcon boolean property, used to trigger the display of the information popover.</p>
<h3>src/redux/store.js</h3>
<p>Used to configure the reducers exported from all *Slice.js files into the React Redux engine.</p>
<h3>src/components/message-popover-button/message-popover-button.component.jsx</h3>
<p>This component is used to quickly inform the user that an error occurred on a specific Site Deployment creation. It is shown in an additional table column in both sites-table-parent-row and sites-table-child-row components:</p>
<p>
  <ac:image ac:width="600">
    <ri:attachment ri:filename="Screenshot 2022-10-25 at 17.20.54.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>On button click, a ResponsivePopover is shown with the error message details:</p>
<p>
  <ac:image ac:width="540">
    <ri:attachment ri:filename="Screenshot 2022-10-25 at 17.22.11.png"/>
  </ac:image>
</p>
<h3>src/components/message-list-item/message-list-item.component.jsx</h3>
<p>This component is used to show in detail each error that occurred when the user tried to perform a Site Deployment creation:</p>
<p>
  <ac:image ac:width="963">
    <ri:attachment ri:filename="Screenshot 2022-10-25 at 17.26.45.png"/>
  </ac:image>
</p>
<h3>src/components/message-list/message-list.component.jsx</h3>
<p>Used to show a list of message-list-item components with multiple error messages corresponding to all errors that occurred for all Site Deployments. If error with different severities occurred, it is possible to filter the list by severity type.</p>
<h3>src/components/dialog-message-inform/dialog-message-inform.component.jsx</h3>
<p>This component is used to show a success message when Site Deployment creation was successful in the Site Deployer component.</p>
<p>After clicking "Ok", a redirect to the Site Selector page is performed.</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="Screenshot 2022-10-25 at 17.37.04.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>It is also used to show when Email and SMS templates are imported without errors. For Email Templates, the count of the imported templates is also calculated and part of the message:</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="MicrosoftTeams-image (12).png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="Screenshot 2022-12-23 at 14.47.57.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>In the Email Templates tab and in the SMS Templates tab, it is also used to display Import and Export Errors:</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="MicrosoftTeams-image (10).png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="MicrosoftTeams-image (9).png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="Screenshot 2023-01-16 at 09.47.10.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="Screenshot 2023-01-16 at 09.47.27.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>When only some Email templates were imported, the count of the imported templates is also calculated and part of the message:</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="Screenshot 2023-01-16 at 09.46.44.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h3>src/components/dialog-message-confim/dialog-message-confim.component.jsx</h3>
<p>This component is used to display HTML validation erros when importing HTML Email Templates. The user still has the option to continue the import anyway:</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="Screenshot 2023-01-09 at 17.20.52.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h3>src/routes/email-templates/email-templates-component.jsx</h3>
<p>This component is used to define the Email templates Export All and Import All buttons that are injected into the standard SAP Customer Data Cloud Email Templates page.</p>
<p>
  <br/>
</p>
<h4>UML Diagram</h4>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="Email Templates.png"/>
  </ac:image>
</p>
<h3>src/routes/sms-templates/sms-templates-component.jsx</h3>
<p>This component is used to define the SMS templates Export All and Import All buttons that are injected into the standard SAP Customer Data Cloud Email Templates page.</p>
<p>
  <br/>
</p>
<h4>UML Diagram</h4>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="SMS Templates.png"/>
  </ac:image>
</p>
<h3>src/components/emails-import-popup/emails-import-popup.component.jx</h3>
<p>In this component, it was implemented the popup used to select a zip file containing the HTML email templates to import, open when the Import All button is clicked:</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="Screenshot 2022-12-13 at 17.12.47.png"/>
  </ac:image>
</p>
<h3>src/components/sms-import-popup/sms-import-popup.component.jx</h3>
<p>In this component, it was implemented the popup used to select a zip file containing the HTML SMS templates to import, open when the Import All button is clicked:</p>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="Screenshot 2022-12-23 at 14.48.13.png"/>
  </ac:image>
</p>
<h3>src/components/credentials-popover/credentials-popover.component.jsx</h3>
<p>With this component, it is implemented the credentials form where users must input their user key and secret key.</p>
<p>When the app starts, these fields are automatically filled with the user and secret key of the logged user.</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="credentialsPopUp.png"/>
  </ac:image>
</p>
<h3>src/components/credentials-popover-button/credentials-popover-button.component.jsx</h3>
<p>This component consists in a toggle button that opens and closes a responsive popover who wraps the credentials popup component:</p>
<p>
  <br/>
</p>
<p>
  <ac:image ac:width="607">
    <ri:attachment ri:filename="Screenshot 2022-11-21 at 11.26.54.png"/>
  </ac:image>
</p>
<h3>src/components/credentials-error-dialog/credentials-error-dialog.component.jsx</h3>
<p>This component is used to display an error message when the user is performing an action that requires its credentials but these are empty.</p>
<p>It consists of a wrapper for the dialog-message-dialog.component.jsx specifically parametrised to show this particular error case.</p>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="Screenshot 2022-12-21 at 14.48.13.png"/>
  </ac:image>
</p>
<h3>src/components/manual-removal-popup/manual-removal-popup.component.jsx</h3>
<p>This component is used to show a confirmation Popup when the rollback action failed and some sites that were created need to be manually removed.</p>
<p>The popup locks the screen until the user checks the acceptance Checkbox which will enable the Confirm button. On checking the Checkbox, the site list is automatically copied to the clipboard with a Toast getting shown informing that that action was performed.</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="Screenshot 2022-11-07 at 17.23.17.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h3>src/routes/copyConfigurationExtended/copy-configuration-extended.component.jsx</h3>
<p>This is the Copy Configuration Extended page main component.</p>
<p>It consists of a container for displaying the current site information and an input to search for the target api keys, a container to display the configuration trees and their checkboxes and a bar with the Save and Cancel buttons. Also makes available to the user a checkbox to select or unselect all configuration checkboxes:</p>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="Screenshot 2023-03-20 at 17.26.31.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h4>UML Diagram</h4>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="Copy Config Extended.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h3>src/components/configuration-tree/configuration-tree.component.jsx</h3>
<p>This component is used to recursively display a configuration tree and its branches. It is used in the site-configurations.component.jsx.</p>
<h3>src/components/site-configurations/site-configurations.component.jsx</h3>
<p>This component is used to display all configuration trees for a given site. It was meant to be re-used in both copy-configuration-extended.component,jsx and copy-configuration-dialog.component.jsx.</p>
<h3>src/components/search-sites-input/search-sites-input.component.jsx</h3>
<p>This component is used to allow the search for sites. It was meant to be re-used in both copy-configuration-extended.component,jsx and copy-configuration-dialog.component.jsx. In the first component, the input is used to search for target sites to where the source configurations will be copied to. In the second component, the input is used to search for the source site, from where the configurations are going to be copied from to the new site that will be created.</p>
<h3>src/components/target-sites-tooltip-icon/target-sites-tooltip-icon.component.jsx</h3>
<p>Since the list of available target sites may not always be updated with recently created sites, this component was introduced to display an icon with a pop over when hovered on, to inform the user about that. It is re-used in both copy-configuration-extended.component,jsx and copy-configuration-dialog.component.jsx.</p>
<h3>src/components/target-api-key-list/target-api-key-list.component.jsx</h3>
<p>This component is used to display the list of target-api-key-item.components.js. It is re-used in both copy-configuration-extended.component,jsx and copy-configuration-dialog.component.jsx.</p>
<h3>src/components/target-api-key-item/target-api-key-item.component.jsx</h3>
<p>This component is used to display the details of each site obtained with the search-sites-input.component.jsx.</p>
<h3>src/components/copy-configuration-dialog/copy-configuration-dialog.component.jsx</h3>
<p>To integrate the copy configuration feature with the site deployer feature, this component was introduced. It allows the user to select a source site and its configurations so they can be copied to the new site when it is created. It is called in the sites-copy-configuration-button-pannel.component.jsx.</p>
<h3>src/components/sites-copy-configuration-button-pannel/sites-copy-configuration-button-pannel.component.jsx</h3>
<p>To integrate the copy configuration feature with the site deployer feature, this component was introduced. It makes available three new buttons on the sites-table-parent-row.component.jsx and on sites-table-child-row.component.jsx to open the copy-configuration-dialog.component.jsx to create or edit the new sites configurations, and another to dismiss the configurations from the site.</p>
<h3>src/components/dataflow-settings/dataflow-settings.component.jsx</h3>
<p>This component was implemented to allow the definition of new values for Dataflows variables when these are copied both in copy-configuration-extended.component.jsx and in copy-configuration-dialog.component.jsx. This component is rendered in the configuration-tree.component.jsx, when the configuration tree contains a node for a root configuration with at least one of its branches containing an array called "variables" and has its checkbox checked. </p>
<h3>cypress/component/<a href="http://component_site_deployer_tests.cy">componentSiteDeployerTests.cy</a>.js</h3>
<p>Cypress file with Site Deployer component tests implementation.</p>
<h3>cypress/e2e/s<a href="http://e2e_site_deployer_tests.cy">iteDeployerTests.cy</a>.js</h3>
<p>Cypress file with Site Deployer end-to-end tests implementation.</p>
<h3>cypress/e2e/<a href="http://e2e_site_deployer_tests.cy">e2eFullTesting.cy</a>.js</h3>
<p>This cypress file is used to demonstrate all the features that were built.</p>
<p>To run this file, first you will need to comment the line '<em>excludeSpecPattern : ['cypress/e2e/e2e_full_testing.cy.js']</em> ' that is in located on the file <em>cypress.config.js</em> on the root of project.</p>
<p>
  <ac:image ac:height="88">
    <ri:attachment ri:filename="image2023-1-17_13-28-49.png"/>
  </ac:image>
</p>
<p>This will enable you to run the cypress spec when you run the command <em>npm run cypress:open</em>
</p>
<p>The next step is adding your gigya credentials on the .env file.</p>
<p>
  <ac:image ac:height="51" ac:thumbnail="true">
    <ri:attachment ri:filename="image2023-1-16_17-46-57.png"/>
  </ac:image>
</p>
<p>The credentials will be used to log-in on gigya when you run the tests.</p>
<p>After the credentials are inserted on gigya during the test, there will be the need to insert an authentication code that will be send to the user that matches the credentials, this is required to continue the testing. </p>
<p>
  <ac:image ac:height="250" ac:thumbnail="true">
    <ri:attachment ri:filename="image2023-1-17_13-48-7.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>The flow that will be tested in this file is:</p>
<p>Creating a Site using <em>Site Deployer:</em>
</p>
<p>
  <em>
    <ac:image ac:height="250">
      <ri:attachment ri:filename="image2023-1-17_13-54-39.png"/>
    </ac:image>
  </em>
</p>
<p>Exporting and importing templates from <em>Email Templates</em>:</p>
<p>
  <ac:image ac:height="150">
    <ri:attachment ri:filename="image2023-1-17_13-57-52.png"/>
  </ac:image> </p>
<p>
  <br/>
</p>
<p>Exporting and importing templates from <em>SMS Templates</em>:</p>
<p>
  <em>
    <ac:image ac:height="150">
      <ri:attachment ri:filename="image2023-1-17_13-58-37.png"/>
    </ac:image>
  </em>
</p>
<p>
  <br/>
</p>
<p>
  <em>Lastly, deleting the site that was created for testing purposes </em>
</p>
<p>
  <em>
    <ac:image ac:height="150">
      <ri:attachment ri:filename="image2023-1-17_13-59-45.png"/>
    </ac:image>
  </em>
</p>
<p>
  <br/>
</p>
<h3>cypress/e2e/e<a href="http://e2e_site_deployer_tests.cy">mailTemplatesTests.cy</a>.js</h3>
<p>Cypress file with Email templates end-to-end tests implementation.</p>
<h3>cypress/e2e/<a href="http://e2e_site_deployer_tests.cy">smsTemplatesTests.cy</a>.js</h3>
<p>Cypress file with SMS templates end-to-end tests implementation.</p>
<h3>cypress/e2e/copyConfigifurationExtended<a href="http://e2e_site_deployer_tests.cy">Tests.cy</a>.js</h3>
<p>Cypress file with copy configuration extended tests implementation.</p>
<h3>src/i18n.js</h3>
<p>File where the react-18next (<a href="https://react.i18next.com/">https://react.i18next.com/</a>) internationalisation library is configured</p>
<h3>src/locales/en/translation.json</h3>
<p>File that stores the key value pairs for the english translated strings, used as the default idiom.</p>
<p>
  <br/>
</p>
<h2>Automated Tests</h2>
<p>This are all the automated tests that are in the file <em>e2e_full_testing.cy.js</em>:</p>
<p>
  <br/>
</p>
<p>Site Deployer:</p>
<p>    - Single parent site Creation with the name <em>e2e_testing</em>
</p>
<p>
  <em>    - </em>Validate if it was a Success</p>
<p>   </p>
<p>Email Templates:</p>
<p>    - Exporting and importing the default email templates</p>
<p>    - Validate if the import was Successful</p>
<p>    - Importing email templates with more languages on <em>Account Deletion Confirmation</em>
</p>
<p>
  <em>    - </em>Validate if the import was Successful and validate if the new languages were imported correctly </p>
<p>
  <em>  </em>
</p>
<p>SMS Templates:</p>
<p>    - Exporting and importing the default sms templates</p>
<p>    - Validate if the import was Successful</p>
<p>    - Importing sms templates with more languages on <em>OTP</em>
</p>
<p>
  <em>    - Validate if the import was Successful and validate if the new languages were imported correctly</em>
</p>
<p>
  <br/>
</p>
<h2>Services</h2>
<p>The services layer is decoupled from the UI layer and contains the business logic of the different services. It is also responsible to interact with the gigya's rest API server.</p>
<h3>Site Deployer</h3>
<p>The site deployer service is responsible to handle the site related features, e.g. site creation, site removal and site configuration.</p>
<h4>Architecture</h4>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="Site Deployer.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<h4>Site Manager</h4>
<p>The <em>Site Manager</em> class is the service facade, that serves all the calls from the UI.</p>
<p>It has a <em>public</em> method "create" that creates an entire site hierarchy. This method receives, as an argument, an object with a json payload explained in the next section.</p>
<p>It returns a list of responses, one for each site creation. Each response list item is a gigya's response, for more details see gigya's documentation for <em>admin.createSite</em> endpoint.</p>
<p>The <em>Site Manager</em> will try to create all the sites' hierarchies, provided in the argument, but if one site creation fails the request stops and all the sites that were already created will be deleted.</p>
<p>Each response contains a boolean attribute called "deleted" that will have the value <em>true</em> if the correspondent site was rollbacked and deleted and <em>false</em> otherwise.</p>
<p>Each response also contains a string attribute called "siteUiId" that will contains the request id, so each response can be linked to each request and a string attribute called "endpoint" that will have the gigya's endpoint name that was called, so similar responses can be linked to the each operation. </p>
<h5>Create argument payload</h5>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="image2022-10-10_13-24-52.png"/>
  </ac:image>
</p>
<p>The json payload contains an array of sites to be created and some authentication/identification atributes: partner id is the identifier of the partner where the sites will be created; the userKey and secret are the data used to perform the authentication to use the gigya's rest API. These attributes are mandatory.</p>
<p>Each sites array instance contains the information of the parent site (baseDomain, description, dataCenter and <em>tempId</em>) and also a list of child sites, each one containing the same information as the parent site. All these attributes are mandatory to be provided, except <em>description</em> and <em>tempId</em>.</p>
<p>The attribute <em>tempId</em> is a request id generated by the UI, it will be used to link a response to each request.</p>
<p>The data center attribute can have one of the following values: <em>au1</em> (Australia), <em>eu1</em> (Europe) and <em>us1 </em>(United States).</p>
<h5>Delete sites </h5>
<p>The delete functionality receives a list of the target sites' identifiers to be deleted.</p>
<p>For each target site, will be retrieved his configuration to get his data center and site members using gigya <em>admin.getSiteConfig</em>, then using his data center will be called gigya endpoint <em>admin.deleteSite for the first time to get the delete token and a second time to delete the site. </em>The site members are deleted first and then the parent site.</p>
<p>Will be returned a list of responses for each attempt to delete a site.</p>
<h4>
  <span style="color: rgb(0,118,202);">Site</span>
</h4>
<p>The <em>Site</em> class performs an operation on a site, e.g creation or removal and returns the operation response to the "Site Manager" to group and track for each request.</p>
<h4>Site Configurator</h4>
<p>The <em>Site Configurator</em> class configures a site, e.g. connects a child site to a parent site to create a site hierarchy or get site's configurations.</p>
<h3>Gigya Client</h3>
<p>The client module is responsible to use the gigya's rest API. All the requests are made using this module.</p>
<p>It corresponds to the yellow box on the architecture diagram.</p>
<h3>Email Templates</h3>
<p>The email templates service is responsible to export all the email templates and create a zip file for the user to download.</p>
<p>The zip file will have a directory for each email template that will contain an html file for each template language. If an email template is not created for any language an empty directory is created inside the zip file, during the export, to make it easy for an user to import several new templates, the user just needs to add one or more html files inside that empty directory.</p>
<p>The following image shows an example of the content of the zip file:</p>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="image2022-11-25_10-39-36.png"/>
  </ac:image>
</p>
<p>The email templates service is also responsible to import all the email templates from a zip file uploaded by the user.</p>
<p>Additionally the email templates are validated to the check if they are syntactically well formed, during the import.</p>
<p>A common use case for this service is when a user needs to change or add a sentence in several template files for a specific language, it can export all the templates, unzip them, find and replace the sentence on the files of the language, zip the root directory and import the zip file; instead of using the UI to navigate to each template, find the sentence to change, change it and then save it</p>
<h4>Architecture</h4>
<p>
  <ac:structured-macro ac:macro-id="4a36b5a7-6339-4a5b-bbd9-3e8ec25a20eb" ac:name="drawio" ac:schema-version="1">
    <ac:parameter ac:name="border">true</ac:parameter>
    <ac:parameter ac:name="diagramName">emailTemplates</ac:parameter>
    <ac:parameter ac:name="simpleViewer">true</ac:parameter>
    <ac:parameter ac:name="links">auto</ac:parameter>
    <ac:parameter ac:name="tbstyle">top</ac:parameter>
    <ac:parameter ac:name="lbox">false</ac:parameter>
    <ac:parameter ac:name="diagramWidth">491</ac:parameter>
    <ac:parameter ac:name="revision">4</ac:parameter>
    <ac:parameter ac:name=""/>
  </ac:structured-macro>
</p>
<h4>Email Manager</h4>
<p>The <em>Email Manager</em> class is the service facade, that serves all the calls from the UI.</p>
<p>It has a <em>public</em> method "export" that exports all email templates of a site. This method receives, as an argument, an api key that references a site.</p>
<p>It returns a rejected promise with the gigya server response in case of an error or otherwise a zip stream of data containing all the templates.</p>
<p>The zip stream contains a directory for each email template; each directory contains an html file for each language supported by the template.</p>
<p>When exporting all the templates will be exported, there is no option to export partial content.</p>
<p>
  <br/>
</p>
<p>It has a <em>public</em> method "import" that imports all email templates of a site. This method receives, as an argument, an api key that references a site and a zip file content.</p>
<p>It returns a rejected promise with the errors related with the import of the email templates, or a list of the gigya server response for each email template imported. The user will have the option to proceed with the import even in the presence of syntactic errors on the templates or to cancel the operation to fix the "errors".</p>
<p>It has a public method "validateEmailTemplates" that parses the email templates searching for syntactic errors. It returns a rejected promise with the parsing errors of the email templates, or a resolved promise indicating no errors.</p>
<p>When importing, the templates inside the zip file will be imported, existing templates that are not in the zip file will not be modified. To delete a template language it's necessary to add an empty language file inside the imported zip.</p>
<h4>Email Template Name Translator</h4>
<p>The <em>EmailTemplateNameTranslator</em> class translates the templates internal names, used by gigya, to the names that can be seen in the UI, to allow the user to easily identify them. The templates' internal names are translated to the following names:</p>
<p>
  <ac:image ac:height="400">
    <ri:attachment ri:filename="image2022-11-25_9-56-45.png"/>
  </ac:image>
</p>
<p>It also translates the template's name, that can be seen in the UI, to the template's internal name used by gigya.</p>
<h4>Email</h4>
<p>The Email class is the gigya client to get and set all the email templates of a site.</p>
<h3>Zip Manager</h3>
<p>The <em>ZipManager</em> class is responsible to compress/uncompress the email templates language files into/from zip format.</p>
<h3>XmlValidator</h3>
<p>The <em>XmlValidator</em> class is responsible to validate the xml/html syntax of the email templates.</p>
<h3>Sms Templates</h3>
<p>The sms templates service is responsible to export and import all the sms templates of a site.</p>
<p>When exporting all the templates will be exported, there is no option to export partial content.</p>
<p>When exporting will be created a zip file for the user to download. The zip file will have a directory for each sms template that will contain a txt file for each template language. If an sms template is not created for any language an empty directory is created inside the zip file, during the export, to make it easy for an user to import several new templates, the user just needs to add one or more txt files inside that empty directory.</p>
<p>The following image shows an example of the content of the zip file:</p>
<p>
  <ac:image ac:height="250" ac:thumbnail="true">
    <ri:attachment ri:filename="image2022-12-23_11-6-50.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>When importing, all the templates inside the zip file will be imported, existing templates that are not in the zip file will be removed.</p>
<h4>Architecture</h4>
<p>
  <ac:structured-macro ac:macro-id="4800972b-048f-4a08-acb6-2890de13cbc8" ac:name="drawio" ac:schema-version="1">
    <ac:parameter ac:name="border">true</ac:parameter>
    <ac:parameter ac:name="diagramName">SmsTemplates</ac:parameter>
    <ac:parameter ac:name="simpleViewer">true</ac:parameter>
    <ac:parameter ac:name="links">auto</ac:parameter>
    <ac:parameter ac:name="tbstyle">top</ac:parameter>
    <ac:parameter ac:name="lbox">false</ac:parameter>
    <ac:parameter ac:name="diagramWidth">373</ac:parameter>
    <ac:parameter ac:name="revision">4</ac:parameter>
    <ac:parameter ac:name=""/>
  </ac:structured-macro>
</p>
<h4>Sms Manager</h4>
<p>The <em>Sms Manager</em> class is the service facade, that serves all the calls from the UI.</p>
<p>It has a <em>public</em> method "export" that exports all sms templates of a site. This method receives, as an argument, an api key that references a site.</p>
<p>It returns a rejected promise with the gigya server response in case of an error or otherwise a zip stream of data containing all the templates.</p>
<p>The zip stream contains a directory for each template group: Two Factor Authentication (tfa) and One Time Password (otp); each directory contains another directory for each template subgroup: Global Default Content and Country Specific Content; Each template subgroup directory contains a txt file for each language supported by the template.</p>
<p>The files have the following name pattern:</p>
<p style="margin-left: 40.0px;">&lt;language_code&gt;[.default].txt</p>
<ul>
  <li>language_code - is the code of the language, e.g: 'en', 'de'</li>
  <li>.default - is optional in the pattern, when appears on the file name it means that language will be chosen as the default language for the template group. <strong>Note</strong>: One file per template sub-group must be selected as the default language. E.g. 'en.default.txt'</li>
</ul>
<p>
  <br/>
</p>
<p>It has a <em>public</em> method "import" that imports all sms templates of a site at once. This method receives, as an argument, an api key that references a site and a zip file content.</p>
<p>It returns a promise with the gigya server response.</p>
<h4>Sms</h4>
<p>The <em>Sms</em> class is the gigya client to get and set all the sms templates of a site.</p>
<h3>GitHub</h3>
<p>The GitHub service is responsible to interact with the GitHub server.</p>
<p>It is used to verify if there is a new SAP Customer Data Cloud toolkit release version available to warn the user that he should update its chrome extension.</p>
<h4>Architecture</h4>
<p>
  <ac:structured-macro ac:macro-id="23835875-194f-4d09-8750-80b0041d6cce" ac:name="drawio" ac:schema-version="1">
    <ac:parameter ac:name="border">true</ac:parameter>
    <ac:parameter ac:name="diagramName">GitHub</ac:parameter>
    <ac:parameter ac:name="simpleViewer">true</ac:parameter>
    <ac:parameter ac:name="links">auto</ac:parameter>
    <ac:parameter ac:name="tbstyle">top</ac:parameter>
    <ac:parameter ac:name="lbox">false</ac:parameter>
    <ac:parameter ac:name="diagramWidth">231</ac:parameter>
    <ac:parameter ac:name="revision">3</ac:parameter>
    <ac:parameter ac:name=""/>
  </ac:structured-macro>
</p>
<h4>GitHub Manager</h4>
<p>The <em>GitHub Manager</em> class is the service facade, that serves all the calls from the UI.</p>
<p>It has a <em>public</em> method "getLatestReleaseInformation" that checks if there is a new SAP Customer Data Cloud toolkit release version available, using the <em>GitHubClient</em> class. It returns an object with the following information:</p>
<ul>
  <li>
    <p>
      <span style="color: rgb(0,51,102);">isNewReleaseAvailable (boolean) : true if a new release version is available; false otherwise</span>
    </p>
  </li>
  <li>
    <span style="color: rgb(0,51,102);">latestReleaseVersion     (string)     : the release version</span>
  </li>
  <li>
    <p>
      <span style="color: rgb(0,51,102);">latestReleaseUrl            (string)     : the url to get the latest release</span>
    </p>
  </li>
</ul>
<h4>GitHub Client</h4>
<p>The <em>GitHub Client</em> class is the github server client to get the releases information.</p>
<p>
  <br/>
</p>
<h3>Copy Configuration Extended</h3>
<p>The copy configuration extended service is an extension to the already existing gygia's copy configuration feature. It copies the same data and more.</p>
<h4>Architecture</h4>
<p>
  <ac:structured-macro ac:macro-id="093d23f4-0ed3-4425-984e-fd3e409b0f2f" ac:name="drawio" ac:schema-version="1">
    <ac:parameter ac:name="border">true</ac:parameter>
    <ac:parameter ac:name="diagramName">CopyConfig</ac:parameter>
    <ac:parameter ac:name="simpleViewer">true</ac:parameter>
    <ac:parameter ac:name="width"/>
    <ac:parameter ac:name="links">auto</ac:parameter>
    <ac:parameter ac:name="tbstyle">top</ac:parameter>
    <ac:parameter ac:name="lbox">false</ac:parameter>
    <ac:parameter ac:name="diagramWidth">479</ac:parameter>
    <ac:parameter ac:name="revision">4</ac:parameter>
    <ac:parameter ac:name=""/>
  </ac:structured-macro>
</p>
<h4>Config Manager</h4>
<p>The <em>ConfigManager</em> class is the service facade, that serves all the calls from the UI.</p>
<p>This class can copy several properties from a source site to a list of destination sites. The user can select which properties to copy.</p>
<p>It contains a list of configuration classes that know how to copy several site's properties.</p>
<p>It has a <em>public</em> method "getConfiguration" that reads the "copiable" properties from the source site and returns a structure with the existing properties. This structure is used by the UI to draw the checkboxes tree, to allow the user to choose which properties wants to copy.</p>
<p>It has a <em>public</em> method "copy" that calls the configuration classes to copy the properties they are responsible for, for each destination api key. This method also receives as an argument a structure with the properties selected by the user in the checkboxes tree, only those properties will be copied by the configuration classes.</p>
<p>It has a <em>public</em> method "getSiteInformation" that retrieves the information of a site according to gygia's endpoint admin.getSiteConfig.</p>
<h4>Schema</h4>
<p>The <em>Schema</em> class handles the copy of the schema related data. It copies the properties of the following objects:</p>
<ul>
  <li>dataSchema - all properties</li>
  <li>profileSchema - all properties, except any allowNull and any dynamicSchema. Also is not copied the properties fields.gender.format and fields.lastLoginLocation.coordinates.*.type. Additionally, for child target sites only is not copied the property required.</li>
  <li>subscriptionsSchema - all properties</li>
</ul>
<p>It has a <em>public</em> method "copy" that copies the schema data for a destination api key. This method receives an argument that can filter the data to be copied.</p>
<h4>Screen Sets</h4>
<p>The <em>ScreenSet</em> class handles the copy of the screen sets related data. It copies the following properties of a screen set:</p>
<ul>
  <li class="li">
    <span class="ph emphasis emphasis">screenSetID</span>
  </li>
  <li class="li">
    <span class="ph emphasis emphasis">html</span>
  </li>
  <li class="li">
    <span class="ph emphasis emphasis">css</span>
  </li>
  <li class="li">
    <span class="ph emphasis emphasis">javascript</span>
  </li>
  <li class="li">
    <span class="ph emphasis emphasis">translations</span>
  </li>
  <li>metadata</li>
</ul>
<p>It has a <em>public</em> method "copy" that copies the screen set data for a destination api key. This method receives an argument that can filter the data to be copied.</p>
<h4>Policies</h4>
<p>The Policy class handles the copy of the policies related data. It copies the properties of the following objects:</p>
<ul class="ul" style="text-align: left;">
  <li class="li">registration</li>
  <li class="li">gigyaPlugins</li>
  <li class="li">accountOptions</li>
  <li class="li">passwordComplexity</li>
  <li class="li">emailVerification</li>
  <li class="li">emailNotifications</li>
  <li class="li">passwordReset</li>
  <li class="li">profilePhoto</li>
  <li class="li">security - except the properties accountLockout, captcha and ipLockout</li>
  <li class="li">twoFactorAuth</li>
  <li class="li">federation</li>
</ul>
<p>
  <span style="letter-spacing: 0.0px;">It has a public method "copy" that copies the policies data for a destination api key. This method receives an argument that can filter the data to be copied.</span>
</p>
<h4>Social Identities</h4>
<p>The <em>Social</em> class handles the copy of all social identities related data.</p>
<p>It has a <em>public</em> method "copy" that copies the social identities data for a destination api key. This method receives an argument that can filter the data to be copied.</p>
<h4>Emails</h4>
<p>The <em>EmailConfiguration</em> class handles the copy of the email templates related data. It copies the properties of the following objects:</p>
<ul>
  <li>
    <span style="color: rgb(51,51,51);">codeVerification</span>
  </li>
  <li>
    <span style="color: rgb(51,51,51);">emailNotifications</span>
  </li>
  <li>
    <span style="color: rgb(51,51,51);">emailVerification</span>
  </li>
  <li>
    <span style="color: rgb(51,51,51);">magicLink</span>
  </li>
  <li>
    <span style="color: rgb(51,51,51);">preferencesCenter</span>
  </li>
  <li>
    <span style="color: rgb(51,51,51);">doubleOptIn</span>
  </li>
  <li>
    <span style="color: rgb(51,51,51);">passwordReset</span>
  </li>
  <li>
    <span style="color: rgb(51,51,51);">twoFactorAuth - except providers property when copying for a child site</span>
  </li>
  <li>
    <span style="color: rgb(51,51,51);">impossibleTraveler</span>
  </li>
</ul>
<p>It has a <em>public</em> method "copy" that copies the email templates' data, one by one, for a destination api key. This method receives an argument that can filter the data to be copied.</p>
<h4>SMS</h4>
<p>The <em>SmsConfiguration</em> class handles the copy of the SMS templates related data.</p>
<p>It has a <em>public</em> method "copy" that copies the SMS templates' data, in one step, for a destination api key. This method receives an argument that can filter the data to be copied.</p>
<h4>Web SDK</h4>
<p>The <em>WebSdk</em> class handles the copy of the web SDK related data.</p>
<p>It has a <em>public</em> method "copy" that copies the web SDK data for a destination api key. This method receives an argument that can filter the data to be copied.</p>
<h4>Consents</h4>
<p>The <em>ConsentConfiguration</em> class handles the copy of the consent statements and the legal statements related data.</p>
<p>It has a <em>public</em> method "copy" that copies the consents data, one by one, for a destination api key. This method receives an argument that can filter the data to be copied.</p>
<p>When copying the consent statement to a parent site all the data is copied; but when copying the consent to a child site only the property <em>isActive</em> can be copied if the consent already exists on its parent site otherwise a warning will be returned because it's not possible to change consents on a child site if it do not exists on its parent. </p>
<p>When copying the legal statement to a parent site all the data is copied, except the statements with the status <em>Historic</em>; no legal statements are copied to child sites. </p>
<h4>Communication topics</h4>
<p>The <em>Communication</em> class handles the copy of the channels and topics related data.</p>
<p>It has a <em>public</em> method "copy" that copies the communication data, one by one, for a destination api key. This method receives an argument that can filter the data to be copied.</p>
<p>When copying the channels to a parent site all the data is copied; no channels are copied to a child site. </p>
<p>When copying the topics to a parent site all the data is copied, except the <em>CommunicationSettings.*.dependsOn</em> and <em>CommunicationSettings.*.lastModified</em> properties; but when copying the topics to a child site only the property <em>isActive</em> can be copied. </p>
<h4>Webhooks</h4>
<p>The <em>Webhook</em> class handles the copy of the webhooks related data.</p>
<p>It has a <em>public</em> method "copy" that copies the webhook's data, one by one, for a destination api key. This method receives an argument that can filter the webhooks to be copied.</p>
<h4>Extensions</h4>
<p>The <em>Extension</em> class handles the copy of the extensions related data.</p>
<p>It has a <em>public</em> method "copy" that copies the extension's data, one by one, for a destination api key. This method receives an argument that can filter the extensions to be copied.</p>
<p>When copying an extension to a parent site all the data is copied; but when copying an extension to a child site only the properties <em>enabled</em> and <em>extensionFuncUrl</em> can be copied. </p>
<h4>Dataflows</h4>
<p>The <em>Dataflow</em> class handles the copy of the dataflows related data.</p>
<p>It has a <em>public</em> method "copy" that copies the dataflow's data (published and draft), one by one, for a destination api key. This method receives an argument that can filter the dataflows to be copied and, optionally, for each dataflow a list of pairs containing a variable name and value.</p>
<p>This feature supports the existence of variables in a dataflow. Any name that appears in the source site dataflow, between the symbols '{{' and '}}', will be treated as a variable.</p>
<p>During the copy, when a variable is detected its placeholder is replaced with the variable's value. It's possible to copy a dataflow template to several destination sites and each one will have its specific values.</p>
<h4>Info</h4>
<p>The <em>Info</em> class reads all the "copiable" properties of a site.</p>
<p>It has a <em>public</em> method "get" that calls all the configuration classes to read the "copiable" properties they are responsible for and returns a structure with the existing properties. This structure will be used by the UI to generate the configurations checkboxes tree.</p>
<h3>Site Finder Paginated</h3>
<p>The SiteFinderPaginated service is responsible to get all the sites the user have access to. The user can have access to a big number of sites, so this service will get them in pages, a portion of data each time.</p>
<p>It has a <em>public</em> method "getFirstPage" that will read all the partners the user have access to and returns the first page of data.</p>
<p>It has a <em>public</em> method "getNextPage" that will read the next page of data. This method should be called successively until it returns undefined, which means all the data was read.</p>
<p>The service will keep track of the data already returned to know how to read the next page. </p>
<h3>Tracker</h3>
<p>The Tracker module is responsible to prepare an email to be sent by the user to allow the track of the application usage.</p>
<p>It has a <em>public</em> method "reportUsage" that will open the user's client email application and prepare an email to be sent to an internal SAP email distribution list with the subject and the static message filled, the user just need to append the project name to the message and send the email.</p>
<p>The email is generated only in case of success using any feature and does not have any personal data besides the sender's email.</p>
<p>If the user do not have its email client application configured the first time the email is generated the email client application will open and requests to user to configure it, it's necessary to configure the user's email so the application can sent an email.</p>
<p>
  <br/>
</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="image2023-4-12_16-45-5.png"/>
  </ac:image>
</p>
<p>For example, the user can select the option Microsoft Exchange and fill the user's SAP email.</p>
<p>After configured the email window will be something like</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="image2023-4-12_18-23-24.png"/>
  </ac:image>
</p>
<h2>Application release</h2>
<p>To release a new application version was decided that, as pre-requisite, the code should be committed on the main branch.</p>
<p>To start the release process the user should open a terminal window, checkout the main branch and execute the following command:</p>
<pre>npm run release -- &lt;version&gt;</pre>
<p>Where &lt;version&gt; can have one of the following values:</p>
<ul>
  <li>major - it will increment the version to the next major version. E.g. if the current version has the value "1.2.3", using this argument will change the version to "2.0.0"</li>
  <li>minor - it will increment the version to the next minor version. E.g. if the current version has the value "1.2.3", using this argument will change the version to "1.3.0"</li>
  <li>patch - it will increment the version to the next patch version. E.g. if the current version has the value "1.2.3", using this argument will change the version to "1.2.4"</li>
  <li>"5.6.7" - it will set the version to the number provided. </li>
</ul>
<p>The release process will perform the following steps:</p>
<ul>
  <li>execute eslint code analysis</li>
  <li>execute unit tests</li>
  <li>set the new version on package.json, package-lock.json and manifest files</li>
  <li>execute a new build</li>
  <li>zip the build folder</li>
  <li>commit the changes on git hub</li>
  <li>create a git hub tag with the version as name</li>
  <li>push the data to the git hub</li>
  <li>create a release on the git hub and upload the release assets</li>
</ul>
<p>If a step fails, for example due to a unit test not passing, the process stops and all the changes are reverted.</p>
<p>If the process executes successfully should be seen a message on the terminal window like the following one:</p>
<pre class="p1">echo Successfully released sap-customer-data-cloud-toolkit v1.0.1 to cx-servicesautomation/cdc-tools-chrome-extension.</pre>
<p class="p1">
  <span class="s1">Additionally, the new release should appear on <a href="https://github.tools.sap/cx-servicesautomation/cdc-tools-chrome-extension/releases" rel="nofollow">https://github.tools.sap/cx-servicesautomation/cdc-tools-chrome-extension/releases</a>
  </span>
</p>
<p class="p1">
  <br/>
</p>
<ac:structured-macro ac:macro-id="9fd5c590-c419-4326-b847-c72bb35115ea" ac:name="info" ac:schema-version="1">
  <ac:parameter ac:name="title">Note</ac:parameter>
  <ac:rich-text-body>
    <p>Because the "release" npm script interacts with the git hub, it expects the user to have an environment variable </p>
    <p class="p1">
      <span class="s1">GITHUB_TOKEN</span>
    </p>
    <p class="p1">
      <span class="s1">set with the token that the user uses to access the github. The token needs to have the "repo" permissions only.</span>
    </p>
    <p class="p1">
      <span class="s1">E.g. export GITHUB_TOKEN="&lt;token_value&gt;"</span>
    </p>
  </ac:rich-text-body>
</ac:structured-macro>
<p class="auto-cursor-target">
  <br/>
</p>
