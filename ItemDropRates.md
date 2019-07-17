# ItemDropRates

**Author:** <a href="azakhi">azakhi</a>

**Last Updated:** January 31, 2018

**In Categories:** <a href="TPS%20Farming%20and%20Looting%3A%20Loot%20System%20Overhauls">Loot System Overhauls</a>

## Download Methods

<table>
<tr>
<td align="center">
<b><a href="https://raw.githubusercontent.com/BLCM/BLCMods/master/Pre%20Sequel%20Mods/azakhi/ItemDropRates.txt">Download from Github</a></b>
<br/>
<em>(right click and "Save Link As")</em>
</td>
</tr>
</table>

<table>
<tr>
<td align="center">
<b><a href="https://github.com/BLCM/BLCMods/tree/master/Pre%20Sequel%20Mods/azakhi/ItemDropRates.txt">View on Github</a></b>
<br/>
<em>(after clicking, right click on "Raw" or<br/>"Download," and then "Save Link As")</em>
</td>
</tr>
</table>

## README

Affects ratio of rarities of (probably) all items. Does not affect quantity.

The changed variable is `ValueFormula->Multiplier->BaseValueConstant` of related Weight_X_XXXX objects.

Ratio Calculation (It is my guess):
Numbers corresponds to amount of that rarity you will probably see in a pool of items with an amount of total of all rarities. E.g. let the values for White, Green and Blue rarity be only possible rarities and their values be 100, 10 and 1. This means for every 111 items you get probably 100 of them will be White, 10 will be Green and 1 will be Blue.

Changes:

| Rarity | Old Value | New Value |
| --- | --- | --- |
| Weight_1_Common | 100 | 100 |
| Weight_2_Uncommon | 10 | 20 |
| Weight_3_Uncommoner | 5 | 12 |
| Weight_4_Rare | 1 | 3.5 |
| Weight_5_VeryRare | 0.1 | 0.6 |
| Weight_6_Legendary | 0.01 | 0.12 |

[View whole README on Github](https://github.com/BLCM/BLCMods/tree/master/Pre%20Sequel%20Mods/azakhi/Readme.MD)

## Description (from inside mod)

    White items
