# [Plugin Tutorial]

## How to increase the initial amount of workers.

In StarCraft II, the initial amount of workers changed from
_4_ (In SC and SC:BW) to
_6_ (and eventually to
_12_ in LotV).

This tutorial will explain how to implement the same behaviour with **GPTP**.

### The idea:

In _firegraft_, we can change the four (five for zerg)
initial units, but we can't increase the amount of initial units.
With the current **GPTP**
we can't modify directly the amount of workers we want.

So, with a few tricks,
we are going to recreate an increase in the initial worker amount:

Check if the game isn't a custom game,
search for the first building of each player
(_Command Center_, _Nexus_, etc.),
check the race
(_Terran_, _Protoss_, _Zerg_)
and create _X_ number of units
(_SCV_, _Probe_, _Drone_)
at the building position.

### Files edited:

	hooks/game_hooks.cpp

### Details:

_SC:BW_ stores some values
that we are going to use eventually:

+ `*elapsedTimeFrames`
+ `*GAME_TYPE`
+ `*firstVisibleUnit`

These are handled by StarCraft internally
and can be found in `scbwdata.h`.

**Step 1:**
_Find the first frame of the current game._

The `nextFrame()` function in `hooks/game_hooks.cpp`
is called every frame, so we need to check here for the first frame.
These can be done inside the `nextFrame() ` function
checking if `*elapsedTimeFrames` is equal to zero.

	bool nextFrame() {

		//(...Some lines...)

		//This block is executed once every game.
		if(*elapsedTimeFrames == 0) {
			//We are going to add our code here
		}

		//(...Some lines...)

	}

**Step 2:**
_Check if the game isn't custom._

Now we need to check if the game isn't a custom game.
For this, we need to compare the
`*GAME_TYPE` variable with any value in the `GameType` _namespace_,
in this case we need `GameType::UseMapSettings`.

	bool nextFrame() {

		//(...Some lines...)

		//This block is executed once every game.
		if(*elapsedTimeFrames == 0) {
			if(*GAME_TYPE != GameType::UseMapSettings) {
				//We are going to add our code here
			}
		}

		//(...Some lines...)

	}

**Step 3:**
_Find the first building of each player._

We are going to check all the units in the map, this is achieved with a _for_ loop:

	for(CUnit *base= *firstVisibleUnit; base; base = base->link.next) {
		//We are going to add our code here
	}
 

Here we check all units in the map,
starting from `*firstVisibleUnit`
(the first visible unit that StarCraft stores
and first node of "visible units" _linked list_).

Because the player starts with only one building,
we only need to check if the unit is a grounded building.
The main problem with this idea is the map itself,
cause a _mapmaker_ could use buildings to decorate.
To avoid this problem,
we are going to check if the building is a _resource depot_
with the lines:

	if(units_dat::BaseProperty[base->id] & UnitProperty::ResourceDepot) {
		//We are going to add our code here
	}

So now we have:

	bool nextFrame() {

		//(...Some lines...)

		//This block is executed once every game.
		if(*elapsedTimeFrames == 0) {
			if(*GAME_TYPE != GameType::UseMapSettings) {
				for(CUnit *base= *firstVisibleUnit; base; base = base->link.next) {
					if(units_dat::BaseProperty[base->id] & UnitProperty::ResourceDepot) {
						//We are going to add our code here
					}
				}
			}
		}

		//(...Some lines...)

	}

**Step 4:**
_Check the building race._

After finding the first building of each player (current `base`),
we need to know the building's race.
The `CUnit` structure has a function for this:
`getRace()`.
To get the value we need to write the lines:

	CUnit *base;
	base->getRace();

By the way, for future use, we need the _id_ of the player who owns the unit,
the `CUnit` structure stores this in `playerId`:

	CUnit *base;
	base->playerId;


In order to make elegant our code, we are going to use a _switch_ statement:

	if(units_dat::BaseProperty[base->id] & UnitProperty::ResourceDepot) {
		switch(base->getRace()) {
			//We are going to add our code here
		}
	}

Then, compare `base->getRace()` with the values in `RaceId` _namespace_:

+ `RaceId::Terran`.
+ `RaceId::Protoss`.
+ `RaceId::Zerg`.

