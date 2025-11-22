# Device Creation

Devices are created by choosing _Add Device_ and choosing Kraken Energy from the list of apps. 
<p><img width="145" height="65" alt="Image" src="https://github.com/user-attachments/assets/a121d5e9-b0e4-49b9-ae24-11b17938e23a" /></p>.

The Driver selection page is presented. There is only one driver - Metering Device. Selecting this driver presents the Driver confirmation page:
<p><img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/c67af13e-75c6-45cd-b0e1-6a68d7549ad1" /></p>


Pressing **Connect** will present the _Account Authorization_ page.

## Account Authorization
To access data from your Octopus Account via Kraken, the App needs to know some basic credentials. These are NOT the same credentials that you use to access your account information using the Octopus Website or the Octopus App on your mobile device - that account information remains secure. 

To access your Octopus Account data in Kraken, the App needs to know your _Account Number_ and a special _API Key_. All methods of accessing Kraken data on line use these two items of information. If you don't have an API Key, you can obtain one [here](https://octopus.energy/dashboard/new/accounts/personal-details/api-access). 

### Account Authorization Page
<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/a9b5f3db-7692-414a-a279-64680f84f179" />

The Account Authorization page gives clues to the format of both pieces of data. The _Account Number_ is 10 characters long in the form _A&#8209;9A999999_. The API key is 32 characters long and normally starts _sk_live__

If the credentials that you provide are accepted you will be presented with a set of device icons for the devices that are available to you.

## Device Selection
Only devices that fit with the data in your account will be presented for creation. All users will be offered an _Import Tariff_ device and an _Octopus Account_ device. 

### Export and Intelligent Tariffs
If you also have an export tariff associated with your account, you will be offered an _Export Tariff_ device. Intelligent Tariff users will be offered _Smart Energy Devices_ - one for each Smart Device configured on the Octopus account.

## Confirming Device Creation
By default all available devices are pre-selected. Pressing _Confirm_ will create the devices that you have selected. 

### Viewing Your Homey Devices
The devices will be immediately visible on the _Devices_ page of the Homey App or Web App. Initially the capability values will all be _null_ (shown as a dash). The app refreshes the data from Kraken on a one minute timed loop. One minute after creation, the capabilities of the devices should be populated with data from your account and live consumption data from your _Octopus Home Mini_.
