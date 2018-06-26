# [Plugin Tutorial]

## How to increase the initial amount of workers.

In StarCraft II, the initial amount of workers changed from
_4_ (In SC and SC:BW) to
_6_ (and eventually to
_12_ in LotV).

This tutorial will explain how to implement the same behaviour with **GPTP**.

### The idea:

In _firegraft_, we can change the four (five if zerg)
initial units, but we can't increase the amount of initial units.

So,
with simple modifications
to the function responsible for unit creation
we're going to increase in the initial worker amount.

### Files edited:

    hooks\create_init_units.cpp

### Details:

`void CreateInitialMeleeUnits()`
is the function that creates the 4 initial units (+1 if the player's race is zerg)
at the starting point of melee games.
A minor modification here should solve our problems.

**Step 1:**
_Locate the unit creation event._

If you look closely you'll notice that
at line 134
there are 21 lines repeated 4 times:

    if(*raceIdOffset == RaceId::Zerg)
        unitId = UnitId::ZergDrone;
    else
    if(*raceIdOffset == RaceId::Terran)
        unitId = UnitId::TerranSCV;
    else
    if(*raceIdOffset == RaceId::Protoss)
        unitId = UnitId::ProtossProbe;
    else
        unitId = UnitId::None;
        
    created_unit = createUnit(unitId,startPositions[playerId].x,startPositions[playerId].y,playerId);
        
    if(created_unit != NULL) {
        
        function_004A01F0(created_unit);
        
        if(function_0049EC30(created_unit) != 0)
            updateUnitStrength(created_unit);
            
    }

These are the ones that create each of the 4 initial units.

We can simplify this with a `for` statement:

    for(int current = 0; current < 4; current++) //Start 4 calls to the same lines
    {
        if(*raceIdOffset == RaceId::Zerg)
            unitId = UnitId::ZergDrone;
        else
        if(*raceIdOffset == RaceId::Terran)
            unitId = UnitId::TerranSCV;
        else
        if(*raceIdOffset == RaceId::Protoss)
            unitId = UnitId::ProtossProbe;
        else
            unitId = UnitId::None;
            
        created_unit = createUnit(unitId,startPositions[playerId].x,startPositions[playerId].y,playerId);
        
        if(created_unit != NULL) {
            
            function_004A01F0(created_unit);
            
            if(function_0049EC30(created_unit) != 0)
                updateUnitStrength(created_unit);
                
        }
    } // End calls

Now, as we want to increase the initial amount of units,
we simply edit the loop condition from:

    for(int current = 0; current < 4; current++) //Start 4 calls to the same lines

to:

    const int InitialWorkerAmount = 12;
    for(int current = 0; current < InitialWorkerAmount; current++)


### Result:

Now all the melee games start with 12 workers.

_Easy, wasn't it?_
