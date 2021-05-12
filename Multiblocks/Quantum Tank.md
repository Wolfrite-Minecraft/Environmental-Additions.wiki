# Quantum Tank

## Description

Stores a large amount of fluid on Quantum Fluid Chips placed inside the multiblock controller.
There is a small upkeep, in terms of power, to allow Fluids in and out of the multiblock. 64 FE/t is needed per Quantum Fluid Chip inside the controller

### Tiers

Like all of the Environmental Tech multiblocks there are 8 tiers.

The first tier of the Quantum Tank can store 512 buckets of fluid. Each tier after that doubles the previous tiers capacity.
Every tier also allows for one Quantum Fluid Chip, meaning a total of 8 Quantum Fluid Chips can be in one Quantum Tank of the highest tier.

The fluid contained inside, is total of all the Quantum Fluid Chips in the Quantum Tank.
All of this means a Tier 8 can store 65536 buckets of up to 8 different fluid.

### Interactions

If a Ender Connector is placed beside, either part of or outside the multiblock, an Fluid IO Port, any Chips inside the Ender Connecter will interact directly with the content accessible by the Quantum Tank. If an Ender Connector is placed as part of the multiblock, any power it need will be supplied by the multiblock.

If an Fluid IO Port of one Quantum Tank is beside another Fluid IO Port of another Quantum Tank, their storages will be linked, and their combined storage can be accessed from any Fluid IO Port on either of them. The Fluid IO Ports can also be linked via Ender Connectors, requiring the Ender Connector to be set up with minimum two Ender Chips for the connection to be established, as either end need to be able to send and receive Fluids.

Fluid IO Port Linking can only happen between Quantum Tanks of the same tier or lower. This means to access the content of multiple Quantum Tanks, one need to access it via the highest tier in the network.

Refined Storage' External Storage and Applied Energistics' Fluid Storage Buses, both are capable of taking and sending Fluids into the Quantum Tank via a Fluid IO Port. Doing so can be done directly on the Fluid IO Port, or via a Ender Connector setup to allow sending and receiving Fluids.
