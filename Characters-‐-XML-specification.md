This is the list of tags a character definition (<code>LmggInSpace.TheAbility.CharacterDef</code>) can have. Most of them are optional: see [[Characters ‐ Creating]] for easy ways to get a complete definition.

## About conditional entries

Many tags are lists of entries that can depend on other mods. Every entry of those lists accepts two extra tags:

* <code>&lt;onlyIfModLoaded&gt;</code>: the entry is only used if the mod with that package id is loaded.
* <code>&lt;onlyIfModNotLoaded&gt;</code>: the entry is only used if that mod is **not** loaded. Useful to give an alternative.

For tags that are plain references to defs (archetypes, backstories, abilities, the base xenotype...), use RimWorld's <code>MayRequire</code> attribute instead. See [[Character packs ‐ Creating]] for examples.

## Tags

<table width="1100">
  <tr>
    <th width="160">Tag</th>
    <th width="500">Description</th>
    <th width="180">Type</th>
    <th width="240">Notes</th>
  </tr>

  <!-- defName -->
  <tr>
    <th><code>&lt;defName&gt;</code></th>
    <td>The mandatory, unique def identifier for the game. It is also used to compute the character identifier, so it should not change once published.</td>
    <td>String.</td>
    <td>Prefixing it with your pack name is recommended.</td>
  </tr>

  <!-- label / description -->
  <tr>
    <th>
      <code>&lt;label&gt;</code><br />
      <code>&lt;description&gt;</code>
    </th>
    <td>The character's full name and a short description, shown in the character card and tooltips.</td>
    <td>String.</td>
    <td></td>
  </tr>

  <!-- portraitPath -->
  <tr>
    <th><code>&lt;portraitPath&gt;</code></th>
    <td>A path to an image showing the character in the profile window (exoversal tab / characterpedia). Ideal resolution: 256×384.</td>
    <td>Resource path.</td>
    <td>Cosmetic only. Without it, the card shows a render of the character. A wrong path shows the error texture.</td>
  </tr>

  <!-- universe -->
  <tr>
    <th><code>&lt;universe&gt;</code></th>
    <td>The universe the character comes from.</td>
    <td>Def reference.</td>
    <td><b>Required</b> for this framework.</td>
  </tr>

  <!-- archetypes -->
  <tr>
    <th><code>&lt;archetypes&gt;</code></th>
    <td>
      Character archetypes (1–4 recommended).
      <details>
        <summary>Example</summary>
        <pre><code>&lt;archetypes&gt;
  &lt;li&gt;LMGG_Archetype_ActionHero&lt;/li&gt;
  &lt;li&gt;LMGG_Archetype_Soldier&lt;/li&gt;
&lt;/archetypes&gt;</code></pre>
      </details>
    </td>
    <td>List of def references.</td>
    <td>Recommended for intended use.</td>
  </tr>

  <!-- displayName -->
  <tr>
    <th><code>&lt;displayName&gt;</code></th>
    <td>The character’s name when displayed by this mod.</td>
    <td>String.</td>
    <td>Defaults to RimWorld’s NameTriple if omitted.</td>
  </tr>

  <!-- firstName / nickName / lastName -->
  <tr>
    <th>
      <code>&lt;firstName&gt;</code><br />
      <code>&lt;nickName&gt;</code><br />
      <code>&lt;lastName&gt;</code>
    </th>
    <td>The three usual parts of a pawn's name in RimWorld, using the NameTriple class.</td>
    <td>String.</td>
    <td></td>
  </tr>

  <!-- singleName -->
  <tr>
    <th><code>&lt;singleName&gt;</code></th>
    <td>If present, the character will use the NameSingle class instead of NameTriple. Previous name fields are ignored, then.</td>
    <td>String.</td>
    <td>Useful for characters with mononyms.</td>
  </tr>

  <!-- title -->
  <tr>
    <th><code>&lt;title&gt;</code></th>
    <td>A short string describing job/role. It is the text shown in the colonist bar under the name.</td>
    <td>String.</td>
    <td></td>
  </tr>

  <!-- age -->
  <tr>
    <th><code>&lt;age&gt;</code></th>
    <td>Character age in years (decimals allowed).</td>
    <td>Float.</td>
    <td></td>
  </tr>

  <!-- sex -->
  <tr>
    <th><code>&lt;sex&gt;</code></th>
    <td>Character sex: None, Male, or Female.</td>
    <td>Enum.</td>
    <td></td>
  </tr>

  <!-- headTypeDef -->
  <tr>
    <th><code>&lt;headTypeDef&gt;</code></th>
    <td>Head shape. The usual pattern is: (Male/Female)_(Average/Narrow)(Normal/Pointy/Wide). Custom defs allowed.</td>
    <td>Def reference.</td>
    <td></td>
  </tr>

  <!-- bodyTypeDef -->
  <tr>
    <th><code>&lt;bodyTypeDef&gt;</code></th>
    <td>Body shape. Usual values: Thin, Male, Female, Fat, Hulk. Custom defs allowed.</td>
    <td>Def reference.</td>
    <td></td>
  </tr>

  <!-- skinColor -->
  <tr>
    <th><code>&lt;skinColor&gt;</code></th>
    <td>Skin color as an RGB vector. The closest matching skin color gene will be assigned in-game during creation.</td>
    <td>Color.</td>
    <td>Format: <code>(R, G, B)</code> — e.g. <code>(255, 223, 191)</code></td>
  </tr>

  <!-- hairs -->
  <tr>
    <th><code>&lt;hairs&gt;</code></th>
    <td>
      Valid hairstyles the character may have. First valid entry is used.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;hairs&gt;
  &lt;li&gt;
    &lt;defname&gt;freemanodz&lt;/defname&gt;
    &lt;color&gt;(95, 63, 39)&lt;/color&gt;
    &lt;onlyIfModLoaded&gt;odz.male.hairstyles&lt;/onlyIfModLoaded&gt;
  &lt;/li&gt;
  &lt;li&gt;
    &lt;defname&gt;Bravo&lt;/defname&gt;
    &lt;color&gt;(95, 63, 39)&lt;/color&gt;
  &lt;/li&gt;
