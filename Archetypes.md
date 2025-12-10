<table>
  <thead>
    <tr>
      <th>Icon</th>
      <th>Description</th>
      <th>Stats</th>
    </tr>
  </thead>
  <tbody>

    <!-- SOLDIER -->
    <tr>
      <td>![soldier](path/to/soldier.png)</td>
      <td>
        <p><strong>Soldier</strong></p>
        <p>Trained and disciplined, this person thrives under fire and never hesitates to pull the trigger.</p>
        <p>Refers to characters defined by military training, bravery under pressure, and proficiency with weapons.</p>
        <p>Examples: Master Chief, Sarah Connor, Marcus Fenix.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        AimingDelayFactor: 0.8<br>
        MeleeDamageFactor: 1.1<br>
        RangedCooldownFactor: 0.8<br>
        <br>
        <strong>Offsets:</strong><br>
        JoyFallRateFactor: 0.1<br>
        MoveSpeed: 0.15<br>
        PainShockThreshold: 0.1<br>
        ResearchSpeed: -0.1<br>
        ShootingAccuracyPawn: 5.0<br>
        SocialImpact: -0.1
      </td>
    </tr>

    <!-- BRAWLER -->
    <tr>
      <td>![brawler](path/to/brawler.png)</td>
      <td>
        <p><strong>Brawler</strong></p>
        <p>Quick to anger and quicker with the fists, this person believes most problems can be solved up close.</p>
        <p>Refers to hot-headed melee fighters who rely on brute force and temper more than tactics.</p>
        <p>Examples: Kratos, The Hulk, Jayne Cobb.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        MeleeCooldownFactor: 0.75<br>
        MeleeDamageFactor: 1.25<br>
        <br>
        <strong>Offsets:</strong><br>
        HuntingStealth: -0.1<br>
        InjuryHealingFactor: 10.0<br>
        MeleeDodgeChance: 0.15<br>
        PainShockThreshold: 0.125<br>
        ResearchSpeed: -0.1<br>
        ShootingAccuracyPawn: -5.0<br>
        SocialImpact: -0.1
      </td>
    </tr>

    <!-- THUG -->
    <tr>
      <td>![thug](path/to/thug.png)</td>
      <td>
        <p><strong>Thug</strong></p>
        <p>A rough enforcer who uses fear and brute strength to get an advantage over the weaker.</p>
        <p>Refers to street-level muscle who intimidate, coerce, or physically dominate others.</p>
        <p>Examples: Butch (Pulp Fiction), Trevor Philips, Kingpin’s goons.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        MeleeDamageFactor: 1.10<br>
        <br>
        <strong>Offsets:</strong><br>
        ArrestSuccessChance: 12.0<br>
        JoyFallRateFactor: 0.08<br>
        MeleeArmorPenetration: 8.0<br>
        PainShockThreshold: 0.05<br>
        NegotiationAbility: -0.2<br>
        SocialImpact: 0.08
      </td>
    </tr>

    <!-- SMUG -->
    <tr>
      <td>![smug](path/to/smug.png)</td>
      <td>
        <p><strong>Smug</strong></p>
        <p>Overconfident and proud, this person often underestimate others — and overestimate themselves.</p>
        <p>Refers to arrogant, self-satisfied characters who radiate superiority (earned or not).</p>
        <p>Examples: Tony Stark (early MCU), Gaston, Zapp Brannigan.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        VEF_PositiveThoughtDurationFactor: 1.2<br>
        WorkSpeedGlobal: 0.9<br>
        <br>
        <strong>Offsets:</strong><br>
        MentalBreakThreshold: 4.0<br>
        PawnBeauty: 0.25<br>
        NegotiationAbility: 0.05<br>
        SocialImpact: 0.1
      </td>
    </tr>

    <!-- BASTARD -->
    <tr>
      <td>![bastard](path/to/bastard.png)</td>
      <td>
        <p><strong>Bastard</strong></p>
        <p>Cruel by nature, this person finds pleasure in the suffering or failure of others.</p>
        <p>Refers to malicious, spiteful individuals who revel in causing harm or discomfort.</p>
        <p>Examples: Joffrey Baratheon, Draco Malfoy, Hans Landa.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        BondAnimalChanceFactor: 0.35<br>
        <br>
        <strong>Offsets:</strong><br>
        ArrestSuccessChance: 0.1<br>
        JoyFallRateFactor: -0.2<br>
        MedicalTendQuality: -0.35<br>
        NegotiationAbility: 0.2<br>
        SocialImpact: 0.1
      </td>
    </tr>

    <!-- SUAVE -->
    <tr>
      <td>![suave](path/to/suave.png)</td>
      <td>
        <p><strong>Suave</strong></p>
        <p>Charming, calm, and hard to rattle. This person can surely talk the way through almost anything.</p>
        <p>Refers to smooth-talking operators, charismatic negotiators, and cool-headed diplomats.</p>
        <p>Examples: James Bond, Lando Calrissian, Lupin III.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        BondAnimalChanceFactor: 1.2<br>
        DrugSellPriceImprovement: 1.2<br>
        TradePriceImprovement: 1.5<br>
        VEF_PositiveThoughtDurationFactor: 1.12<br>
        <br>
        <strong>Offsets:</strong><br>
        ArrestSuccessChance: -0.15<br>
        NegotiationAbility: 0.35<br>
        SocialImpact: 0.25
      </td>
    </tr>

    <!-- BIKER -->
    <tr>
      <td>![biker](path/to/biker.png)</td>
      <td>
        <p><strong>Biker</strong></p>
        <p>A rebel of the roads, living for a bike, leather and a tasty, spirituous drink on the hand.</p>
        <p>Refers to outlaws, drifters, and freedom-loving gearheads who embrace rough lifestyles.</p>
        <p>Examples: Jax Teller, Mad Max, Ghost Rider.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        DrugSellPriceImprovement: 1.12<br>
        MeleeDamageFactor: 1.12<br>
        VEF_MassCarryCapacity: 1.12<br>
        <br>
        <strong>Offsets:</strong><br>
        PainShockThreshold: -0.1<br>
        RestFallRateFactor: -0.15<br>
        NegotiationAbility: -0.15<br>
        ShootingAccuracyPawn: -5.0<br>
        SocialImpact: 0.15
      </td>
    </tr>

    <!-- LONE WOLF -->
    <tr>
      <td>![lonewolf](path/to/lonewolf.png)</td>
      <td>
        <p><strong>Lone Wolf</strong></p>
        <p>A rugged survivalist, self-sufficient, precise and quick to act. Team work is not meant for this person.</p>
        <p>Refers to solitary, independent characters who work best alone and avoid group reliance.</p>
        <p>Examples: The Mandalorian, Wolverine, Snake Plissken.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        FilthRate: 1.2<br>
        HuntingStealth: 1.25<br>
        JoyFallRateFactor: 0.75<br>
        VEF_MassCarryCapacity: 1.12<br>
        <br>
        <strong>Offsets:</strong><br>
        InjuryHealingFactor: 0.1<br>
        MoveSpeed: 0.2<br>
        NegotiationAbility: -0.20<br>
        SocialImpact: -0.15
      </td>
    </tr>

    <!-- BARBARIAN -->
    <tr>
      <td>![barbarian](path/to/barbarian.png)</td>
      <td>
        <p><strong>Barbarian</strong></p>
        <p>Fierce and primal, valuing strength and instinct over intellect or refinement.</p>
        <p>Refers to savage warriors who embrace raw physicality and untamed nature.</p>
        <p>Examples: Conan, Korg, Thundarr.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        CarryingCapacity: 1.2<br>
        FilthRate: 2.0<br>
        InjuryHealingFactor: 1.35<br>
        LeatherAmount: 1.2<br>
        MeatAmount: 1.2<br>
        MeleeArmorPenetration: 1.2<br>
        MeleeDamageFactor: 1.2<br>
        ResearchSpeed: 0.2<br>
        VEF_BodySize_Multiplier: 1.12<br>
        <br>
        <strong>Offsets:</strong><br>
        MaxNutrition: 0.5<br>
        MentalBreakThreshold: 5.0<br>
        MinimumHandlingSkill: 5.0<br>
        ShootingAccuracyPawn: -10.0<br>
        PainShockThreshold: 0.25
      </td>
    </tr>

    <!-- VIGILANTE -->
    <tr>
      <td>![vigilante](path/to/vigilante.png)</td>
      <td>
        <p><strong>Vigilante</strong></p>
        <p>Obsessed with justice on their own terms, this person acts when others hesitate.</p>
        <p>Refers to street-level heroes who take justice into their own hands, often violently.</p>
        <p>Examples: Batman, Punisher, Rorschach.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        HuntingStealth: 1.5<br>
        <br>
        <strong>Offsets:</strong><br>
        ArrestSuccessChance: 0.2<br>
        MeleeHitChance: 0.2<br>
        RangedCooldownFactor: -0.2
      </td>
    </tr>

    <!-- NERD -->
    <tr>
      <td>![nerd](path/to/nerd.png)</td>
      <td>
        <p><strong>Nerd</strong></p>
        <p>Intelligent, awkward, and endlessly curious about how things work.</p>
        <p>Refers to socially awkward but highly intelligent figures driven by knowledge and curiosity.</p>
        <p>Examples: Velma, Egon Spengler, Lisa Simpson.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        GlobalLearningFactor: 1.25<br>
        MeleeDamageFactor: 0.75<br>
        NegotiationAbility: 0.65<br>
        ReadingSpeed: 1.8<br>
        ResearchSpeed: 1.5<br>
        SocialImpact: 0.65<br>
        <br>
        <strong>Offsets:</strong><br>
        MoveSpeed: -0.35<br>
        HackingSpeed: 0.2<br>
        VSE_ArtQuality: 10.0
      </td>
    </tr>

    <!-- TECH GEEK -->
    <tr>
      <td>![techgeek](path/to/techgeek.png)</td>
      <td>
        <p><strong>Tech Geek</strong></p>
        <p>A sixth sense of the inner working of computers and programs is imprinted in this person.</p>
        <p>Refers to hackers, coders, and deeply tech-savvy tinkerers obsessed with digital systems.</p>
        <p>Examples: Neo, Felicity Smoak, Abby Sciuto.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        HackingSpeed: 2.0<br>
        HackingStealth: 2.0<br>
        MiningSpeed: 0.75<br>
        <br>
        <strong>Offsets:</strong><br>
        ConstructionSpeed: 0.08<br>
        JoyFallRateFactor: 0.15<br>
        ResearchSpeed: 0.12<br>
        FixBrokenDownBuildingSuccessChance: 0.15<br>
        SocialImpact: -0.05
      </td>
    </tr>

    <!-- TINKERER -->
    <tr>
      <td>![tinkerer](path/to/tinkerer.png)</td>
      <td>
        <p><strong>Tinkerer</strong></p>
        <p>Loves to take machines apart just to see how they tick — and sometimes even puts them back together.</p>
        <p>Refers to hands-on inventors and mechanical hobbyists.</p>
        <p>Examples: Donatello, Hiro Hamada, Doc Brown.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        ConstructionSpeed: 1.25<br>
        VSE_ComponentCraftingSpeed: 1.5<br>
        VSE_WeaponCreationSpeed: 1.5<br>
        <br>
        <strong>Offsets:</strong><br>
        ConstructSuccessChance: 0.35<br>
        GeneralLaborSpeed: 0.2<br>
        FixBrokenDownBuildingSuccessChance: 0.35
      </td>
    </tr>

    <!-- DIMWIT -->
    <tr>
      <td>![dimwit](path/to/dimwit.png)</td>
      <td>
        <p><strong>Dimwit</strong></p>
        <p>Slow to understand the world around, but steady and reliable in simple tasks.</p>
        <p>Refers to low-intelligence but earnest and dependable characters.</p>
        <p>Examples: Patrick Star, Kronk, Forrest Gump.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        GlobalLearningFactor: 0.5<br>
        JoyFallRateFactor: 0.6<br>
        VEF_PositiveThoughtDurationFactor: 1.5<br>
        ResearchSpeed: 0.2<br>
        <br>
        <strong>Offsets:</strong><br>
        PainShockThreshold: 0.35<br>
        PawnTrapSpringChance: -0.2<br>
        FixBrokenDownBuildingSuccessChance: -0.35
      </td>
    </tr>

    <!-- ACTION HERO -->
    <tr>
      <td>![actionhero](path/to/actionhero.png)</td>
      <td>
        <p><strong>Action Hero</strong></p>
        <p>Daring and dramatic, this person charges into danger with style and impossible confidence.</p>
        <p>Refers to hyper-competent, cinematic adrenaline junkies.</p>
        <p>Examples: John McClane, Lara Croft, Ethan Hunt.</p>
      </td>
      <td>
        <strong>Factors:</strong> None<br>
        <strong>Offsets:</strong> None
      </td>
    </tr>

    <!-- TREACHEROUS -->
    <tr>
      <td>![treacherous](path/to/treacherous.png)</td>
      <td>
        <p><strong>Treacherous</strong></p>
        <p>Untrustworthy and opportunistic, always ready to betray if a benefit can be obtained.</p>
        <p>Refers to backstabbers, schemers, and double agents.</p>
        <p>Examples: Littlefinger, Gollum, Starscream.</p>
      </td>
      <td>
        <strong>Factors:</strong> None<br>
        <strong>Offsets:</strong> None
      </td>
    </tr>

    <!-- LUCKAHOLIC -->
    <tr>
      <td>![luckaholic](path/to/luckaholic.png)</td>
      <td>
        <p><strong>Luckaholic</strong></p>
        <p>Misfortune seems to miss this person just by inches, and no one knows why.</p>
        <p>Refers to improbably lucky characters who survive or succeed by sheer chance.</p>
        <p>Examples: Domino, Jack Sparrow, Inspector Gadget.</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        PawnTrapSpringChance: 0.1<br>
        <br>
        <strong>Offsets:</strong><br>
        MeleeDodgeChance: 0.35<br>
        VEF_RangedDodgeChance: 0.35
      </td>
    </tr>

    <!-- ATHLETE -->
    <tr>
      <td>![athlete](path/to/athlete.png)</td>
      <td>
        <p><strong>Athlete</strong></p>
        <p>Competitive and disciplined, this person loves to push the body to its limits.</p>
        <p>Refers to sports-driven characters defined by training and physical ambition.</p>
        <p>Examples: Rocky Balboa, Usain Bolt (fictionalized), Toph (as a martial artist).</p>
      </td>
      <td>
        <strong>Factors:</strong> None<br>
        <strong>Offsets:</strong> None
      </td>
    </tr>

    <!-- BOOKWORM -->
    <tr>
      <td>![bookworm](path/to/bookworm.png)</td>
      <td>
        <p><strong>Bookworm</strong></p>
        <p>Prefers the quiet company of books to the noise of people, always chasing knowledge.</p>
        <p>Refers to quiet, introverted academic types.</p>
        <p>Examples: Belle, Twilight Sparkle, Giles (Buffy).</p>
      </td>
      <td>
        <strong>Factors:</strong> None<br>
        <strong>Offsets:</strong> None
      </td>
    </tr>

    <!-- EXPLORER -->
    <tr>
      <td>![explorer](path/to/explorer.png)</td>
      <td>
        <p><strong>Explorer</strong></p>
        <p>Adventurous and restless, this person is always drawn to the unknown and unmapped.</p>
        <p>Refers to globe-trotters and adventurers seeking discovery.</p>
        <p>Examples: Indiana Jones, Nathan Drake, Dora.</p>
      </td>
      <td>
        <strong>Factors:</strong> None<br>
        <strong>Offsets:</strong> None
      </td>
    </tr>

    <!-- MOUNTAINEER -->
    <tr>
      <td>![mountaineer](path/to/mountaineer.png)</td>
      <td>
        <p><strong>Mountaineer</strong></p>
        <p>Tough and enduring, comfortable where the air is thin and the climb never ends.</p>
        <p>Refers to hardy climbers and rugged alpinists.</p>
        <p>Examples: Edmund Hillary (fictionalized), Aloy (mountain biomes), Geralt (Skellige).</p>
      </td>
      <td>
        <strong>Factors:</strong><br>
        MiningSpeed: 1.8<br>
        MiningYield: 1.5<br>
        SmoothingSpeed: 1.25<br>
        <br>
        <strong>Offsets:</strong> None
      </td>
    </tr>

    <!-- GUARDIAN -->
    <tr>
      <td>![guardian](path/to/guardian.png)</td>
      <td>
        <p><strong>Guardian</strong></p>
        <p>Protective and steadfast, this person would rather take a hit than see a loved one or a friend hurt.</p>
        <p>Refers to shield-bearing protectors and loyal defenders.</p>
        <p>Examples: Samwise, Big Daddy, All Might.</p>
      </td>
      <td>
        <strong>Factors:</strong> None<br>
        <strong>Offsets:</strong> None
      </td>
    </tr>

  </tbody>
</table>