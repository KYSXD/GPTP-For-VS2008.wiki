# [Plugin source]

## Extended buttonset.

In StarCraft II, the console allows the user to interact with as many as 15 buttons for each unit.

This tutorial will explain how to implement the same behaviour with **GPTP**.

Here is a [video preview](https://youtu.be/OkUwcAJM9tM) of it.

### The idea:

We're going to create a new buttonset (bin dialog) and edit any address necessary to read this new file.

**Notes**

+ PyBin may be required.
+ PyMPQ may be required.
+ Firegraft may be required.
+ This wiki will not guide in BinDialog-modification

### Files edited:

From SC:BW files

    rez\statbtnt.bin
    rez\statbtnp.bin
    rez\statbtnz.bin

From GPTP

    hooks\interface\buttonsets_inject.cpp
    hooks\interface\buttonsets.cpp

### Details:

**Step 0:**
_Create the structure_

First of all you need an extended `BinDlg` structure:

Via PyBin create a buttonset
(or just edit the existing ones)
to have as many buttons as you may want.

**Take care with the index value**.

Via PyMPQ save the `.bin` file in your `.mpq` file.

Via Firegraft save the `.mpq` file in your `.exe` file.

**Step 1:**
_Load the structure_

Now the structure exists,
but the engine doesn't know how to handle the extra buttons.

_Let's fix this_

In `buttonsets.cpp`, at line `851`
there's an array which sets the `fxnInteract` member
of the `BinDlg` struct.
Next to this we're going to add a map for our new extended buttonset:

    //The original array
    const u32 Btn_fxnInteractFuncs[] =
    {
        0x004598D0, 0x004598D0, 0x004598D0,
        0x004598D0, 0x004598D0, 0x004598D0,
        0x004598D0, 0x004598D0, 0x004598D0,
        0x00459890
    };
    //And our new array
    const u32 Extended_Btn_fxnInteractFuncs[] = // Assuming 12 buttons in statbtnX.bin
    {
        0x004598D0, 0x004598D0, 0x004598D0, 0x004598D0,
        0x004598D0, 0x004598D0, 0x004598D0, 0x004598D0,
        0x004598D0, 0x004598D0, 0x004598D0, 0x004598D0
    };


Then, in `void statbtn_BIN_CustomCtrlID(BinDlg* dialog)`
we need to redirect to our new array if and only if _SC:BW_ is not in replay.
In order to do this we add an `if` statement:

    void statbtn_BIN_CustomCtrlID(BinDlg* dialog) {
        if(scbw::isInReplay())
            // Check for replay
            registerUserDialogAction(dialog,(u32)&Btn_fxnInteractFuncs,sizeof(Btn_fxnInteractFuncs));
        else
            // Link to our extended array
            registerUserDialogAction(dialog,(u32)&Extended_Btn_fxnInteractFuncs,sizeof(Extended_Btn_fxnInteractFuncs));
        BINDLG_BlitSurface(dialog);
    }

Now the engine loads the extended buttonset.

_But there are a few problems yet to solve..._

**Step 2:**
_Tell the engine to update all our buttons_

_SC:BW_ doesn't handle all the buttons in the buttonset.
It only knows how to manage 9 of them.

This part is very easy to fix:

At line 707 in `buttonsets.cpp`:

    if(current_dialog->index > 12) // Assuming 12 buttons in statbtnX.bin

Now the engine will load all the buttons in our buttonset.

**Step 3:**
_But... What about the hotkeys?_

As above, some weird stuff is happening in the background.
This time the problem is the hotkey's reading process.

Sadly there's no hook done for an elegant modification.
Because of this we need to add
to `void injectButtonSetHooks()`
(in `buttonsets_inject.cpp`) this patch:

    u8 patch1[] = {0x66, 0x3D, 0xF8, 0x0C}; // Allows to search in 0x0C (12) buttons for keyboard shortcut
    memoryPatch(0x004588C4, patch1, sizeof patch1);

That should be it.

There are a lot of improvements that could be done,
like a global variable to save the amount of buttons.
I'll try to clean this mess in the future.
