# Interface Specs
This document describe the interfaces has to be implemented in order to allow us to divide the work of the offline battle.

## What to do
- Implement interface related to your task
- Other team members should not need to read your code to be able to use it
- If any of the below interfaces does not make sense it's your call. change it.
- What you do to accomplish the task is up to you
- keep the design of the design document in your mind. you should follow the arch. and do not divert too much unless you can justify

## Enemy
The enemy model generates the random enemies shown on the map viewModel

It has to implement the following:
- `generateRandomEnemies(location) : enemies`
  - params: player's current location <br>
latitude: `Double` <br>
longitude: `Double` <br>
  - returns: 3 random enemies proportional to player's level <br>
enemies: `[Enemy]`

## Equipment
The equipment model gives the battle viewModel players' used equipment
- `getEquipment() : equipment`
  - returns: equipment of type attack <br>
equipment: `Equipment` (mainly requires its value)

## Item
The item model give the battle viewModel items player can use in offline battle
- `getItems() : [Item]`
  - returns: list of items can be used <br>
items: `[Item]`
- `useItem(item) : effect`
  - params: item to use it <br>
item: `Item`
  - returns: items effect (value)
effect: `Int`

## Player
The player model handles rewards (item or equipment) and points
- `getReward(enemyLevel) : reward`
  - params: defeated enemy level <br>
enemyLevel: `Int`
  - returns: reward for defeating enemy <br> 
reward: `Item/Equipment` 
- `getProgress() : progress`
  - returns: progress of the player (level and point in the level) <br>
progress: `Progress(level: Long, progress: Long)`

## Battle Activity
The battle activity's viewModel has to provide the activity's model with the following
- enemy's photo `png`
- enemy's HP `LiveData<Int>`
- player's HP `LiveData<Int>`
- `OnBattleCancelled()` <br>
handles cancelling battle
- 'getItems() : items'
  - returns: list of usable items <br>
items: `[Item]`
- `onItemUsed(Item)`
  - params: the item the player chose <br>
item: `Item`