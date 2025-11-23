# The Tariff Device

The _Tariff Device_ tracks the live consumption data reported by the _Octopus Home Mini_ via _Kraken_. It calculates the _value_ of the energy tracked using pricing data for the _Tariff_. Each Tariff relates to a _Product_. Tariffs and Products are both identified by a unique code.

Octopus supply their customers through many different products and tariffs. Each product has specific characteristics including:

* Whether the tariff is for consumption of energy (_import_) or generation of energy (_export_)
* Whether the price is variable or fixed for an extended period (typically a year)
* Whether the price includes multiple price _registers_ (e.g. different prices for day use or night use)
* Whether the price changes during the day according to a fixed pattern that reflects likely patterns of demand
* Whether the price varies every 30 minutes according to market price

The _Tariff Device_ will change its appearance depending on the type of tariff registered on the account.

## Import Tariffs

Track the energy being consumed (imported) and its cost. 

The image shows a Tariff Device set up for the Cosy Octopus product - the tariff is fixed for a year. Cosy Octopus charges three different charge rates. The day is divided up into 7 _Tariff Slots_; each Tariff Slot is allocated to one of the charge rates. Charge rates vary according the details of the Tariff - fixed tariffs change once a year; variable tariffs in-line with the Ofgem Price Cap. The pattern of slots and which charge rate is assigned to which slot changes very infrequently. 

<img width="490" height="520" alt="image" src="https://github.com/user-attachments/assets/da40169f-3085-4416-86e8-047dea0741e6" />
