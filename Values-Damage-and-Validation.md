# Battle Value, cost, damage and validation

## Battle Value and cost

The Summary panel shows the design's **Battle Value** (BV 2.0) and **cost** in C-bills. **Show the working** opens the
breakdown: for BV, the defensive and offensive halves and what goes into each; for cost, each part of the unit. Canon
units' Battle Values match the Master Unit List.

## Damage by range

The chart shows how much damage the unit can expect to deal at each range in hexes (or space hexes for aerospace
units):

- **Expected** (solid line): damage multiplied by the chance to hit, assuming gunnery 4, no movement or terrain
  modifiers, and the usual range modifiers (+0 short, +2 medium, +4 long, +6 extreme for aerospace). Inside a weapon's
  minimum range the extra to-hit modifier applies. Missiles and other cluster weapons count the average of the Cluster
  Hits Table; Streaks hit with every missile.
- **If every shot hits** (dashed line): the damage if everything hits.
- The shaded bands show short, medium and long range.
- **Heat-neutral** ('Mechs, aerospace fighters and spacecraft): only fire the weapons the heat sinks can cool each
  turn, picking the combination that does the most damage at each range.

Hover over the chart to see the weapons firing at that range. The note below the chart says which weapons are counted
(for example a 'Mech counts forward-firing weapons, a vehicle its front, turret and sponson weapons).

## Validation

The **Validation** list in the Summary panel shows:

- **Errors**: construction rules the design breaks, for example being over tonnage, armor above a location's maximum,
  or equipment not allowed in the era. Any error turns the status light red (**Illegal**).
- **Warnings**: things worth checking that do not make the design illegal, such as unused tonnage or no armor.
  Warnings turn the light amber (**Legal, incomplete**).

The record sheet prints **Construction: Legal** or **Illegal**. Some canon designs break the rules on purpose; for
these MechForger supports the **Illegal Design** quirk, which turns their rule breaches into warnings.

Next: [Tips and troubleshooting](Tips-and-Troubleshooting)
