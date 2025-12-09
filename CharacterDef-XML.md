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
</table>