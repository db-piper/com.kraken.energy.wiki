# Tracking Energy, Power and Charges

The _Tariff Device_ tracks the live consumption data reported by the _Octopus Home Mini_ via _Kraken_. It calculates the _value_ of the energy tracked using pricing data for the _Tariff_. Each Tariff relates to a _Product_. Tariffs and Products are both identified by a unique code.

Octopus supply their customers through many different products and tariffs. Each product has specific characteristics including:

* Whether the tariff is for consumption of energy (_import_) or generation of energy (_export_)
* Whether the price is variable or fixed for an extended period (typically a year)
* Whether the price includes multiple price _registers_ (e.g. different prices for day use or night use)
* Whether the price changes during the day according to a fixed pattern that reflects average patterns of demand (Tariff Slots)
* Whether the price varies every 30 minutes according to market price (Agile tariffs)
* Whether the tariff supports Smart Devices and automates the cost effective use of these devices (Dispatch Slots via Intelligent Tariffs)

The _Tariff Device_ will change its appearance depending on the type of tariff registered on the account.

## Import Tariffs

Track the energy being consumed (imported) and its cost.

### Complex Tariffs

Many import tariffs are examples of more complex tariffs. The image shows a Tariff Device set up for the Cosy Octopus product - this is a relatively complex tariff that is fixed for a year. Cosy Octopus charges three different charge rates. The day is divided up into 7 _Tariff Slots_; each Tariff Slot is allocated to one of the charge rates. Charge rates vary according the details of the Tariff - fixed tariffs change once a year; variable tariffs in-line with the Ofgem Price Cap. The pattern of slots and which charge rate is assigned to which slot changes very infrequently. 

<img width="500" height="520" alt="image" src="https://github.com/user-attachments/assets/d1e549ed-683b-4897-8fc9-3071d8da79d4" />

### Pricing Quadrants

Pricing quadrants are a mechanism to allow price comparisons between different Tariff Slots. The band between the lowest and highest price is divided into 4 equal parts and each Slot Price is numbered according to the quadrant in which it lies. Cheapest prices are in quadrant zero and the most expensive to quadrant three. Using flows, you can automate actions depending on the current quadrant.

In the example image, the next slot's price quadrant is lower than that of the current slot. It would be beneficial to have Homey flows that trigger activity during the next slot rather than the current slot.

## Export Tariffs

Track energy being generated (exported) and revenue being earned.

### Simple Tariffs

Export Tariffs are normally _simple tariffs_ that adhere to a single price throughout the day. The concept of Tariff Slots is not relevant to this type of tariff. The view of the Tariff Device is simplified as a result. It reports usage and expenditure day-by-day rather than slot-by-slot.