Characters are the soul of this mod, and their creation is a hard but satisfactory work to do! There are two main ways to make them, the technical one, and the visual/interactive one:

## Technical character creation

Although it is not recommended, you can always make a CharacterDef XML from scratch, checking the XML specification and following the guidelines, but even if it gives a lot of freedom from the start, it is cumbersome and an error-prone process.

It is heavily recomended to use the next method if possible, as it makes a well-formed XML template for you.

## Visual character creation

It is recommended to use a pawn editing mod, such as [Character Editor](https://steamcommunity.com/sharedfiles/filedetails/?id=1874644848) or [Pawn Editor](https://steamcommunity.com/sharedfiles/filedetails/?id=3219801790). Just load into the game the editor you feel more comfortable to use.

Select any pawn in any map and then start editing in until you achieve the desired result:

<img width="800" height="480" alt="101" src="https://github.com/user-attachments/assets/5b9b4f35-d95b-4b75-8170-b54706096b05" />

<img width="1200" height="880" alt="102" src="https://github.com/user-attachments/assets/4b199576-bc62-4157-aa2d-d2e02c588e22" />

Then, enable the development mode and go to the debug actions menu. There, select the "Generate character template" option.

<img width="224" height="256" alt="103" src="https://github.com/user-attachments/assets/4cc42d79-4b67-4e60-8da3-e74bf1097f9b" />

With that tool active, click on the character you have just modified.

<img width="400" height="320" alt="104" src="https://github.com/user-attachments/assets/a8121122-cf16-419b-a508-cf87da649b11" />

After that, a file explorer window will automatically show you the path to a generated template file. If you open that file, you should find something like this:

<img width="1248" height="984" alt="105" src="https://github.com/user-attachments/assets/4d6a7c74-0791-4ed1-b218-54f483279c55" />

From here, you can start filling all the missing entries that cannot be calculated from an in-game pawn. Most fields are pretty intuitive, but when in doubt, you can always check the character XML specification here, in this wiki.

