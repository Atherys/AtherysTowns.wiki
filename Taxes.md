The towns tax system is a method to manage inactive towns. The idea is to discourage town inactivity and clean up towns by removing them if they fail to pay their tax.

When a town is created, it will be taxed at regular intervals. Each town has its own timer for paying taxes.

## How Taxes Are Calculated
The basic tax formula is as follows:
```
[nation tax modifier] * [pvp-tax-modifier] * ((town base tax) + (town area tax) + (town resident tax)) + [town debt]
```
Each of these parts can be modified by their configured amounts and conditional modifiers, explained below

#### **`(town base tax)`**
Town base tax is taken directly from the configuration ( `taxes.base-tax` )
#### **`(town area tax)`**
Town area tax is calculated by multiplying the `taxes.per-block-area-tax` amount by the total area of the town.
If a town is oversize ( it has claimed more area than its allowed maximum ), the additional area which is over the maximum size will be taxed as normal, and then multiplied by the `oversize-area-tax-modifier`. For example, if a town is of size `3000/2000`, the area tax calculation will be `3000 * (per-block-area-tax) + 1000 * (oversize-area-tax-modifier) * (per-block-area-tax)`
#### **`(town resident tax)`**
Only active town residents contribute to the town tax ( `taxes.per-resident-tax` ). The definition of a tax resident is any player who is part of the town and was last online within a configured amount of time ( `taxes.inactive-resident-duration` ).
#### **`[nation tax modifier]`**
The entire final town tax sum is multiplied by the `nation tax modifier` if the town is part of a nation.
#### **`[pvp-tax-modifier]`**
The entire final town tax sum is multiplied by the `pvp-tax-modifier` if the town has PvP enabled.
#### **`[town debt]`**
When town tax is calculated, it also takes into account any debts the town has. The next tax is added on top of these debts.


### Tax Amounts
* Base Tax
  * Town base tax is taken directly from the configuration ( `taxes.base-tax` )
  * It is conditionally multiplied by the `pvp-tax-modifier` if the town has PvP enabled. In this case, the town base tax will be calculated as follows `(base-tax) * (pvp-tax-modifier)`
* Per Block Area Tax
  * Town area tax is calculated by multiplying the `taxes.per-block-area-tax` amount by the total area of the town.
  * If a town is oversize ( it has claimed more area than its allowed maximum ), the additional area which is over the maximum size will be taxed as normal, and then multiplied by the `oversize-area-tax-modifier`. For example, if a town is of size `3000/2000`, the area tax calculation will be `3000 * (per-block-area-tax) + 1000 * (oversize-area-tax-modifier) * (per-block-area-tax)`
* Per Resident Tax
  * Only active town residents contribute to the town tax ( `taxes.per-resident-tax` ). The definition of a tax resident is any player who is part of the town and was last online within a configured amount of time ( `taxes.inactive-resident-duration` ).

## Configuration
```python
taxes = {
    # Whether to enable the tax system. If disabled, no taxes will be collected
    is-enabled = true
    # How often to tax towns. A town will be taxed for the first time after its creation after this amount of time as well.
    tax-collection-interval = "12h"
    # How often to check if a town is ready to be taxed
    tax-timer-interval = "1m"
    # How long ago a town resident must have been last seen online in order to be considered inactive
    inactive-resident-duration = "14d"
    # The town base tax
    base-tax = 100
    # The per-resident tax
    per-resident-tax = 5
    # The per-block-area tax
    per-block-area-tax = 0.1
    # By how much to multiply oversize town area taxes
    oversize-area-tax-modifier = 1.25 # 25% increase. 1.0 would mean 0%.
    # By how much to multiply town base tax if the town has pvp enabled
    pvp-tax-modifier = 1.25
    # Minimum limit of how low a nation can set its own tax modifier
    min-nation-modifier = 1.0
    # Maximum limits of how high a nation can set its own tax modifier
    max-nation-modifier = 2.0
    # How often a town can fail to pay its town taxes before it is removed
    max-tax-failures-before-ruin = 3
}
```