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
    <td>- - - -</td>
  </tr>

  <!-- label -->
  <tr>
    <th><code>&lt;label&gt;</code></th>
    <td>The readable label for the game.</td>
    <td>String.</td>
    <td>Should be lowercase.</td>
  </tr>

  <!-- description -->
  <tr>
    <th><code>&lt;description &gt;</code></th>
    <td>The description of the trait.</td>
    <td>String.</td>
    <td>- - - -</td>
  </tr>

  <!-- category-->
  <tr>
    <th><code>&lt;category&gt;</code></th>
    <td>The category the trait belongs to.</td>
    <td>Enum.</td>
    <td>Valid values are: Author, Company, Franchise, Product, Variant, Other.</td>
  </tr>

</table>

## About traits and categories

The framework can work with universes that have no traits defined, but it is strongly recommended to include as many relevant traits as possible.

Traits are used by the system to generate universe identifiers. When two or more universes share traits (except those categorized as “Other”), their identifiers will be similar. This allows the system to group related universes and characters together, making them appear closer to each other when browsing the character-pedia or other in-game dialogs.

If no traits are assigned, the universe identifier will be completely random, and this organizational benefit is lost.