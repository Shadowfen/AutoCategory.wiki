# Rule Function Page

## Item Type
```
type("arg1", ...)
```

Match item by item type arg1, OR arg2, OR ...

*Available Add-on Version:	1.03*

**Available Values:**

additive
armor
armor_booster
armor_trait
ava_repair
blacksmithing_booster
blacksmithing_material
blacksmithing_raw_material
clothier_booster
clothier_material
clothier_raw_material
collectible
container
costume
crown_item
crown_repair
deprecated
disguise
drink
dye_stamp

enchanting_rune - (matches aspect, essence, or potency)
enchanting_rune_aspect
enchanting_rune_essence
enchanting_rune_potency
enchantment_booster
fish
flavoring
food
furnishing
furnishing_material
glyph - (matches armor, jewelry, or weapon)
glyph_armor
glyph_jewelry
glyph_weapon
ingredient

jewelry_booster
jewelry_material
jewelry_raw_booster
jewelry_raw_material
jewelry_raw_trait
jewelry_trait
lockpick
lure
master_writ
mount
none
plug
poison
poison_base
potion
potion_base
racial_style_motif
raw_material
reagent
recall_stone
recipe

siege
soul_gem
spellcrafting_tablet
spice
style_material
tabard
tool
trash
treasure
trophy
weapon
weapon_booster
weapon_trait
woodworking_booster
woodworking_material
woodworking_raw_material

## Specialized Item Type
```
sptype("arg1", ...)
```

Match item by item specialized type arg1, OR arg2, OR ...

*Available Add-on Version:	1.03*

**Available Values:**

additive
armor
armor_booster
armor_trait
ava_repair
blacksmithing_booster
blacksmithing_material
blacksmithing_raw_material
clothier_booster
clothier_material
clothier_raw_material

collectible_monster_trophy
collectible_rare_fish
container
container_event
costume
crown_item
crown_repair
disguise
drink_alcoholic
drink_cordial_tea
drink_distillate
drink_liqueur
drink_tea
drink_tincture
drink_tonic
drink_unique
dye_stamp

enchanting_rune_aspect
enchanting_rune_essence
enchanting_rune_potency
enchantment_booster
fish
flavoring
food_entremet
food_fruit
food_gourmet
food_meat
food_ragout
food_savoury
food_unique
food_vegetable

furnishing_attunable_crafting_station
furnishing_crafting_station
furnishing_light
furnishing_material_alchemy
furnishing_material_blacksmithing
furnishing_material_clothier
furnishing_material_enchanting
furnishing_material_jewelry
furnishing_material_provisioning
furnishing_material_woodworking
furnishing_ornamental
furnishing_seating
furnishing_target_dummy

glyph (matches glyph_armor, glyph_jewelry, or glyph_weapon)
glyph_armor
glyph_jewelry
glyph_weapon
holiday_writ
ingredient_alcohol
ingredient_drink_additive
ingredient_food_additive
ingredient_fruit
ingredient_meat
ingredient_rare
ingredient_tea
ingredient_tonic
ingredient_vegetable

jewelry_booster
jewelry_material
jewelry_raw_booster
jewelry_raw_material
jewelry_raw_trait
jewelry_trait
lockpick
lure
master_writ
mount
none
plug
poison
poison_base
potion
potion_base
racial_style_motif_book
racial_style_motif_chapter
raw_material
reagent_animal_part
reagent_fungus
reagent_herb
recall_stone_keep

recipe_alchemy_formula_furnishing
recipe_blacksmithing_diagram_furnishing
recipe_clothier_pattern_furnishing
recipe_enchanting_schematic_furnishing
recipe_jewelry_sketch_furnishing
recipe_provisioning_design_furnishing
recipe_provisioning_standard_drink
recipe_provisioning_standard_food
recipe_woodworking_blueprint_furnishing

siege_ballista
siege_battle_standard
siege_catapult
siege_graveyard
siege_monster
siege_oil
siege_ram
siege_trebuchet
siege_universal

soul_gem
spellcrafting_tablet
spice
style_material
tabard
tool
trash
treasure

trophy_collectible_fragment
trophy_key
trophy_key_fragment
trophy_material_upgrader
trophy_museum_piece
trophy_recipe_fragment
trophy_runebox_fragment
trophy_scroll
trophy_survey_report
trophy_toy
trophy_treasure_map
trophy_upgrade_fragment

