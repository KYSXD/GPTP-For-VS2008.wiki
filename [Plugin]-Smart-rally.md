# [Plugin Tutorial]

## Smart rally point.

In StarCraft II,
the rally points were improved with automated orders for the rallied units.
This allows players to rally the units to a resource point,
bunker or transport,
and the emerging units will inmediately head to the point and
start harvesting or entering the building/unit.

This tutorial will explain how to implement the same behaviour with **GPTP**.

### The idea:

For factories,
we are going to check if the rally point is on any unit,
if the target can be harvested and the new unit is a worker,
or if the target can be entered (is transport, bunker or Nydus canal),
and order the new unit to harvest or enter the target.

### Files edited:

    hooks/rally_point.cpp

### Details:

Inside `rally_point.cpp`
we can see some functions that recreate the default starcraft behaviour.
One of them is `orderNewUnitToRally()`.
This function _orders newly-produced units to rally,
based upon the properties of the building that produced it_,
and receives two parameters:

+ `unit`: The unit that needs to receive rally orders.
+ `factory`: The unit (building) that created the given unit.

These two are the ones we need to check.

**Step 1:**
_Check if the target can be harvested._

First, we need to locate the rally target.
The `CUnit` structure stores the rally point:

    CUnit *factory;
    factory->rally; \\Here is stored the rally target or point

Here, `rally` is a structure with 2 members:

+ `pt`: Point structure with two mebers (`x`, `y`, map coordinates)
+ `unit`: Unit structure, this is what we want.

First, we need to check if the target rally exist:

    CUnit *rallyTarget = factory->rally.unit;
    if(rallyTarget != NULL) {
        //We are going to add our code here
    }

Also check if the unit is a resource container,
this is done compairing the unit's flags
in `units_dat` _namespace_
with the ones in `UnitProperty` _namespace_:

    CUnit *rallyTarget;
    units_dat::BaseProperty[rallyTarget->id] & UnitProperty::ResourceContainer;

This expresion returns true if the unit has `ResourceContainer` flag.

Finally, we need to check if the unit is a worker:

    CUnit *unit;
    units_dat::BaseProperty[unit->id] & UnitProperty::Worker;

Adding these to the _if_ statement we have the following lines:

    void orderNewUnitToRally(CUnit* unit, CUnit* factory) {
        //Do nothing if the rally target is the factory itself or the rally target position is 0
        if (
            factory != NULL && 
            factory->isFactory() && 
            factory->rally.unit != factory && 
            factory->rally.pt.x != 0
        )
        {
            //First part of our plugin: Harvest
            CUnit *rallyTarget = factory->rally.unit;
            if(units_dat::BaseProperty[unit->id] & UnitProperty::Worker
                && rallyTarget != NULL
                && units_dat::BaseProperty[rallyTarget->id] & UnitProperty::ResourceContainer) {
                //We are going to add our code here
            }
            if(factory->rally.unit && factory->rally.unit->playerId == unit->playerId)
            //(...Some lines...)
        }
    }

**Step 2:**
_Manage vespene gas containers._

Not all the resource containers can be harvested by the new unit,
gas containers must be owned by the same player as the new unit.

We're going to check if the unit is a mineral field
or a completed gas depot owned by the player.

To achieve the first is enough with compairing the unit's id with
the values of `UnitId` _namespace_:

+ `UnitId::ResourceMineralField`
+ `UnitId::ResourceMineralFieldType2`
+ `UnitId::ResourceMineralFieldType3`

Because this values are consecutive,
we only need to check if our target's id is in this range:

    CUnit *rallyTarget;
    if(UnitId::ResourceMineralField <= rallyTarget->id
        && rallyTarget->id <= UnitId::ResourceMineralFieldType3) {
        //We are going to add our code here
    }

To check for vespene gas containers,
the target must be a completed unit
and the owner must be the same as the new unit (or the factory):

Checking if the unit is complete is done with:

    CUnit *rallyTarget;
    rallyTarget->status & UnitStatus::Completed;

This expresion returns true if the unit has `Completed` flag.

And, for the owner:

    CUnit *factory;
    CUnit *rallyTarget;
    if(factory->playerId == rallyTarget->playerId) {
        //We are going to add our code here
    }

So, adding this lines in our code we have the following:

    void orderNewUnitToRally(CUnit* unit, CUnit* factory) {
        //Do nothing if the rally target is the factory itself or the rally target position is 0
        if (
            factory != NULL && 
            factory->isFactory() && 
            factory->rally.unit != factory && 
            factory->rally.pt.x != 0
        )
        {
            //First part of our plugin: Harvest
            CUnit *rallyTarget = factory->rally.unit;
            if(units_dat::BaseProperty[unit->id] & UnitProperty::Worker
                && rallyTarget != NULL
                && units_dat::BaseProperty[rallyTarget->id] & UnitProperty::ResourceContainer) {
                //Check if 'is mineral' or 'owned gas depot'
                if((UnitId::ResourceMineralField <= rallyTarget->id
                    && rallyTarget->id <= UnitId::ResourceMineralFieldType3)
                    || (rallyTarget->status & UnitStatus::Completed
                        && factory->playerId == rallyTarget->playerId)) {
                        //We are going to add our code here
                }
            }
            if(factory->rally.unit && factory->rally.unit->playerId == unit->playerId)
            //(...Some lines...)
        }
    }


**Step 3:**
_Order to harvest._

We have located an available harvest target,
now we are going to add a harvest order,
the `CUnit` structure has a function to do this:

    void orderTo(u8 orderId, const CUnit *target = NULL);

Here:

