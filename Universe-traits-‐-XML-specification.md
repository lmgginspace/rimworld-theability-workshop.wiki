This is the list of tags a universe trait definition (<code>LmggInSpace.TheAbility.UniverseTraitDef</code>) can have. Before creating a new trait, check whether one of the standard ones fits (see [[Universe traits]]).

## Tags

<table width="1100">
  <tr>
    <th width="160">Tag</th>
    <th width="500">Description</th>
    <th width="180">Type</th>
    <th width="240">Notes</th>
  </tr>

  <!-- defName-->
  <tr>
    <th><code>&lt;defName&gt;</code></th>
    <td>The mandatory, unique def identifier for the game.</td>
    <td>String.</td>
    <td>Prefixing it with your pack name is recommended.</td>
  </tr>

  <!-- label -->
  <tr>
    <th><code>&lt;label&gt;</code></th>
    <td>The readable name of the trait, shown when it is chosen as a search criterion.</td>
    <td>String.</td>
    <td>Lowercase, except for proper nouns. For Author, Company, Franchise, Product and Variant traits, its consonants are part of the universe identifier, so it should not change once published.</td>
  </tr>

  <!-- description -->
  <tr>
    <th><code>&lt;description&gt;</code></th>
    <td>The description of the trait.</td>
    <td>String.</td>
    <td>Not shown in the game for now, but useful for other pack authors.</td>
  </tr>

  <!-- category-->
  <tr>
    <th><code>&lt;category&gt;</code></th>
    <td>The category the trait belongs to.</td>
    <td>Enum.</td>
    <td>Valid values are: Author, Company, Franchise, Product, Variant, Other. <strong>Author</strong> if omitted, so set it for genre traits.</td>
  </tr>

</table>

### Categories

<table>
  <tr>
    <th>Category</th>
    <th>Use it for</th>
    <th>Example</th>
  </tr>
  <tr>
    <th>Author</th>
    <td>The writer or creator of the work.</td>
    <td>Arthur Conan Doyle's work</td>
  </tr>
  <tr>
    <th>Company</th>
    <td>The studio, publisher or company that owns the work.</td>
    <td>Capcom</td>
  </tr>
  <tr>
    <th>Franchise</th>
    <td>The franchise or series as a whole.</td>
    <td>Resident Evil</td>
  </tr>
  <tr>
    <th>Product</th>
    <td>A specific work within the franchise: a game, a film, a book.</td>
    <td>Resident Evil 4</td>
  </tr>
  <tr>
    <th>Variant</th>
    <td>A version of a work: a remake, an alternative continuity, an adaptation.</td>
    <td>Remake</td>
  </tr>
  <tr>
    <th>Other</th>
    <td>Genres, tones and themes. All the standard traits belong here.</td>
    <td>Biopunk world</td>
  </tr>
</table>

### Example

```xml
<LmggInSpace.TheAbility.UniverseTraitDef>
  <defName>MYPACK_UniverseTrait_ConanDoyle</defName>
  <label>Arthur Conan Doyle's work</label>
  <description>A universe written by Sir Arthur Conan Doyle.</description>
  <category>Author</category>
</LmggInSpace.TheAbility.UniverseTraitDef>
```

## About traits and categories

The framework can work with universes that have no traits defined, but it is strongly recommended to include as many relevant traits as possible. Every trait can be used as a criterion in universe searches (see [[Universes ‐ Searching]]), and they are discovered along with the universes that have them.

Traits are also used by the system to generate universe identifiers. When two or more universes share traits (except those categorized as "Other"), their identifiers will be similar. Character identifiers start with the identifier of their universe, so this allows the system to group related universes and characters together, making them appear closer to each other when sorting by identifier in the character-pedia or other in-game dialogs.

If no traits are assigned (or only "Other" ones), the universe identifier is random-looking, and this organizational benefit is lost.

### How the identifier is built

A universe identifier looks like `CP/RSD42` (for a universe with a "Capcom" company trait and a "Resident Evil" franchise trait):

* The first part comes from the consonants of the **Author** and **Company** traits.
* The second part comes from the consonants of the **Franchise**, **Product** and **Variant** traits.
* The last two digits come from the universe's `defName`.

If a universe only has traits of one of those two groups, the identifier is built from them alone, and the missing letters are derived from the def names. Only the first trait of each category is used.

So, for example, two universes with the same company and franchise traits share the beginning of their identifier, and their characters are listed together.
