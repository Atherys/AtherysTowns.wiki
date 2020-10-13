The towns tax system has a degree of complexity to it which this article will attempt to clear up.

## How Taxes Are Calculated
The basic tax formula is as follows:
```
(town base tax) + (town area tax) + (town resident tax)
```
Each of these parts can be modified by their configured amounts and conditional modifiers, explained below

### Tax Amounts
* Base Tax
  * Town base tax is taken directly from the configuration ( `taxes.base-tax` )
  * It is conditionally multiplied by the `pvp-tax-modifier` if the town has PvP enabled.
* Per Block Area Tax
  * Town area tax is calculated by multiplying the `taxes.per-block-area-tax` amount by the total area of the town.
  * If a town is oversize ( it has claimed more area than its allowed maximum ), the additional area which is over the maximum size will be taxed as normal, and then multiplied by the `oversize-area-tax-modifier`.
* Per Resident Tax
### Tax Modifiers
#### Oversize Area Tax Modifier
#### PvP Tax Modifier
#### Nation Tax Modifier

## Configuration