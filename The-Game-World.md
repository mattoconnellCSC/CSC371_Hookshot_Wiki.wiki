# Section 8.0: The Game World

## 8.1: Overview

This game world is incredibly small. At this point in development, there is only one environment--city. The character hops on top of and through buildings and construction, avoiding enemies and the dangerous traffic below.

## 8.2: Key Locations

The only location available currently is an unnamed city. Total space spans one city block (.25 square miles).

## 8.3: Travel

Currently there is no need to implement a travel system, as every scenario and location is divided up into levels, with automatic transfer between them.

## 8.4: Mapping

There is no need for a map in this game, as each stage is separated from each other, small enough for no map to be necessary.

## 8.5: Scale

Scale is currently foreseen to be very small, a total of ~.25 square miles, or one city block.

## 8.6: Physical Objects

Physical objects in this game include buildings, construction equipment, doors, keys, and movable obstacles. Examples of movable obstacles include cell towers that can be destroyed, and a construction crane that can be pulled. 

Locked doors act as walls until the character collects a "key" collectible, which causes the door to disappear on collision.

## 8.7: Weather Conditions

Currently no weather conditions are implemented to have any effect on the game. There is a possibility of addition of weather conditions with future levels.

## 8.8: Day and Night/Time

There is currently no implementation of a Day/Night cycle or the effect of time on the level.

## 8.9: Physics

Physics usage is the basis of this game and its core mechanics. Gravity will be applied to all moving characters (Player, AI enemies), and the usage of conservation of momentum to carry the player through a swing of his hookshot onto a platform, for instance.

Player impacts will hopefully be fully implemented in the final project, and mass of objects will directly impact their inertia and movement speeds.