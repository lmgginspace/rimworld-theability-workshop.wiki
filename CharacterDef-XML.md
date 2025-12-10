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
    <td style="width: 80px;">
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
    <td>If no hair is found to be valid, the character will result bald when created.</td>
  </tr>
  <tr>
    <th><code>&lt;beards&gt;</code></th>
    <td style="width: 80px;">
      The valid beard styles the character may have. The list is checked for the first valid entry to apply as beard style. More information about defining conditional entries according to the mods that are loaded in the next section.<br />
Example:<pre><code>&lt;beards&gt;
&nbsp;&nbsp;&lt;li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;defname&gt;HT_Warden&lt;/defname&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;onlyIfModLoaded&gt;botchjob.hthair&lt;/onlyIfModLoaded&gt;
&nbsp;&nbsp;&lt;li&gt;
&nbsp;&nbsp;&lt;li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;defname&gt;Full&lt;/defname&gt;
&nbsp;&nbsp;&lt;li&gt;
&lt;/beards&gt;</code></pre></td>
    <td>List of hair items</td>
    <td>If no beard is found to be valid, the character will just have no facial hair when created.</td>
  </tr>
  <tr>
    <th><code>&lt;profile&gt;</code></th>
    <td style="width: 80px;">A simple, lightweight set of data about the character. Not strictly needed (save for the weight), but it adds to the ambience. It is shown in the <i>exoversal</i> tab or the <i>characterpedia</i>. It is simple enough to be described through the following sample:<br />
<pre><code>&lt;profile&gt;
&nbsp;&nbsp;&lt;height&gt;1.85&lt;/height&gt; &lt;!-- In meters --&gt;
&nbsp;&nbsp;&lt;weight&gt;77.1&lt;/weight&gt; &lt;!-- In kilograms --&gt;
&nbsp;&nbsp;&lt;hairColor&gt;Blond&lt;/hairColor&gt;
&nbsp;&nbsp;&lt;eyesColor&gt;Blue&lt;/eyesColor&gt;
&nbsp;&nbsp;&lt;originalHomeland&gt;California, contemporary USA&lt;/originalHomeland&gt;
&lt;/profile&gt;</code></pre></td>
    <td>Object</td>
    <td>The weight is actually used to determine how much energy is it needed to project the character, but if no weight is specified, a default weight based on the character's body type will be used instead.</td>
  </tr>
  <tr>
    <th><code>&lt;abilities&gt;</code></th>
    <td>What abilities the character should have.</td>
    <td>List of def references</td>
    <td></td>
  </tr>
  <tr>
    <th><code>&lt;skills&gt;</code></th>
    <td style="width: 80px;">What skills the character should have. The way this tag works can be easily described by the example:<br />
<pre><code>&lt;skills&gt;
&nbsp;&nbsp;&lt;li&gt; &lt;def&gt;Shooting&lt;/def&gt;     &lt;level&gt;12&lt;/level&gt; &lt;passion&gt;Minor&lt;/passion&gt;&lt;/li&gt;
&nbsp;&nbsp;&lt;li&gt; &lt;def&gt;Melee&lt;/def&gt;        &lt;level&gt;16&lt;/level&gt; &lt;passion&gt;Major&lt;/passion&gt;&lt;/li&gt;
&nbsp;&nbsp;&lt;li&gt; &lt;def&gt;Construction&lt;/def&gt; &lt;level&gt;8&lt;/level&gt;  &lt;/li&gt;
&nbsp;&nbsp;...
&lt;/skills&gt;</code></pre></td>
    <td>List of def references</td>
    <td>The skills that are not defined in the XML, will just appear with random values upon the character's creation.</td>
  </tr>
  <tr>
    <th><code>&lt;abilities&gt;</code></th>
    <td>What abilities the character should have.</td>
    <td>List of def references</td>
    <td></td>
  </tr>
  <tr>
    <th><code>&lt;hediffs&gt;</code></th>
    <td style="width: 80px;">What hediffs the character should have upon creation:<br />
<pre><code>&lt;hediffs&gt;
&nbsp;&nbsp;&lt;li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;def&gt;GutWorms&lt;/def&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;bodyPartDef&gt;Stomach&lt;/bodyPartDef&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;severity&gt;0.25lt;/severity&gt;
&nbsp;&nbsp;&lt;/li&gt;
&lt;/hediffs&gt;</code></pre></td>
    <td>List of def references</td>
    <td>The skills that are not defined in the XML, will just appear with random values upon the character's creation.</td>
  </tr>
  <tr>
    <th><code>&lt;childBackStories&gt;</code><br /><code>&lt;adultBackStories&gt;</code></th>
    <td>What backstories should the character have. Each one is a list, and if they have more than one element, a random one will be chosen.</td>
    <td>List of def references</td>
    <td>If no item is defined in one of the lists, a default RimWorld backstory will be assigned to the character upon creation.</td>
  </tr>
  <tr>
    <th><code>&lt;traits&gt;</code></th>
    <td>...</td>
    <td>List of objects</td>
    <td></td>
  </tr>
  <tr>
    <th><code>&lt;favoriteColor&gt;</code></th>
    <td style="width: 80px;">The character's favorite color, specified as an RGB vector. It is used in the Ideology expansion, despite being a pretty obscure feature. The closest game color will be chosen when it is created.</td>
    <td>Color</td>
    <td>The format is a combination of three byte values, such as: <code>(255, 223, 191)</code></td>
  </tr>
</table>