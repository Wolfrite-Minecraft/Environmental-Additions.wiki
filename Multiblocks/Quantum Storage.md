# Quantum Storage

## Description

Stores a large amount of items on Quantum Storage Chips placed inside the multiblock controller.
There is a small upkeep, in terms of power, to allow items in and out of the multiblock. 64 FE/t is needed per Quantum Storage Chip inside the controller

### Tiers

Like all of the Environmental Tech multiblocks there are 8 tiers.

Each tier of the multiblock allows for an additional Quantum Storage Chip to be inside the controller.

### Interactions

If a Ender Connector is placed beside, either part of or outside the multiblock, an Item IO Port, any Chips inside the Ender Connecter will interact directly with the content accessible by the Quantum Storage. If an Ender Connector is placed as part of the multiblock, any power it need will be supplied by the multiblock.

If an Item IO Port of one Quantum Storage is beside another Item IO Port of another Quantum Storage, their storages will be linked, and their combined storage can be accessed from any Item IO Port on either of them. The Item IO Ports can also be linked via Ender Connectors, requiring the Ender Connector to be set up with minimum two Ender Chips for the connection to be established, as either end need to be able to send and receive items.

Item IO Port Linking can only happen between Quantum Storages of the same tier or lower. This means to access the content of multiple Quantum Storages, one need to access it via the highest tier in the network.

Refined Storage' External Storage and Applied Energistics' Storage Buses, both are capable of taking and sending items into the Quantum Storage via a Item IO Port. Doing so can be done directly on the Item IO Port, or via a Ender Connector setup to allow sending and receiving items.
