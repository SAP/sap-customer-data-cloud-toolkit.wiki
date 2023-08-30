# Installation
The steps below describe how to download and install the SAP Customer Data Cloud toolkit Chrome extension.

1. Navigate to the releases page to download the latest release:
[https://github.tools.sap/SAP/sap-customer-data-cloud-toolkit/releases](https://github.tools.sap/sap/sap-customer-data-cloud-toolkit/releases)

2. Expand the **`Assets`** and click **sap-customer-data-cloud-toolkit-&lt;version&gt;.zip** to download the file

![release](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/Installation/release.png?raw=true)


3. Unzip the **sap-customer-data-cloud-toolkit-&lt;version&gt;.zip** file
4. Navigate to Google Chrome extensions [chrome://extensions/](https://chrome://extensions/)
5. Enable the **`Developer mode`** by clicking the switch in the top right of the window


![developer_mode](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/34c5f861-6be6-4757-8ebc-fd9e5fdf2272)


6. If you are already using the SAP Customer Data Cloud toolkit chrome extension then click the
**`Remove`** button; otherwise, ignore this step


![chromeExtension](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/1628afc1-2541-48fe-a384-5c58cdd8bec0)

7. Click the **`Load unpacked`** button in top left of the window


![ExtensionsLoadUnpacked](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/af32db6f-6096-45ed-b25d-03794d856edd)

8. Go to the **sap-customer-data-cloud-toolkit-&lt;version&gt;.zip** file in the step 3 and select the **`build`** directory to load the extension


![buildDirectory](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/91091c40-cc8d-49ab-8cdb-57b4d5225e2b)

9. Navigate to [https://console.gigya.com/](https://console.gigya.com/) and login, then check if the SAP Customer Data Cloud toolkit Chrome extension was loaded successfully

![newVersion](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/21b04cf8-9a49-41fa-a248-b4e6aa97a9bb)


# Site Deployer
The Site Deployer functionality can be used to create sites in bulk and also generate site structures based on best
practices.
1. Open the **`Site Deployer`** tab on the main menu

![siteDeployer](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/05f0b482-e7f3-4e68-bea1-5504b645b3c7)

2. Specify the site domain, choose the data centers, select the site structure you want to generate and click on **`Create Structure`**

![siteStructures](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/72ebc3da-b5c5-481c-ae73-4996695e565a)

3. You can personalize the sites that will be created on the preview table

![SiteTable](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/c21f968c-88e4-4e01-988a-f4e775e80d78)

4. You can also add parent and child sites manually by clicking **`Add Parent Site`** on the bottom of the table or **`Create Child Site`**
on the **`...`** popover menu

![createChildAndParent](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/fee5871c-7013-4557-bfeb-df181d46b072)

5. You can choose configurations from a source site to be copied to the new site

![copyConfigurationSiteDeployer](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/2448fdcb-4416-4312-b410-f57f79957301)

5.1 By clicking on **`Add`** button, the Copy Configuration Dialog is displayed. There, you can select the source site from where you want to copy configurations to the new site

![sourceSiteCopyConfiguration](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/aa9f2592-8526-4b78-abd2-649edf7a0e4f)

5.2 After selecting a source site, you can choose which configurations you want to copy to the new site. Once you are done, press the **`Save`** button. If you press the **`Cancel`** button, the dialog is closed

![SelectConfiguration](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/10429723-7376-4b14-87e7-75435f019099)

5.3 When copying the dataflows configuration, to attribute a value to the variables for the dataflow you will need to click on the gear icon that's after the dataflow name

![copyingDataflows](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/e011af0a-3c56-457c-b43d-4ab0ba90f4ab)

5.4 When you are happy with the name, you can press the **`Save`** button

![DataflowVariables](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/df732e49-4e4d-4c03-857e-613daf181179)

5.5 If a configuration was set to be copied to the new site, you can edit it or remove it by pressing one of the corresponding buttons

![CopyConfigurationEditAndDeleteButtons](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/a2011f27-5932-415f-91d5-775299b60323)

6. After you're happy with the structure, click on **`Save`** to generate the sites or **`Cancel`** to clear the preview table

![SaveButton](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/2a229f38-6263-48c9-894b-63f17514f9d4)

7. If there is any error, you will receive an error message

![Error_USERKEY_Not_Found](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/dc88fdf4-af79-4ab1-92fa-50850ece4aae)

7.1. To see more details, just click the error message

![ERROR_DETAILS](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/2365a828-5cff-4dae-9e47-37ede7ecda10)

8. If all sites were created successfully, a success message will appear

![Success_Message_SiteDeployer](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/feb1cc26-6d58-42b9-9f7a-427a7c48e793)

9. If all sites were created successfully, but an error occurred while copying the site configurations, you will receive a success message followed by the error message

![Site_Were_created_sucessfully_with_warning](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/4f104ba0-3627-4ac1-ad05-e0ee59fdded2)

# Email Templates
The Email Templates functionality can be used to import and export custom email templates.

![EmailTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/64c4a9aa-82b4-4aa6-b31f-e18aae6d2422)

1. Open the **`Email Templates`** tab on the main menu

![EmailTemplates_TabMenu](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/58b77731-025d-41ba-bacd-97f771852272)
![EmailTemplates_TabMenu](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/58b77731-025d-41ba-bacd-97f771852272)

2. You can choose to export the templates that are already implemented or you can import new email templates
3. If you choose to export the email templates the current email templates folder **cdc-toolkit-email-templates.zip** will be downloaded
4. To import a new email template click on the button **`Import All`**

![Import_button](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/0d07445f-3be5-4ec3-86f6-1268adb1c4f6)
![ImportEmailTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/7f7c24e5-dcd2-4f29-85fa-cec24d46521e)

5. Choose the zip file that you want to import and click on the **`Import`** button

![ImportEmailTemplates_FromExistingSite](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/98c32f72-e87e-4003-a8af-dd84e2e3401c)

6. If there is any error in the html files you will receive an error message, but you can still continue with
the import. To continue click on the **`Continue`** button

![Error_importing_email_templates](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/6250c461-a787-418c-b84e-4aa017f655a3)

6.1. To see more details, just click on the error message

![Error_details_email_templates](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/4adde494-1378-459c-bff3-13692e8064c2)

6.2. If there's an error with the other files there will appear an error message that will not let you
continue with the import

![EmailTemplates_wereNotImported](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/5d7b998f-9eeb-4c75-ab32-7e2445857838)

7. If all email templates are imported successfully, a success message will appear

![EmailTemplatesWereImportedSuccessfully](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/ea7452cd-6dcf-4b63-998a-f86b0ccd1e24)
    

# SMS Templates
The SMS Templates functionality can be used to import and export custom email templates.

1. Open the **`SMS Templates`** tab on the main menu

![SMSTemplates](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/34254bd2-a870-4943-b24a-7f1199e07ae8)

2. Here you can choose to export the templates that are already in use by clicking on the **`Export All`** button or you can import a new set of SMS templates by clicking on the **`Import All`** button

![SMS_Export_Import_Button](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/04369b96-7347-460a-8a83-a9a2611d92bb)

3. If you choose to click on the **`Export All`** button the **cdc-toolkit-sms-templates.zip** file will be downloaded

4. If you choose to click on the **`Import All`** button, the Import SMS templates window will open up and you need to choose the zip file that you want to import

![Import_SMS_Templates](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/027f5b84-1366-4776-b2b0-635dcb705923)

5. After you choose the zip file you can click on the **`Import`** button to continue

![Import_Existing_SMS_templates_](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/811a2501-1729-4c31-b505-42f7a2320249)

6. If there's an error with your import file, an error message will appear

![ERROR_SMS_Templates_were_not_imported](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/5734fff5-fc56-4866-8a19-33274504c1b0)

6.1. To see more details, just click on the error message

![SMS_TEMPLATES_ERROR_DETAILS](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/c757d0ae-20e6-411e-97e3-376c930730b8)

7. If the SMS templates are imported successfully, a success message will appear

![SMS_SUCCESS_MESSAGE](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/fa0f4d86-6ad8-4171-8e3e-4ba14f4acfa0)

# Copy Configuration Extended
The Copy Configuration Extended functionality can be used to copy configurations from the current site to
multiple target sites.
1. Open the Copy Configuration Extended tab in the main menu

![CopyConfigurationExtended](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/CopyConfigurationExtended/CopyConfigurationExtended.png?raw=true)

2. You can choose multiple target sites where to copy the configurations. A list of the available target sites is present as suggestions that allow auto-complete on input

![CopyConfigurationExtended_SelectTargetSites](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/f9ee3c3e-abe2-4e93-be7b-ef1500e6d1a4)

3. You are not allowed to choose the current site as a target site, or to choose the same target site more than once.

If you try, an error message is presented
![Error_CopyConfiguration](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/302cf5c0-8e08-4093-9302-a3a1857fc664)
![Error_CopyConfiguration_Site](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/CopyConfigurationExtended/Erro_CopyConfiguration_Site_Already.png?raw=true)

4. You can select which configurations you want to copy. When all target sites and configurations are set, you can press the **`Save`** button

![SelectConfigurations](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/1766322f-5e16-4c18-bc3e-3ecd3c3f9fee)

5. To copy the dataflows you can just select the **`Dataflow`** checkbox, and if you need to attribute a value to the variables for the dataflow you will need to click on the gear icon after the dataflow name.

![CopyConfiguration_SelectDataflows](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/4cfaa90d-10c7-4386-ba4d-bb91ab7ce9cb)

6. After clicking on the gear icon the user will need to insert the name of the variables on the textboxes. When all inputs are written, you can press the **`Save`** button.
![CopyConfiguration_InputDataflowVariables](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/49f4346f-bcbf-4aef-adab-8b5425b18786)

7. If all configurations are copied without errors, a success message is presented

![CopyConfiguration_SuccessMessage](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/8add5ee2-0990-4e18-b33a-0ae30a9bd1df)

8. If an error occurs, an error message is presented and also associated with the corresponding configuration and target site

![CopyConfiguration_ErrorMessage](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/d5de357c-f264-4103-b91b-ad54fc7a62ee)

# Upgrade Chrome Extension
Here you can learn where you can upgrade your chrome extension to a newer one.

1. If you notice a red exclamation point above the **Customer Data Cloud toolkit**that means that there's a new version and you should upgrade your extension, to do that click on the link that says **`Download SAP Customer Data Cloud toolkit`**

![UpgradeChromeExtension_RedExclamation](https://github.com/SAP/sap-customer-data-cloud-toolkit/blob/main/docs/wiki/assets/End_User_Documentation/UpgradeChromeExtension/UpgradeChromeExtension_RedExclamation.png?raw=true)

2. That will take you to the github page that contains the newer version and you just have to click on the **`build`** file that's inside **`Assets`** and the **cdc-tools-chrome-extension-1.1.0.zip** will be downloaded

![UpgradeChrome_Release](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/f993fa93-dbba-4998-8008-994379ec1c41)

3. The next will be replacing the previous extension with the newer one that was downloaded. To achieve that, click on the puzzle piece that is in the top right corner of your browser and go to **`Manage extensions`**

![UpgradeChrome_Extension](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/5af48121-abf5-49ed-9837-ff457b162b90)

4. On the **`Manage extensions`** page you are going to remove the previous **SAP Customer Data Cloud toolkit**

![UpgradeChrome_RemoveExtension](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/1592be94-1e7f-416d-b062-38d55bbebd48)

5. Then after you extract the zip folder click on the **`Load unpacked`** option to load the new version

![UpgradeChrome_LoadUnpacked](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/cbdd727f-5b63-435b-b5ac-1994e0a64600)

6. To finalize, pick the **`build`** folder that's inside the **cdc-tools-chrome-extension-1.1.0**

![UpgradeChrome_PickBuildFolder](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/28ff4278-baa3-4aec-9531-aa5d81d5ee22)

7. After you do all those steps, the extensions should be visible and you should have the newest version of the **SAP Customer Data Cloud toolkit tool** 

# Use Different Credentials
To use the SAP Customer Data Cloud toolkit Chrome extension, you must set the **`User Key`** and **`Secret Key`** that will be used to complete the requests.

1. On the top bar of the SAP Customer Data Cloud Console, you can see a new button that is now available

![DifferentCredentials_FridgeIcon](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/497fdb66-770f-4b9e-97b2-36495e0d8817)

2. After clicking the button, a popover will appear for you to configure your credentials

![emptyCredentials](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/729e3fde-5c6d-4db2-b39f-9e956bd80069)

3. Please set your SAP Customer Data Cloud user credentials

![filledCredentials](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/37254615/3bf9e3dd-4f48-436e-a273-e25cc11278c8)

4. You can now use SAP Customer Data Cloud toolkit

# Usage Tracker
After a successful use of the tool, you are prompted to send a tracking e-mail to measure usage so that we can continue to improve this project.
If you don't have a default e-mail client application configured, this popup will appear:

![image-2023-5-22_11-54-51](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/92848022/9153443d-38e8-4cc5-9b0a-f90161e498ca)

1. Select the option **Microsoft Exchange** and fill your **SAP e-mail address**.

After configured, the email window will be something like this:

![image2023-4-12_18-23-24](https://github.com/SAP/sap-customer-data-cloud-toolkit/assets/92848022/5bee129c-470e-4d34-bb2c-898d07291c95)

2. Just fill in the name of the project you are working on and hit send.
            