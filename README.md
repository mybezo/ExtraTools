# ExtraTools

ExtraTools is a [Slimefun](https://github.com/mybezo/Slimefun4-Gugu) addon that supplies useful tools which, although unnecessary, are certain to improve your Slimefun experience.

## Download

Download the latest build of this fork from the [Actions tab](https://github.com/mybezo/ExtraTools/actions/workflows/maven.yml):
open a run and download the **ExtraTools** artifact. It is made for the [mybezo Slimefun edition](https://github.com/mybezo/Slimefun4-Gugu) ([latest build](https://github.com/mybezo/Slimefun4-Gugu/releases/tag/exp)).

Original build: [resources.guizhanss.com](https://resources.guizhanss.com/plugin/ExtraTools)

## Machine speed

The speed of the machines is set by the [mybezo Slimefun edition](https://github.com/mybezo/Slimefun4-Gugu), not by ExtraTools: edit `plugins/Slimefun/machine-speed.yml` or use
`/sf tick speed <machine id> <multiplier>` (`1` = default, `2` = twice as fast). It applies to the Vaporizer, Pulverizer,
Concrete Factory, Gold Transmuter, the Electric Composters and the Cobblestone Generator (the time between two outputs,
never less than one tick). The energy per tick follows the speed, so the energy per product stays the same, and no item is
changed. On a Slimefun without this feature the machines run at their normal speed.

## Contents

### Items

- Hammer - Pulverizes cobblestone, gravel and dirt into finer pieces;

### Machines

- Gold Transmuter - Turns SF gold into vanilla gold and vice versa;
- Electric Composters - Like a Composter, but electric (duh!);
- Cobblestone Generator - Passively creates cobble if powered;
- Vaporizer - Salt and Sulfate production;
- Concrete Factory - Turns Concrete Powder into Concrete, 8 at a time;
- Pulverizer - Turns blocks into sand (allows cobblestone -> sand automation! No need to choose in Slimefun's config which recipe would work for the Electric Ore Grinder, you can have both with this).
