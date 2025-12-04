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
Currently this app is only available as a _Test_ release. If you try to search for the app in the Homey App Store, you will not find it. You can install **Kraken Energy** [here](https://homey.app/en-gb/app/com.kraken.energy/Kraken-Energy/test/).

## Homey Driver
There is one driver class called _Kraken Devices_.  It uses a simple image of the Octopus Home Mini as its icon:
<p><img src="https://github.com/user-attachments/assets/239c3580-794b-453b-bca6-18cd0c265625" width=50 height=50></p>

All Homey Devices in the App are created and controlled by this driver class.

## Relationship Between Octopus and Kraken
Octopus is the energy brand that supplies energy to its customers using the tariffs associated with the customers' accounts. Kraken is the technology that Octopus has created and uses to administer all aspects of its energy supply business. Kraken is becoming increasingly independent of Octopus - it supplies the technology to other energy companies in the UK, Europe and more widely. There are signs that Kraken may be spun-out of Octopus as a separate business.

For the time-being this App supports Octopus customers to access their energy account data using the Kraken Technology.

## Managing Time

Handling time appropriately has been a major aspect of getting the App to work and to manage the data usefully and appropriately. First there is the complexity of daylight saving time. Changes to DST occur on different days each year. In the autumn, there is a day of 25 hours with times between 01:00:00.000 and 01:59:59.999 occurring twice. In the spring there is a day of 23 hours when times between 02:00:00.000 and 02:59:59.999 just disappear. 

The App also needs to handle leap years correctly.

Data reported by Kraken is all expressed in UTC (the same time base as GMT), so all date and time calculations (in practice every calculation in the app) need to account for these complexities. 

A Javascript utility called [Luxon](https://moment.github.io/luxon/#/) deals with these problems very well.

There are several overlapping cycles of time the App has to take into account. Rationalising these has been quite an intellectual challenge - who would have thought it could be so complicated? The App uses the following terminology:

| Cycle Name | Description |
|:---|:---|
| ### Chunk | A period of 30 minutes always starting and ending on a half-hourly boundary (xx:00 or xx:30). The pattern of chunks is imposed by the Smart Meter network in the UK that manages all its data in chunks. This is the heart-beat of the energy management system. In an Agile tariff, a different price is applied to each chunk. |

### Chunk
A period of 30 minutes always starting and ending on a half-hourly boundary (xx:00 or xx:30). The pattern of chunks is imposed by the Smart Meter network in the UK that manages all its data in chunks. This is the heart-beat of the energy management system. In an Agile tariff, a different price is applied to each chunk.

### Dispatch Slot
A number of contiguous _chunks_ that are charged at a discounted price to facilitate the use of smart devices under the control of an Intelligent Tariff. Dispatch Slots are of variable length and always begin and end at a _chunk_ boundary. The availability of Dispatch Slots is based on spot prices in the electricity market, consequently Dispatch Slots that are planned even in the very near future may change at short notice. Dispatch Slots are unpredictable.

### Tariff Slot
A number of contiguous _chunks_ defined by a tariff to support a regular pattern of pricing. For example, Cosy Octopus defines 7 tariff slots per day. Intelligent tariffs define 2 tariff slots in addition to being subjected to _dispatch slots_. Each tariff slot can be of different duration, but the pattern of tariff slots repeats every day. Tariff slots always begin and end at a _chunk_ boundary. Tariff slots are predictable.

### Day
The basic unit of billing activity, comprising 48 _chunks_ covering 24 hours (except when DST changes). Standing charges are applied once per day.

### Period
The time period over which an invoice is calculated. Normally 30 or 31 days (except Feb-Mar).
