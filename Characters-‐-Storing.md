Your colonists can become characters too! Any colonist can be registered in a _**character-pedia**_ and stored as a character. Stored characters are saved outside your game, so they can be found and projected in your other games, in other worlds, exactly like the characters from any character pack.

## Requirements

* A built _**character-pedia**_. It needs no power.
* The colonist to store.
  * Must be a living, human-like person.
  * Must not be a character already (for example, a projected character).

## How to store a colonist

* Select the _**character-pedia**_.
* In the building’s command bar, select _"Catalog someone"_. You will be prompted to select the colonist to store.
  * Alternatively, you can select a colonist, right-click the _**character-pedia**_, and order it through the usual float menu.
* The colonist walks to the _**character-pedia**_ and gets scanned for a few seconds.
* When the scan finishes, the character editor opens. Review the data, edit what you want, and click _"Save"_.

<!-- Screenshot: "Catalog someone" button on the character-pedia -->

Nothing is stored until you click _"Save"_: if the scan is interrupted, or you close the editor with _"Cancel"_, everything stays as it was.

## The character editor

The editor starts filled in with everything that can be calculated from the colonist, and shows a portrait of the resulting character.

<!-- Screenshot: character editor -->

* **Identity**: first name, nickname and last name (or a single name), plus an optional display name and title.
* **Profile**: height, weight, hair, eyes and homeland. They are calculated automatically (height and weight from the body type, hair from its color, homeland from your colony and world), but you can change them.
* **Description**: a first description is written from the colonist's backstories.
* **Universe**: the universe of origin. By default, a universe is created for your current world, named _"parallel RimWorld: (planet name)"_. All the colonists stored from the same world share it, even from different colonies.
* **Archetypes**: up to three. The editor suggests some based on the colonist's skills and traits, and you can change them freely. Below, a preview shows every stat the chosen archetypes affect, with the real combined values (see [[Archetypes]]).
* **Equipment to keep**: the apparel and weapon the character will come with. Unchecked apparel disappears from the portrait.

## What is stored

Besides the data in the editor, the character keeps:

* Appearance: head and body type, skin color, hair and beard with their colors, favorite color.
* Skills and passions, backstories and traits.
* Permanent health conditions: implants and bionic parts (psylinks included, with their level), chronic diseases, scars and missing body parts, each one on its exact body part (left or right).
* Psycasts (Royalty).
* Xenotype and genes (Biotech). Custom xenotypes are stored gene by gene.

Some things are never stored: fresh injuries, temporary diseases, "The Ability" (see [[The Ability]]) and the ideology.

## After storing

* In the current game, the colonist becomes that character: it gets the _exoversal_ tab, and its archetypes affect its stats from now on. The character and its universe are already discovered in this game.
* In your other games, the character is unknown, and must be found with a character search, like any other (see [[Characters ‐ Searching]]).

## Managing stored characters

The _"Stored characters"_ button of the _**character-pedia**_ opens a list of all your stored characters, with their portrait, universe and file. From there you can:

* **Edit** a character: the same editor opens with its data. Changes are applied immediately, even to characters already present in your game.
* **Delete** a character: its file is removed. People who are that character in a game keep existing, but without their character data while the file is missing. If the file comes back, they recover it.
* **Open folder**: opens the folder where the files are.
* **Reload files**: loads again the files of the folder, if you changed them by hand.

<!-- Screenshot: stored characters window -->

## Where the files are

Each stored character is an XML file, and so is each stored universe:

* `%USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Config\TheAbility\Characters`
* `%USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Config\TheAbility\Universes`

The files use the same format as a character pack, so you can:

* Share a character with a friend: send the character file and its universe file, to be copied to the same folders.
* Put them in a character pack (see [[Character packs ‐ Creating]]). Add a portrait if you want one.
* Edit them by hand, following the [[Characters ‐ XML specification]].

Content from DLCs and other mods is marked in the file, so a character stored in a game with lots of mods can still be used in a game without them: the missing parts are just skipped, and a warning icon in the character browsers tells you which mods it needs.

## Finding them in the browsers

Stored characters are shown together with all the others. To tell them apart, the character browsers have an _"Origin"_ filter and sorting criterion: stored characters appear as _"Stored by you"_, and the rest with the name of the mod that adds them. The character tooltip also shows the origin.
