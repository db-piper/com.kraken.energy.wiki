# Access Octopus Account Data In Homey

![Person controlling energy in a domestic setting](https://apps.homeycdn.net/app/com.kraken.energy/25/9b2be536-b1bd-4c5a-a8bf-e9256f0fdb61/assets/images/kraken_energy_monitoring_medium.png)

The **Kraken Energy** app for Homey Pro gives access to Octopus Energy account data and to live consumption data using the _Octopus Home Mini_. The _Octopus Home Mini_ is a prerequisite for the successful use of the app.

## Prerequisites
To use the **Kraken Energy** app you must:
1. Have an Octopus Account
2. Have an installed and functioning Octopus Home Mini device
3. Know the Octopus Account Number
4. Have obtained an API Key to give access to your Kraken Data (available [here](https://octopus.energy/dashboard/new/accounts/personal-details/api-access))

## Installation
Currently this app is only available as a _Test_ release. If you try to search for the app in the Homey App Store, you will not find it. You can install **Kraken Energy** [using this link](https://homey.app/en-gb/app/com.kraken.energy/Kraken-Energy/test/) or by clicking the App Store link below.

[<img width="783" height="196" alt="image" src="https://github.com/user-attachments/assets/8dfce966-eabe-4971-9208-0d607f94252c" />](https://homey.app/en-gb/app/com.kraken.energy/Kraken-Energy/test/)


## Homey Driver
There is one driver class called _Kraken Devices_.  It uses a simple image of the Octopus Home Mini as its icon:
<p><img src="https://github.com/user-attachments/assets/239c3580-794b-453b-bca6-18cd0c265625" width=50 height=50></p>

All Homey Devices in the App are created and controlled by this driver class.

## Relationship Between Octopus and Kraken
Octopus is the energy brand that supplies energy to its customers using the tariffs associated with the customers' accounts. Kraken is the technology that Octopus has created and uses to administer all aspects of its energy supply business. Kraken is becoming increasingly independent of Octopus - it supplies the technology to other energy companies in the UK, Europe and more widely. There are signs that Kraken may be spun-out of Octopus as a separate business.

For the time-being this App supports Octopus customers to access their energy account data using the Kraken Technology.