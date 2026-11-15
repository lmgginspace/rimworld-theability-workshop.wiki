The universes that hold characters have certain characteristics called universe traits. These help classify the worlds based on their general tone, they can be used as criteria in universe searches (see [[Universes ‐ Searching]]), and some of them take part in the universe's identifier.

The mod comes with a set of universe traits already defined, intended to be a standard. All of them belong to the "Other" category: they describe genres and themes, so they do not affect identifiers. When creating a home universe for a group of characters, it is a good idea to add at least one of them, so players can find it when searching for their favorite topics.

New traits can be defined if necessary, especially for the authors, companies and franchises behind your universes: these are the ones that group related universes together. See [[Universe traits ‐ XML specification]].

The standard traits are the following:

<table>
  <tr>
    <th>Label</th>
    <th>Description</th>
    <th>Def name</th>
  </tr>

  <!-- Hard Science Fiction -->
  <tr>
    <th>Hard science fiction</th>
    <td>
      <p><em>A universe where advanced technology remains bound to realistic physics, rigorous engineering, and plausible scientific theory.</em></p>
      <p>This refers to worlds that, even in a speculative future, prioritize scientific accuracy, hard constraints, and grounded speculation.</p>
      <p>Examples: 2001: A Space Odyssey, Interstellar.</p>
    </td>
    <td><code>LMGG_UniverseTrait_HardScienceFiction</code></td>
  </tr>

  <!-- Soft Science Fiction -->
  <tr>
    <th>Soft science fiction</th>
    <td>
      <p><em>A universe where science is flexible, dramatic, and occasionally allergic to peer review. Faster-than-light drives, energy fields, and plot-powered solutions are standard operating procedure.</em></p>
      <p>This refers to settings that use science more loosely than the previous one, even if it is still important. More focus is given on spectacle, drama, and imaginative technology.</p>
      <p>Examples: Star Trek, Doctor Who, Mass Effect.</p>
    </td>
    <td><code>LMGG_UniverseTrait_SoftScienceFiction</code></td>
  </tr>

  <!-- Cyberpunk -->
  <tr>
    <th>Cyberpunk</th>
    <td>
      <p><em>A neon-drenched world shaped by megacorporations, cybernetic augmentations, and perpetual drizzle. Its people arrive fully prepared to hack your deep drill for "optimization."</em></p>
      <p>This refers to dystopian, tech-heavy futures dominated by corporate power and cybernetics.</p>
      <p>Examples: Blade Runner, Neuromancer, Cyberpunk 2077.</p>
    </td>
    <td><code>LMGG_UniverseTrait_Cyberpunk</code></td>
  </tr>

  <!-- Post-apocalyptic -->
  <tr>
    <th>Post-apocalyptic</th>
    <td>
      <p><em>A shattered world where civilization collapsed, rebuilt itself from scrap, and probably collapsed again. These survivors view food, clean water, and stable walls as suspicious luxuries.</em></p>
      <p>This refers to worlds shaped by catastrophic events and ongoing survivalism.</p>
      <p>Examples: Mad Max, Fallout, The Walking Dead.</p>
    </td>
    <td><code>LMGG_UniverseTrait_PostApocalyptic</code></td>
  </tr>

  <!-- Space Opera -->
  <tr>
    <th>Space opera</th>
    <td>
      <p><em>A grand, galaxy-spanning universe filled with noble houses, alien empires, dramatic duels, and ships that jump between stars as casually as changing rooms.</em></p>
      <p>This refers to epic, melodramatic sci-fi settings with huge stakes and sweeping stories.</p>
      <p>Examples: Star Wars, Dune, Battlestar Galactica.</p>
    </td>
    <td><code>LMGG_UniverseTrait_SpaceOpera</code></td>
  </tr>

  <!-- High Fantasy -->
  <tr>
    <th>High fantasy</th>
    <td>
      <p><em>A land of abundant magic, mythical creatures, enchanted forests, and destiny-laden heroes. Many newcomers arrive expecting a tavern to ask for quests, and are disappointed when it fails to materialize.</em></p>
      <p>This refers to worlds very rich in magic, legendary beings, and mythic adventures. Science is completely out of the equation.</p>
      <p>Examples: The Lord of the Rings, The Witcher, Dragon Age.</p>
    </td>
    <td><code>LMGG_UniverseTrait_HighFantasy</code></td>
  </tr>

  <!-- Low Fantasy -->
  <tr>
    <th>Low fantasy</th>
    <td>
      <p><em>A grounded medieval world where magic is rare, subtle, or widely distrusted. Its inhabitants instinctively hide bread everywhere "in case the sorcerers return."</em></p>
      <p>This refers to realistic or gritty fantasy worlds in which magic is more hidden, or the supernatural forces are more unreliable.</p>
      <p>Examples: Game of Thrones, The First Law.</p>
    </td>
    <td><code>LMGG_UniverseTrait_LowFantasy</code></td>
  </tr>

  <!-- Dark Fantasy -->
  <tr>
    <th>Dark fantasy</th>
    <td>
      <p><em>A grim realm where magic is dangerous, monsters are real, and hope tends to fall below acceptable atmospheric levels. Perfectly normal to them; concerning to everyone else.</em></p>
      <p>This refers to bleak, horror-tinged fantasy worlds with morally gray tones.</p>
      <p>Examples: Dark Souls, Berserk.</p>
    </td>
    <td><code>LMGG_UniverseTrait_DarkFantasy</code></td>
  </tr>

  <!-- Mythic World -->
  <tr>
    <th>Mythic world</th>
    <td>
      <p><em>A universe shaped by gods, legendary beasts, and ancient prophecies. Its travelers treat supernatural catastrophes as routine weather events.</em></p>
      <p>This refers to settings based on myth, divine intervention, and legendary cosmology. Every Greek or Roman-styled fantasy world is probably here.</p>
      <p>Examples: Greek mythology tales, Percy Jackson, God of War.</p>
    </td>
    <td><code>LMGG_UniverseTrait_MythicWorld</code></td>
  </tr>

  <!-- Isekai -->
  <tr>
    <th>Isekai</th>
    <td>
      <p><em>A universe specializing in ordinary people mysteriously transported into extraordinary worlds... And maybe into yours. They often question where their "scripted bonuses" went.</em></p>
      <p>This refers to transported-to-another-world narratives focused on outsider protagonists.</p>
      <p>Examples: Digimon, Re:Zero, Sword Art Online.</p>
    </td>
    <td><code>LMGG_UniverseTrait_Isekai</code></td>
  </tr>

  <!-- Steampunk -->
  <tr>
    <th>Steampunk</th>
    <td>
      <p><em>A Victorian-inspired world powered by steam engines, brass machinery, and impractically stylish goggles. Expect sudden urges to "improve" any machine within reach.</em></p>
      <p>This refers to worlds focused on retro-futuristic tech driven by steam and clockwork aesthetics.</p>
      <p>Examples: Dishonored, The Golden Compass, SteamWorld.</p>
    </td>
    <td><code>LMGG_UniverseTrait_Steampunk</code></td>
  </tr>

  <!-- Dieselpunk -->
  <tr>
    <th>Dieselpunk</th>
    <td>
      <p><em>A gritty setting driven by roaring engines, heavy industry, and mid-20th-century aesthetics. If given enough scrap metal, their people will attempt to build a tank.</em></p>
      <p>This refers to alternate-history settings with diesel-era tech, pulp action, and industry.</p>
      <p>Examples: Iron Harvest, Sky Captain, Wolfenstein.</p>
    </td>
    <td><code>LMGG_UniverseTrait_Dieselpunk</code></td>
  </tr>

  <!-- Ancient Civilization -->
  <tr>
    <th>Ancient civilization</th>
    <td>
      <p><em>A classical era filled with bronze, spears, mythology, and surprisingly advanced engineering. Incoming people probably have excellent spear form and questionable hygiene.</em></p>
      <p>This refers to settings inspired by ancient historical cultures and early technology.</p>
      <p>Examples: Ancient Greece, Egypt epics, 300.</p>
    </td>
    <td><code>LMGG_UniverseTrait_AncientCivilization</code></td>
  </tr>

  <!-- Feudal World -->
  <tr>
    <th>Feudal world</th>
    <td>
      <p><em>A realm defined by knights, lords, stone keeps, and complicated tax systems. New arrivals often attempt to swear fealty to the first person wearing a hat.</em></p>
      <p>This refers to medieval, feudal society-based worlds with rigid hierarchy, from European to Japanese ones.</p>
      <p>Examples: Braveheart, The Last Kingdom, Kingdom (manga).</p>
    </td>
    <td><code>LMGG_UniverseTrait_FeudalWorld</code></td>
  </tr>

  <!-- Pirate World -->
  <tr>
    <th>Pirate world</th>
    <td>
      <p><em>An ocean-dominated world of ships, treasure, rum, and questionable cartography. You can expect occasional involuntary "arr" noises and a deep distrust of dry land from its inhabitants.</em></p>
      <p>This refers to seafaring adventure settings with piracy and maritime culture.</p>
      <p>Examples: One Piece, Pirates of the Caribbean, Treasure Island.</p>
    </td>
    <td><code>LMGG_UniverseTrait_PirateWorld</code></td>
  </tr>

  <!-- Wild West -->
  <tr>
    <th>Wild west frontier</th>
    <td>
      <p><em>A dusty, rugged universe of pioneers, outlaws, saloons, and improvised justice. The people there talk slow, shoot fast, and never trust snake oil.</em></p>
      <p>This refers to frontier-era western settings filled with lawlessness, survival and epic duels.</p>
      <p>Examples: Red Dead Redemption, The Good the Bad and the Ugly, Westworld.</p>
    </td>
    <td><code>LMGG_UniverseTrait_WildWest</code></td>
  </tr>

  <!-- Lovecraftian -->
  <tr>
    <th>Lovecraftian realm</th>
    <td>
      <p><em>A cosmic-horror universe where sanity is optional and the gods are real and have tentacles. Do not ask its inhabitants about "forbidden research" unless you want enthusiastic monologues.</em></p>
      <p>This refers to cosmic-horror settings with unknowable entities and psychological dread. If supernatural equals evil, it probably belongs here.</p>
      <p>Examples: Lovecraft stories, Bloodborne, Call of Cthulhu.</p>
    </td>
    <td><code>LMGG_UniverseTrait_LovecraftianRealm</code></td>
  </tr>

  <!-- Slasher Horror -->
  <tr>
    <th>Modern horror world</th>
    <td>
      <p><em>A reality where masked killers always know where you are, and cabins in the woods are statistically fatal. Its people refuse to sleep near windows or shrubbery.</em></p>
      <p>This refers to contemporary slasher-style horror settings. Psychological horror over supernatural one.</p>
      <p>Examples: Friday the 13th, Halloween, Scream.</p>
    </td>
    <td><code>LMGG_UniverseTrait_SlasherHorrorWorld</code></td>
  </tr>

  <!-- Haunted Modern -->
  <tr>
    <th>Haunted modern world</th>
    <td>
      <p><em>A present-day setting plagued by ghosts, cursed places, and paranormal nonsense. A very well-known fact there is that every creaking sound is a warning.</em></p>
      <p>This refers to ghost-focused supernatural modern horror. Supernatural horror over psychological one.</p>
      <p>Examples: The Conjuring, The Ring, Insidious.</p>
    </td>
    <td><code>LMGG_UniverseTrait_HauntedModernWorld</code></td>
  </tr>

  <!-- Nanotech Utopia -->
  <tr>
    <th>Nanotech utopia</th>
    <td>
      <p><em>A hyper-advanced society sustained by self-replicating nanomachines capable of repairing, building, or occasionally misbehaving. Visitors may be disappointed by your lack of programmable dust.</em></p>
      <p>This refers to utopian or post-scarcity settings built on nanotechnology.</p>
      <p>Examples: The Diamond Age, Stellaris.</p>
    </td>
    <td><code>LMGG_UniverseTrait_NanotechUtopia</code></td>
  </tr>

  <!-- Biopunk -->
  <tr>
    <th>Biopunk world</th>
    <td>
      <p><em>A genetic-engineering-driven realm where biology replaces circuitry, and organisms are tools, weapons, and appliances. You should hide your livestock from its people, should you not want it to receive "upgrades."</em></p>
      <p>This refers to biotech-driven dystopias (or almost one) where organic engineering dominates.</p>
      <p>Examples: Resident Evil, BioShock.</p>
    </td>
    <td><code>LMGG_UniverseTrait_BiopunkWorld</code></td>
  </tr>

  <!-- Machine Dominion -->
  <tr>
    <th>Machine dominion</th>
    <td>
      <p><em>A universe controlled or heavily populated by sentient robots and artificial intelligences. The "slaves" have effectively turned into "slavers" there.</em></p>
      <p>This refers to AI-ruled or machine-supremacy future settings.</p>
      <p>Examples: Terminator, The Matrix.</p>
    </td>
    <td><code>LMGG_UniverseTrait_MachineDominion</code></td>
  </tr>

  <!-- Video Game Reality -->
  <tr>
    <th>Video game reality</th>
    <td>
      <p><em>A dimension governed by inconsistent physics, hidden loot, and ground food that instantly heals injuries. Expect attempts to break containers for money.</em></p>
      <p>This refers to meta, game-logic worlds with gamified physics.</p>
      <p>Examples: Wreck-It Ralph, Ready Player One, .hack//.</p>
    </td>
    <td><code>LMGG_UniverseTrait_VideoGameReality</code></td>
  </tr>

  <!-- Cartoon Realm -->
  <tr>
    <th>Cartoon realm</th>
    <td>
      <p><em>A physics-optional world where explosions are harmless, bodies stretch like rubber, and logic exists only for comedic timing. They leave dust clouds when running.</em></p>
      <p>This refers to slapstick, toon-logic comedic universes.</p>
      <p>Examples: Looney Tunes, Tom & Jerry, Animaniacs.</p>
    </td>
    <td><code>LMGG_UniverseTrait_CartoonRealm</code></td>
  </tr>

  <!-- Superhero Earth -->
  <tr>
    <th>Superhero Earth</th>
    <td>
      <p><em>A reality filled with caped vigilantes, mutants, secret identities, and dramatic monologues. New arrivals often search for phone booths that do not exist anymore.</em></p>
      <p>This refers to comic-style worlds defined by powered individuals, both in the good and evil side.</p>
      <p>Examples: Marvel, DC, Invincible.</p>
    </td>
    <td><code>LMGG_UniverseTrait_SuperheroEarth</code></td>
  </tr>

  <!-- Grimdark Future -->
  <tr>
    <th>Grimdark future</th>
    <td>
      <p><em>A brutally dystopian universe where war is endless, hope is contraband, and everything has spikes for no clear reason. Its inhabitants would find the rim "remarkably cheerful."</em></p>
      <p>This refers to hyper-bleak, war-torn dystopian sci-fi settings.</p>
      <p>Examples: Warhammer 40k, Judge Dredd, Legion.</p>
    </td>
    <td><code>LMGG_UniverseTrait_GrimdarkFuture</code></td>
  </tr>

  <!-- Classic Earth -->
  <tr>
    <th>Classic Earth world</th>
    <td>
      <p><em>A grounded universe with realistic, classic technology reminiscent of those of the well-known 80s and 90s. Its people are usually calm and composed, not tainted by old Earth cultural staples like the Internet or social media.</em></p>
      <p>This refers to retro-modern Earth-like settings with pre-digital-culture vibes. Real-world settings based on the 20th century and the very early 2000s fit here.</p>
      <p>Examples: X-Files, Die Hard, Friends.</p>
    </td>
    <td><code>LMGG_UniverseTrait_ClassicEarthWorld</code></td>
  </tr>

  <!-- Globalized World -->
  <tr>
    <th>Globalized world</th>
    <td>
      <p><em>A sleek, semi-advanced society experiencing a boom of self-driving cars, smart homes, and slightly intrusive AI assistants. The lack of something known as "smartphone" can drive someone from here nuts on arrival.</em></p>
      <p>This refers to worlds based on actual 2015-2025, or even near-future real life Earth.</p>
      <p>Examples: Black Mirror.</p>
    </td>
    <td><code>LMGG_UniverseTrait_GlobalizedWorld</code></td>
  </tr>

</table>
