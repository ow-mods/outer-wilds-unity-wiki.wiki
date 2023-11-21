# Owlks Intro
These dumb birds are dumb and you will HATE THEM

# Owlk AI

## Need to Know Vocabulary

### Utility
Is a number that says how much an Owlk wants to be in a given action. It will always choose the highest number ranging from -100 to 100.

### Threat Awareness
Deals with the currently level of awareness the Owlk is to the player's existence. It is set in Directives or when they have visual on you and used in Actions.
The Threat Awareness types are:
* everythingIsNormal.
* somethingIsAmiss is unused.
* someoneIsInHere.
* intruderConformed.

# Node Map Basics
Node maps are a set of points and connections between those points an Owlk will use to navigate the world. The maps are the only thing that governs movement walls mean nothing to them.

## Node Layers
Owlks use different colored layers to dictate what search nodes they use during the [Search For Intruders](#search-for-intruders) and [Guard](#guard) Actions. An Owlk will ONLY look for search nodes of the same color as them These colors are:
* Red
* Yellow
* Blue
* Orange
* Green
* Purple

## Ghost Nodes 
The individual nodes you place down.

### Is Path Node
This is used during the [Party Path](#party-path) Action for in-between nodes.

### Path Start
This is used during the [Party Path](#party-path) Action for the starting node.

### Path End
This is used during the [Party Path](#party-path) Action for ending.

## Is Search Node
Used during the [Search For Intruders](#search-for-intruders) and [Guard](#guard) Actions. Uses the Node Layer flag for the layer it is on.

## Creation

### Node Map Generator

### Node Connector

# Actions 

## Wait
Makes the Owlk not move. Can still face and grab player if they are in range that being 3 meters.
Utility is always 0

## Sleep
Useless and unused.
Utility is always -100

## Sleepwalk
Owlk moves to random Patrol Nodes and then picks another. If it cannot get to a Patrol Node in its node map the Owlk will freeze up and do nothing. If it has no Patrol Nodes it will choose any node at random.
Utility is 100 if it's not woken up and is -100 if it is woken up.

## Party Path
Set the path the Owlk will move on, and it will follow. When it reaches the end, it does nothing and stops. Requires the GhostPartyPathDirector. Does nothing without it. Look it full game rip for GhostPartyPathDirector.
Utility is 10 with any path nodes and -100 without any path nodes.

## Party House
Stands around and waits for the player. Looks at the player and chases the player after a delay. Requires the GhostPartyDirector. Does nothing without it. Look it full game rip for GhostPartyDirector.
Utility is 99 if it cannot chase the player and 94 if it can.

## Elevator Walk
Owlk will move to the elevator node. Requires the GhostZone2Director. Does nothing without it. Look it full game rip for GhostZone2Director.
When it is called to use the elevator, utility is 100 if player location is not known, 70 if it is, and other wise -100

## Search For Intruders
The Owlk will go to a random search node on the layer the Owlk is set to and do a full 360 spin. After 4 seconds it will pick another node on the same layer and path find to it.
Utility is 50 if someone is in here and is -100 otherwise or without search nodes.

## Guard
The Owlk will go to a random search node on the layer the Owlk is set to and do a full 360 spin. After 4 seconds it will pick another node on the same layer and path find to it. If it at any point sees the player, it will stop and face them until it can no longer see them and the resume moving. If the Owlk ONLY has 1 search node it will not spin and not look at the player if it sees them simply facing the direction of the node.
Utility is 90 if someone is in here (or 60 if reduceGuardUtility is true) and is -100 otherwise or without search nodes.

## Identify Intruders

Utility:
- running
- OR
  - player lantern visible
  - AND
    - threatAwareness > EverythingIsNormal
    - OR
    - player closer than 20 meters
  - AND
  - player is in node map bounds
- OR 
- illuminated by player

## Call For Help

## Chase

## Hunt

## Stalk

## Grab