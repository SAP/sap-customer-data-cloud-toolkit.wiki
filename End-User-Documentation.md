<p>
  <br/>
</p>
<ac:structured-macro ac:macro-id="721af0f8-0a33-4d83-bb24-085a4cd39755" ac:name="expand" ac:schema-version="1">
  <ac:parameter ac:name="title">Installation</ac:parameter>
  <ac:rich-text-body>
    <p>
      <span>The steps below describe how to download and install the SAP Customer Data Cloud toolkit Chrome extension.</span>
    </p>
    <p>
      <span>1.  Navigate to the releases page to download the latest release: <a href="https://github.tools.sap/sap/sap-customer-data-cloud-toolkit/releases">https://github.tools.sap/cx-servicesautomation/cdc-tools-chrome-extension/releases</a>
      </span>
    </p>
    <p>2. Expand the <strong>
        <code>Assets</code>
      </strong> and click <strong>sap-customer-data-cloud-toolkit<span class="s1">-&lt;version&gt;.zip</span>
      </strong> to download the file</p>
    <p>
      <ac:image ac:width="741">
        <ri:attachment ri:filename="release.png"/>
      </ac:image>
    </p>
    <p>
      <br/>
    </p>
    <p>3. Unzip the <strong>sap-customer-data-cloud-toolkit</strong>
      <strong>
        <span class="s1">-&lt;version&gt;.zip</span>
      </strong> file</p>
    <p>4. Navigate to Google Chrome extensions (<a href="chrome://extensions/">chrome://extensions/</a>)</p>
    <p>
      <span>5. Enable the <strong>
          <code>Developer mode</code>
        </strong> by clicking the switch in the top right of the window</span>
    </p>
    <p>
      <span>
        <ac:image ac:thumbnail="true" ac:width="200">
          <ri:attachment ri:filename="Screenshot 2022-11-18 at 11.26.32.png"/>
        </ac:image>
      </span>
    </p>
    <p>6. If you are already using the SAP Customer Data Cloud toolkit chrome extension then click the "Remove" button; otherwise ignore this step.</p>
    <p>
      <ac:image ac:height="218">
        <ri:attachment ri:filename="chromeExtension.png"/>
      </ac:image>
    </p>
    <p>7. Click the "Load unpacked" button in top left of the window</p>
    <p>
      <ac:image ac:height="150">
        <ri:attachment ri:filename="Screenshot 2022-11-18 at 11.27.35.png"/>
      </ac:image>
    </p>
    <p>8. Go to the<span> </span>
      <code>the</code>
      <span> </span>directory where you unziped the <strong>sap-customer-data-cloud-toolkit-&lt;version&gt;.</strong>
      <strong>
        <code>zip</code>
      </strong> file in the step 3 and select the<span> </span>
      <strong>
        <code>build</code>
      </strong>
      <span> </span>directory to load the extension</p>
    <p>
      <ac:image ac:height="400">
        <ri:attachment ri:filename="Screenshot 2022-11-18 at 11.30.35.png"/>
      </ac:image>
    </p>
    <p>9. Navigate to<span> </span>
      <a href="https://console.gigya.com/" rel="nofollow" style="text-decoration: none;">https://console.gigya.com/</a>
      <span> and login, then check if the SAP Customer Data Cloud toolkit Chrome extension was loaded successfully</span>
    </p>
    <p>
      <ac:image ac:height="250" ac:thumbnail="true">
        <ri:attachment ri:filename="newVersion.png"/>
      </ac:image>
    </p>
  </ac:rich-text-body>
</ac:structured-macro>
<p class="auto-cursor-target">
  <br/>
</p>
<p class="auto-cursor-target">
  <br/>
</p>
<ac:structured-macro ac:macro-id="aadce6a0-0a6a-48ec-a9b7-6d0800f1489d" ac:name="expand" ac:schema-version="1">
  <ac:parameter ac:name="title">Site Deployer</ac:parameter>
  <ac:rich-text-body>
    <p>The Site Deployer functionality can be used to create sites in bulk and also generate site structures based on best practices.</p>
    <p>1. Open the <span>
        <strong>
          <code>Site Deployer</code>
        </strong>
      </span> tab on the main menu</p>
    <p>
      <ac:image ac:height="250" ac:thumbnail="true">
        <ri:attachment ri:filename="Screenshot 2022-11-18 at 11.00.14.png"/>
      </ac:image>
    </p>
    <p>2. Specify the site domain, choose the data centers, select the site structure you want to generate and click on <span>
        <strong>
          <code>Create Structure</code>
        </strong>
      </span>
    </p>
    <p>
      <ac:image ac:height="250">
        <ri:attachment ri:filename="Screenshot 2022-11-18 at 10.55.44.png"/>
      </ac:image>
    </p>
    <p>3. You can personalize the sites that will be created on the preview table </p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 15.31.12.png"/>
      </ac:image>
    </p>
    <p>4. You can also add parent and child sites manually by clicking <span>
        <strong>
          <code>Add Parent Site</code>
        </strong>
      </span> on the bottom of the table or <span>
        <strong>
          <code>Create Child Site</code>
        </strong>
      </span> on the <span>
        <strong>
          <code>...</code>
        </strong>
      </span> popover menu.</p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 15.32.51.png"/>
      </ac:image>
    </p>
    <p>5. You can choose configurations from a source site to be copied to the new site </p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 15.33.37.png"/>
      </ac:image>
    </p>
    <p>5.1 By clicking on Add button the Copy Configuration Dialog is displayed. There, you can select the source site from where you want to copy configurations to the new site</p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 15.35.53.png"/>
      </ac:image>
    </p>
    <p>5.2 After selecting a source site, you can choose which configurations you want to copy to the new Site. Once you are done, press the Save button. If you press the Cancel button, the dialog is closed</p>
    <p>
      <ac:image>
        <ri:attachment ri:filename="image-2023-5-31_9-0-58.png"/>
      </ac:image>
    </p>
    <p>5.4. When copying the dataflows configuration, to attribute a value to the variables for the dataflow you will need to click on the gear icon that's after the dataflow name.  </p>
    <p>
      <ac:image ac:height="235">
        <ri:attachment ri:filename="image-2023-5-31_9-11-59.png"/>
      </ac:image>
    </p>
    <p>5.5. When you are happy with the name, you can press the Save button.</p>
    <p>
      <ac:image ac:height="400">
        <ri:attachment ri:filename="image-2023-5-31_9-19-26.png"/>
      </ac:image>
    </p>
    <p>
      <br/>
    </p>
    <p>5.6 If a configuration was set to be copied to the new site, you can edit it or remove it by pressing one of the corresponding buttons</p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 15.37.07.png"/>
      </ac:image>
    </p>
    <p>
      <br/>
    </p>
    <p>6. After you're happy with the structure, click on <span>
        <strong>
          <code>Save</code>
        </strong>
      </span> to generate the sites or <span>
        <strong>
          <code>Cancel</code>
        </strong>
      </span> to clear the preview table</p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2022-11-18 at 10.57.50.png"/>
      </ac:image>
    </p>
    <p>7. If there is any error, you will receive an error message</p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2022-11-18 at 11.02.58.png"/>
      </ac:image>
    </p>
    <p>7.1. To see more details, just click the error message</p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2022-11-18 at 11.03.16.png"/>
      </ac:image>
    </p>
    <p>8. If all sites were created successfully, a success message will appear</p>
    <p>
      <ac:image ac:height="150">
        <ri:attachment ri:filename="Screenshot 2022-11-18 at 11.04.27.png"/>
      </ac:image>
    </p>
    <p>9. If all sites were created successfully, but an error occurred while copying the site configurations, you will receive a success message followed by the error message</p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 16.05.57.png"/>
      </ac:image>
    </p>
  </ac:rich-text-body>
</ac:structured-macro>
<p class="auto-cursor-target">
  <br/>
</p>
<ac:structured-macro ac:macro-id="e0eb1665-be9e-4a4a-a191-31ca6d47bf95" ac:name="expand" ac:schema-version="1">
  <ac:parameter ac:name="title">Email Templates</ac:parameter>
  <ac:rich-text-body>
    <p>The Email Templates functionality can be used to import and export custom email templates.</p>
    <ol>
      <li>Open the <em>Email Templates tab on the main menu</em>   <ac:image ac:height="250" ac:thumbnail="true">
          <ri:attachment ri:filename="image2023-1-19_10-59-4.png"/>
        </ac:image>
      </li>
      <li>
        <em>You can choose to export the templates that are already implemented or you can import new email templates   <ac:image ac:height="250">
            <ri:attachment ri:filename="image2023-1-19_16-38-18.png"/>
          </ac:image>
        </em>
      </li>
      <li>If you choose to export the email templates the current email templates folder <em>cdc-toolkit-email-templates.zip </em>will be downloaded</li>
    </ol>
    <p>     </p>
    <p>
      <em>       4. To import a new email template click on the button <strong>
          <code>Import All</code>
        </strong>
      </em>
    </p>      <ac:image ac:thumbnail="true" ac:width="200">
      <ri:attachment ri:filename="image2023-1-19_15-29-36.png"/>
    </ac:image>
    <p>
      <br/>
    </p>
    <p>     <ac:image ac:height="204">
        <ri:attachment ri:filename="image2023-1-19_12-2-6.png"/>
      </ac:image>
    </p>
    <p>       5. Choose the zip file that you want to import and click on the <strong>Import</strong> button</p>
    <p>     <ac:image ac:height="204">
        <ri:attachment ri:filename="image2023-1-19_12-3-19.png"/>
      </ac:image>
    </p>
    <p>
      <br/>          <ac:image ac:height="202">
        <ri:attachment ri:filename="image2023-1-19_14-40-14.png"/>
      </ac:image>
    </p>
    <p>
      <br/>
    </p>
    <p>
      <em>       6. If there is any error with the html files you will receive an error, but you can still continue with the import, to continue click on the <strong>Continue </strong>button</em>
    </p>
    <p>
      <br/>
    </p>
    <p>
      <em>     <ac:image ac:height="150">
          <ri:attachment ri:filename="image2023-1-19_15-6-29.png"/>
        </ac:image>
      </em>
    </p>
    <p>
      <em>       6.1. To see more details, just click on the error message </em>
    </p>
    <p>
      <em>    <ac:image ac:height="250">
          <ri:attachment ri:filename="image2023-1-19_15-7-11.png"/>
        </ac:image>
      </em>
    </p>
    <p>
      <em>       6.2. If there's an error with the other files there will appear an error message that will not let you continue with the import </em>
    </p>
    <p>
      <em>    <ac:image ac:height="178">
          <ri:attachment ri:filename="image2023-1-19_15-15-32.png"/>
        </ac:image>
      </em>
    </p>
    <p>       7. If all email templates are imported successfully, a success message will appear</p>
    <p>    <ac:image ac:height="143">
        <ri:attachment ri:filename="image2023-1-19_15-11-15.png"/>
      </ac:image>
    </p>
    <p>
      <br/>
    </p>
    <p>          </p>
    <p>
      <br/>
    </p>
    <p>
      <br/>
    </p>
  </ac:rich-text-body>
</ac:structured-macro>
<p class="auto-cursor-target">
  <br/>
</p>
<ac:structured-macro ac:macro-id="e95c6bb5-a3d4-4ea2-9f1d-3a17672320a0" ac:name="expand" ac:schema-version="1">
  <ac:parameter ac:name="title">SMS Templates</ac:parameter>
  <ac:rich-text-body>
    <p>The SMS Templates functionality can be used to import and export custom email templates.</p>
    <p>
      <br/>
    </p>
    <ol>
      <li>Open the <strong>SMS Templates</strong> tab on the main menu</li>
    </ol>
    <p>    <ac:image ac:height="250" ac:thumbnail="true">
        <ri:attachment ri:filename="image2023-1-19_15-25-45.png"/>
      </ac:image>
    </p>
    <p>       2. Here you can choose to export the templates that are already in use by clicking on the <strong>Export All </strong>button or you can import a new set of sms templates by clicking on the <strong>Import All </strong>button</p>
    <p>           <ac:image ac:height="250">
        <ri:attachment ri:filename="image2023-1-19_15-48-23.png"/>
      </ac:image>
    </p>
    <p>       3. If you choose to click on the <strong>Export All </strong>button the <em>cdc-toolkit-sms-templates.zip </em>file will be downloaded </p>
    <p>       4. If you choose to click on the <strong>Import All </strong>button the <em>Import SMS templates window </em>will open up and you need to choose the zip file that you want to import</p>
    <p>    <ac:image ac:height="203">
        <ri:attachment ri:filename="image2023-1-19_15-54-7.png"/>
      </ac:image>
    </p>
    <p>       5.After you choose the zip file you can click on the <strong>Import </strong>button to continue</p>
    <p>    <ac:image ac:height="204">
        <ri:attachment ri:filename="image2023-1-19_16-27-24.png"/>
      </ac:image>
    </p>
    <p>       6. If there's an error with your import file, an error message will appear</p>
    <p>    <ac:image ac:height="176">
        <ri:attachment ri:filename="image2023-1-19_16-32-44.png"/>
      </ac:image>
    </p>
    <p>       6.1. <span style="color: rgb(0,0,0);">To see more details, just click on the error message</span>
    </p>
    <p>
      <span style="color: rgb(0,0,0);">    <ac:image ac:height="250">
          <ri:attachment ri:filename="image2023-1-19_16-34-26.png"/>
        </ac:image>
      </span>
    </p>
    <p>
      <br/>
    </p>
    <p>       7. <span style="color: rgb(0,0,0);">If the SMS templates are imported successfully, a success message will appear</span>
    </p>
    <p>    <ac:image ac:height="143">
        <ri:attachment ri:filename="image2023-1-19_16-27-59.png"/>
      </ac:image>
    </p>
    <p>
      <br/>
    </p>
    <p>
      <br/>
    </p>
    <p>
      <br/>
    </p>
    <p>
      <br/>
    </p>
  </ac:rich-text-body>
</ac:structured-macro>
<p class="auto-cursor-target">
  <br/>
</p>
<ac:structured-macro ac:macro-id="add2caac-a058-4e11-bbbb-c005ca483256" ac:name="expand" ac:schema-version="1">
  <ac:parameter ac:name="title">Copy Configuration Extended</ac:parameter>
  <ac:rich-text-body>
    <p>The Copy Configuration Extended functionality can be used to copy configurations from the current site to multiple target sites.</p>
    <ol>
      <li>Open the Copy Configuration Extended tab in the main menu</li>
    </ol>
    <p>
      <ac:image ac:width="230">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 16.33.05.png"/>
      </ac:image>
    </p>
    <p>2. You can choose multiple target to sites to copy the configurations. A list of the available target sites is present as suggestions that allow auto complete on input</p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 16.38.23.png"/>
      </ac:image>
    </p>
    <p>3. You are not allowed to choose the current site as a target site, or to choose the same target site more than once. If you try, an error message is presented</p>
    <p>
      <ac:image ac:width="500">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 16.41.37.png"/>
      </ac:image>
    </p>
    <p>
      <ac:image ac:width="502">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 16.41.56.png"/>
      </ac:image>
    </p>
    <p>4. You can select which configurations you want to copy. When all target sites and configurations are set, you can press the Save button</p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 16.39.00.png"/>
      </ac:image>
    </p>
    <p>6. To copy the dataflows you can just select the Dataflow checkbox, and if you need to attribute a value to the variables for the dataflow you will need to click on the gear icon after the dataflow name.  </p>
    <p>
      <ac:image ac:height="400">
        <ri:attachment ri:filename="image-2023-5-30_17-47-9.png"/>
      </ac:image>
    </p>
    <p>7.After clicking on the gear icon the user will need to insert the name of the variables on the textboxes. When all inputs are written, you can press the Save button.</p>
    <p>
      <ac:image ac:height="250">
        <ri:attachment ri:filename="image-2023-5-30_17-52-48.png"/>
      </ac:image>
    </p>
    <p>5. If all configurations are copied without errors, a success message is presented</p>
    <p>
      <ac:image ac:width="400">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 16.39.33.png"/>
      </ac:image>
    </p>
    <p>6. If an error occurs, an error message is presented and also associated to the corresponding configuration and target site</p>
    <p>
      <ac:image ac:width="776">
        <ri:attachment ri:filename="Screenshot 2023-04-14 at 17.07.52.png"/>
      </ac:image>
    </p>
    <p>
      <br/>
    </p>
    <p>
      <br/>
    </p>
  </ac:rich-text-body>
</ac:structured-macro>
<p class="auto-cursor-target">
  <br/>
</p>
<p class="auto-cursor-target">
  <br/>
</p>
<ac:structured-macro ac:macro-id="59a0acfa-8a2c-4da4-9c80-23e41bf90c95" ac:name="expand" ac:schema-version="1">
  <ac:parameter ac:name="title">Upgrade Chrome Extension</ac:parameter>
  <ac:rich-text-body>
    <p>Here you can learn where you can upgrade your chrome extension to a newer one.</p>
    <ol>
      <li>If you notice a red exclamation point above the <em>Customer Data Cloud toolkit </em>that means that there's a new version and you should upgrade your extension, to do that click on the link that says <em>Download SAP Customer Data Cloud toolkit</em>
      </li>
    </ol>
    <p>        <ac:image ac:height="250" ac:thumbnail="true">
        <ri:attachment ri:filename="MicrosoftTeams-image.png"/>
      </ac:image>
    </p>
    <p>        2.That will take you to the github page that contains the newer version and you just have to click on the <em>build </em>file that's inside <strong>Assets </strong>and the <em>cdc-tools-chrome-extension-1.1.0.zip</em> will be downloaded.</p>
    <p>        <ac:image ac:height="250">
        <ri:attachment ri:filename="image2023-1-20_15-56-28.png"/>
      </ac:image>  </p>
    <p>       3. The next will be replacing the previous extension with the newer one that was downloaded, for that click on puzzle piece that is on the top right corner of your browser and go to <em>Manage extensions</em>
    </p>
    <p>        <ac:image ac:height="250" ac:thumbnail="true">
        <ri:attachment ri:filename="image2023-1-20_16-2-6.png"/>
      </ac:image>
    </p>
    <p>
      <br/>
    </p>
    <p>       4. On the <em>Manage extensions </em>page you are going to remove the previous <em>SAP Customer Data Cloud toolkit </em>
      <em> </em>
    </p>
    <p>
      <em>       <ac:image ac:height="150" ac:thumbnail="true">
          <ri:attachment ri:filename="image2023-1-20_16-7-25.png"/>
        </ac:image>
      </em>
    </p>
    <p>     5. Then after you extract the zip folder click on the <em>Load unpacked</em> option to load the new version</p>
    <p>        <ac:image ac:height="150">
        <ri:attachment ri:filename="image2023-1-20_16-8-53.png"/>
      </ac:image>
    </p>
    <p>
      <br/>
    </p>
    <p>       6. To finalize, pick the <em>Build </em>folder that's inside the <em>cdc-tools-chrome-extension-1.1.0</em>
    </p>
    <p>        <ac:image ac:height="250">
        <ri:attachment ri:filename="image2023-1-20_16-13-8.png"/>
      </ac:image>
    </p>
    <p>
      <br/>
    </p>
    <p>      7.After you do all those steps, the extensions should be visible and you should have the newest version of the SAP Customer Data Cloud toolkit tool</p>
    <p>
      <br/>
    </p>
    <p>
      <br/>
    </p>
  </ac:rich-text-body>
</ac:structured-macro>
<p class="auto-cursor-target">
  <br/>
</p>
<ac:structured-macro ac:macro-id="03965e97-17b6-42ba-bf16-a9c3a33e891d" ac:name="expand" ac:schema-version="1">
  <ac:parameter ac:name="title">Use Different Credentials</ac:parameter>
  <ac:rich-text-body>
    <p>To use the SAP Customer Data Cloud  toolkit Chrome extension, you must set the <span>
        <strong>
          <code>User Key</code>
        </strong>
      </span> and <span>
        <strong>
          <code>Secret Key</code>
        </strong>
      </span> that will be used to complete the requests.</p>
    <p>1. On the top bar of the SAP Customer Data Cloud Console, you can see a new button that is now available</p>
    <p>
      <ac:image ac:width="439">
        <ri:attachment ri:filename="Screenshot 2022-11-18 at 11.01.06.png"/>
      </ac:image>
    </p>
    <p>2. After clicking the button, a popover will appear for you to configure your credentials</p>
    <p>
      <ac:image ac:height="250" ac:thumbnail="true">
        <ri:attachment ri:filename="emptyCredentials.png"/>
      </ac:image>
    </p>
    <p>3. Please set your SAP Customer Data Cloud user credentials</p>
    <p>
      <ac:image ac:height="250" ac:thumbnail="true">
        <ri:attachment ri:filename="filledCredentials.png"/>
      </ac:image>
    </p>
    <p>4. You can now use SAP Customer Data Cloud  toolkit</p>
  </ac:rich-text-body>
</ac:structured-macro>
<p class="auto-cursor-target">
  <br/>
</p>
<h2>Usage Tracker</h2>
<p>After a successful use of the tool, you are prompt to send a tracking e-mail to measure usage so that we can continue to improve this project.</p>
<p>If you don't have a default e-mail client application configured, this popup will appear:</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="image-2023-5-22_11-54-51.png"/>
  </ac:image>
</p>
<p>Select the option <strong>Microsoft Exchange</strong> and fill your <strong>SAP e-mail address</strong>.</p>
<p>After configured, the email window will be something like this:</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="image2023-4-12_18-23-24.png"/>
  </ac:image>
</p>
<p>Just fill with the name of the project you are working on and hit send.</p>
<p class="auto-cursor-target">
  <br/>
</p>