For now we only add these lines without any action:

	bool nextFrame() {

		//(...Some lines...)

		//This block is executed once every game.
		if(*elapsedTimeFrames == 0) {
			if(*GAME_TYPE != GameType::UseMapSettings) {
				for(CUnit *base= *firstVisibleUnit; base; base = base->link.next) {
					if(units_dat::BaseProperty[base->id] & UnitProperty::ResourceDepot) {
						switch(base->getRace()) {
							case RaceId::Terran:
								//We are going to add some magic code here
								break;
							case RaceId::Zerg:
								//We are going to add some magic code here
								break;
							case RaceId::Protoss:
								//We are going to add some magic code here
								break;
						   default: break;
						}
					}
				}
			}
		}

		//(...Some lines...)

	}

**Step 5:**
_Store the unit's Id we are going to create._

Now we know the first building's race,
but we need to do something with that.
We are going to create a variable named _newUnitId_
where we are going to store the new id of the unit we want:

	u16 newUnitId;

In this case, we are going to use the
`UnitId` _namespace_ to change the value of `newUnitId` to
_scv_, _probe_ or _drone_:

+ UnitId::TerranSCV
+ UnitId::ProtossProbe
+ UnitId::ZergDrone

By default we are going to initialize `newUnitId` to `UnitId::None`.

	bool nextFrame() {

		//(...Some lines...)

		//This block is executed once every game.
		if(*elapsedTimeFrames == 0) {
			if(*GAME_TYPE != GameType::UseMapSettings) {
				for(CUnit *base= *firstVisibleUnit; base; base = base->link.next) {
					if(units_dat::BaseProperty[base->id] & UnitProperty::ResourceDepot) {

						u16 newUnitId = UnitId::None; //Here we are going to store the new unit id.

						switch(base->getRace()) { //... and here we change the id for the unit we want
							case RaceId::Terran:
								newUnitId= UnitId::TerranSCV;
								break;
							case RaceId::Zerg:
								newUnitId = UnitId::ZergDrone;
								break;
							case RaceId::Protoss:
								newUnitId = UnitId::ProtossProbe;
								break;
						   default: break;
						}
					}
				}
			}
		}

		//(...Some lines...)

	}

**Step 6:**
_Create the new unit_

_We are almost done!_

We have located the first building's race and we now have the new unit id,
so we are going to create the unit
if `newUnitId` isn't `UnitId::None`.
This is done with:

	if(newUnitId != UnitId::None) {
		//We are going to add our code here
	}

First we need to store somewhere the amount of units we want,
so we are going to create a variable named _newUnitsAmount_
and set it to any value we want,
in this example we are going to set it to _12_:

	int newUnitsAmount = 12;

We also need a _create unit_ function.
SC:BW has one, this is in the `scbw` _namespace_:

	scbw::createUnitAtPos(u16 unitType, u16 playerId, u32 x, u32 y)

In this function:

+ `unitType` is the unit id to be created
(_UnitId::Marine_, etc.)
+ `playerId` is the owner of the new unit
+ `x` and `y` are the coordinates where the unit is going to be created

With a _for_ loop,
we run `createUnitAtPos()` the amount of times we need:

	if(newUnitId != UnitId::None) {
		for(int i = 0; i < (newUnitsAmount-4); i++) { //-4 cause StarCraft creates 4 by default
			scbw::createUnitAtPos(newUnitId, base->playerId, base->getX(), base->getY());
		}
	}

Adding these lines, we finally have our code:

	bool nextFrame() {

		//(...Some lines...)

		//This block is executed once every game.
		if(*elapsedTimeFrames == 0) {
			if(*GAME_TYPE != GameType::UseMapSettings) {
				for(CUnit *base= *firstVisibleUnit; base; base = base->link.next) {
					if(units_dat::BaseProperty[base->id] & UnitProperty::ResourceDepot) {
						u16 newUnitId = UnitId::None;
						switch(base->getRace()) {
							case RaceId::Terran:
								newUnitId= UnitId::TerranSCV;
								break;
							case RaceId::Zerg:
								newUnitId = UnitId::ZergDrone;
								break;
							case RaceId::Protoss:
								newUnitId = UnitId::ProtossProbe;
								break;
						   default: break;
						}

						int newUnitsAmount = 12;
						if(newUnitId != UnitId::None) {
							for(int i = 0; i < (newUnitsAmount-4); i++) {
								scbw::createUnitAtPos(newUnitId,
									base->playerId,
									base->getX(),
									base->getY());
							}
						}

					}
				}
			}
		}

		//(...Some lines...)

	}

### Result:

Now all the non-custom games start with 12 workers (4 created by default and 8 created by us).