There are some extra characteristics that a character can have, called archetypes, and they actually have an impact during a RimWorld run. These archetypes represent typical traits any fictional character has, and most of them add multiplicative factors or offsets to in-game stats.

When you are creating a character, it is a good idea to add at least one archetype, because it makes things a little bit more interesting during runs. I would also say four should be the max to keep things from getting too imbalanced.

The mod comes with a set of archetypes already defined. It is recommended to use these exclusively since they are intended to be a standard, but new ones can be defined if absolutely necessary just by going to the XML file where the archetypes are defined and copying one as template (they are easy to understand).

The list is as follows:

<table>
  <tr>
    <th>Archetype</th>
    <th>Description</th>
    <th>Stats</th>
  </tr>

  <!-- SOLDIER -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Soldier.png" />
      <strong>Soldier</strong>
    </td>
    <td>
      <p><em>Trained and disciplined, this person thrives under fire and never hesitates to pull the trigger.</em></p>
      <p>Characters defined by formal military training, discipline, and combat readiness.</p>
      <p>Examples: Master Chief, Sarah Connor, Marcus Fenix.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      AimingDelayFactor: 0.8<br />
      MeleeDamageFactor: 1.1<br />
      RangedCooldownFactor: 0.8<br /><br />
      <strong>Offsets:</strong><br />
      JoyFallRateFactor: 0.1<br />
      MoveSpeed: 0.15<br />
      PainShockThreshold: 0.1<br />
      ResearchSpeed: -0.1<br />
      ShootingAccuracyPawn: 5.0<br />
      SocialImpact: -0.1
    </td>
  </tr>

  <!-- BRAWLER -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Brawler.png" />
      <strong>Brawler</strong>
    </td>
    <td>
      <p><em>Quick to anger and quicker with the fists, this person believes most problems can be solved up close.</em></p>
      <p>Melee bruisers who rely on physical strength and instinct.</p>
      <p>Examples: Son Goku, Kratos, The Hulk, Jayne Cobb.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      MeleeCooldownFactor: 0.75<br />
      MeleeDamageFactor: 1.25<br /><br />
      <strong>Offsets:</strong><br />
      HuntingStealth: -0.1<br />
      InjuryHealingFactor: 10.0<br />
      MeleeDodgeChance: 0.15<br />
      PainShockThreshold: 0.125<br />
      ResearchSpeed: -0.1<br />
      ShootingAccuracyPawn: -5.0<br />
      SocialImpact: -0.1
    </td>
  </tr>

  <!-- THUG -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Thug.png" />
      <strong>Thug</strong>
    </td>
    <td>
      <p><em>A rough enforcer who uses fear and brute strength to get an advantage over the weaker.</em></p>
      <p>Intimidating, coercive, physically dominant characters.</p>
      <p>Examples: Trevor Philips, Butch (Pulp Fiction), generic goons.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      MeleeDamageFactor: 1.10<br /><br />
      <strong>Offsets:</strong><br />
      ArrestSuccessChance: 12.0<br />
      JoyFallRateFactor: 0.08<br />
      MeleeArmorPenetration: 8.0<br />
      PainShockThreshold: 0.05<br />
      NegotiationAbility: -0.2<br />
      SocialImpact: 0.08
    </td>
  </tr>

  <!-- SMUG -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Smug.png" />
      <strong>Smug</strong>
    </td>
    <td>
      <p><em>Overconfident and proud, this person often underestimate others — and overestimate themselves.</em></p>
      <p>Arrogant, self-important personalities who radiate superiority.</p>
      <p>Examples: Johnny Cage, Gaston, Zapp Brannigan.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      PositiveThoughtDurationFactor: 1.2<br />
      WorkSpeedGlobal: 0.9<br /><br />
      <strong>Offsets:</strong><br />
      MentalBreakThreshold: 4.0<br />
      PawnBeauty: 0.25<br />
      NegotiationAbility: 0.05<br />
      SocialImpact: 0.1
    </td>
  </tr>

  <!-- BASTARD -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Bastard.png" />
      <strong>Bastard</strong>
    </td>
    <td>
      <p><em>Cruel by nature, this person finds pleasure in the suffering or failure of others.</em></p>
      <p>Actually evil individuals who delight in cruelty or sabotage.</p>
      <p>Examples: Joffrey Baratheon, Hans Landa, Draco Malfoy.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      BondAnimalChanceFactor: 0.35<br /><br />
      <strong>Offsets:</strong><br />
      ArrestSuccessChance: 0.1<br />
      JoyFallRateFactor: -0.2<br />
      MedicalTendQuality: -0.35<br />
      NegotiationAbility: 0.2<br />
      SocialImpact: 0.1
    </td>
  </tr>

  <!-- SUAVE -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Suave.png" />
      <strong>Suave</strong>
    </td>
    <td>
      <p><em>Charming, calm, and hard to rattle. This person can surely talk the way through almost anything.</em></p>
      <p>Persuasive, smooth-talking charmers.</p>
      <p>Examples: James Bond, Lando Calrissian, Lupin III.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      BondAnimalChanceFactor: 1.2<br />
      DrugSellPriceImprovement: 1.2<br />
      TradePriceImprovement: 1.5<br />
      PositiveThoughtDurationFactor: 1.12<br /><br />
      <strong>Offsets:</strong><br />
      ArrestSuccessChance: -0.15<br />
      NegotiationAbility: 0.35<br />
      SocialImpact: 0.25
    </td>
  </tr>

  <!-- BIKER -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Biker.png" />
      <strong>Biker</strong>
    </td>
    <td>
      <p><em>A rebel of the roads, living for a bike, leather and a tasty, spirituous drink on the hand.</em></p>
      <p>Rebellious drifters with a rough edge.</p>
      <p>Examples: Jax Teller, Mad Max, Ghost Rider.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      DrugSellPriceImprovement: 1.12<br />
      MeleeDamageFactor: 1.12<br />
      MassCarryCapacity: 1.12<br /><br />
      <strong>Offsets:</strong><br />
      PainShockThreshold: -0.1<br />
      RestFallRateFactor: -0.15<br />
      NegotiationAbility: -0.15<br />
      ShootingAccuracyPawn: -5.0<br />
      SocialImpact: 0.15
    </td>
  </tr>

  <!-- LONE WOLF -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/LoneWolf.png" />
      <strong>Lone wolf</strong>
    </td>
    <td>
      <p><em>A rugged survivalist, self-sufficient, precise and quick to act. Team work is not meant for this person.</em></p>
      <p>Independent, solitary, and often silent characters.</p>
      <p>Examples: Solid Snake, Wolverine.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      FilthRate: 1.2<br />
      HuntingStealth: 1.25<br />
      JoyFallRateFactor: 0.75<br />
      MassCarryCapacity: 1.12<br /><br />
      <strong>Offsets:</strong><br />
      InjuryHealingFactor: 0.1<br />
      MoveSpeed: 0.2<br />
      NegotiationAbility: -0.20<br />
      SocialImpact: -0.15
    </td>
  </tr>

  <!-- BARBARIAN -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Barbarian.png" />
      <strong>Barbarian</strong>
    </td>
    <td>
      <p><em>Fierce and primal, valuing strength and instinct over intellect or refinement.</em></p>
      <p>Just those wild, brutal warriors with a primitive background.</p>
      <p>Examples: Conan, Red Sonja, Thundarr.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      CarryingCapacity: 1.2<br />
      FilthRate: 2.0<br />
      InjuryHealingFactor: 1.35<br />
      LeatherAmount: 1.2<br />
      MeatAmount: 1.2<br />
      MeleeArmorPenetration: 1.2<br />
      MeleeDamageFactor: 1.2<br />
      ResearchSpeed: 0.2<br />
      BodySizeMultiplier: 1.12<br /><br />
      <strong>Offsets:</strong><br />
      MaxNutrition: 0.5<br />
      MentalBreakThreshold: 5.0<br />
      MinimumHandlingSkill: 5.0<br />
      ShootingAccuracyPawn: -10.0<br />
      PainShockThreshold: 0.25
    </td>
  </tr>

  <!-- VIGILANTE -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Vigilante.png" />
      <strong>Vigilante</strong>
    </td>
    <td>
      <p><em>Obsessed with justice on their own terms, this person acts when others hesitate.</em></p>
      <p>Justice-driven lone enforcers, often portrayed by super-heroes.</p>
      <p>Examples: Batman, Punisher, Rorschach.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      HuntingStealth: 1.5<br /><br />
      <strong>Offsets:</strong><br />
      ArrestSuccessChance: 0.2<br />
      MeleeHitChance: 0.2<br />
      RangedCooldownFactor: -0.2
    </td>
  </tr>

  <!-- NERD -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Nerd.png" />
      <strong>Nerd</strong>
    </td>
    <td>
      <p><em>Intelligent, awkward, and endlessly curious about how things work.</em></p>
      <p>The usual knowledge-driven, socially awkward thinkers.</p>
      <p>Examples: Egon Spengler, Velma, Lisa Simpson.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      GlobalLearningFactor: 1.25<br />
      MeleeDamageFactor: 0.75<br />
      NegotiationAbility: 0.65<br />
      ReadingSpeed: 1.8<br />
      ResearchSpeed: 1.5<br />
      SocialImpact: 0.65<br /><br />
      <strong>Offsets:</strong><br />
      MoveSpeed: -0.35<br />
      HackingSpeed: 0.2<br />
      ArtQuality: 10.0
    </td>
  </tr>

  <!-- TECH GEEK -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/TechGeek.png" />
      <strong>Tech geek</strong>
    </td>
    <td>
      <p><em>A sixth sense of the inner working of computers and programs is imprinted in this person.</em></p>
      <p>Tech-savvy hackers and coders.</p>
      <p>Examples: Neo, any 90s film hacker.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      HackingSpeed: 2.0<br />
      HackingStealth: 2.0<br />
      MiningSpeed: 0.75<br /><br />
      <strong>Offsets:</strong><br />
      ConstructionSpeed: 0.08<br />
      JoyFallRateFactor: 0.15<br />
      ResearchSpeed: 0.12<br />
      FixBrokenDownBuildingSuccessChance: 0.15<br />
      SocialImpact: -0.05
    </td>
  </tr>

  <!-- TINKERER -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Tinkerer.png" />
      <strong>Tinkerer</strong>
    </td>
    <td>
      <p><em>Loves to take machines apart just to see how they tick — and sometimes even puts them back together.</em></p>
      <p>Mechanical hobbyists and inventors that can make marvels in minutes.</p>
      <p>Examples: Doc Brown, Donatello, Rick Sánchez.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      ConstructionSpeed: 1.25<br />
      ComponentCraftingSpeed: 1.5<br />
      WeaponCreationSpeed: 1.5<br /><br />
      <strong>Offsets:</strong><br />
      ConstructSuccessChance: 0.35<br />
      GeneralLaborSpeed: 0.2<br />
      FixBrokenDownBuildingSuccessChance: 0.35
    </td>
  </tr>

  <!-- DIMWIT -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Dimwit.png" />
      <strong>Dimwit</strong>
    </td>
    <td>
      <p><em>Slow to understand the world around, but steady and reliable in simple tasks.</em></p>
      <p>Simple but dependable characters that are often portrayed as "stupid" for comical reasons.</p>
      <p>Examples: Homer Simpson, Patrick Star, Forrest Gump.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      GlobalLearningFactor: 0.5<br />
      JoyFallRateFactor: 0.6<br />
      PositiveThoughtDurationFactor: 1.5<br />
      ResearchSpeed: 0.2<br /><br />
      <strong>Offsets:</strong><br />
      PainShockThreshold: 0.35<br />
      PawnTrapSpringChance: -0.2<br />
      FixBrokenDownBuildingSuccessChance: -0.35
    </td>
  </tr>

  <!-- ACTION HERO -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/ActionHero.png" />
      <strong>Action hero</strong>
    </td>
    <td>
      <p><em>Daring and dramatic, this person charges into danger with style and impossible confidence.</em></p>
      <p>Hyper-competent cinematic heroes.</p>
      <p>Examples: John McClane, Jack Slater, Ethan Hunt.</p>
    </td>
    <td>
      <strong>Factors:</strong> None<br />
      <strong>Offsets:</strong> None
    </td>
  </tr>

  <!-- TREACHEROUS -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Treacherous.png" />
      <strong>Treacherous</strong>
    </td>
    <td>
      <p><em>Untrustworthy and opportunistic, always ready to betray if a benefit can be obtained.</em></p>
      <p>Schemers and backstabbers, both in the good or evil side.</p>
      <p>Examples: Littlefinger, Starscream, Gollum.</p>
    </td>
    <td>
      <strong>Factors:</strong> None<br />
      <strong>Offsets:</strong> None
    </td>
  </tr>

  <!-- LUCKAHOLIC -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Luckaholic.png" />
      <strong>Luckaholic</strong>
    </td>
    <td>
      <p><em>Misfortune seems to miss this person just by inches, and no one knows why.</em></p>
      <p>Characters with improbable supernatural luck, often because of comical reasons.</p>
      <p>Examples: Roger Wilco, Inspector Gadget, Jack Sparrow.</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      PawnTrapSpringChance: 0.1<br /><br />
      <strong>Offsets:</strong><br />
      MeleeDodgeChance: 0.35<br />
      RangedDodgeChance: 0.35
    </td>
  </tr>

  <!-- ATHLETE -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Athlete.png" />
      <strong>Athlete</strong>
    </td>
    <td>
      <p><em>Competitive and disciplined, this person loves to push the body to its limits.</em></p>
      <p>Characters that are usually portrayed as always training to the limit, and often physically big and strong.</p>
      <p>Examples: Rocky Balboa, Rock 'n Roll.</p>
    </td>
    <td>
      <strong>Factors:</strong> None<br />
      <strong>Offsets:</strong> None
    </td>
  </tr>

  <!-- BOOKWORM -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Bookworm.png" />
      <strong>Bookworm</strong>
    </td>
    <td>
      <p><em>Prefers the quiet company of books to the noise of people, always chasing knowledge.</em></p>
      <p>Those that are often portrayed relying on books.</p>
      <p>Examples: Belle, Giles, Twilight Sparkle.</p>
    </td>
    <td>
      <strong>Factors:</strong> None<br />
      <strong>Offsets:</strong> None
    </td>
  </tr>

  <!-- EXPLORER -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Explorer.png" />
      <strong>Explorer</strong>
    </td>
    <td>
      <p><em>Adventurous and restless, this person is always drawn to the unknown and unmapped.</em></p>
      <p>Those whose main motivation is discovering new things, or going where nobody has been before.</p>
      <p>Examples: Indiana Jones, James T. Kirk, Nathan Drake.</p>
    </td>
    <td>
      <strong>Factors:</strong> None<br />
      <strong>Offsets:</strong> None
    </td>
  </tr>

  <!-- MOUNTAINEER -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Mountaineer.png" />
      <strong>Mountaineer</strong>
    </td>
    <td>
      <p><em>Tough and enduring, comfortable where the air is thin and the climb never ends.</em></p>
      <p>The stereotype of hardy climbers and rugged alpinists or hikers.</p>
      <p>Examples: Aloy (mountain biomes), Edmund Hillary (fictionalized), Geralt (Skellige).</p>
    </td>
    <td>
      <strong>Factors:</strong><br />
      MiningSpeed: 1.8<br />
      MiningYield: 1.5<br />
      SmoothingSpeed: 1.25<br /><br />
      <strong>Offsets:</strong> None
    </td>
  </tr>

  <!-- GUARDIAN -->
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/lmgginspace/rimworld-theability-workshop/main/ArchetypeIcons/Guardian.png" />
      <strong>Guardian</strong>
    </td>
    <td>
      <p><em>Protective and steadfast, this person would rather take a hit than see a loved one or a friend hurt.</em></p>
      <p>Those characters who usually have a little brother or sister and are always obsessed with protection.</p>
      <p>Examples: Joey Wheeler, Yagami Taichi, Big Daddy.</p>
    </td>
    <td>
      <strong>Factors:</strong> None<br />
      <strong>Offsets:</strong> None
    </td>
  </tr>

</table>