weapon
weapon_booster
weapon_trait
woodworking_booster
woodworking_material
woodworking_raw_material

## Equip Type
```
equiptype("arg1", ...)
```

Match item by equip type arg1, OR arg2, OR ...

Available Add-on Version:	1.03

Available Values:

chest
costume
feet
hand
head
invalid
legs
main_hand
neck
off_hand
one_hand
poison
ring
shoulders
two_hand
waist

## Filter Type
```
filtertype("arg1", ...)
```

Match item by filter type arg1, OR arg2, OR ...

Available Add-on Version:	1.03

Available Values:

alchemy
all
armor
blacksmithing
buyback
clothing
collectible
consumable
crafting
damaged
enchanting
furnishing
house_with_template
jewelry
jewelrycrafting
junk
miscellaneous
provisioning
quest
quickslot
reuse
style_materials
trait_items
weapons
woodworking

## Trait Type
```
traittype("arg1", ...)
```
Match item by trait type arg1, OR arg2, OR ...

Available Add-on Version:	1.03

Available Values:

_**Convenience Values:**_

traittype | Same As
---------|---------
divines | armor_divines
infused | armor_infused or jewelry_infused or weapon_infused_
intricate | any of armor_intricate or jewelry_intricate or weapon_intricate
nirnhoned | any of armor_nirnhoned or weapon_nirnhoned
ornate | any of armor_ornate or jewelry_ornate or weapon_ornate


_**ESO Values:**_

armor_divines
armor_impenetrable
armor_infused
armor_intricate
armor_nirnhoned
armor_ornate
armor_prosperous
armor_reinforced
armor_sturdy
armor_training
armor_well_fitted

deprecated

jewelry_arcane
jewelry_bloodthirsty
jewelry_harmony
jewelry_healthy
jewelry_infused
jewelry_intricate
jewelry_ornate
jewelry_protective
jewelry_robust
jewelry_swift
jewelry_triune

none

weapon_charged
weapon_decisive
weapon_defending
weapon_infused
weapon_intricate
weapon_nirnhoned
weapon_ornate
weapon_powered
weapon_precise
weapon_sharpened
weapon_training

## Armor Type
```
armortype("arg1", ...)
```

Match item by armor type arg1, OR arg2, OR ...

Available Add-on Version:	1.10

Available Values:

heavy
light
medium
none

## Weapon Type
```
weapontype("arg1", ...)
```
Match item by weapon type arg1, OR arg2, OR ...

Available Add-on Version:	1.10

Available Values:

axe
bow
dagger
fire_staff
frost_staff
hammer
healing_staff
lightning_staff
none
rune
shield
sword
two_handed_axe
two_handed_hammer
two_handed_sword

## Is New Item
```
isnew()
```

Match item if the item is new.

_Available Add-on Version:	1.03_


## Is Locked
```
islocked()
```

Match item if the item has been locked.

_Available Add-on Version:	1.26_

## Is Lockpick
```
islockpick()
```
Convenience function to detect lockpicks in inventory since, due to a Zenimax bug, lockpicks do not belong to `type("lockpick")`

_Available Addon version: 2.0_

## Is Bound Item
```
isbound()
```

Match item if the item is bound.

_Available Add-on Version:	1.03_


## Is Stolen Item
```
isstolen()
```

Match item if the item is stolen.

_Available Add-on Version:	1.03_


## Is BoP and Tradeable Item
```
isboptradeable()
```

Match item if the item is Bind on pickup and tradeable.

_Available Add-on Version:	1.03_

## Is Crafted Item
```
iscrafted()
```

Match item if the item is crafted. Now works with potions and poisons as well.

_Available Add-on Version:	1.05, 1.37_

## Is Learnable
```
islearnable()
```


## Is Assigned in Quickslots
```
isinquickslot()
```
Match item if the item is assigned in quick slots.

_Available Add-on Version:	1.03_

No Arguments

## Item Level
```
level()
```

Get Item's level for testing. Value range [1-50].

_Available Add-on Version:	1.03_

No Arguments, can be used in expression

## Item Champion Points Level (CP Level)
```
cp()
```

Get Item's CP level for testing. Value range [1-160].

_Available Add-on Version:	1.03_

No Arguments, can be used in expression

## Set Name String
```
set("arg1", "arg2", ...)
```
Match item by testing if it's set gear and its set name contains string arg1, OR arg2, OR ...

_Available Add-on Version:	1.03_

Arguments are strings to be searched, case insensitive

