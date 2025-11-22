# Access Octopus Account Data In Homey

![Person controlling energy in a domestic setting](https://apps.homeycdn.net/app/com.kraken.energy/25/9b2be536-b1bd-4c5a-a8bf-e9256f0fdb61/assets/images/kraken_energy_monitoring_medium.png)

The **Kraken Energy** app for Homey Pro gives access to Octopus Energy account data and to live consumption data using the _Octopus Home Mini_. The _Octopus Home Mini_ is a prerequisite for the successful use of the app.

## Homey Driver
There is one driver class called _Metering Devices_.  It uses a simple image of the Octopus Home Mini as its image:
<p><img src="https://github.com/user-attachments/assets/239c3580-794b-453b-bca6-18cd0c265625" width=50 height=50></p>

All Homey Devices in the App are created and controlled by this driver class.
