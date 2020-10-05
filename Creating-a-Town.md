# Basic Concepts

Before jumping into a guide on how to create your first town, here's a brief description of some of the basic concepts of the AtherysTowns plugin

### Residents
A resident is any player. All players are residents. A resident can be part of a town, part of a nation, he can have friends and can be given permissions to act in certain ways within towns and nations. For example, to destroy blocks, or to interact with entities.

### Town Plots
Towns are subdivided into plots. A plot is a region of the world between a set of 2 coordinates which belongs to a town. All plots belonging to a town must be connected to each other, and there are limitations to the size and area of a plot. 

### Town
Finally, a town is a named collection of town plots and residents. The plots are the area that the town takes up in the world, while the residents are the people who live within the town. A town may belong to a nation.

# Creating Your First Town
To create a town, you must first make a plot selection. Select the two corners of your town's first plot with `/plot select a` and `/plot select b`. Then, use the command `/town create <name>` to create it. By default, the home plot is required to be in a nation. This can be circumvented with the `atherystowns.town.create_without_nation` permission.

A party is also required by default, and you must be the party leader. Upon using the command, a poll will be sent to everyone in your party to agree to its formation. Once the configurable amount of players required is fulfilled ( `min-residents-to-create-town` ), you will receive a prompt to create your town. A configurable fee will also be charged. The `atherystowns.town.create_without_party` can circumvent this party requirement.
