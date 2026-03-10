# CB_QueryDetails
Webapp that queries Google ChromeosDevices API for details on provided serial number in URL

Best used in combination with [CB_LookUp](https://github.com/NoSubstitute/CB_LookUp).
## Now with the ability to Wipe profiles, Powerwash, Disable, Re-enable and Deprovision devices!

# Swedish version!
I try to keep the English version up to date, but since I develop this for my own needs, the Swedish version often gets the new features and ideas first. Do check it out, as I comment in English, so the code should be fairly easy to understand anyway.

[CB_DeviceDetails can be found over here](https://github.com/NoSubstitute/CB_DeviceDetails)

## Demo site for English version here
https://tools.no-substitute.com/cb-tools/cb_lookup
<br>Demo doesn't have all features!

## Disable
![CB_QueryDetails interface after disabling device](https://drive.google.com/uc?export=download&id=1xdgIdbgC597tLw_Z1y5VinfeW4bq3cbH)

## Enable
![CB_QueryDetails interface after enabling device](https://drive.google.com/uc?export=download&id=1by7cw5iGc5xlt3iz9K4gy48GxUVvQVwg)

Create a new project in https://script.google.com (name it CB_QueryDetails) and add the all files listed here as files in your project. The .html files are of course created with "File/New/HTML file" in the menu. The .gs files are created with "File/New/Script file".

Then you save all your code and go to _Deploy_ as web app.

Choose to run the app as "User accessing the web app". You have to make sure each user that needs to use it actually has a proper admin role with the necessary access to devices, else nothing happens. Also make sure to limit the web app to your domain users in the setting "Who has access to the app".

When you have selected your options, click _Deploy / New deployment_. You are then given the exec URL of your web app, which you can distribute to users who should have access to the app, and _more importanly_ is required for the most recent update of [CB_LookUp](https://github.com/NoSubstitute/CB_LookUp)!

If you ever need to change the code, don't forget to publish a new version under _Deploy / Manage deployments_ (don't use _Deploy/new deployment_), so your new code is made available to your users. While experimenting, you yourself can always use _Deploy / Test deployments_", which is a dev version of your code, which doesn't require publishing to run.

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.me/NoSubstitute/25USD)