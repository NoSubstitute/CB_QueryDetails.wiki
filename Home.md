# CB_QueryDetails
Webapp that queries Google ChromeosDevices API for details on provided serial number in URL
## Now with the ability to Disable and Re-enable devices!
## Demo site here
https://sites.google.com/no-substitute.com/tools/cb-tools/cb_lookup

## Disable
![CB_QueryDetails interface after disabling device](https://drive.google.com/uc?export=download&id=1xdgIdbgC597tLw_Z1y5VinfeW4bq3cbH)

## Enable
![CB_QueryDetails interface after enabling device](https://drive.google.com/uc?export=download&id=1by7cw5iGc5xlt3iz9K4gy48GxUVvQVwg)

Create a new project in https://script.google.com (name it CB_QueryDetails) and add the all files listed here as files in your project. The .html files are of course created with "File/New/HTML file" in the menu. The .gs files are created with "File/New/Script file".

Then you save all your code and go to _Deploy_ as web app.

Choose to run the app as "User accessing the web app". You have to make sure each user that needs to use it actually has a proper admin role with the necessary access to devices, else nothing happens. Also make sure to limit the web app to your domain users in the setting "Who has access to the app".

When you have selected your options, click _Deploy / New deployment_. You are then given the exec URL of your web app, which you can distribute to users who should have access to the app, and _more importanly_ is required for the most recent update of [CB_LookUp](https://github.com/NoSubstitute/CB_LookUp)!

If you ever need to change the code, don't forget to publish a new version under _Deploy / Manage deployments_ (don't use _Deploy/new deployment_), so your new code is made available to your users. While experimenting, you yourself can always use _Deploy / Test deployments_", which is a dev version of your code, which doesn't require publishing to run.

# PRIVACY POLICY

You are in full control of all the data. The script is only accessing data you yourself have access to. No data is sent anywhere, except between you and Google. No matter if you create a copy of my Sheet or my scripts, I will never gain access to any of your data. All data reading and writing is done by you on your own account.

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.me/NoSubstitute)