# Updating Security Credentials
From time-to-time it may be necessary for you to change your data access credentials - in particular the Kraken _API Key_. If the API Key changes and you do not update this information in Homey, the Homey devices will no longer have access to your data in Kraken. 

Note, the reference to _re-pairing_ is not about _mending_ the devices. Rather it concerns re-establishing the pairing between your account data in Kraken and the Homey devices you have created.

## Starting to Re-Pair
Right click on any of your Kraken Energy app devices and choose the _Repair_ option. The account authorization page will be displayed:

<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/a9b5f3db-7692-414a-a279-64680f84f179" />

You need to specify both your _Account Reference_ and _API Key_, then press _Log In_. One minute later you should see the data in your Homey Devices begin to refresh.

## Confirming the Re-Pair is Successful

The best way to confirm that the re-pair has been fully successful is to observe capabilities to see that data is being updated. A good capability to observe is the "Slot Ave. Power" capability on the _Import Tariff_ device (the title may be "Day Ave. Power", depending on your tariff type). The value of this capability changes very frequently. By hovering over (web app), or touching the capability (mobile app), the title will change to the time that has elapsed since the data in the capability was last updated. If that's a minute or two (or even less), then it indicates that the capability is being updated.