## Auto Set
```
autoset()
```
Auto generate set categories for each set gear.

_Available Add-on Version:	1.03_

No Arguments, will make more than one category

## Is Set
```
isset()
```
Match item if it has a set.

_Available Add-on Version:	1.16_

No Arguments

## Is Monster Set
```
ismonsterset()
```
Match item if it is from any monster set.

_Available Add-on Version:	1.16_

No Arguments

## Trait String
```
traitstring("arg1", "arg2", ...)
```
Match item by testing if the trait type contains string arg1, OR arg2, OR ...

_Available Add-on Version:	1.03_

Arguments are strings to be searched, case insensitive

## Bound Type
```
boundtype("arg1", ...)
```

Match item by bound type arg1, OR arg2, OR ...

_Available Add-on Version:	1.03_

Available Values:

none
on_equip
on_pickup
on_pickup_backpack
unset

## Keep for Researching
```
keepresearch()
```
Match item if the item is researchable.

_Available Add-on Version:	1.03_

No Arguments

## Sell Price

sellprice()
Get item's sell price.

_Available Add-on Version:	1.11_

No Arguments, can be used in expression

## Stack Size
```
stacksize()
```
Get item's stack size.

_Available Add-on Version:	1.15_

No Arguments, can be used in expression

## Is Learnable
```
islearnable()
```
Match item if the item is unknown by current character. This item can be a recipe or a motif book.

_Available Add-on Version:	1.11_

No Arguments

## Is Equipping Item
```
isequipping()
```
Match item if the item is equipping currently.

_Available Add-on Version:	1.03_

No Arguments

## Is In Bank
```
isinbank()
```
Match item if the item is in the bank.

_Available Add-on Version:	1.15_

No Arguments

## Quality
```
quality("arg1", ...)
```

Match item by quality arg1, OR arg2, OR ...

_Available Add-on Version:	1.12_

Available Values:

trash
normal
magic
arcane
artifact
legendary
grey - (same as trash)
white - (same as normal)
green - (same as magic)
blue - (same as arcane)
purple - (same as artifact)
gold - (same as legendary)

## Get Quality
```
getquality()
```

Get item's quality value.

_Available Add-on Version:	1.13_

No Arguments, need comparison expression with operators <, <=, ==(Equal), ~=(Not Equal), > or >= and with a valid number in range [0, 5]:

| **Quality** | **Value** |
| ----- | - |
| trash | 0 |
| normal | 1 |
|magic | 2
arcane | 3
artifact | 4
legendary | 5

## Get Max Traits
```
getmaxtraits()
```

When used with posions and potions, such as this rule:
```
type("poison","potion") and getmaxtraits() <=2

```
it can tell you which are crafted (i.e. having more than one trait).

_Available Add-on Version:	1.37_

No Arguments, need comparison expression with operator <, <=, ==(Equal), ~=(Not Equal), > or >= and with a valid number

## Char Level
```
charlevel()
```

Pull current character level. Can be used to compare item level to your character level with a custom rule.

_Available Add-on Version:	1.23_

## Char Champion Points
```
charcp()
```

Pull current character CP. Can be used to compare item level to your character CP with a custom rule.

_Available Add-on Version:	1.23_

## Item Name
```
itemname(arg1,...)
```

Match item if the item's name matches one of the arguments.
Returns true if the item name contains any of the provided strings (case insensitive), e.g. `itemname("Maelstrom", "Alkosh")`

_Available Add-on Version:	1.34_

# Built-in Add-on Support:

## (Iakoni's Gear Changer) Set Slot Index
```
setindex("arg1", ...)
```
Match item if the item is in set slot which index is arg1, OR arg2, OR ...

_Available Add-on Version:	1.03_

Available Value:

1
2
3
4
5
6
7
8
9
10

## (Iakoni's Gear Changer) Is In Set Slot
```
inset()
```
Match item if the item is included in any set slot.

_Available Add-on Version:	1.03_


## (FCO Item Saver) IsMarked
```
ismarked("arg1", ...)
```
Match item if the item is marked as arg1, OR arg2, OR ...

_Available Add-on Version:	1.09_

Available Value:

gear_1
gear_2
gear_3
gear_4
gear_5
sell
lock
research
deconstruction
improvement
sell_at_guildstore
intricate