&lt;/hairs&gt;</code></pre>
      </details>
    </td>
    <td>List of items.</td>
    <td>If none valid → character shows up bald.</td>
  </tr>

  <!-- beards -->
  <tr>
    <th><code>&lt;beards&gt;</code></th>
    <td>
      Valid beard styles. First valid entry is used.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;beards&gt;
  &lt;li&gt;
    &lt;defname&gt;HT_Warden&lt;/defname&gt;
    &lt;onlyIfModLoaded&gt;botchjob.hthair&lt;/onlyIfModLoaded&gt;
  &lt;/li&gt;
  &lt;li&gt;
    &lt;defname&gt;Full&lt;/defname&gt;
  &lt;/li&gt;
&lt;/beards&gt;</code></pre>
      </details>
    </td>
    <td>List of items</td>
    <td>No valid beard → no facial hair.</td>
  </tr>

  <!-- profile -->
  <tr>
    <th><code>&lt;profile&gt;</code></th>
    <td>
      Lightweight set of physical / personal data. Shown in exoversal tab and characterpedia.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;profile&gt;
  &lt;height&gt;1.85&lt;/height&gt;
  &lt;weight&gt;77.1&lt;/weight&gt;
  &lt;hairColor&gt;Blond&lt;/hairColor&gt;
  &lt;eyesColor&gt;Blue&lt;/eyesColor&gt;
  &lt;originalHomeland&gt;California, contemporary USA&lt;/originalHomeland&gt;
&lt;/profile&gt;</code></pre>
      </details>
    </td>
    <td>Object.</td>
    <td>Weight actually affects projection cost, but gets a default value by body type if absent.</td>
  </tr>

  <!-- abilities -->
  <tr>
    <th><code>&lt;abilities&gt;</code></th>
    <td>Abilities the character should have.</td>
    <td>List of def references.</td>
    <td></td>
  </tr>

  <!-- skills -->
  <tr>
    <th><code>&lt;skills&gt;</code></th>
    <td>
      Skill definitions for the character.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;skills&gt;
  &lt;li&gt; &lt;def&gt;Shooting&lt;/def&gt;     &lt;level&gt;12&lt;/level&gt; &lt;passion&gt;Minor&lt;/passion&gt; &lt;/li&gt;
  &lt;li&gt; &lt;def&gt;Melee&lt;/def&gt;        &lt;level&gt;16&lt;/level&gt; &lt;passion&gt;Major&lt;/passion&gt; &lt;/li&gt;
  &lt;li&gt; &lt;def&gt;Construction&lt;/def&gt; &lt;level&gt;8&lt;/level&gt;                         &lt;/li&gt;
