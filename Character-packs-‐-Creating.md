A character pack is a regular RimWorld mod that adds characters, their universes and anything else they need (backstories, universe traits, portraits...). The framework does the rest: your characters will appear in searches, browsers and the character-pedia automatically.

## Folder structure

```
MyCharacterPack/
  About/
    About.xml
    Preview.png
  Defs/
    Universes.xml
    Characters_MyUniverse.xml
  Textures/
    CharacterPortraits/
    UniverseIcons/
```

The names of the XML files do not matter: RimWorld loads every file in the _Defs_ folder.

## About.xml

The pack must depend on The Ability, and load after it:

```xml
<modDependencies>
  <li>
    <packageId>lmgginspace.theability</packageId>
    <displayName>[lmgginspace] The Ability - Multiversal Character Framework</displayName>
    <steamWorkshopUrl>steam://url/CommunityFilePage/3620088955</steamWorkshopUrl>
  </li>
</modDependencies>
<loadAfter>
  <li>lmgginspace.theability</li>
</loadAfter>
```

## What to define

* **Universe traits** (optional): reuse the standard ones whenever possible (see [[Universe traits]]), and add your own for authors, companies or franchises. See [[Universe traits ‐ XML specification]].
* **Universes**: at least one, with traits, divergence level and an icon. See [[Universes ‐ XML specification]].
* **Backstories** (optional): your own `BackstoryDef`s, or vanilla ones. If a character has none, random vanilla backstories are used.
* **Characters**: see [[Characters ‐ XML specification]], and [[Characters ‐ Creating]] for ways to make them easily.

It is a good idea to prefix all your def names to avoid clashes with other packs (for example, `MYPACK_Character_JohnDoe`).

## Portraits and icons

* Character portraits (`<portraitPath>`): 256×384 pixels, in _Textures_. Recommended: they are shown in the character card. Characters without one show a render of the character instead.
* Universe icons (`<iconPath>`): a square image, tinted with `<iconColor>`.

## Content from DLCs and other mods

A pack should work no matter which DLCs and mods the player has. Anything that comes from a DLC or another mod must be guarded, or RimWorld will show errors when it is not loaded:

* **Lists of def references** (archetypes, backstories, abilities...): add `MayRequire` to the entry.
* **Single def references** (for example, `<baseXenotype>`): add `MayRequire` to the field.
* **Data entries** (hairs, beards, apparel, weapons, traits, genes, hediffs, relations): use `<onlyIfModLoaded>`. To give an alternative for players without that mod, add another entry with `<onlyIfModNotLoaded>`.

```xml
<forcedApparel>
  <li>
    <defName>Apparel_Cape</defName>
    <onlyIfModLoaded>ludeon.rimworld.royalty</onlyIfModLoaded>
  </li>
  <li>
    <defName>Apparel_Duster</defName>
    <onlyIfModNotLoaded>ludeon.rimworld.royalty</onlyIfModNotLoaded>
  </li>
</forcedApparel>
<baseXenotype MayRequire="Ludeon.RimWorld.Biotech">Sanguophage</baseXenotype>
```

Things to watch out for:

* Some items live in the Core files but need a DLC anyway. For example, `Apparel_Cape` needs Royalty or Biotech, and the `Baseliner` xenotype needs Biotech.
* In hairs, beards and weapons, the first valid entry is used, so put the preferred (modded) options first and the vanilla fallback last.
* If something is still missing in a game (a typo, a mod not loaded), the character is created anyway without that element, and the log shows a single warning about it. The browsers show a warning icon on characters whose required mods are not loaded.

## Good practices

* Give every character at least one archetype, and no more than four (see [[Archetypes]]).
* Do not add the "The Ability" hediff to characters: the system decides who has it (see [[The Ability]]).
* Fill all twelve skills, so characters are always the same.
* Relations between characters only need to be declared in one of them, and they are added when both characters exist in the game.

## Testing the pack

Enable the development mode. In the debug actions menu, under the _"The Ability"_ category, you can:

* _"Spawn character"_: create any character directly in the map.
* _"Discover all characters"_ and _"Discover all universes"_: skip the searches.

Check the log for errors and warnings. A good test is to load the game with only Core and your pack, and then with all the DLCs: there should be no errors in either case.
