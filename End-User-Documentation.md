# Installation
The steps below describe how to download and install the SAP Customer Data Cloud toolkit Chrome extension.

1. Navigate to the releases page to download the latest release:
[https://github.tools.sap/SAP/sap-customer-data-cloud-toolkit/releases](https://github.tools.sap/sap/sap-customer-data-cloud-toolkit/releases)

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

![newVersion](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/SiteDeployer/newVersion.png)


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
3. If you choose to export the email templates the current email templates folder **cdc-toolkit-email-templates.zip** will be downloaded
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

# Upgrade Chrome Extension
Here you can learn where you can upgrade your chrome extension to a newer one.

1. If you notice a red exclamation point above the **Customer Data Cloud toolkit**that means that there's a new version and you should upgrade your extension, to do that click on the link that says **`Download SAP Customer Data Cloud toolkit`**

![UpgradeChromeExtension_RedExclamation](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UpgradeChromeExtension/UpgradeChromeExtension_RedExclamation.png)

2. That will take you to the github page that contains the newer version and you just have to click on the **`build`** file that's inside **`Assets`** and the **cdc-tools-chrome-extension-1.1.0.zip** will be downloaded

![UpgradeChrome_Release](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UpgradeChromeExtension/UpgradeChrome_Release.png)

3. The next will be replacing the previous extension with the newer one that was downloaded. To achieve that, click on the puzzle piece that is in the top right corner of your browser and go to **`Manage extensions`**

![UpgradeChrome_Extension](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UpgradeChromeExtension/UpgradeChrome_Extension.png)

4. On the **`Manage extensions`** page you are going to remove the previous **SAP Customer Data Cloud toolkit**

![UpgradeChrome_RemoveExtension](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UpgradeChromeExtension/UpgradeChrome_RemoveExtension.png)

5. Then after you extract the zip folder click on the **`Load unpacked`** option to load the new version

![UpgradeChrome_LoadUnpacked](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/Installation/ExtensionsLoadUnpacked.png)

6. To finalize, pick the **`build`** folder that's inside the **cdc-tools-chrome-extension-1.1.0**

![UpgradeChrome_PickBuildFolder](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UpgradeChromeExtension/UpgradeChrome_PickBuildFolder.png)

7. After you do all those steps, the extensions should be visible and you should have the newest version of the **SAP Customer Data Cloud toolkit tool** 

# Use Different Credentials
To use the SAP Customer Data Cloud toolkit Chrome extension, you must set the **`User Key`** and **`Secret Key`** that will be used to complete the requests.

1. On the top bar of the SAP Customer Data Cloud Console, you can see a new button that is now available

![DifferentCredentials_FridgeIcon](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/DifferentCredentials/DifferentCredentials_FridgeIcon.png)

2. After clicking the button, a popover will appear for you to configure your credentials

![emptyCredentials](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/DifferentCredentials/emptyCredentials.png)

3. Please set your SAP Customer Data Cloud user credentials

![filledCredentials](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/DifferentCredentials/filledCredentials.png)

4. You can now use SAP Customer Data Cloud toolkit

# Usage Tracker
After a successful use of the tool, you are prompted to send a tracking e-mail to measure usage so that we can continue to improve this project.
If you don't have a default e-mail client application configured, this popup will appear:

![Choose_mail_provider](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UsageTracker/Choose_mail_provider.png)

1. Select the option **Microsoft Exchange** and fill your **SAP e-mail address**.

After configured, the email window will be something like this:

![EmailWindow](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UsageTracker/EmailWindow.png)

2. Just fill in the name of the project you are working on and hit send.
            