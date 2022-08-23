# Item rolling

Performing any item roll will be done through WIRE. WIRE represents one roll as one chat card, the card progressing through various stages  depending on the properties of the item (whether it is an attack, requires a save, has damage, has associated effects etc.).

After the process is complete and any targeting, attack rolls, saves and damage rolls are done, separate damage cards are presented to apply any resulting damage (see below) and any effects defined for the item (on the effects tab, rarely used in the dnd5e system out of the box) are applied according to how they are set up (see below).

The caused damage and applied effects are collectively referred to as _applications_ for the purpose of this documentation. They can be defined to be **immediate**, **delayed** or **over time**. Immediate applications are applied as part of the roll by default, delayed and over time are really only labels that define what to do when a condition (see below) requires something to happen later on after the initial roll is already completed.

### Modifiers

It is good to be aware of the following available modifiers you can use when triggering the roll:

- **Alt pressed:** Make the roll with advantage (applicable to attacks)
- **Cmd/Ctrl pressed:** Make the roll with disadvantage (applicable to attacks)
- **Shift pressed:** Ignore WIRE for the roll, falling back to the functionality from dnd5e

# Concentration / master effect

Whenever a concentration spell or an item with an area of effect is used, a _master effect_ is created on the item user/caster. Concentration is generally preferred, but when it is not specified, a separate master effect is used. Examples of spells that need the master effect are _Spiritual Weapon_ and _Magic Circle_.

If the master effect is deleted, all the relevant things created as part of the spell are removed as well. This includes

- The area template attached to the item
- Any effects created on the targets
- Any statuses/conditions applied as a result of an effect

Note that it is possible to make effects have a duration of their own independent of the master effect and statuses can be made persistent (until switched off manually), but these are the exception.

# Conditions

Many spells and abilities affect things after the initial casting depending on various conditions. Some examples of these are:

- Things that are triggered as an action (attacking with a _Spiritual Weapon_, activating _Heat Metal_, escaping from a _Web_)
- Things that should happen every round (making a save to get released from a _Hold Person_)
- Things that are saved against only after a successful attack (poison from a spider's bite)
- Area triggered things (entering a _Moonbeam_, walking into _Darkness_)
- Making an attack (a paladin's _Smites_)

These are implemented using **conditions**. Conditions that are fulfilled result in an **updater** being triggered (see below).

There is a separate page detailing all the conditions available.

### Item conditions

Conditions can be applied to the item itself, as the following example from _Spirit Guardians_ illustrates:

![Spirit Guardians conditions](https://user-images.githubusercontent.com/1235386/186144310-c7c82076-a66d-4bbb-a990-2a9f8f560ea0.png)

Conditions on the item are generally triggered on the caster's turn or are tied to an area effect.

### Effect conditions

The most common location for conditions is on an applied effect. These are copied on to the effect applied on a target actor and mostly trigger on the effect recipient. Here is an example from _Divine Smite_:

![Divine Smite effect conditions](https://user-images.githubusercontent.com/1235386/186145303-e92ed19f-4828-4009-907c-112cf8a0a4fb.png)

# Updaters

Updaters are what happen as a result of a condition being triggered. These generally fall into three categories:

- Create a new chat card to activate the item again at a later time. Each condition can be set to use immediate, delayed or over time damage and/or effects.
- Apply only active effects to the recipient. The condition can be set to use immediate, delayed or over time effects.
- End the effect, optionally requiring a save or a skill check

There is a separate page available listing all the updaters available.

# Extended item damage parts

Items have damage defined as any number of damage rows technically referred to as **damage parts**. Out of the box, dnd5e has a column for damage dice and the damage type (which WIRE brings meaning to). WIRE adds two columns.

![Acid Arrow damage parts](https://user-images.githubusercontent.com/1235386/186146924-bbcacc87-2f27-4283-b76f-c141da0cf1b6.png)

### Halving

Each row can be given a halving option from the set **None on save/miss**, **Half on save/miss** and **Always full**. This is pretty self explanatory, but one thing is worth a note. If all damage for a spell **for a certain application type** (immediate, delayed, over time) is set to always full, a save is not made at all. Similarly, if an attack has damage at half or full, a damage roll is made despite the attack missing.

### Application type

Each activation of an item (see the page on how WIRE works) only activates damage and effects of a certain **application type**, the options being **immediate**, **delayed** and **over time**. All other entries are considered to not exist for the purposes of a particular roll or activation. So things like _Moonbeam_ that only have damage applied on the target's turn should not have any damage rows of the immediate type and no damage roll will be made as part of the initial casting.

# A skill check as an option to a save

![Web](https://user-images.githubusercontent.com/1235386/186148295-c89d4d05-5b51-4a50-888c-735f71a46006.png)

Some spells or abilities require the target to make a skill check rather than a saving throw to be released from its effects. The above example is from the _Web_ spell, where initial contact with the web requires a dex save, but failing that, getting released requires a strength check. The roll used depends on which updater is selected for the condition on the effect.

# Damage cards

![image](https://user-images.githubusercontent.com/1235386/186148757-a32cab2a-dc65-4e80-a44d-85ab2411372f.png)

When an item causes damage, a damage card is created. If a spell causes damage to multiple targets, the card will include them all as a list. Damage affecting PCs is presented to the players, while damage to NPCs is only presented to the GM. In case a spell damages both, two damage cards are created.

The damage can be applied or undone using the buttons on the card. The card also shows how much damage was done to hit points and/or temporary hit points and the amount of healing/gained temporary hit points.

Damage resistance, immunity and vulnerability are taken into account when calculating damage (see below) and the results of the calculation are displayed on the card.

# Damage resistance, immunity and vulnerability

# Template handling

# Variants

# Turn switching hot keys

# Round and turn change notifications