&lt;/skills&gt;</code></pre>
      </details>
    </td>
    <td>List of items.</td>
    <td>Undefined skills will get random values.</td>
  </tr>

  <!-- hediffs -->
  <tr>
    <th><code>&lt;hediffs&gt;</code></th>
    <td>
      Hediffs the character begins with. Each entry can have:
      <ul>
        <li><code>&lt;def&gt;</code>: the hediff.</li>
        <li><code>&lt;bodyPartDef&gt;</code>: the body part, if the hediff needs one.</li>
        <li><code>&lt;bodyPartIndex&gt;</code>: which of the parts of that kind (0 is the first one in the body). Distinguishes left and right, or each finger.</li>
        <li><code>&lt;woundAnchorTag&gt;</code>: an alternative to the index, such as <code>LeftLeg</code> or <code>RightShoulder</code>. It is also checked in the parent parts, so a foot can be marked with <code>LeftLeg</code>.</li>
        <li><code>&lt;severity&gt;</code>: severity, or level for leveled hediffs such as psylinks.</li>
        <li><code>&lt;permanent&gt;</code>: <code>true</code> for injuries that must be scars.</li>
        <li><code>&lt;painCategory&gt;</code>: for scars: Painless, LowPain, MediumPain or HighPain.</li>
      </ul>
      <details>
        <summary>Example</summary>
        <pre><code>&lt;hediffs&gt;
  &lt;li&gt;
    &lt;def&gt;GutWorms&lt;/def&gt;
    &lt;bodyPartDef&gt;Stomach&lt;/bodyPartDef&gt;
    &lt;severity&gt;0.25&lt;/severity&gt;
  &lt;/li&gt;
  &lt;li&gt;
    &lt;def&gt;MissingBodyPart&lt;/def&gt;
    &lt;bodyPartDef&gt;Foot&lt;/bodyPartDef&gt;
    &lt;woundAnchorTag&gt;LeftLeg&lt;/woundAnchorTag&gt;
  &lt;/li&gt;
  &lt;li&gt;
    &lt;def&gt;Gunshot&lt;/def&gt;
    &lt;bodyPartDef&gt;Shoulder&lt;/bodyPartDef&gt;
    &lt;bodyPartIndex&gt;1&lt;/bodyPartIndex&gt;
    &lt;severity&gt;6&lt;/severity&gt;
    &lt;permanent&gt;true&lt;/permanent&gt;
    &lt;painCategory&gt;LowPain&lt;/painCategory&gt;
  &lt;/li&gt;
&lt;/hediffs&gt;</code></pre>
      </details>
    </td>
    <td>List of items.</td>
    <td>Applied on creation. Do not add "The Ability" here (see [[The Ability]]).</td>
  </tr>

  <!-- backstories -->
  <tr>
    <th>
      <code>&lt;childBackStories&gt;</code><br />
      <code>&lt;adultBackStories&gt;</code>
    </th>
    <td>Backstories the character may have. Randomly chosen if multiple.</td>
    <td>List of def references.</td>
    <td>Defaults to a random RimWorld stories if none defined.</td>
  </tr>

  <!-- traits -->
  <tr>
    <th><code>&lt;traits&gt;</code></th>
    <td>
      The RimWorld traits the character has.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;traits&gt;
  &lt;li&gt;
    &lt;defName&gt;Kind&lt;/defName&gt;
  &lt;/li&gt;
  &lt;li&gt;
    &lt;defName&gt;VTE_Brave&lt;/defName&gt;
    &lt;onlyIfModLoaded&gt;vanillaexpanded.vanillatraitsexpanded&lt;/onlyIfModLoaded&gt;
  &lt;/li&gt;
&lt;/traits&gt;</code></pre>
      </details>
    </td>
    <td>List of objects.</td>
    <td></td>
  </tr>

  <!-- favoriteColor -->
  <tr>
    <th><code>&lt;favoriteColor&gt;</code></th>
    <td>The character’s favorite color as an RGB vector. Used by Ideology, albeit by a pretty unknown feature.</td>
    <td>Color.</td>
    <td>Format: <code>(R, G, B)</code> — e.g. <code>(255, 223, 191)</code></td>
  </tr>

  <!-- realtions -->
  <tr>
    <th><code>&lt;relations&gt;</code></th>
    <td>
      The relation this character has with another character. It is added when both characters exist in the game (in a map, a caravan or the world), and declaring it in one of the two characters is enough.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;relations&gt;
  &lt;li&gt;
    &lt;characterDefName&gt;LMGG_Character_AlbertWesker&lt;/characterDefName&gt;
    &lt;relationDefName&gt;LMGG_PawnRelation_OldEnemy&lt;/relationDefName&gt;
  &lt;/li&gt;
