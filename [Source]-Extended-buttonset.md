# [Plugin source]

## Extended buttonset.

In StarCraft II, the console allows the user to interact with as many as 15 buttons for each unit.

This tutorial will explain how to implement the same behaviour with **GPTP**.

Here is a [video preview](https://youtu.be/OkUwcAJM9tM) of it.

### The idea:

We're going to create a new buttonset (bin dialog) and edit any address necessary to read this new file.

**Notes**

+ BinEdit or PyBin may be required
+ Firegraft may be required (in order to include the custom buttonset dialog)
+ This wiki will not guide in BinDialog-modification

### Files edited:

From SC:BW files

	rez/statbtnt.bin
	rez/statbtnp.bin
	rez/statbtnz.bin

From GPTP

	hooks/interface/buttonsets_inject.cpp
	hooks/interface/buttonsets.h
	hooks/interface/buttonsets.cpp

### Details:

Via BinEdit or PyBin create a buttonset
(or just edit the existing ones)
to have as many buttons as you may want.

**Take care with the index value**.

Save that file within your new EXE (could be done with Firegraft).

Now, to the code:

The main problem loading the new buttonset is the initialization attempt at
`0x00459D6C`.
Here, the engine calls the function at
`0x00419D20 (InitDialog)`
and tries to set all the values to each instance in the current dialog. It fails when buttons with index above 10 are loaded.

For reference, indexes from 1 to 9 are saved to buttons, 10 for the replay's progress bar and -45 to -47 for strings in the replay's buttonset.

As I'm not good with assembler translation, I just made a _patch_ to make SC think that the current button set is the default one (with only 9 buttons) and let it initialize it. Then I link the remaining buttons to the list and copy the initialization values.

In `buttonsets_inject.cpp` add the custom function

	const u32 Func_InitializeDialog = 0x00419D20;
	void __declspec(naked) onDialogInit() {
		_asm PUSHAD;

		hooks::preInitButtonset();

		_asm POPAD;

		__asm {
			CALL Func_InitializeDialog
			PUSHAD
		}

		hooks::postInitButtonset();
		hooks::finishInitButtonset();

		__asm {
			POPAD
			RETN
		}
	}

And a `callpatch` to it within `injectButtonSetHooks()`:

	callPatch(onDialogInit, 0x00459D6C);

Now, let me explain this function:

`const u32 Func_InitializeDialog = 0x00419D20`
is the original function which initializes the buttonset.
What we're doing is _extending_ this call to edit the dialog structure.

In `preInitButtonset()` we remove the references to the buttons with index above 10.
Then we let `Func_InitializeDialog` to do its job.
Finally, we add again the references to
the buttons removed before
via `postInitButtonset()`
and copy the values of the initialization
via `finishInitButtonset()`.

So... the functions:

First we should add in `buttonsets.h` the prototype to those functions:

	void preInitButtonset();
	void postInitButtonset();
	void finishInitButtonset();

And the implementation in `buttonsets.cpp`:

	// This address will save the extra buttons so we don't lose the reference to them
	BinDlg *buttonAddress = 0;

	void preInitButtonset() {
		if( scbw::isInReplay() ) {
			buttonAddress = 0;
			return;
		}

		BinDlg** const BUTTONSET_DIALOG	= (BinDlg**) 0x0068C148;

		BinDlg* current_dialog; // This will point to the button
		current_dialog = *BUTTONSET_DIALOG;
		current_dialog = (BinDlg*)current_dialog->childrenSmk;

		// Now find the last button allowed by default in SC:BW
		while(current_dialog && current_dialog->index != 9)
			current_dialog = current_dialog->next;

		// If the button is not NULL, save the remaining buttons
		if(current_dialog && current_dialog->index == 9) {
			buttonAddress = current_dialog->next;
			current_dialog->next = NULL;
		}
	}

	void postInitButtonset() {
		BinDlg** const BUTTONSET_DIALOG	= (BinDlg**) 0x0068C148;

		BinDlg* current_dialog; // This will point to the button
		current_dialog = *BUTTONSET_DIALOG;
		current_dialog = (BinDlg*)current_dialog->childrenSmk;

		while(current_dialog && current_dialog->index != 9)
			current_dialog = current_dialog->next;

		// Now we'll recover the button's list and add it to the initialized ones
		if(current_dialog && current_dialog->index == 9)
			current_dialog->next = buttonAddress;
	}

	void finishInitButtonset() {
		BinDlg**	const BUTTONSET_DIALOG	= (BinDlg**)	0x0068C148;

		BinDlg* current_dialog;	// This will point to the button
		current_dialog = *BUTTONSET_DIALOG;
		current_dialog = (BinDlg*)current_dialog->childrenSmk;

		// These are the values modified in Func_InitializeDialog
		u16 nGraphic = 0;
		u32 nFlags = 0;
		void *funcInter = NULL;
		void *funcUpdte = NULL;

		// We'll copy the values from the first button
		if(current_dialog) {
			nGraphic = current_dialog->graphic;
			nFlags = current_dialog->flags;
			funcInter = current_dialog->fxnInteract;
			funcUpdte = current_dialog->fxnUpdate;
		}

		// Finally we'll set the values to each button
		current_dialog = buttonAddress;
		while(current_dialog)
		{
			current_dialog->graphic = nGraphic;
			current_dialog->flags = nFlags;
			current_dialog->fxnInteract = funcInter;
			current_dialog->fxnUpdate = funcUpdte;

			current_dialog = current_dialog->next;
		}

	};

And it is done!

Now the engine will load all the buttons regardless to the amount of them.

**There's only one problem:**

Some functions still work with 9 as the total amount of buttons.
Because of these we still need to add in `buttonsets_inject.cpp` these patches:

	u8 patch1[] = {0x66, 0x3D, 0xF8, 0x0C}; // Allows to search in 0x0C buttons for keyboard shortcut
	memoryPatch(0x004588C4, patch1, sizeof patch1);

	u8 patch2[] = {0x66, 0x83, 0xF8, 0x0C}; // Assuming 0x0C buttons in statbtnX.bin
	memoryPatch(0x0045923E, patch2, sizeof patch2); // In updateCmdCard

	u8 patch3[] = {0x83, 0xF8, 0x0D}; // Assuming 0x0C buttons in statbtnX.bin
	memoryPatch(0x004598DB, patch3, sizeof patch3); // In cmdBtn_EVtHandle

And line 707 in buttonsets.cpp:

	if(current_dialog->index > 12) // Assuming 12 buttons in statbtnX.bin

That should be it.

There are a lot of improvements that could be done,
like a global variable to save the amount of buttons
or translating (and editing) Func_InitializeDialog.
I'll try to clean this mess in the future.