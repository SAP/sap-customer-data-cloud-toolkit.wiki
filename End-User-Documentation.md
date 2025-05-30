# Installation
The steps below describe how to download and install the SAP Customer Data Cloud toolkit Chrome extension.

1. Navigate to the SAP Customer Data Cloud toolkit Chrome Store page and install the extension:
[https://chrome.google.com/webstore/detail/sap-customer-data-cloud-t/bdgkgahkohocjopmgdbgjjkagblobafb](https://chrome.google.com/webstore/detail/sap-customer-data-cloud-t/bdgkgahkohocjopmgdbgjjkagblobafb)

2. Navigate to the desired gigya console and log in, then check if the new features are available to validate if the SAP Customer Data Cloud toolkit Chrome extension was loaded successfully.

The following gigya consoles are supported:
* [https://console.gigya.com/](https://console.gigya.com/)
* https://*.my.console.gigya.com/
* [https://console.cdc.cloud.sap/](https://console.cdc.cloud.sap/)
* https://*.my.console.cdc.cloud.sap/
* [https://console.cn1.sapcdm.cn/](https://console.cn1.sapcdm.cn/)
* https://*.my.console.cn1.sapcdm.cn/
* [https://console.eu2.gigya.com/](https://console.eu2.gigya.com/)
* https://*.my.console.eu2.gigya.com/
* [https://console.eu2.cdc.cloud.sap/](https://console.eu2.cdc.cloud.sap/)
* https://*.my.console.eu2.cdc.cloud.sap/
* [https://console.us1.gigya.com/](https://console.us1.gigya.com/)
* https://*.my.console.us1.gigya.com/
* [https://console.us1.cdc.cloud.sap/](https://console.us1.cdc.cloud.sap/)
* https://*.my.console.us1.cdc.cloud.sap/

# Site Deployer
The Site Deployer functionality can be used to create sites in bulk and also generate site structures based on best
practices.
1. Open the **`Site Deployer`** tab on the main menu

![siteDeployer](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/siteDeployer.png)

2. Specify the site domain, choose the data centers, select the site structure you want to generate and click on **`Create Structure`**

![siteStructures](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/siteStructures.png)

3. You can personalize the sites that will be created on the preview table

![SiteTable](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/SiteTable.png)

4. You can also add parent and child sites manually by clicking **`Add Parent Site`** on the bottom of the table or **`Create Child Site`**
on the **`...`** popover menu

![createChildAndParent](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/createChildAndParent.png)

5. You can choose configurations from a source site to be copied to the new site

![copyConfigurationSiteDeployer](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/copyConfigurationSiteDeployer.png)

5.1 By clicking on **`Add`** button, the Copy Configuration Dialog is displayed. There, you can select the source site from where you want to copy configurations to the new site

![sourceSiteCopyConfiguration](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/sourceSiteCopyConfiguration.png)

5.2 After selecting a source site, you can choose which configurations you want to copy to the new site. Once you are done, press the **`Save`** button. If you press the **`Cancel`** button, the dialog is closed

![SelectConfiguration](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/SelectConfiguration.png)

5.3 When copying the dataflows configuration, to attribute a value to the variables for the dataflow you will need to click on the gear icon that's after the dataflow name

![copyingDataflows](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/copyingDataflows.png)

5.4 When you are happy with the name, you can press the **`Save`** button

![DataflowVariables](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/DataflowVariables.png)

5.5 If a configuration was set to be copied to the new site, you can edit it or remove it by pressing one of the corresponding buttons

![CopyConfigurationEditAndDeleteButtons](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/CopyConfigurationEditAndDeleteButtons.png)

6. After you're happy with the structure, click on **`Save`** to generate the sites or **`Cancel`** to clear the preview table

![SaveButton](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/SaveButton.png)

7. If there is any error, you will receive an error message

![Error_USERKEY_Not_Found](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/Error_USERKEY_Not_Found.png)

7.1. To see more details, just click the error message

![ERROR_DETAILS](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/ERROR_DETAILS.png)

8. If all sites were created successfully, a success message will appear

![Success_Message_SiteDeployer](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/Success_Message_SiteDeployer.png)

9. If all sites were created successfully, but an error occurred while copying the site configurations, you will receive a success message followed by the error message

![Site_Were_created_sucessfully_with_warning](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/Site_Were_created_sucessfully_with_warning.png)

# Email Templates
The Email Templates functionality can be used to import and export custom email templates.

![EmailTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/EmailTemplates/EmailTemplates.png)

1. Open the **`Email Templates`** tab on the main menu

![EmailTemplates_TabMenu](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/EmailTemplates/EmailTemplates_TabMenu.png)
![EmailTemplates_TabMenu](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/EmailTemplates/EmailTemplates_TabMenu.png)

2. You can choose to export the templates that are already implemented or you can import new email templates
3. If you choose to export the email templates the current email templates folder **cdc-toolkit-email-templates.zip** will be downloaded.
The following image shows an example of the content of the zip file:

<img width="267" alt="Screenshot 2023-11-15 at 14 04 41" src="https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/139251295/a277c19c-6f6c-4724-8028-f2361b64a38a">

Note that the "PasswordResetNotification" template is not available on the standard CDC Email Templates UI.

4. To import a new email template click on the button **`Import All`**

![Import_button](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/EmailTemplates/Import_button.png)
![ImportEmailTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/EmailTemplates/ImportEmailTemplates.png)

5. Choose the zip file that you want to import and click on the **`Import`** button

![ImportEmailTemplates_FromExistingSite](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/EmailTemplates/ImportEmailTemplates_FromExistingSite.png)

6. If there is any error in the html files you will receive an error message, but you can still continue with
the import. To continue click on the **`Continue`** button

![Error_importing_email_templates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/EmailTemplates/Error_importing_email_templates.png)

6.1. To see more details, just click on the error message

![Error_details_email_templates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/EmailTemplates/Error_details_email_templates.png)

6.2. If there's an error with the other files there will appear an error message that will not let you
continue with the import

![EmailTemplates_wereNotImported](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/EmailTemplates/EmailTemplates_wereNotImported.png)

7. If all email templates are imported successfully, a success message will appear

![EmailTemplatesWereImportedSuccessfully](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/EmailTemplates/EmailTemplatesWereImportedSuccessfully.png)
    

# SMS Templates
The SMS Templates functionality can be used to import and export custom email templates.

1. Open the **`SMS Templates`** tab on the main menu

![SMSTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SMSTemplates/SMSTemplates.png)

2. Here you can choose to export the templates that are already in use by clicking on the **`Export All`** button or you can import a new set of SMS templates by clicking on the **`Import All`** button

![SMS_Export_Import_Button](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SMSTemplates/SMS_Export_Import_Button.png)

3. If you choose to click on the **`Export All`** button the **cdc-toolkit-sms-templates.zip** file will be downloaded

4. If you choose to click on the **`Import All`** button, the Import SMS templates window will open up and you need to choose the zip file that you want to import

![Import_SMS_Templates](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SMSTemplates/Import_SMS_Templates.png)

5. After you choose the zip file you can click on the **`Import`** button to continue

![Import_Existing_SMS_templates_](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SMSTemplates/Import_Existing_SMS_templates_.png)

6. If there's an error with your import file, an error message will appear

![ERROR_SMS_Templates_were_not_imported](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SMSTemplates/ERROR_SMS_Templates_were_not_imported.png)

6.1. To see more details, just click on the error message

![SMS_TEMPLATES_ERROR_DETAILS](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SMSTemplates/SMS_TEMPLATES_ERROR_DETAILS.png)

7. If the SMS templates are imported successfully, a success message will appear

![SMS_SUCCESS_MESSAGE](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SMSTemplates/SMS_SUCCESS_MESSAGE.png)

# Copy Configuration Extended
The Copy Configuration Extended functionality can be used to copy configurations from the current site to
multiple target sites.
1. Open the Copy Configuration Extended tab in the main menu

![CopyConfigurationExtended](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/CopyConfigurationExtended/CopyConfigurationExtended.png)

2. You can choose multiple target sites where to copy the configurations. A list of the available target sites is present as suggestions that allow auto-complete on input

![CopyConfigurationExtended_SelectTargetSites](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/CopyConfigurationExtended/CopyConfigurationExtended_SelectTargetSites.png)

3. You are not allowed to choose the current site as a target site, or to choose the same target site more than once.

If you try, an error message is presented
![Error_CopyConfiguration](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/CopyConfigurationExtended/Error_CopyConfiguration.png)
![Error_CopyConfiguration_Site](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/CopyConfigurationExtended/Erro_CopyConfiguration_Site_Already.png)

4. You can select which configurations you want to copy. When all target sites and configurations are set, you can press the **`Save`** button

![SelectConfigurations](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/SelectConfiguration.png)

5. To copy the dataflows you can just select the **`Dataflow`** checkbox, and if you need to attribute a value to the variables for the dataflow you will need to click on the gear icon after the dataflow name.

![CopyConfiguration_SelectDataflows](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/CopyConfigurationExtended/CopyConfiguration_SelectDataflows.png)

6. After clicking on the gear icon the user will need to insert the name of the variables on the textboxes. When all inputs are written, you can press the **`Save`** button.
![CopyConfiguration_InputDataflowVariables](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/CopyConfigurationExtended/CopyConfiguration_InputDataflowVariables.png)

7. If all configurations are copied without errors, a success message is presented

![CopyConfiguration_SuccessMessage](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/CopyConfigurationExtended/CopyConfiguration_SuccessMessage.png)

8. If an error occurs, an error message is presented and also associated with the corresponding configuration and target site

![CopyConfiguration_ErrorMessage](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/CopyConfigurationExtended/CopyConfiguration_ErrorMessage.png)

# Usage Tracker
After a successful use of the tool, you are prompted to send a tracking e-mail to measure usage so that we can continue to improve this project.
If you don't have a default e-mail client application configured, this popup will appear:

![Choose_mail_provider](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UsageTracker/Choose_mail_provider.png)

1. Select the option **Microsoft Exchange** and fill your **SAP e-mail address**.

After configured, the email window will be something like this:

![EmailWindow](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UsageTracker/EmailWindow.png)

2. Just fill in the name of the project you are working on and hit send.

# Prettier
After successfully installing the extension, you can navigate to the UI Builder tab, inside you will see a button called "Prettify All Screen-Sets’ Javascript".
When clicked it will format all the javascript inside all the Screen-Sets using prettier. If successfull it will show you a PopUp with all the Screen-Sets that were formatted. If there is an error on a single Screen-Set it will show a PopUp explaining where the error is.
When the user enters a Screen-Set, the button will change it's name to "Prettify Javascript". The functionality will remain the same except it will only format the Screen-Set the user is on.

# Import Data
The import data functionality can be used to streamline the data import process. CSV files can be generated based on schema fields for full or lite accounts.
After that you are able to import the populated CSV files from your Azure repository, and import accounts to CDC, using our pre-built dataflows

1. Open the **`Import Data`** tab on the main menu
            
![ImportData](https://github.com/user-attachments/assets/80b3f866-11bf-4dc5-9396-675362399602)

2. Open the Download Template tab

![ImportData_DownloadTemplates](https://github.com/user-attachments/assets/a0179550-d8a9-44ae-b324-2e85c9d7a134)

3. Choose the account type and the schema fields that you wish to download

![ImportData_GenerateTemplate](https://github.com/user-attachments/assets/839ff7d0-ac75-4264-b359-c2de75b70389)

4. If you can't find the specific schema, search for it on the search tab

![ImportData_SearchSchema](https://github.com/user-attachments/assets/521b8c6e-189d-4991-9440-c673fc3f4600)

5. When the CSV has finished generating, it should appear on the download tab.

![ImportData_GenerateTemplateResult](https://github.com/user-attachments/assets/01b4a09a-f322-43a0-bc1a-55390c28663b)

6. After populating the CSV file you can then use Server Import to import the accounts through the Azure Server provider by filling the text inputs with the correct Azure credentials and the file name you wish to import.

![ImportData_DeployDataflow](https://github.com/user-attachments/assets/4397f3f3-f042-44a6-b0c5-72ab41fd0a94)

7. Lastly when all the mandatory inputs are filled, click on the "Import" button.
 The id of the created dataflow and a link for the dataflow page will appear on the success popup.

![ImportData_SuccessMessage](https://github.com/user-attachments/assets/fd4807b8-9c39-4ef3-be47-fbc3fae964c0)

7.1. If there is no more space on the partner for more dataflows, the following error will be shown:

![ImportData_PartnerLimitError](https://github.com/user-attachments/assets/47d8e8f6-124f-45db-b22b-b685983ded96)

7.2. If your partner reaches the maximum allowed full extract jobs, the following error will be shown:

![ImportData_SchedulerErrorMessage](https://github.com/user-attachments/assets/04295028-0607-485e-a3f5-356de67a3e03)



# Version Control

The Version Control feature within the SAP Customer Data Cloud Toolkit extension improves flexibility and control by giving the ability to manage and track CDC configuration changes using Github. It allows users to back up configurations, monitor changes, and restore to previous versions when needed. This functionality allows clients to analyze configuration changes, identify causes of behavioral changes, and roll back to previous versions.

Key Features

* Track Changes: Monitor changes of configurations across the Customer Data Cloud ecosystem.

* Create Backups: Easily create backups of your current configurations.

* Revert Configurations: Revert to previous configurations in case of errors or exploratory changes.

* Version Control for Configurations: New functionality to store configurations in version control repositories, enabling better management and tracking of changes.

Setup Instructions

Prerequisites

* Repository Account (e.g., Github): A repository account to access its functionalities.

* Access Token: Required for access with appropriate repository credentials.

* Main Branch: Required to use as a reference so other branches can be created and store the configurations.

Limitations

* On child Api keys, it is not possible to save configurations related to Social Identities, Data Flow, Webhooks, and Risk-Based Authentication. To save this configurations, use the parent Api Key

Important Notes

* While checking modifications, this feature ignores certain fields such as callId, time, version and lastModified. These fields are not considered in the change tracking process as they do not affect the configuration logic. This helps in focusing on substantial changes that impact the system's behavior.

1. Open the **`Version Control`** tab on the main menu

![Tabs](https://raw.githubusercontent.com/SAP/sap-customer-data-cloud-toolkit/refs/heads/main/docs/wiki/assets/End_User_Documentation/VersionControl/Version_Control_Tab.jpg)

2. Input your credentials

![Credentials](https://raw.githubusercontent.com/SAP/sap-customer-data-cloud-toolkit/refs/heads/main/docs/wiki/assets/End_User_Documentation/VersionControl/Version_Control_Credentials_Error.jpg)

3. If the entered credentials are correct, you will set a list of the backups done.

![Version list](https://raw.githubusercontent.com/SAP/sap-customer-data-cloud-toolkit/refs/heads/main/docs/wiki/assets/End_User_Documentation/VersionControl/Version_Control_VersionList.jpg)

4. To create a backup, click the "Create backup" button. This will create a branch in github.
A pop up with the files that have been changed since the last backup will be shown.
In the screenshot below, all files have been backed up, since It's the first time doing a backup.

![](https://raw.githubusercontent.com/SAP/sap-customer-data-cloud-toolkit/refs/heads/main/docs/wiki/assets/End_User_Documentation/VersionControl/Version_Control_features_backup.jpg)

5. If the backup is done successfully, a success messaage is triggered.

![Success message Backup](https://raw.githubusercontent.com/SAP/sap-customer-data-cloud-toolkit/refs/heads/main/docs/wiki/assets/End_User_Documentation/VersionControl/Version_Control_success_backup.jpg)

6. To revert to a certain backup, click the Revert button of the desired backup.

![](https://raw.githubusercontent.com/SAP/sap-customer-data-cloud-toolkit/refs/heads/main/docs/wiki/assets/End_User_Documentation/VersionControl/Version_Control_VersionList.jpg)

7. If the revert is successfull, a success message will appear.

![restore success](https://raw.githubusercontent.com/SAP/sap-customer-data-cloud-toolkit/refs/heads/main/docs/wiki/assets/End_User_Documentation/VersionControl/Version_Control_successRestore.jpg)
