<table>
  <tr>
    <th>Tag</th>
    <th>Description</th>
    <th>Type</th>
    <th>Notes</th>
  </tr>
  <tr>
    <th><code>&lt;portraitPath&gt;</code></th>
    <td>A path to an image showing the character for the profile window in the <i>exoversal</i> tab or the <i>characterpedia</i>. Ideal resolution should be 256 x 384.</td>
    <td>Resource path</td>
    <td>Only for cosmetic purposes.</td>
  </tr>
  <tr>
    <th><code>&lt;universe&gt;</code></th>
    <td>The universe the character comes from.</td>
    <td>Def reference</td>
    <td><b>Required</b> for the mod's intended use.</td>
  </tr>
  <tr>
    <th><code>&lt;archetypes&gt;</code></th>
    <td>
      The archetypes of the character. Should have 1 to 4 to make it interesting.<br />Example:<pre><code>&lt;archetypes&gt;
  &lt;li&gt;LMGG_Archetype_ActionHero&lt;/li&gt;
  &lt;li&gt;LMGG_Archetype_Soldier&lt;/li&gt;
&lt;/archetypes&gt;</code></pre></td>
    <td>List of def references</td>
    <td>Recommended for the mod's intended use.</td>
  </tr>
  <tr>
    <th><code>&lt;displayName&gt;</code></th>
    <td>The name this mod uses to show the character's name.</td>
    <td>String</td>
    <td>If not used, it will be the pawn's default representation of the NameTriple class.</td>
  </tr>
  <tr>
    <th><code>&lt;firstName&gt;</code><br /><code>&lt;nickName&gt;</code><br /><code>&lt;lastName&gt;</code></th>
    <td>The the three usual parts of the character's name, just as they work in RimWorld.</td>
    <td>String</td>
    <td></td>
  </tr>
  <tr>
    <th><code>&lt;singleName&gt;</code></th>
    <td>If this field is defined and not empty, it will tell the framework the character should use NameSingle class instead of the usual NameTriple class to name the character. The previous fields are ignored if that is the case.</td>
    <td>String</td>
    <td>May be needed for some characters.</td>
  </tr>
  <tr>
    <th><code>&lt;title&gt;</code></th>
    <td>A short string designing the character's job, role, etc. It is the string that shows under the name in the colonist bar.</td>
    <td>String</td>
    <td></td>
  </tr>
  <tr>
    <th><code>&lt;age&gt;</code></th>
    <td>The age of the character in years. A decimal number may be used to be more exact if needed.</td>
    <td>Float</td>
    <td></td>
  </tr>
  <tr>
    <th><code>&lt;sex&gt;</code></th>
    <td>The sex of the character. The valid values are the same as defined in the game: None, Male, and Female.</td>
    <td>Enum</td>
    <td></td>
  </tr>
  <tr>
    <th><code>&lt;headTypeDef&gt;</code></th>
    <td>The head shape of the character. Usual values are of the following pattern: (Male/Female)_(Average/Narrow)(Normal/Pointy/Wide). Custom ones may be used if you specify the def name.</td>
    <td>Def reference</td>
    <td></td>
  </tr>
  <tr>
    <th><code>&lt;bodyTypeDef&gt;</code></th>
    <td>The body shape of the character. The five usual values are Thin, Male, Female, Fat and Hulk. Custom ones may be used if you specify the def name.</td>
    <td>Def reference</td>
    <td></td>
  </tr>
  <tr>
    <th><code>&lt;skinColor&gt;</code></th>
    <td>The skin color of the character, specified as a RGB vector. This allows to make characters with exotic skin colors. When the character is created in the game, the skin color gene with the closest color will be added to the endogenes.</td>
    <td>Color</td>
    <td>The format is a trio of byte values, such as <code>(255, 223, 191)</code></td>
  </tr>
  <tr>
    <th><code>&lt;hairs&gt;</code></th>
    <td>
      The valid hair styles the character may have. The list is checked for the first valid entry to apply as hair style and color. More information about defining conditional entries according to the mods that are loaded in the next section.<br />
Example:<pre><code>&lt;hairs&gt;
&nbsp;&nbsp;&lt;li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;defname&gt;freemanodz&lt;/defname&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;color&gt;(95, 63, 39)&lt;/color&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;onlyIfModLoaded&gt;odz.male.hairstyles&lt;/onlyIfModLoaded&gt;
&nbsp;&nbsp;&lt;li&gt;
&nbsp;&nbsp;&lt;li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;defname&gt;Bravo&lt;/defname&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;color&gt;(95, 63, 39)&lt;/color&gt;
&nbsp;&nbsp;&lt;li&gt;
&lt;/hairs&gt;</code></pre></td>
    <td>List of hair items</td>
    <td></td>
  </tr>
</table>