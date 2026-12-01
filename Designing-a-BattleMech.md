# Designing a BattleMech

The 'Mech editor has four panels: **Chassis** and **Armor** on the left, **Equipment** in the middle, **Summary** on the
right, and **Critical slots** across the bottom. A good order to work in is the one below.

## 1. Chassis

- **Tonnage** (20–100 tons; superheavies up to 200) and **Configuration**: biped, quad, tripod or QuadVee. Land-Air
  'Mechs and IndustrialMechs are also set up in this panel, where the era allows them.
- **Tech base**: Inner Sphere or Clan. **Mixed tech** lets the 'Mech use both (Advanced rules); **OmniMech** turns on
  pod-mounted configurations (see below).
- **Options**: special cases such as full head ejection, the Illegal Design quirk, FrankenMeks, the heat sink override
  kit and the Good Reputation quirk. Options the era or rules level do not allow are disabled.
- **Structure**, **Walking MP** (the running speed follows), **Engine**, **Myomer**, **Gyro** and **Cockpit**. The engine
  rating is set by tonnage × walking MP; the weight of each part is shown beside it.
- **Jumping MP** and the jump jet type, plus jump boosters.
- **Heat sinks**: how many, single or double (and other types the era allows), and how many sit inside the engine
  (the rest take critical slots).

Only components available in your chosen era and tech base are offered.

## 2. Armor

Choose the **armor type**, then set each location's armor in the table (front and rear for the torsos). The **Max**
column shows each location's limit and the footer the totals.

- **Maximize**: fills every location to its maximum.
- **Distribute tons**: spreads a given tonnage of armor across the locations sensibly.
- **Clear**: removes all armor.

## 3. Equipment

The tabs (**Energy**, **Ballistic**, **Missile**, **Ammo**, **Melee**, **Equipment**) list everything available in the
era, with damage, heat, range, tons and critical slots. Click **Add** to mount an item.

Mounted items appear in the **Mounted** list, where you can:

- choose the item's **location**;
- mark weapons as **Rear**-facing (torso locations);
- mark components as **Armored**, where the rules allow;
- **split** large weapons across two adjacent locations, where the rules allow;
- remove the item with **✕**.

Hand and lower arm actuators are items too: new 'Mechs get them, and you can remove them (for example to mount an
arm-mounted weapon that needs the space).

## 4. Critical slots

The critical slot diagram shows every location's slots. Equipment without a slot yet appears in the
**Unallocated** bar above it:

1. click an item in the bar (or an item in the Mounted list);
2. click the location in the diagram where it should go.

**Auto-allocate** places every unallocated item in the first location with room. Endo steel, ferro-fibrous armor and
similar components that take several slots each appear as one group (for example "Endo Steel ×14").

## OmniMechs

Tick **OmniMech** in the Chassis panel. A configuration bar appears where you can create, **Copy**, **Rename** and
**Delete** configurations (Prime, A, B, …). Equipment is either **fixed** (part of every configuration) or
**pod-mounted** (belongs to the current configuration only). The record sheet can print one configuration or all of
them.

## When is it finished?

When the status light is green: the design is within its tonnage, every item has a slot, and it breaks no construction
rule. Warnings (amber) are fine to play with; they point out things like unused tonnage.

Next: [Other unit types](Other-Unit-Types)