&lt;/relations&gt;</code></pre>
      </details>
    </td>
    <td>List of objects.</td>
    <td></td>
  </tr>

  <!-- forcedApparel -->
  <tr>
    <th><code>&lt;forcedApparel &gt;</code></th>
    <td>
      The apparel this character will spawn with.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;forcedApparel&gt;
  &lt;li&gt;
    &lt;defName&gt;Apparel_BasicShirt&lt;/defName&gt;
    &lt;quality&gt;Good&lt;/quality&gt;
    &lt;stuffDefs&gt;&lt;li&gt;Cloth&lt;/li&gt;&lt;/stuffDefs&gt;
    &lt;desiredColor&gt;(191, 183, 183)&lt;/desiredColor&gt;
  &lt;/li&gt;
  &lt;li&gt;
    &lt;defName&gt;Apparel_FlakPants&lt;/defName&gt;
    &lt;quality&gt;Good&lt;/quality&gt;
    &lt;desiredColor&gt;(111, 111, 111)&lt;/desiredColor&gt;
  &lt;/li&gt;
&lt;/forcedApparel&gt;</code></pre>
      </details>
    </td>
    <td>List of objects.</td>
    <td>The stuffDefs field is a list. If more than one stuff is defined, a random one will be chosen. It has no effect on non-stuffable items.</td>
  </tr>

  <!-- forcedWeapon -->
  <tr>
    <th><code>&lt;forcedWeapon&gt;</code></th>
    <td>
      The weapon this character will spawn with. The first valid entry is used.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;forcedWeapon&gt;
  &lt;li&gt;
    &lt;defName&gt;MeleeWeapon_Axe&lt;/defName&gt;
    &lt;quality&gt;Good&lt;/quality&gt;
    &lt;stuffDefs&gt;&lt;li&gt;Steel&lt;/li&gt;&lt;/stuffDefs&gt;
    &lt;onlyIfModLoaded&gt;ludeon.rimworld.royalty&lt;/onlyIfModLoaded&gt;
  &lt;/li&gt;
  &lt;li&gt;
    &lt;defName&gt;MeleeWeapon_BreachAxe&lt;/defName&gt;
    &lt;quality&gt;Good&lt;/quality&gt;
  &lt;/li&gt;
&lt;/forcedWeapon&gt;</code></pre>
      </details>
    </td>
    <td>List of objects.</td>
    <td>No valid entry → the character keeps the weapon it was generated with.</td>
  </tr>

  <!-- extraInventory -->
  <tr>
    <th><code>&lt;extraInventory&gt;</code></th>
    <td>
      Items the character carries in the inventory. Every valid entry is added.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;extraInventory&gt;
  &lt;li&gt;
    &lt;defName&gt;MeleeWeapon_Knife&lt;/defName&gt;
    &lt;stuffDefs&gt;&lt;li&gt;Silver&lt;/li&gt;&lt;/stuffDefs&gt;
  &lt;/li&gt;
&lt;/extraInventory&gt;</code></pre>
      </details>
    </td>
    <td>List of objects.</td>
    <td>Same fields as <code>&lt;forcedWeapon&gt;</code>.</td>
  </tr>

  <!-- baseXenotype -->
  <tr>
    <th><code>&lt;baseXenotype&gt;</code></th>
    <td>
      The character's xenotype (Biotech).
      <details>
        <summary>Example</summary>
        <pre><code>&lt;baseXenotype MayRequire="Ludeon.RimWorld.Biotech"&gt;Sanguophage&lt;/baseXenotype&gt;</code></pre>
      </details>
    </td>
    <td>Def reference.</td>
    <td>Needs <code>MayRequire</code>, since xenotypes (<code>Baseliner</code> included) come from Biotech.</td>
  </tr>

  <!-- xenogenes / endogenes -->
  <tr>
    <th>
      <code>&lt;xenogenes&gt;</code><br />
      <code>&lt;endogenes&gt;</code>
    </th>
    <td>
      Extra genes added on top of the base xenotype (Biotech). Skin and hair color genes are chosen automatically from the character's colors.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;xenogenes&gt;
  &lt;li&gt;
    &lt;defName&gt;Aggression_HyperAggressive&lt;/defName&gt;
    &lt;onlyIfModLoaded&gt;ludeon.rimworld.biotech&lt;/onlyIfModLoaded&gt;
  &lt;/li&gt;
&lt;/xenogenes&gt;</code></pre>
      </details>
    </td>
    <td>List of objects.</td>
    <td>Use <code>&lt;onlyIfModLoaded&gt;</code> with Biotech in every entry.</td>
  </tr>

</table>