1-10 | 11-20 | 21-30
---------|----------|---------
dynamic_1 | dynamic_11 | dynamic_21
dynamic_2 | dynamic_12 | dynamic_22
dynamic_3 | dynamic_13 |dynamic_23
dynamic_4 | dynamic_14 | dynamic_24
dynamic_5 | dynamic_15 | dynamic_25
dynamic_6 | dynamic_16 | dynamic_26
dynamic_7 | dynamic_17 | dynamic_27
dynamic_8 | dynamic_18 | dynamic_28
dynamic_9 | dynamic_19 | dynamic_29
dynamic_10 | dynamic_20 | dynamic_30


## (Alpha Gear) Alpha Gear Set Index
```
alphagear("arg1", ...)
```
Match item if the item is in set which index is arg1, OR arg2, OR ...

_Available Add-on Version:	1.15_

Available Value:[1-16], will make more than one category if there are multiple arguments

## (Tamriel Trade Centre) Market Price
```
getpricettc()
getpricettc("arg")
```
Get the price from TTC for testing. If no argument is presented, default is "suggested".

_Available Add-on Version:	1.15_

Available Values:
| arg | returns
| --- | -------
"average" | if there's an average price, return it, or return 0.
"suggested" | if there's a suggested price, return it, or return 0.
"both" | if there's a suggested price, return it, or if there's an average price, return it, or return 0.

## (Master Merchant) Market Price
```
getpricemm()
```
Get the price from MM for testing. If there's no price data, return 0.

_Available Add-on Version:	1.15_

## (Set Tracker) Is Tracked
```
istracked(arg1, ...)
```

Match if the item belongs to a defined tracked set in the SetTracker addon.

_Available Add-on Version:	1.32_

Argument(s) is one (or more) names of SetTracker defined sets.

--------------------------------------------------------------
# Tutorial
This is a tutorial, for those who want to take more control of your bag.

1. Open Addon Setting

   You will need to open this add-on setting in the game, if you want to customize your categories. You have two ways:

   * type `/ac` in chat then press 'enter'.
   * press 'ESC', then select SETTINGS -> Addons -> Auto Category
Looks like:



2. Rearrange your categories in your bag

   First, select a bag you want to modify. Currently support 'Backpack'/'Bank'.

   You must notice the headers added into your inventory already(If not, enable this add-on first.). Each header's name appears in the 'Categories' combo box. And you'll find its priority value to the right of the name. Higher priority means the position is more ahead:



   Select a category then drag the 'Category Priority' slider to a new value, then the order of this category will be changed immediately.

   An item only belongs to ONE category at the same time, so if you want to move an item to another category, you have to make its category's priority higher than its current one.

   Matching items will obey this priority, if an item is matched by 'BoE' and 'Set(xxx)', it will show in the highest priority one, not all of them.

3. Add/Remove a category in the bag

   You can find a 'Remove' button under the 'Category Priority' slider. If you click it, current selected category will be removed from the bag shown in the left. Don't worry, this category can still be used later.

   If you want to add a new category for this bag, look at the 'Add Category' section. You will need to do these steps:

   * Select a tag. (A tag is for grouping categories, one category can be put in only one tag)
   * Select a category from this tag.
   * Click 'Add' button under the 'Edit' button.
   * Then the category is moved to your bag. You will find it in the categories in bag settings.

   Bags can be customized separately.

4. Customize a category

   You can change a category's name, description, tag or even its rule to make better use of them. You can find more details about custom rules examples here.



   Click 'Learn Rules' or just go to the rules page to learn all of the available rules. You can request more if you want more conditions to filter items.

5. Ooooops I screwed it up!

   Just click 'X' to reset and confirm. Everything is fine now.

--------------------------------------------------------------
# Examples of Custom Rules
Example 1 - **Match multiple conditions**

Items matched by:

* Set is Necropotency
* Item level is cp 160
* Item trait is Divines or Infused
Rule:

```
set("Necropotency") and cp() == 160 and traitstring("divine", "infused")

```
Example 2 - **Use FCO Item Saver's api**

Items matched by:

* Marked as Gear1 in FCO Item Saver
Rule:

```
ismarked("gear_1")

```
Example 3 - **Exclude Conditions (Using 'not')**

Items matched by:

* Item is armor type
* Item is for research
* Item trait is not Divines or Infused
```
type("armor") and keepresearch() and not traittype("armor_infused", "armor_divines")

```
Example 4 - **Enhanced Deconstruct**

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
_**Acknowledgement: Page is based on the older version by Rockingdice**_