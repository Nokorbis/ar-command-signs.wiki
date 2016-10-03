**The base skeleton of a Command Block is the following :  **

1. ID
1. Name  
1. The location of the block (and the type of the block)  
1. Needed permissions  
1. Costs  
1. Timers  
1. Temporary permissions  
1. Commands  

# ID  
This is a unique identifier (a positive number). Only one Command Block can have it. You may need it if you want to run some commands remotely.

# Name  
The name of the Command Block. Only use for listing purposes. It should help you to recognize a Command Block from another. This attribute is facultative but it is highly advised to fill it.

# The Block  
The Block where the Command Block is. It is set to where you put it when you created the Command Block at start. The display shows you the type of the block and its location [#X:Z(Y)]

# Needed permissions
This is a list of permissions that a player needs to be allowed to use the Command Block.

# Costs
Costs that a player needs to pay to use the Command Block

## Economy
This part of a Command Block only is available if you added the Vault plugin on your server. It allows you to set an amount on money that the players will have to pay to be allowed to use the Command Block

# Timers

# Temporary permissions
This is a list of permissions that a player may need to be able to use the commands on the Command Block.  
For instance, if you want your player to do a */warp hub* (from the essentials plugin), the Command Block will need *essentials.warp* and *essentials.warps.hub* as temporary permissions.

# Commands
This is a list of commands that will be executed when a player interact with a Command Block.

## Variables/Placeholders
There are some placeholders to help you have a better use of a Command Block.
* **%player%** (in any capital mode)  
Will be replaced by the name of the player that interacted with the Command Block.
* **%radius=9%** (in any capital mode)
The command will be executed for every player in a given radius (where %radius=9% will be replaced by the players name)  
9 is the radius which can be any positive number.  
* **%all%** (in any capital mode)
The command will be executed for every connected player (where %all% will be replaced by the players name)

## Run as  
You may want to make commands runned as OP or server. This is also possible the Command Blocks.
To do this : 
* Replace the prefixed **/** by **^** to run as OP.  
Example : _^kill %player%_  (this will be resulted by a suicide...)
* Replace the prefixed **/** by **#** to run as the server.  
Example : _#op %player%_

