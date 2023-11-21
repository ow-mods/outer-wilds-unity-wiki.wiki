# Owlks Intro
These dumb birds are dumb and you will HATE THEM

## Need to Know Vocabulary

### Utility
Is a number that says how much an Owlk wants to be in a given action. It will always choose the highest number ranging from -100 to 100.

# Owlk AI

## 

# Node Map Basics

## Node Layers

## Path Nodes

### Is Path Node

### Path Start

### Path End

## Is Search Node

## Creation

### Node Map Generator

### Node Connector

# Actions 

## Wait
Makes the Owlk not move. Can still face and grab player if they are in range that being 3 meters.
Utility = 0

## Sleep
Useless and unused.
Utility = -100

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


## Search For Intruders

## Gard

## Identify Intruders

## Call For Help

## Chase

## Hunt

## Stalk

## Grab