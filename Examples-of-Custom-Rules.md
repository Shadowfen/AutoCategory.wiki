## Example 1 - **Match multiple conditions**

Items matched by:

* Set is Necropotency
* Item level is cp 160
* Item trait is Divines or Infused
Rule:

```
set("Necropotency") and cp() == 160 and traittype("divine", "infused")
```
## Example 2 - **Use FCO Item Saver's api**

Items matched by:

* Marked as Gear1 in FCO Item Saver
Rule:

```
ismarked("gear_1")
```
## Example 3 - **Exclude Conditions (Using 'not')**

Items matched by:

* Item is armor type
* Item is for research
* Item trait is not Divines or Infused
```
type("armor") and keepresearch() and not traittype("armor_infused", "armor_divines")
```
## Example 4 - **Enhanced Deconstruct**

This rule combines several different ways that an item can be included in this group, combining base ESO information with addon integrations for FCOItemSaver, ItemSaver, and SetTracker. Note that you do not have to have all (or even any of these addons installed) for this rule to work. 

If for instance you do not have SetTracker installed, then the `istracked()` function provided by the AutoCategory-SetTracker integration will always return false so that it falls to the rest of your rule to match with an item.

Items matched by:
* Item `traittype` is intricate, or
* Item is marked for deconstruction by **ItemSaver** (using `ismarkedis()`), or
* Item is marked for deconstruction by **FCOIS** (using `ismarked()`), or
* Item is tracked by **SetTracker** (using `istracked()`) for "Sell/Decon", or
* Item matches both:
  * Item is either of type armor or weapon, and
  * Item does not belong to any set
* Item matches both:
  * Item's equipment type is either "head" or "shoulders", and
  * Item does not belong to a monster set

```
traittype("intricate") or ismarkedis("Decon") or ismarked("deconstruction")
 or istracked("Sell/Decon") or (type("armor","weapon") and not isset()) 
 or (equiptype("head","shoulders") and not ismonsterset())
```


--------------------------------------------------------------


_**Acknowledgement: Page is based on the older version by Rockingdice**_