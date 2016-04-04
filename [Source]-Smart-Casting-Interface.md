# [Plugin Source]

## Smart cast interface.

In StarCraft II,
when multiple units are given the same spell order,
only one of them will comply,
preventing a serious waste of spellcaster energy.

This source tries to implement the same behaviour with **GPTP**.

### The idea:

Find all the casters,
get best target (and set the correct point target)
and,
for the casters,
continue the last order.

### Files edited:

	hooks/game_hooks.cpp

### The code:

	#include "game_hooks.h"
	#include <graphics/graphics.h>
	#include <SCBW/api.h>
	#include <SCBW/scbwdata.h>
	#include <SCBW/ExtendSightLimit.h>
	#include "psi_field.h"
	#include <cstdio>

	//Here we store our helpers for smart casting
	namespace {
		//Get a COrder pointer with the current order
		COrder *getCurrentOrder(CUnit *unit) {
			static COrder main;
			main.prev = NULL;
			main.next = NULL;
			main.orderId = (u16)unit->mainOrderId;
			main.unitId = unit->buildQueue[unit->buildQueueSlot];
			main.target.unit = CUnit::getFromIndex(unit->orderTarget.unit->getIndex());
			main.target.pt.x = unit->orderTarget.pt.x;
			main.target.pt.y = unit->orderTarget.pt.y;

			return &main;
		}

		//Get a COrder pointer with the last order
		COrder *getLastOrder(CUnit *unit) {
			static COrder last;
			last.prev = NULL;
			last.next = NULL;
			last.orderId = (u16)unit->_unknown_0x086;
			last.unitId = unit->_unknown_0x066;
			last.target.unit = CUnit::getFromIndex(unit->_unknown_0x052);
			last.target.pt.x = unit->secondaryOrderPos.x;
			last.target.pt.y = unit->secondaryOrderPos.y;

			return &last;
		};

		//Get a COrder pointer with a custom order
		COrder *createOrder(u16 orderId = OrderId::Nothing2, u8 unitId = 0, CUnit *target = NULL, u16 posX = 0, u16 posY = 0){
			static COrder thisOrder;
			thisOrder.prev = NULL;
			thisOrder.next = NULL;
			thisOrder.orderId = orderId;
			thisOrder.unitId = unitId;
			thisOrder.target.unit = target;
			thisOrder.target.pt.x = posX;
			thisOrder.target.pt.y = posY;

			return &thisOrder;
		}

		//Stores all variables of COrder in the unit using unused members of CUnit
		void saveAsLastOrder(CUnit *unit, COrder *lastOrder = NULL) {
			if(lastOrder) {
				unit->_unknown_0x086 = (u8)lastOrder->orderId;
				unit->_unknown_0x066 = lastOrder->unitId;
				unit->_unknown_0x052 = lastOrder->target.unit->getIndex();
				unit->secondaryOrderPos.x = lastOrder->target.pt.x;
				unit->secondaryOrderPos.y = lastOrder->target.pt.y;
			}
			else {
				COrder *order = createOrder();
				saveAsLastOrder(unit, getCurrentOrder(unit));
			}
		}

		//Stores all variables of COrder in the variables of the current order
		void saveAsMainOrder(CUnit *unit, COrder *mainOrder) {
			if(mainOrder) {
				unit->mainOrderId = (u8)mainOrder->orderId;
				unit->buildQueue[unit->buildQueueSlot] = mainOrder->unitId;
				unit->orderTarget.unit = mainOrder->target.unit;
				unit->orderTarget.pt.x = mainOrder->target.pt.x;
				unit->orderTarget.pt.y = mainOrder->target.pt.y;
			}
		}

		//This function does three things:
		//1) resets the variables of the current order
		//2) issues the COrder newOrder
		//3) stores the newOrder's variables in the unit's last order variables
		void setOrderInUnit(CUnit *unit, COrder *newOrder = NULL) {
			COrder *nothingOrder = createOrder();
			if(newOrder) {
				saveAsMainOrder(unit, nothingOrder);
				unit->order((u8)newOrder->orderId, newOrder->target.pt.x, newOrder->target.pt.y, newOrder->target.unit, newOrder->unitId, true);
				saveAsLastOrder(unit, newOrder);
			}
			else {
				setOrderInUnit(unit, nothingOrder);
			}
		}

		//This function checks three things:
		//1) If the user has interacted with the unit
		//2) if the unit's mainOrderId is the same as the asked orderId
		//3) If the last order is different from the asked orderId or is allowed to overrun orders
		bool isCasterValidForSmartCast(CUnit *unit, u8 orderId, bool allowOverrun = false) {
			if(unit
				&& unit->userActionFlags == 2
				&& unit->mainOrderId == orderId) {
				COrder *last = getLastOrder(unit);
				if(last->orderId != orderId
					|| allowOverrun) {
					return true;
				}
			}
			return false;
		}

		//Checks of the orderId requires two units (warp archon)
		bool isCouplesOrder(u8 orderId) {
			switch(orderId) {
				case OrderId::WarpingArchon:
				case OrderId::WarpingDarkArchon:
					return true;
					break;
				default:
					return false;
					break;
			}
		}

		//Checks if two units are partners in a 2-units order
		bool isPartnerInOrder(CUnit *unit1, CUnit *unit2, u8 orderId) {
			if(unit1 && unit2 && isCouplesOrder(orderId)
				&& unit1->orderTarget.unit == unit2
				&& unit2->orderTarget.unit == unit1) {
				return true;
			}
			else return false;
		}

		//Returns the best caster running orderId for player playerId
		CUnit *getBestCaster(u8 orderId, u8 playerId, bool allowOverrun = false) {
			CUnit *bestCaster = NULL;
			for(CUnit *otherCaster = *firstVisibleUnit; otherCaster; otherCaster = otherCaster->link.next) {
				if(otherCaster->playerId == playerId
					&& isCasterValidForSmartCast(otherCaster, orderId, allowOverrun)) {
					if(bestCaster) {
						//Evaluate "scores"
						//In this case, score = energy
						if(bestCaster->energy < otherCaster->energy) {
							bestCaster = otherCaster;
						}
					}
					else bestCaster = otherCaster;
				}
			}
			if(bestCaster || allowOverrun)
				return bestCaster;
			else return getBestCaster(orderId, playerId, true);
		}

		//Issued the last order to unit
		//If the last order was completed, orders to idle
		void tryLastOrder(CUnit *unit) {
			COrder *last = getLastOrder(unit);
			if(unit->orderSignal) {
				setOrderInUnit(unit);
				unit->orderSignal = 0;
			}
			else
				setOrderInUnit(unit, last);
		}

		//Smartcast behaviour
		void smartCastOrder(u8 orderId) {
			CUnit *bestCaster[8];
			long int target_x[8];
			long int target_y[8];
			u16 totalCasters[8];

			for(int i = 0; i < 8; i++){
				bestCaster[i] = getBestCaster(orderId, i);
				if(bestCaster[i]) {
					bestCaster[i]->userActionFlags = 0;
				}
				target_x[i] = 0;
				target_y[i] = 0;
				totalCasters[i] = 0;
			}
	 
			//Find the best caster
			//Order other units to continue with the lasts orders
			for(CUnit *caster = *firstVisibleUnit; caster; caster = caster->link.next) {
				if(caster->userActionFlags == 2
					&& caster->mainOrderId == orderId) {

					target_x[caster->playerId] += caster->orderTarget.pt.x;
					target_y[caster->playerId] += caster->orderTarget.pt.y;
					totalCasters[caster->playerId]++;

					if(bestCaster[caster->playerId]
						&& caster != bestCaster[caster->playerId]
						&& !isPartnerInOrder(bestCaster[caster->playerId], caster, orderId)) {
						tryLastOrder(caster);
						caster->userActionFlags = 0;
					}
				}
			}

			//If the order is requires a point target, set the correct point
			for(int i = 0; i < 8; i++) {
				if(bestCaster[i]
					&& !bestCaster[i]->orderTarget.unit
					&& totalCasters[i]) {
					target_x[i] /= totalCasters[i];
					target_y[i] /= totalCasters[i];

					bestCaster[i]->orderTarget.pt.x = (u16)target_x[i];
					bestCaster[i]->orderTarget.pt.y = (u16)target_y[i];
				}
			}

		}

		//Sets flags and saves last order
		void prepareUnitsForNextFrame() {
			for (CUnit *unit = *firstVisibleUnit; unit; unit = unit->link.next) {
				//Stores the last order for smartCast
				saveAsLastOrder(unit);
			}
		}

		//Runs smartcast for each order and prepares for next frame
		//Archon's orders doesn't work now:
		//Archon Merge and Dark Archon Meld buttons doesn't set userActionFlags on the unit
		void runSmarCast() {
			smartCastOrder(OrderId::WarpingArchon);
			smartCastOrder(OrderId::FireYamatoGun1);
			smartCastOrder(OrderId::MagnaPulse);
			smartCastOrder(OrderId::DarkSwarm);
			smartCastOrder(OrderId::CastParasite);
			smartCastOrder(OrderId::SummonBroodlings);
			smartCastOrder(OrderId::EmpShockwave);
			smartCastOrder(OrderId::NukePaint);
			smartCastOrder(OrderId::PlaceMine);
			smartCastOrder(OrderId::PlaceScanner);
			smartCastOrder(OrderId::DefensiveMatrix);
			smartCastOrder(OrderId::PsiStorm);
			smartCastOrder(OrderId::Irradiate);
			smartCastOrder(OrderId::Plague);
			smartCastOrder(OrderId::Consume);
			smartCastOrder(OrderId::Ensnare);
			smartCastOrder(OrderId::StasisField);
			smartCastOrder(OrderId::Hallucianation1);
			smartCastOrder(OrderId::Restoration);
			smartCastOrder(OrderId::CastDisruptionWeb);
			smartCastOrder(OrderId::CastMindControl);
			smartCastOrder(OrderId::WarpingDarkArchon);
			smartCastOrder(OrderId::CastFeedback);
			smartCastOrder(OrderId::CastOpticalFlare);
			smartCastOrder(OrderId::CastMaelstrom);

			prepareUnitsForNextFrame();
		}
	}

	namespace hooks {

		bool nextFrame() {

			if (!scbw::isGamePaused()) { //If the game is not paused

				scbw::setInGameLoopState(true); //Needed for scbw::random() to work
				graphics::resetAllGraphics();
				hooks::updatePsiFieldProviders();
				
				//Runs smart casting!!
				runSmarCast();

				scbw::setInGameLoopState(false);
			}
			return true;
		}

		bool gameOn() {
			return true;
		}

		bool gameEnd() {
			return true;
		}

	} //hooks