+ `orderId` is an order for our unit.
Order's id can be found in `OrderId` _namespace_.
+ `target` is a target for the order, NULL by default.

In order to make our unit harvest the target, we add the lines:

    CUnit *unit, *rallyTarget;
    unit->orderTo(OrderId::Harvest1, rallyTarget);
    return; //To do not check the rest of the code

So now our code looks like:

    void orderNewUnitToRally(CUnit* unit, CUnit* factory) {
        //Do nothing if the rally target is the factory itself or the rally target position is 0
        if (
            factory != NULL && 
            factory->isFactory() && 
            factory->rally.unit != factory && 
            factory->rally.pt.x != 0
        )
        {
            //First part of our plugin: Harvest
            CUnit *rallyTarget = factory->rally.unit;
            if(units_dat::BaseProperty[unit->id] & UnitProperty::Worker
                && rallyTarget != NULL
                && units_dat::BaseProperty[rallyTarget->id] & UnitProperty::ResourceContainer) {
                //Check if 'is mineral' or 'owned gas depot'
                if((UnitId::ResourceMineralField <= rallyTarget->id
                    && rallyTarget->id <= UnitId::ResourceMineralFieldType3)
                    || (rallyTarget->status & UnitStatus::Completed
                        && factory->playerId == rallyTarget->playerId)) {
                    //Order to harvest
                    unit->orderTo(OrderId::Harvest1, rallyTarget);
                    return;
                }
            }
            if(factory->rally.unit && factory->rally.unit->playerId == unit->playerId)
            //(...Some lines...)
        }
    }

**Step 4:**
_Check if the target can be entered._

We have managed the harvest orders,
now we're going to manage the transports, bunkers and Nydus canals.

For this, only check if the target unit exist
and can be entered by the unit.
SC:BW has a function for this in `scbw` _namespace_:

    bool canBeEnteredBy(const CUnit* transport, const CUnit* unit);

_This function checks whether (transport) has any status effects (Lockdown,
Maelstrom, etc.), is owned by the same player, and has enough space for
(unit). It does NOT check whether (transport) is a hallucination, or is an
Overlord without the transport upgrade, or whether the (unit) itself has any
status effects. Note that this function is affected by the EXE edits
"change bunker size check to organic flag check" and
"remove bunker size check" in FireGraft._

Adding these lines:

    void orderNewUnitToRally(CUnit* unit, CUnit* factory) {
        //Do nothing if the rally target is the factory itself or the rally target position is 0
        if (
            factory != NULL && 
            factory->isFactory() && 
            factory->rally.unit != factory && 
            factory->rally.pt.x != 0
        )
        {
            //First part of our plugin: Harvest
            CUnit *rallyTarget = factory->rally.unit;
            if(units_dat::BaseProperty[unit->id] & UnitProperty::Worker
                && rallyTarget != NULL
                && units_dat::BaseProperty[rallyTarget->id] & UnitProperty::ResourceContainer) {
                //Check if 'is mineral' or 'owned gas depot'
                if((UnitId::ResourceMineralField <= rallyTarget->id
                    && rallyTarget->id <= UnitId::ResourceMineralFieldType3)
                    || (rallyTarget->status & UnitStatus::Completed
                        && factory->playerId == rallyTarget->playerId)) {
                    //Order to harvest
                    unit->orderTo(OrderId::Harvest1, rallyTarget);
                    return;
                }
            }
            //Second part of our plugin: Enter the unit
            if(rallyTarget != NULL
                && scbw::canBeEnteredBy(rallyTarget, unit)) {
                //We are going to add our code here
            }
            if(factory->rally.unit && factory->rally.unit->playerId == unit->playerId)
            //(...Some lines...)
        }
    }

**Step 5:**
_Order to enter._


Like the _step 3_, we need to order our unit to enter the target:

    CUnit *unit, *rallyTarget;
    unit->orderTo(OrderId::EnterTransport, rallyTarget);
    return; //To do not check the rest of the code

Finally, our code looks like this:

    void orderNewUnitToRally(CUnit* unit, CUnit* factory) {
        //Do nothing if the rally target is the factory itself or the rally target position is 0
        if (
            factory != NULL && 
            factory->isFactory() && 
            factory->rally.unit != factory && 
            factory->rally.pt.x != 0
        )
        {
            //First part of our plugin: Harvest
            CUnit *rallyTarget = factory->rally.unit;
            if(units_dat::BaseProperty[unit->id] & UnitProperty::Worker
                && rallyTarget != NULL
                && units_dat::BaseProperty[rallyTarget->id] & UnitProperty::ResourceContainer) {
                //Check if 'is mineral' or 'owned gas depot'
                if((UnitId::ResourceMineralField <= rallyTarget->id
                    && rallyTarget->id <= UnitId::ResourceMineralFieldType3)
                    || (rallyTarget->status & UnitStatus::Completed
                        && factory->playerId == rallyTarget->playerId)) {
                    //Order to harvest
                    unit->orderTo(OrderId::Harvest1, rallyTarget);
                    return;
                }
            }
            //Second part of our plugin: Enter the unit
            if(rallyTarget != NULL
                && scbw::canBeEnteredBy(rallyTarget, unit)) {
                //Order to enter the target
                unit->orderTo(OrderId::EnterTransport, rallyTarget);
                return;
            }
            if(factory->rally.unit && factory->rally.unit->playerId == unit->playerId)
            //(...Some lines...)
        }
    }

### Result:

Now all the new units will harvest
(if the unit is a worker and the target can be harvesetd)
or enter the transport, bunker or Nydus canal.
