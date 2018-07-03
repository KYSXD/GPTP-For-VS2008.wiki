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

## More improvements (sort of)

We can take some time to clean our function.

### About raceIdOffset

You'll notice that `raceIdOffset` is an important value.
More important is that the lines:

    u32 playerId;
    u8* raceIdOffset;
    // raceIdOffset points to playerTable[8].race
    playerId = 8;
    raceIdOffset = (u8*)0x0057F009;
    // This compares raceIdOffset with playerTable[0].race
    while(raceIdOffset != (u8*)0x0057EEE9) {
        // And this moves the pointer below, by sizeof(PLAYER)
        raceIdOffset -= 0x24;
        playerId--;

can be re-written to do something logically equivalent:

    // Now we store the current playerId
    int playerId;
    playerId = 8;
    // And compare with zero
    while(playerId--) {

Now we just have to edit the calls to `*(raceIdOffset-1)` below:

    // This line (raceIdOffset-1 points to playerTable[i].type)
    if(*(raceIdOffset-1) == 2 || *(raceIdOffset-1) == 1) {
    // To these ones
    if(playerTable[playerId].type == PlayerType::Human
        || playerTable[playerId].type == PlayerType::Computer)

and the remaining calls to `*raceIdOffset` with `playerTable[playerId].race`

Also, we could remove the line

    playerId < 8 && // playable player

as we know the playerId goes between 0 and 7 within the loop.

### About the static addresses

You'll also notice a weird line:

    u8 startingUnits = (u8)(*(u16*)(0x00596871));

This can be modified to:

    u8* startingUnits = (u8*)0x00596871;

And change `startingUnits` to `*startingUnits`.

We also have 3 `static` addresses...
but we don't actually need that.
This values could go outside the `while` loop
and the `static` keyword gone.

### About the race check

Just for aesthetic reasons we can change the lines:

    if(playerTable[playerId].race == RaceId::Zerg)
        unitId = UnitId::ZergDrone;
    else
    if(playerTable[playerId].race == RaceId::Terran)
        unitId = UnitId::TerranSCV;
    else
    if(playerTable[playerId].race == RaceId::Protoss)
        unitId = UnitId::ProtossProbe;
    else
        unitId = UnitId::None;

To a `switch` statement:

    switch(playerTable[playerId].race) {
        case RaceId::Zerg:
            unitId = UnitId::ZergDrone;
            break;
        case RaceId::Terran:
            unitId = UnitId::TerranSCV;
            break;
        case RaceId::Protoss:
            unitId = UnitId::ProtossProbe;
            break;
        default:
            unitId = UnitId::None;
            break;
    }

Also, as this assignation is the same for each unit
and it doesn't change, we could move this statement
before the _newly created_ `for` loop.

### The result

Now our function void `CreateInitialMeleeUnits()`

    void CreateInitialMeleeUnits() {
    
        u32 playerId;
        playerId = 8;
    
        u8* startingUnits = (u8*)0x00596871;
        u8* victory_conditions = (u8*)0x0059686D;
        u8* tournament_mode = (u8*)0x00596877;
        u8* user_select_slots = (u8*)0x0059BDA8;
    
        while(playerId--) {
    
            if(playerTable[playerId].type == PlayerType::Human
                || playerTable[playerId].type == PlayerType::Computer) {
    
                if(
                    *victory_conditions == 0 && //check triggers for conditions
                    *startingUnits == 0 &&      //use map units
                    *tournament_mode == 0 &&    //tournament mode off
                    (user_select_slots[playerId]) != 0  //race selected instead of using map settings?
                )
                    *startingUnits = 2;
    
                if(*startingUnits == 2) {
                    CreateInitialMeleeBuildings(playerTable[playerId].race,playerId);
                    if(playerTable[playerId].race == RaceId::Zerg)
                        CreateInitialOverlord(playerId);
                }
    
                if(*startingUnits == 1 || *startingUnits == 2) {
                    u8 unitId;
                    CUnit* created_unit;
                    switch(playerTable[playerId].race) {
                        case RaceId::Zerg:
                            unitId = UnitId::ZergDrone;
                            break;
                        case RaceId::Terran:
                            unitId = UnitId::TerranSCV;
                            break;
                        case RaceId::Protoss:
                            unitId = UnitId::ProtossProbe;
                            break;
                        default:
                            unitId = UnitId::None;
                            break;
                    }
                    const int InitialWorkerAmount = 12;
                    for(int current = 0; current < InitialWorkerAmount; current++) {
                        created_unit = createUnit(unitId,startPositions[playerId].x,startPositions[playerId].y,playerId);
                        if(created_unit != NULL) {
                            function_004A01F0(created_unit);
                            if(function_0049EC30(created_unit) != 0)
                                updateUnitStrength(created_unit);
                        }
                    }
                }
            }
        }
    }

These should help us see what is happening inside the function.