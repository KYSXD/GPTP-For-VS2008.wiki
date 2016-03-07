# [Plugin Tutorial]

## Creep bonus speed.

In StarCraft II,
All Zerg ground units move faster when traveling on Creep
(with the exception of burrowed units, Drones,
Broodlings, and Changelings not disguised as Zerglings).

This tutorial will explain how to implement the same behaviour with **GPTP**.

### The idea:

We're going to check if:

+ The unit is a grounded zerg unit
+ The tile where the unit is located is covered with creep

Then increase its speed by _X_.

### Files edited:

	hooks/unit_speed.cpp

### Details:

Inside `unit_speed.cpp`
we can see some functions that recreate the default starcraft behaviour.
One of them is `getModifiedUnitSpeedHook()`.
This function _Calculates the unit's modified movement speed,
factoring in upgrades and status effects._,
and receives two parameters:

+ `unit`: The unit.
+ `baseSpeed`: Base speed of the unit without modifications.

These two are the ones we need to check.

**Step 1:**
_Check if the unit is a grounded zerg unit._

Because the speed bonus on creep is only for zerg ground units,
we're going to look for the race of the unit first.
The `CUnit` structure has a function for this:

	CUnit unit;
	unit->getRace();

Also, we need to know if `getRace()` returns `Zerg`,
this is done by compairing
with the value in `RaceId` _namespace_:

+ `RaceId::Zerg`.

This could be done with the line:

	CUnit unit;
	if(unit->getRace() == RaceId::Zerg) {
		//We are going to add our code here
	}

Also, check if `unit` is a ground unit.
this is done compairing the unit's status flags
with the ones in `UnitStatus` _namespace_:

	CUnit unit;
	!(unit->status & UnitStatus::InAir);

This will return true if the unit isn't in air.

Adding this to the _if_ statement:

	CUnit unit;
	if(unit->getRace() == RaceId::Zerg
		&& !(unit->status & UnitStatus::InAir)) {
		//We are going to add our code here
	}

**Step 2:**
_Find the active tile of the unit._

In order to achieve the speed on creep,
the first step is to get the map coordinates of the unit.
The `CUnit` structure has two functions for this:

+ `getX()`.
+ `getY()`.

With this values we can find the current tile where the unit is placed.
We need now a _find tile_ function.
SC:BW has one, this is in the `scbw` _namespace_:

	scbw::getActiveTileAt(s32 x, s32 y)

This function
_returns the pointer to the active tile data at (x, y)_,
this is an `ActiveTile` structure.

So our first lines should look like these:

	CUnit unit;

	s32 coord_x = unit->getX();
	s32 coord_y = unit->getY();
	ActiveTile currentTile = scbw::getActiveTileAt( coord_x, coord_y);

	if(unit->getRace() == RaceId::Zerg
		&& !(unit->status & UnitStatus::InAir)) {
		//We are going to add our code here
	}

Here we store the position of our unit in
`coord_x` and `coord_y`, use them in `getActiveTileAt()`
and store the active tile in `currentTile`.

**Step 3:**
_Check if the active tile has creep._

This part is short. Now that we have the tile,
the next step is check if the active tile is covered by creep.
The `ActiveTile` structure has a member that stores this:

	ActiveTile currentTile;
	currentTile.hasCreep;

`hasCreep` is a `u8` value, and is
_Set when creep occupies the area_.

In order to check if the active tile is covered by creep,
we write an _if_ statement:

	ActiveTile currentTile;
	if(currentTile.hasCreep) {
		//We are going to write our code here
	}

Adding this lines to our code we have the following:

	CUnit unit;
	s32 coord_x = unit->getX();
	s32 coord_y = unit->getY();
	ActiveTile currentTile = scbw::getActiveTileAt( coord_x, coord_y);
	if(unit->getRace() == RaceId::Zerg
		&& !(unit->status & UnitStatus::InAir)
		&& currentTile.hasCreep) {
		//We are going to add our code here
	}

**Step 4:**
_Modify the unit speed._

The `getModifiedUnitSpeedHook()` function
returns a `u32` value,
this is the final speed of the unit:

	u32 getModifiedUnitSpeedHook(const CUnit* unit, u32 baseSpeed) {
		//Default StarCraft behavior
		u32 speed = baseSpeed;

		//(...Some lines...)

		else if (speedModifier < 0)
			speed >>= 1;

		return speed;
	}

Here, `speed` is the value we are going to modify:

	u32 getModifiedUnitSpeedHook(const CUnit* unit, u32 baseSpeed) {
		//Default StarCraft behavior
		u32 speed = baseSpeed;

		//(...Some lines...)

		else if (speedModifier < 0)
			speed >>= 1;

		//Creep speed plugin
		s32 coord_x = unit->getX();
		s32 coord_y = unit->getY();
		ActiveTile currentTile = scbw::getActiveTileAt( coord_x, coord_y);
		if(unit->getRace() == RaceId::Zerg
			&& !(unit->status & UnitStatus::InAir)
			&& currentTile.hasCreep) {

			//Here we add 50 percent to the final speed
			speed += (speed*50)/100;
		}

		return speed;
	}

### Result:

Now all the ground units will gain
a 50 percent speed bonus on creep.