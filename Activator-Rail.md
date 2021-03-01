[back](https://github.com/SpaceWalkerRS/redstone-tweaks/wiki/Tweaks)

These are all the settings in the Activator Rail settings pack.

## delayRisingEdge

Delay in ticks before powering on.

## delayFallingEdge

Delay in ticks before powering off.

## lazyRisingEdge

When enabled, the block is "lazy" on the rising edge. Whenever it is ticked and it is unpowered, it will power on without checking for received power.

## lazyFallingEdge

When enabled, the block is "lazy" on the falling edge. Whenever it is ticked and it is powered, it will power off without checking for received power.

## powerLimit

The maximum distance power can flow through activator rails.

## quasiConnectivity

A list of all directions in which quasi-connectivity for this block is enabled. If quasi-connectivity is enabled in a direction then the block checks for power to its neighbor in that direction.

## randomizeQuasiConnectivity

When enabled, quasi connectivity works randomly in all directions where it is enabled.

## tickPriorityRisingEdge

The tick priority of ticks scheduled for the rising edge.

## tickPriorityFallingEdge

The tick priority of ticks scheduled for the falling edge.