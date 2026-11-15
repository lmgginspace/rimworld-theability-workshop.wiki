Characters are the soul of this mod, and their creation is a hard but satisfactory work to do! There are three ways to make them: storing your own colonists in-game, the visual/interactive one, and the technical one.

## Storing your colonists

The easiest way: any colonist can be registered in a _**character-pedia**_ and stored as a character, ready to be found and projected in other games. You can review and edit the character's data before saving it, and no XML editing is needed at all.

This is the best option if you want to reuse your colonists, or to create characters for your own games. See [[Characters ‐ Storing]] for the details.

## Visual character creation

If you want to make characters for a character pack to share with other players, it is recommended to use a pawn editing mod, such as [Character Editor](https://steamcommunity.com/sharedfiles/filedetails/?id=1874644848) or [Pawn Editor](https://steamcommunity.com/sharedfiles/filedetails/?id=3219801790). Just load into the game the editor you feel more comfortable to use.

Select any pawn in any map and then start editing in until you achieve the desired result:

<img width="800" height="480" alt="" src="https://github.com/user-attachments/assets/5b9b4f35-d95b-4b75-8170-b54706096b05" />

<img width="600" height="440" alt="" src="https://github.com/user-attachments/assets/4b199576-bc62-4157-aa2d-d2e02c588e22" />

Then, enable the development mode and go to the debug actions menu. There, select the "Generate character template" option.

<img width="224" height="256" alt="" src="https://github.com/user-attachments/assets/4cc42d79-4b67-4e60-8da3-e74bf1097f9b" />

With that tool active, click on the character you have just modified.

<img width="400" height="320" alt="" src="https://github.com/user-attachments/assets/a8121122-cf16-419b-a508-cf87da649b11" />

After that, a file explorer window will automatically show you the path to a generated template file. If you open that file, you should find something like this:

<img width="624" height="492" alt="" src="https://github.com/user-attachments/assets/4d6a7c74-0791-4ed1-b218-54f483279c55" />

From here, you can start filling all the missing entries that cannot be calculated from an in-game pawn. Most fields are pretty intuitive, but when in doubt, you can always check the character XML specification here, in this wiki.

Tip: a character stored with the first method is also a complete, valid XML file (see [[Characters ‐ Storing]]). It can be a good starting point for a pack too.

## Technical character creation

Although it is not recommended, you can always make a CharacterDef XML from scratch, checking the [[Characters ‐ XML specification]] and following the guidelines, but even if it gives a lot of freedom from the start, it is cumbersome and an error-prone process.

To learn how to put your characters together in a mod, see [[Character packs ‐ Creating]].
