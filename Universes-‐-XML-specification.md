<table width="1100">
  <tr>
    <th width="180">Tag</th>
    <th width="520">Description</th>
    <th width="160">Type</th>
    <th width="240">Notes</th>
  </tr>

  <tr>
    <th><code>&lt;label&gt;</code></th>
    <td>Human-readable name of the universe.</td>
    <td>String.</td>
    <td>Shown in UI and selection dialogs.</td>
  </tr>

  <tr>
    <th><code>&lt;description&gt;</code></th>
    <td>
      A short lore description summarizing the universe and its defining themes.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;description&gt;
  A late-20th-century bio-terror universe in which
  a secret corporation has developed viruses and
  biological weapons that mutate life and trigger
  global outbreaks.
&lt;/description&gt;</code></pre>
      </details>
    </td>
    <td>String.</td>
    <td>Used in info panels and tooltips.</td>
  </tr>

  <tr>
    <th><code>&lt;sourceMaterial&gt;</code></th>
    <td>
      Reference to the original franchise, work, or inspiration the universe is based on.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;sourceMaterial&gt;
  Resident Evil franchise (1996–2025), Capcom.
&lt;/sourceMaterial&gt;</code></pre>
      </details>
    </td>
    <td>String.</td>
    <td>Purely informational/cosmetic.</td>
  </tr>

  <tr>
    <th><code>&lt;iconPath&gt;</code></th>
    <td>
      Path to the icon used to visually represent the universe.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;iconPath&gt;UniverseIcons/LMGG_ResidentEvil&lt;/iconPath&gt;</code></pre>
      </details>
    </td>
    <td>Resource path.</td>
    <td>Relative to the mod's textures folder.</td>
  </tr>

  <tr>
    <th><code>&lt;iconColor&gt;</code></th>
    <td>
      Tint color applied to the universe icon.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;iconColor&gt;(255, 247, 239)&lt;/iconColor&gt;</code></pre>
      </details>
    </td>
    <td>Color (RGB).</td>
    <td>Optional; defaults to white if omitted.</td>
  </tr>

  <tr>
    <th><code>&lt;divergenceLevel&gt;</code></th>
    <td>
      Numeric indicator of how far this universe diverges from baseline Earth reality, ranging from 1.0 to 10.0. A value of 1.0 describes a universe completely similar to ours, 1.5 to 2.0 could mean a universe with science fiction physics and/or some supernatural phenomena, 4.0 to 5.0 a world where magic outright exists, and 10.0 a world with completely alien physics and rules. 
      <details>
        <summary>Example</summary>
        <pre><code>&lt;divergenceLevel&gt;1.22&lt;/divergenceLevel&gt;</code></pre>
      </details>
    </td>
    <td>Float.</td>
    <td>Universes with less divergence are easier to find.</td>
  </tr>

  <tr>
    <th><code>&lt;divergenceDescription&gt;</code></th>
    <td>
      Narrative explanation of what makes this universe different from baseline reality.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;divergenceDescription&gt;
  Very close to real Earth, except for the presence
  of bio-hazards, mutant creatures, and corporations
  with advanced viral technology.
&lt;/divergenceDescription&gt;</code></pre>
      </details>
    </td>
    <td>String.</td>
    <td>Complements <code>&lt;divergenceLevel&gt;</code>, adding to the immersion.</td>
  </tr>

  <tr>
    <th><code>&lt;traits&gt;</code></th>
    <td>
      List of universe traits that describe genre, tone, or thematic clichés.
      <details>
        <summary>Example</summary>
        <pre><code>&lt;traits&gt;
  &lt;li&gt;LMGG_UniverseTrait_BiopunkWorld&lt;/li&gt;
  &lt;li&gt;LMGG_UniverseTrait_Capcom&lt;/li&gt;
&lt;/traits&gt;</code></pre>
      </details>
    </td>
    <td>List of def references.</td>
    <td>Used for generating universe identifiers and grouping.</td>
  </tr>

</table>
