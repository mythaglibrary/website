---
title: How to Build a Team
description: How to build a Morimens team with example comps, including wheels, covenants, and posse recommendations.
icon: lucide/blocks
---

# How to Build a Team

<figure markdown="span">
  ![](/images/emojis/ramona-wise.png){width="128"} <figcaption>"A Keeper needs partners they can count on. Isn’t that right, partner?"</figcaption>
</figure>

!!! info "Quick Start Guide"

    1. Pick a character as your **main DPS**.
    2. Add 3 **supports**.
    3. Make sure you have :weak: **weakness** and :vuln: **vulnerable**.
    4. Make sure you have a source of **keyflare** — either a Primordia: Chaos awakener, or a **keyflare bot** holding Keyflare Regen wheels.

## The Purpose of a Team

**How you build a team depends on what you are using it for.**

When you build a team in Morimens, you aren’t building it for no reason. Your goal is to use that team to clear a specific stage, in a specific game mode and ruleset.

**The “best” team you can make is different for every stage.** There is no such thing as a team that can do everything at every difficulty. Even if you have a strong newbie carry like [Mouchette](/handbook/awakeners/mouchette/) or [GLotan](/handbook/awakeners/glotan/), they will still get hard countered by specific stages.

Most characters in this game are situationally good — they perform much better in certain situations than others. Part of learning Morimens is understanding which situations are best for each character and which characters are best for each stage.

**The best wheels and covenants depend on the stage too.** For example, in [Faded Legacy](/handbook/storylines#faded-legacy-arc-1) stages, you should be using a lot of [R wheels](/handbook/storylines#r-wheels) unless you have a good reason otherwise.

## How Do You Win?

**Every team starts with a plan on how it is going to win.**

In Morimens, the way you beat stages is by reducing the boss HP to 0 before your own HP runs out. There are different approaches to this you can take.

- You can focus on dealing damage, so all the enemies die before you do.
- You can focus on shielding and healing, so you can take as long as you want to kill enemies.
- You can focus on a specific mechanic, such as poison, and characters that have synergy with that mechanic.
- You can focus on abusing a specific vulnerability of the boss or stage you’re trying to beat.

All of these are viable approaches. The important part is to **know what your team is trying to do**. If you don’t know your path to victory, if you just use awakeners because they’re from the same realm or use wheels because they’re auto-recommended by the game, your team might not actually have a way to win.

## Types of Teams

### Hypercarry

```team
name: Caro Mouchette
context: Faded Legacy - Story
summary: A team that enables Mouchette to kill as fast as possible
posse: tiny-wish
members:
  - awakener: mouchette
    archetype: dps
    role: DPS
    note: Main damage dealer
    covenant: crimson-pulse
    wheels: [blade-of-the-titan, analysis-of-death]
  - awakener: ramona
    archetype: support
    role: Support
    note: Keyflare, searches for key cards
    covenant: burial-grounds-sighs
    wheels: [elevated-focus, frenzy]
  - awakener: aigis
    archetype: support
    role: Support
    note: Stuns, applies vulnerable
    covenant: burial-grounds-sighs
    wheels: [gluttony, whisper]
  - awakener: helot
    archetype: support
    role: Support
    note: Buffs Strike damage
    covenant: burial-grounds-sighs
    wheels: [aged, emerge]
```

**The most common type of team, best for new players.**

A hypercarry team is built around a single damage dealer (the “DPS” or “carry”) who can potentially deal enough damage to clear the stage by themselves.

The other 3 characters are there to support the DPS. The most important things they can provide are:

- **keyflare** for posses (and [Keyflare Rouse](/handbook/storylines#keyflare-rouse) in [Astral Reign](/handbook/storylines#astral-reign-arc-2))
- the :vuln: **vulnerable** debuff (+50% damage dealt)
- the :weak: **weakness** debuff (-25% damage taken)

The supports can also provide:

- damage buffs for the DPS, like STR and crit buffs
- aliemus, so the team can exalt more often
- arithmetica and cards, so the team can do more stuff every turn
- healing and shielding, for dangerous fights or multi-phase bosses

Sometimes the supports include secondary DPS who also contribute damage. For example, [GMurphy](/handbook/awakeners/gmurphy/) has trouble killing multiple enemies at once, so you might bring [Tulu](/handbook/awakeners/tulu/), who is both a good support for her and a good damage dealer against mob waves.

This guide’s [Newbie DPS Tier List](/handbook/tier-list) and [Newbie Support Tier List](/handbook/tier-list) rank characters based on how well they fit into this type of team.

### Stall

```team
name: Caro Vortice
context: Astral Reign - D-Effect Zone
summary: A team that outlasts enemies and grinds them down
posse: drowned-innocence
members:
  - awakener: vortice
    archetype: dps
    role: DPS
    note: Main damage dealer
    covenant: cursed-rabbit
    wheels: [birth-of-a-soul, data-is-flesh]
  - awakener: murphy
    archetype: tank
    role: Tank
    note: Debuffs, shields, keyflare
    covenant: life-drain
    wheels: [shrouded-birth, moment-of-reunion]
  - awakener: leigh
    archetype: tank
    role: Tank
    note: Shields, heals
    covenant: burial-grounds-sighs
    wheels: [memory-spiral, noblemans-staff]
  - awakener: celeste
    archetype: tank
    role: Tank
    note: Weakness, heals, revive
    covenant: burial-grounds-sighs
    wheels: [the-gluttons-tale, memory-syndrome]
```

**A steady grind for patient players.**

A stall team is based on surviving as long as possible. If you can survive forever, you don’t need to do much damage to beat a stage — a bit of damage each turn is enough.

In [Astral Reign](/handbook/storylines), you can buy relics that generate poison or counter and use them as your main source of damage. This strategy is effective all the way into D-Effect Zone SS difficulty.

Stall teams have to be wary of [Gaze](/handbook/storylines#light-cone-of-fate) if they take too long in normal fights. They also have to actually survive every attack to work properly. Some bosses deal too much damage, or scale too much over time, to be stalled.

### Poison

```team
name: Xu Poison
context: Astral Reign - Story
summary: A team that applies and triggers poison
posse: plague-of-illusions
members:
  - awakener: xu
    archetype: dps
    role: Poison / DPS
    note: Applies and triggers poison
    covenant: steppenwolf
    wheels: [gift-of-decay, cursed-binding]
  - awakener: gdoll
    archetype: support
    role: Poison / Support
    note: Aliemus, applies poison
    covenant: dream-of-medicine
    wheels: [manikin-of-oblivion, elevated-focus]
  - awakener: nymphaea
    archetype: support
    role: Poison / Support
    note: Keyflare, triggers poison
    covenant: life-drain
    wheels: [merciful-nurturing, gateway-of-truth]
  - awakener: faint
    archetype: tank
    role: Tank
    note: Weakness, death resistance
    covenant: burial-grounds-sighs
    wheels: [dusk-and-dawn, cloaked-in-the-night]
```

**A consistent strategy that ramps up over time.**

Poison characters get stronger the more of them you put together. The more poison you apply, the more damage you deal by triggering poison, and the better overall the team becomes.

When building a poison team, consider which characters will apply poison and which characters will trigger poison. Most poison characters can do both, but some are better at applying poison (and should be built as damage dealers), while others are better at triggering poison (and should be built as supports).

A poison team is usually also a stall team, but it can be faster depending on the characters you use. A team with [Liz](/handbook/awakeners/liz/) and [Xu](/handbook/awakeners/xu/) can apply tons of poison and trigger it right away, killing as fast as a hypercarry team.

Poison teams are not very effective in high-difficulty [Astral Reign](/handbook/storylines) stages, such as D-Effect Zone ▼ difficulty, because of the poison cap. To deal with this, endgame players often run [Caraboo](/handbook/awakeners/caraboo/), to increase the team’s Max HP, and thus raise the poison cap.

**Poison teams should rouse everyone in [Astral Reign](/handbook/storylines).** This is because [Prismatic Lens](/handbook/storylines/#prismatic-lens) makes poison tick faster each turn for each roused character in the team. You should also buy as many poison relics as possible to get the Corrosion set bonus.

### Counter

```team
name: Arachne Counter
context: Faded Legacy - Story Hard Mode
summary: A team that stalls and builds counter
posse: feast-of-decay
members:
  - awakener: arachne
    archetype: dps
    role: DPS / Support
    note: DMG amp, Final Verdict
    covenant: doom-recurring
    wheels: [eternal-weave, rota-fortunae]
  - awakener: wanda
    archetype: tank
    role: Counter / Tank
    note: Shields, builds counter
    covenant: dream-of-medicine
    wheels: [queens-edict, the-gaze-of-isarawu]
  - awakener: caecus
    archetype: tank
    role: Counter / Tank
    note: Heals, builds counter
    covenant: cursed-rabbit
    wheels: [fin-of-sorrow, gluttony]
  - awakener: winkle
    archetype: support
    role: Support
    note: Keyflare, aliemus, weakness
    covenant: life-drain
    wheels: [merciful-nurturing, frenzy]
```

**A niche strategy for specific fights.**

Counter teams are about stacking so much counter that enemies die when they attack you. At low levels, this is pretty easy. At endgame, it’s harder, but [Daffodil](/handbook/awakeners/daffodil/) and [AA Caecus](/handbook/awakeners/caecus/) can do it because their counter scales with buffs.

The effectiveness of counter varies depending on the stage. It’s amazing when enemies do a lot of multihit attacks. It’s awful against enemies that attack in big single hits, or against attacks that don’t trigger counter (such as poison, bleed, or tentacles).

A good counter team has a plan B for when the enemies don’t trigger counter. The example team can use [Wanda](/handbook/awakeners/wanda/) to trigger counter extra times or convert counter directly into damage. It can also use [Arachne](/handbook/awakeners/arachne/)’s Final Verdict as an alternate win condition.

**If you rely on permanent counter, you should rouse everyone in [Astral Reign](/handbook/storylines).** This is because [Prismatic Lens](/handbook/storylines/#prismatic-lens) gives you bonus temporary counter each turn for each roused character in the team. You should also buy as many counter relics as possible to get the Discernment set bonus.

### Tentacle DMG

```team
name: Classic Lemurian
context: Astral Reign - Story
summary: A team that wins by triggering tentacle attacks
posse: a-mouses-wisdom
members:
  - awakener: gmurphy
    archetype: dps
    role: DPS / Support
    note: Multihits, Tentacle DMG
    covenant: dream-of-medicine
    wheels: [uteri-somnia, blade-of-the-titan]
  - awakener: tulu
    archetype: dps
    role: DPS / Support
    note: AOE, Tentacle DMG
    covenant: returnal-line
    wheels: [hymn-of-the-sovereign, memory-syndrome]
  - awakener: miryam
    archetype: support
    role: Support
    note: Aliemus, debuffs, heals
    covenant: burial-grounds-sighs
    wheels: [memory-spiral, to-my-dearest-friend]
  - awakener: goliath
    archetype: support
    role: Support
    note: STR, shields (from wheels)
    covenant: scarlet-embrace
    wheels: [grace-through-pain, sever-and-scar]
```

**A playstyle that focuses on buffing Aequor tentacles.**

In [Corposant](/handbook/awakeners/corposant/), [GMurphy](/handbook/awakeners/gmurphy/), and [GTulu](/handbook/awakeners/gtulu/) teams, there is no main damage dealer. Instead, the team focuses on building up Tentacle DMG and triggering tentacle attacks.

Once you have a bunch of Tentacle DMG, you can switch to Raging Waves stance, then do as many hits as possible in one turn. Each hit will be followed up with a tentacle attack. You can get even more tentacle attacks with characters like [Tulu](/handbook/awakeners/tulu/) or [Aurita](/handbook/awakeners/Aurita/), or the covenant [Returnal Line](#returnal-line).

Tentacle-focused teams tend to be expensive, as the whole team needs to be leveled to increase Max HP and starting Tentacle DMG. To crit with tentacles, they need either crit buffs or a lot of :crit-rate: Crit Rate on the team. They’re also reliant on limited characters that are good at building Tentacle DMG, like [Tulu](/handbook/awakeners/tulu/), [Corposant](/handbook/awakeners/corposant/), [GMurphy](/handbook/awakeners/gmurphy/), and [Pontos](/handbook/awakeners/pontos/).

## What Every Team Needs

### Keyflare

<figure markdown="span">
  [![Life Drain](/images/covenants/life-drain--icon.png "Life Drain"){width="128" loading=lazy}](#life-drain)
  <span class="flex-center">
    ![Rewinding Time](/images/wheels/rewinding-time.png "Rewinding Time"){width="64" loading=lazy} ![Winter’s Requiem](/images/wheels/winters-requiem.png "Winter’s Requiem"){width="64" loading=lazy} ![Core Meltdown](/images/wheels/core-meltdown.png "Core Meltdown"){width="64" loading=lazy} ![Moment of Reunion](/images/wheels/moment-of-reunion.png "Moment of Reunion"){width="64" loading=lazy} ![Elevated Focus](/images/wheels/elevated-focus.png "Elevated Focus"){width="64" loading=lazy} ![Gateway of Truth](/images/wheels/gateway-of-truth.png "Gateway of Truth"){width="64" loading=lazy}
  </span> <figcaption>So much power...</figcaption>
</figure>

**Keyflare** :keyflare-regen: **is the best resource in the game.** Your posse is very powerful and having a lot of keyflare lets you use it every turn. Keyflare is even more important in [Astral Reign](/handbook/storylines#astral-reign-arc-2), as you need it to [Keyflare Rouse](/handbook/storylines#keyflare-rouse).

The easiest way to get keyflare is by making one of your characters a **keyflare bot**. Their job to hold the covenant [Life Drain](#life-drain) (unlocked after completing Faded Legacy Chapter 7) and as much Keyflare Regen as possible. This will give you keyflare at the end of each turn and whenever you play their cards.

If the team is Caro, [Life Drain](#life-drain) has a different effect, so you can run a different covenant if you want.

If the team is [Primordia: Chaos](#primordia-chaos), your posse is free, and you get a lot of keyflare at the start of the battle, so you don’t need a keyflare bot.

Dedicated keyflare supports like [Ramona](/handbook/awakeners/ramona/) and [Aigis](/handbook/awakeners/aigis/) scale with Keyflare Regen and don’t need any other stats to work, making them the best keyflare bots. However, any character can be a keyflare bot as long as they hold Keyflare Regen wheels.

<h3 class="flex-center-inline" markdown="span">
  ![](/images/icons/effects/weakness.png){width="24" loading=lazy}
  <span style="color: var(--md-effect-weakness)">Weakness</span>
  &
  ![](/images/icons/effects/vulnerable.png){width="24" loading=lazy}
  <span style="color: var(--md-effect-vulnerable)">Vulnerable</span>
</h3>

<figure markdown="span">
  ![](/images/posses/voices-in-your-head.png){width="128" loading=lazy} <figcaption>The voices are telling you to put weakness and vulnerable on your team.</figcaption>
</figure>

Do you like taking less damage? How about 25% less damage?

Do you like dealing more damage? How about 50% more damage?

**Weakness and vulnerable are the best debuffs in the game.** There’s a huge difference between a team that can consistently apply weakness and vulnerable and a team that can’t.

Some characters, like [Thais](/handbook/awakeners/thais/) and [Horla](/handbook/awakeners/horla/), can achieve close to 100% uptime of weakness and vulnerable. These are naturally two of the best supports in the game.

Even if you don’t have 100% uptime, you should have weakness and vulnerable somewhere, so you have them when you really need them. For example, [Erica](/handbook/awakeners/erica/)’s exalt inflicts vulnerable for one turn, which is good enough to unload all your burst damage.

Teams that don’t want weakness or vulnerable are rare:

- [Mouchette](/handbook/awakeners/mouchette/) prefers to trigger death resistance rather than mitigate damage, so her teams don’t need weakness.
- [GLotan](/handbook/awakeners/glotan/)’s exalt gets stronger when there’s more incoming damage, so inflicting weakness makes her weaker as well.
- Fixed DMG and fixed poison and counter aren’t affected by vulnerable, so characters like [Pontos](/handbook/awakeners/pontos/) that deal damage through these effects benefit less from it.

**If all else fails, you can run the [Voices In Your Head](https://skeydb.com/database/posses/voices-in-your-head){target="_blank"} posse**, and cry yourself to sleep dreaming of all the other posses you could use if only you had weakness and vulnerable on your team.

## Realms & Teambuilding

<figure markdown="span">
  ![](/images/emojis/miryam-embracing.png){width="128" loading=lazy} <figcaption>"The best realm is clearly Aequor, the Divine Realm of my lord!" <br /> Miryam is not a good source of teambuilding advice.</figcaption>
</figure>

**Choose your characters first and your realm second.**

Characters have the most impact on a team. The “best realm” for your team is the realm of whatever the best character on your account is.

However, realms do have an impact on how a team will play. If you need to choose between 2 equally good supports that are from different realms, the effect of adding the second realm might be the deciding factor.

Here is a quick guide to what each realm means for a team.

### Mono Chaos

![](/images/realms/chaos.png){width="64" loading=lazy}

**Nonstop posses and exalts.**

In Mono Chaos you don’t have a gimmick to rely on like any of the other realms. Instead, you get more keyflare and more aliemus. A good Mono Chaos team uses dual posse every turn and abuses the Chaos Realm Mastery effect to exalt every turn.

**Mono Chaos isn’t a good option for new players.** It’s great if you’re a veteran player with 50 unlocked posses, OE characters, and +12 Realm Mastery wheels. It sucks if your only options from dual posse are [Voices In Your Head](https://skeydb.com/database/posses/voices-in-your-head){target="_blank"} and [Tiny Wish](https://skeydb.com/database/posses/tiny-wish){target="_blank"}.

### Primordia: Chaos

**Tons of keyflare and posses.**

Some characters like [GLotan](/handbook/awakeners/glotan/) change how Chaos mechanics work when they’re on your team. In Primordia: Chaos, the way keyflare works is different; your equipped posse activates whenever you play a rouse; and your keyflare button allows you to combine random unlocked posses. You can also activate your equipped posse manually without consuming keyflare, but at the cost of charges, which must be recharged over time.

Since [keyflare is the best resource in Morimens](#keyflare), Primordia: Chaos is very powerful. The only downside is that you can get unlucky with the random posses.

### Aequor

![](/images/realms/aequor.png){width="64" loading=lazy}

**Consistent shields and bonus damage per hit.**

Aequor gives you a free shield every turn from Tranquil Sea stance, which adds up over long fights. Tentacles also add damage to every hit in Raging Waves stance, which works well with characters that have multihit attacks.

**Tentacle damage scales with Crit Rate and Crit DMG.** Aequor teams can equip more wheels and covenants with these stats to multiply the effectiveness of their tentacle hits. They can also make good use of teamwide crit buffs, such as the SR wheel [To My Dearest Friend](https://skeydb.com/database/wheels/to-my-dearest-friend){target="_blank"}.

**Passive tentacle damage is good early but weak later on.** When you’re fighting level 40+ enemies, you need big damage buffs for your end-of-turn slaps to have any impact. Spamming Tranquil Sea stance for shields is usually better than sitting in Surging Tides stance to get more tentacles.

### Benthos: Aequor

**Riskier but more powerful Aequor tentacles.**

Some characters like [GMurphy](/handbook/awakeners/gmurphy/) change how Aequor mechanics work when they’re on your team. In Benthos: Aequor, the tentacle stances are stronger, but cost charges to use, which must be recharged over time.

Since you can’t shield every turn, this realm is more fragile than regular Aequor. However, the tentacles deal much more damage.

### Caro

![](/images/realms/caro.png){width="64" loading=lazy}

**High sustain and aliemus generation.**

You get a lot of free healing by using Crimson Furnace. Embryos let you exalt more often and crit more often. You even get shields and temporary STR when you Devour and trigger the Caro Realm Mastery effect.

**Caro is a well-rounded realm for both newbies and veterans.** Adding [Aigis](/handbook/awakeners/aigis/) and mixing in Caro is the easiest way for new players to make a good team.

**Remember that you need to build more keyflare.** The [Life Drain](#life-drain) covenant provides embryo fusion instead of keyflare, so your [keyflare bot](#keyflare) will be less effective.

### Propagation: Caro

**Decent sustain and supercharged exalts.**

Some characters like [Saya](/handbook/awakeners/saya/) change how Caro mechanics work when they’re on your team. In Propagation: Caro, your exalts are buffed; embryos and Realm Mastery further buff your exalts instead of providing shields and STR. Crimson Furnace is more powerful, but it costs charges to use, which must be recharged over time.

This realm is generally weaker than normal Caro, but it makes your characters’ exalts much more powerful. For characters with high-impact exalts like [Sanga](/handbook/awakeners/sanga/), it’s worth the tradeoff.

### Ultra

![](/images/realms/ultra.png){width="64" loading=lazy}

**Play more cards, take extra turns.**

Ultra gives you more cards and arithmetica, so you can do more stuff each turn. It's one of the best support realms for characters that rely on command cards, like [GHelot](/handbook/awakeners/ghelot/) and [Mouchette](/handbook/awakeners/mouchette/).

**Pure Ultra depends on how good your characters are.** If you aren’t in Aequor or Caro, you don’t have free damage, shields, or healing — your cards are all you have. Your characters need to function all by themselves, and you might need a defensive character like [Lily](/handbook/awakeners/lily/) or [Castor](/handbook/awakeners/castor/) to survive long fights.

### Singularity: Ultra

**Supercharged command card combos.**

Some characters like [Arachne](/handbook/awakeners/arachne/) change how Ultra mechanics work when they’re on your team. In Singularity: Ultra, your command cards are buffed; Ultra Round extends the current turn instead of starting a new turn; and Annihilation is changed to take the leftmost card from Ultra Space and reduces its cost to 0. However, Annihilation now costs charges to use, which must be recharged over time.

This realm is riskier and harder to play than normal Ultra, but it boosts command cards even further. It also lets you carry over temporary buffs into the Ultra Round, enabling potentially insane combos (such as with [Arachne](/handbook/awakeners/arachne/)’s pursuits).

## Choosing a Posse

<figure class="flex-center" markdown="span">
  ![Tiny Wish](/images/posses/tiny-wish.png "Tiny Wish"){width="64" loading=lazy} ![A Mouse’s Wisdom](/images/posses/a-mouses-wisdom.png "A Mouse’s Wisdom"){width="64" loading=lazy} ![Warded Injection](/images/posses/warded-injection.png "Warded Injection"){width="64" loading=lazy}
</figure>

**Don’t forget the posse is part of the team too.**

Think of the posse as a 5th character on the team. It should round out the team by providing the effect it needs the most. For example:

- If your team needs to exalt to do anything, try [Tiny Wish](https://skeydb.com/database/posses/tiny-wish){target="_blank"}.
- If your team needs a lot of arithmetica to work, try [A Mouse’s Wisdom](https://skeydb.com/database/posses/a-mouses-wisdom){target="_blank"}.
- If your team keeps dying and needs more sustain, try [Warded Injection](https://skeydb.com/database/posses/warded-injection){target="_blank"}.

The [Awakener Guides](/handbook/awakeners/) section has a suggested posse for every character, but these are just suggestions. There are many viable posses and you can’t repeat posses in D-Effect Zone. Experiment and see what works best for your playstyle.

## Building Characters

<figure markdown="span">
  ![](/images/emojis/aigis-scared.png){width="128" loading=lazy} <figcaption>"Aigis will do her best to be useful!"</figcaption>
</figure>

### Building DPS

DPS builds are straightforward: give them the build that make them deal the most damage.
<h4 class="flex-center-inline" markdown="span">
  :crit-rate: Crit Rate & :crit-dmg: Crit DMG
</h4>

[![Mouchette](/images/awakeners/chaos/mouchette--mini.png "Mouchette"){width="80" loading=lazy}](/handbook/awakeners/mouchette/)
[![GMurphy](/images/awakeners/aequor/gmurphy--mini.png "GMurphy"){width="80" loading=lazy}](/handbook/awakeners/gmurphy/)
[![Sorel](/images/awakeners/caro/sorel--mini.png "Sorel"){width="80" loading=lazy}](/handbook/awakeners/sorel/)
[![Pollux](/images/awakeners/ultra/pollux--mini.png "Pollux"){width="80" loading=lazy}](/handbook/awakeners/pollux/)

**If the DPS can crit, build crit.**

In Morimens, investing in Crit Rate has better returns than Crit DMG, until you have a 100% chance to crit, at which point Crit DMG is obviously better.

When building your DPS, keep in mind which of their skills are actually doing damage. For example, the wheel [Twisted Knight Ballad](https://skeydb.com/database/wheels/twisted-knight-ballad){target="_blank"} increases the Crit Rate and Crit DMG of command cards, but [Sorel](/handbook/awakeners/sorel/) benefits very little from it because all her damage comes from her exalt.

Crit is extra valuable for Aequor teams because tentacle damage benefits from your team’s Crit Rate and Crit DMG. Teams that rely on tentacle damage often have a dedicated crit buffer like [Tulu](/handbook/awakeners/tulu/) or [Corposant](/handbook/awakeners/corposant/).

**Example SSR wheels:** [Blade of the Titan](https://skeydb.com/database/wheels/blade-of-the-titan){target="_blank"}, [Celestial Beast](https://skeydb.com/database/wheels/celestial-beast){target="_blank"}

**Example SR wheels:** [Analysis of Death](https://skeydb.com/database/wheels/analysis-of-death){target="_blank"}, [Critical Point](https://skeydb.com/database/wheels/critical-point){target="_blank"}

**Example covenants:** [Crimson Pulse](#crimson-pulse), [April Tribute](#april-tribute)

<h4 class="flex-center-inline" markdown="span">
  :dmg-amp: DMG Amplification & Base DMG
</h4>

[![Nymphaea](/images/awakeners/chaos/nymphaea--mini.png "Nymphaea"){width="80" loading=lazy}](/handbook/awakeners/nymphaea/)
[![Faros](/images/awakeners/aequor/faros--mini.png "Faros"){width="80" loading=lazy}](/handbook/awakeners/faros/)
[![Xu](/images/awakeners/caro/xu--mini.png "Xu"){width="80" loading=lazy}](/handbook/awakeners/xu/)
[![Daffodil](/images/awakeners/ultra/daffodil--mini.png "Daffodil"){width="80" loading=lazy}](/handbook/awakeners/daffodil/)

:dmg-amp: **DMG Amplification is situational.** It only multiplies Base DMG and effects that create a fixed amount of poison or counter. It doesn’t apply to STR or other bonuses to your damage. This means it’s only useful for a few types of DPS:

- Those with high Base DMG multipliers, like [“24”](/handbook/awakeners/24/) or [Daffodil](/handbook/awakeners/daffodil/)
- Those that mainly generate fixed poison or counter, like [Nymphaea](/handbook/awakeners/nymphaea/) or [Faros](/handbook/awakeners/faros/)
- Those that rely on unique effects scaling with DMG amplification, like [Arachne](/handbook/awakeners/arachne/)

You also get a lot of free DMG amplification if your team is [Primordia: Chaos](#primordia-chaos), [Benthos: Aequor](#benthos-aequor), [Propagation: Caro](#propagation-caro), or [Singularity: Ultra](#singularity-ultra). This means that the effect of building DMG amplification is diluted compared to building other stats.

For DPS that simply have high Base DMG, building crit is usually a higher priority than DMG amplification, but they can make good use of incidental DMG amplification from relics and substats. They also benefit from effects that boost Base DMG, such as the wheel [Hand of Oblivion](https://skeydb.com/database/wheels/hand-of-oblivion){target="_blank"}.

**DMG amplification is teamwide, so it can be on your supports too.** However, some DPS like [Nymphaea](/handbook/awakeners/nymphaea/) have a talent that gives them bonus scaling from equipped DMG amplification, so it isn’t a waste to put it on them.

**Example SSR wheels:** [Gift of Decay](https://skeydb.com/database/wheels/gift-of-decay){target="_blank"}, [Chains Unbound](https://skeydb.com/database/wheels/chains-unbound){target="_blank"}

**Example SR wheels:** [Cursed Binding](https://skeydb.com/database/wheels/cursed-binding){target="_blank"}, [Sever and Scar](https://skeydb.com/database/wheels/sever-and-scar){target="_blank"}

**Example covenants:** [Steppenwolf](#steppenwolf)

#### Other Considerations

Some characters scale with stats other than crit, DMG amplification, or Base DMG. For example, [Mouchette](/handbook/awakeners/mouchette/)’s E1 gives her a lot of crit from :dr: Death Resistance. This means building death resistance on Mouchette is as good as building crit on her.

Specific characters may have other needs as well. Some might want the wheel [Will Unyielding](https://skeydb.com/database/wheels/will-unyielding){target="_blank"} to get more Strikes and Defenses. Others might want the covenant [Dream of Medicine](#dream-of-medicine) to have more copies of a key card.

### Building Supports

[![Ramona](/images/awakeners/chaos/ramona--mini.png "Ramona"){width="80" loading=lazy}](/handbook/awakeners/ramona/)
[![Celeste](/images/awakeners/aequor/celeste--mini.png "Celeste"){width="80" loading=lazy}](/handbook/awakeners/celeste/)
[![Aigis](/images/awakeners/caro/aigis--mini.png "Aigis"){width="80" loading=lazy}](/handbook/awakeners/aigis/)
[![Casiah](/images/awakeners/ultra/casiah--mini.png "Casiah"){width="80" loading=lazy}](/handbook/awakeners/casiah/)

Stats don’t matter on the vast majority of supports. This means they can hold any wheels and covenants and still do their job.

**In [Faded Legacy](/handbook/storylines#faded-legacy-arc-1), supports should be holding [R wheels](/handbook/storylines#r-wheels)** unless you have a good reason otherwise.

In [Astral Reign](/handbook/storylines#astral-reign-arc-2), they can hold wheels and covenants that give them aliemus, have a useful teamwide effect, or boost the specific supportive thing they do (like healing or shielding).

Some supports do need a specific stat to function. For example, [Faint](/handbook/awakeners/faint/)’s exalt is stronger the more :dr: Death Resistance her wheels and covenants have. In this case you should obviously give her as much death resistance as possible.

**Remember to have a [keyflare bot](#keyflare) holding [Life Drain](#life-drain)!**

**Example SSR wheels:** [Dusk and Dawn](https://skeydb.com/database/wheels/dusk-and-dawn){target="_blank"}, [Incalculable Factor](https://skeydb.com/database/wheels/incalculable-factor){target="_blank"}

**Example SR wheels:** [Elevated Focus](https://skeydb.com/database/wheels/elevated-focus){target="_blank"}, [To My Dearest Friend](https://skeydb.com/database/wheels/to-my-dearest-friend){target="_blank"}

**Other wheels:** [R wheels in Faded Legacy](/handbook/storylines#r-wheels)

**Example covenants:** [Burial Ground’s Sighs](#burial-grounds-sighs), [Dream of Medicine](#dream-of-medicine), [Deus Ex Machina](#deus-ex-machina)

## Building Covenants

<figure class="flex-center" markdown="span">
  ![Deus Ex Machina](/images/covenants/deus-ex-machina.png "Deus Ex Machina"){width="64" loading=lazy} ![Burial Ground’s Sighs](/images/covenants/burial-grounds-sighs.png "Burial Ground’s Sighs"){width="64" loading=lazy} ![Life Drain](/images/covenants/life-drain.png "Life Drain"){width="64" loading=lazy}
</figure>

**Binding covenants to your awakeners is not required.** Covenants can be moved freely between teams, and you can repeat covenant sets in D-Effect Zone. This means you only need to build a few sets to use them across all your teams.

You can worry about the minor stat bonus from binding covenants when you’ve played for months and have tons of resources to spend on rerolling extra covenant sets.

**You only need one of each Team Unique set.** If you have two on the same team, the second one does nothing.

### Choosing Stats

Here are the possible main stats for each piece:

| I | II | III | IV | V | VI |
| :-: | :-: | :-: | :-: | :-: | :-: |
| :crit-rate: Crit Rate | :crit-rate: Crit Rate | :crit-rate: Crit Rate | :aliemus-regen: Aliemus Regen | :aliemus-regen: Aliemus Regen | :realm-mastery: Realm Mastery |
| :crit-dmg: Crit DMG | :crit-dmg: Crit DMG | :crit-dmg: Crit DMG | :keyflare-regen: Keyflare Regen | :keyflare-regen: Keyflare Regen | :sigil-yield: Sigil Yield |
| :aliemus-regen: Aliemus Regen | :realm-mastery: Realm Mastery | :dmg-amp: DMG Amplification | :realm-mastery: Realm Mastery | :dmg-amp: DMG Amplification | :dmg-amp: DMG Amplification |
| :keyflare-regen: Keyflare Regen | :sigil-yield: Sigil Yield | :death-resistance: Death Resistance | :sigil-yield: Sigil Yield | :death-resistance: Death Resistance | :death-resistance: Death Resistance |

For most covenant sets, you only care about one or two specific stats and don’t care about the rest. On pieces that don’t have those stats, you can just pick whatever stat you think will be the least useless.

Personally, I default to :keyflare-regen: Keyflare Regen and :death-resistance: Death Resistance, as these stats are always useful regardless of the character, team, or stage.

Some stats to be wary of investing in:

- :realm-mastery: Realm Mastery is only strong in specific realms (Mono Chaos and Benthos Aequor). It’s a middling stat for most realm combinations, and nearly useless in base Ultra.
- :dmg-amp: DMG Amplification is only good for [specific teams](#dmg-amplification-base-dmg).
- :aliemus-regen: Aliemus Regen has very low returns on investment and is basically never worth building.

Start by making one of each covenant set you’re going to use. When you’re a veteran player with a lot of resources, you can build extra covenant sets for specific characters and tailor the stats to exactly what they need.

### Common Meta Covenant Sets

#### Life Drain

<p class="flex-center" markdown="span">
  ![](/images/covenants/life-drain--icon.png){width="136" loading=lazy}
  ![](/images/covenants/life-drain.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Verboten Covenant <br /> *(Faded Legacy Ch. 7)*</span>
    <span>**Used by** <br /> Your [keyflare bot](#keyflare)</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Gives keyflare every turn, or embryo fusion in Caro teams.

[As you know](#keyflare), this is one of the best covenant sets. In Caro it’s less good, but usually still better than other options.

Build as much :skey: Keyflare Regen as possible.

#### Burial Ground’s Sighs

<p class="flex-center" markdown="span">
  ![](/images/covenants/burial-grounds-sighs--icon.png){width="136" loading=lazy}
  ![](/images/covenants/burial-grounds-sighs.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Verboten Covenant <br /> *(Faded Legacy Ch. 4)*</span>
    <span>**Used by** <br /> Any support</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-no)">**Team Unique?** <br /> No</span>
  </span>
</div>

Gives a lot of death resistance, and aliemus when you trigger DR.

This is a good generic covenant set if you don’t know what to put on your supports. Death resistance is never bad to have. It isn’t Team Unique, so you can put 2 or even 3 sets on your team.

Prioritize :dr: Death Resistance and :skey: Keyflare Regen.

#### Deus Ex Machina

<p class="flex-center" markdown="span">
  ![](/images/covenants/deus-ex-machina--icon.png){width="136" loading=lazy}
  ![](/images/covenants/deus-ex-machina.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Verboten Covenant <br /> *(Faded Legacy Ch. 1)*</span>
    <span>**Used by** <br /> Any support</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-no)">**Team Unique?** <br /> No</span>
  </span>
</div>

A generic support set that gives a bit of arithmetica.

If you aren’t in danger of dying, or if you have a carry like [GHelot](/handbook/awakeners/ghelot/) or [GLotan](/handbook/awakeners/glotan/) who needs a lot of arithmetica, you can run this instead of [Burial Ground’s Sighs](#burial-grounds-sighs).

Prioritize :skey: Keyflare Regen and any supportive stats of your choice.

#### April Tribute

<p class="flex-center" markdown="span">
  ![](/images/covenants/april-tribute--icon.png){width="136" loading=lazy}
  ![](/images/covenants/april-tribute.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Verboten Covenant <br /> *(Faded Legacy Ch. 8)*</span>
    <span>**Used by** <br /> DPS that can crit</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Gives big crit buffs at the start of your turn if the enemies have more than 75% HP remaining.

This is the best set for most DPS if you aren’t doing SSS or ▼ difficulty. Most bosses have multiple phases, and each phase counts as a new HP bar, so the condition is easier to fulfil than it looks.

Prioritize :crit-dmg: Crit DMG, :crit-rate: Crit Rate, and :skey: Keyflare Regen.

#### Crimson Pulse

<p class="flex-center" markdown="span">
  ![](/images/covenants/crimson-pulse--icon.png){width="136" loading=lazy}
  ![](/images/covenants/crimson-pulse.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Badges)*</span>
    <span>**Used by** <br /> DPS that can crit</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-no)">**Team Unique?** <br /> No</span>
  </span>
</div>

Gives crit rate when you activate your posse. (You have a [keyflare bot](#keyflare), right?)

If you haven’t unlocked [April Tribute](#april-tribute), this is the next best option. It’s also better in fights where enemies spend most of the fight below 75% HP, such as bosses that have death resistance or giant HP bars.

Prioritize :crit-dmg: Crit DMG, :crit-rate: Crit Rate, and :skey: Keyflare Regen.

#### Steppenwolf

<p class="flex-center" markdown="span">
  ![](/images/covenants/steppenwolf--icon.png){width="136" loading=lazy}
  ![](/images/covenants/steppenwolf.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Rose Scrip)*</span>
    <span>**Used by** <br /> Base DMG and fixed poison/counter DPS</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-no)">**Team Unique?** <br /> No</span>
  </span>
</div>

Boosts the wielder’s Base DMG, Poison Infliction, and Counter Generation.

This is the highest-damage option for DPS that apply fixed poison or counter, like [Nymphaea](/handbook/awakeners/nymphaea/). It can also be used by DPS that have innate Crit Rate buffs and high Base DMG, like [“24”](/handbook/awakeners/24/), [GHelot](/handbook/awakeners/ghelot/), and [Daffodil](/handbook/awakeners/daffodil/).

If the DPS scales with critical hits and can’t reach 100% Crit Rate on their own, you should probably run [April Tribute](#april-tribute) or [Crimson Pulse](#crimson-pulse) instead.

Prioritize :crit-dmg: Crit DMG and :crit-rate: Crit Rate if a crit DPS is holding this, :dmg-amp: DMG Amplification otherwise. :skey: Keyflare Regen is always good.

#### Dream of Medicine

<p class="flex-center" markdown="span">
  ![](/images/covenants/dream-of-medicine--icon.png){width="136" loading=lazy}
  ![](/images/covenants/dream-of-medicine.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Badges)*</span>
    <span>**Used by** <br /> Characters with key cards to duplicate</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Adds extra copies of the wielder’s skill cards to your deck.

This is a powerful covenant set for specific characters where the extra cards make a difference. It’s Team Unique, so you have to consider which of your characters needs it the most.

Prioritize :crit-dmg: Crit DMG and :crit-rate: Crit Rate if a crit DPS is holding this, teamwide stats otherwise. :skey: Keyflare Regen is always good.

### Other Covenant Sets

#### Twisted Twins: White

<p class="flex-center" markdown="span">
  ![](/images/covenants/twisted-twins-white--icon.png){width="136" loading=lazy}
  ![](/images/covenants/twisted-twins-white.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Verboten Covenant <br /> *(Faded Legacy Ch. 2)*</span>
    <span>**Used by** <br /> Supports with good Defense cards</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-no)">**Team Unique?** <br /> No</span>
  </span>
</div>

Gives you a copy of the wielder’s basic Defense card every other turn.

This is only worth it if there’s something special about the Defense that makes you want it every turn. For example, [Horla](/handbook/awakeners/horla/)’s Defense inflicts weakness at E1, making this a great covenant set for her.

#### Twisted Twins: Black

<p class="flex-center" markdown="span">
  ![](/images/covenants/twisted-twins-black--icon.png){width="136" loading=lazy}
  ![](/images/covenants/twisted-twins-black.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Verboten Covenant <br /> *(Faded Legacy Ch. 3)*</span>
    <span>**Used by** <br /> Supports with good Strike cards</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-no)">**Team Unique?** <br /> No</span>
  </span>
</div>

Gives you a copy of the wielder’s basic Strike card every other turn.

This is only worth it if there’s something special about the Strike that makes you want it every turn. For example, [Clementine](/handbook/awakeners/clementine/)’s cards generate STR when played as the first card each turn.

Works great with the wheels [Amidst the Downpour](https://skeydb.com/database/wheels/amidst-the-downpour){target="_blank"}, [Grace Through Pain](https://skeydb.com/database/wheels/grace-through-pain){target="_blank"}, and [Birth of a Soul](https://skeydb.com/database/wheels/birth-of-a-soul){target="_blank"}.

#### Unstained Chronicle

<p class="flex-center" markdown="span">
  ![](/images/covenants/unstained-chronicle--icon.png){width="136" loading=lazy}
  ![](/images/covenants/unstained-chronicle.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Verboten Covenant <br /> *(Faded Legacy Ch. 5)*</span>
    <span>**Used by** <br /> 
[Doll](/handbook/awakeners/doll/) or supports with high CON</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Heals for a tiny amount when you use your posse.

Keyflare Regen is a good 3-piece set bonus, but the healing from this covenant set is so insignificant that it’s rarely worth the slot.

[Doll](/handbook/awakeners/doll/) is the best user of this covenant set, because the heal triggers the shield from her rouse, effectively generating 150+ shield per turn in a Mono Chaos team.

If you have a really stacked [Pontos](/handbook/awakeners/pontos/) or [Xu](/handbook/awakeners/xu/), this covenant set might be worth it on them as well.

#### Returnal Line

<p class="flex-center" markdown="span">
  ![](/images/covenants/returnal-line--icon.png){width="136" loading=lazy}
  ![](/images/covenants/returnal-line.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Verboten Covenant <br /> *(Faded Legacy Ch. 6)*</span>
    <span>**Used by** <br /> Aequor teams with high Realm Mastery</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Gives a tiny amount of STR at the start of the battle; or in Aequor teams, gives a chance to get extra tentacle slaps at end of turn.

For most teams, this effect isn’t worth a covenant slot. However, if you’re running a [Benthos: Aequor](#benthos-aequor) team focused on [Tentacle DMG](#tentacle-dmg), the extra slaps can add up to significant damage.

This covenant set is also a good option for [Vortice](/handbook/awakeners/vortice/), who doesn’t benefit much from other covenant sets.

#### Organic Form

<p class="flex-center" markdown="span">
  ![](/images/covenants/organic-form--icon.png){width="136" loading=lazy}
  ![](/images/covenants/organic-form.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Rose Scrip)*</span>
    <span>**Used by** <br /> Aliemus supports in [Faded Legacy](/handbook/storylines#faded-legacy-arc-1)</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Increases the wielder’s aliemus generation, at the cost of reducing your death resistance.

If you’re a god gamer who never dies, you can put this on [Thais](/handbook/awakeners/thais/) or [GDoll](/handbook/awakeners/gdoll/) to push your Phantasmal Dive: Faded Legacy leaderboard score.

Very weak in [Astral Reign](/handbook/storylines#astral-reign-arc-2) due to rules changes.

#### Scarlet Embrace

<p class="flex-center" markdown="span">
  ![](/images/covenants/scarlet-embrace--icon.png){width="136" loading=lazy}
  ![](/images/covenants/scarlet-embrace.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Sediment)*</span>
    <span>**Used by** <br /> Supports with multihit attacks</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-no)">**Team Unique?** <br /> No</span>
  </span>
</div>

Generates keyflare the first 3 times the wielder hits each turn.

This is a good covenant set, but it only works on supports that attack a lot. It also costs Sediment, making it an expensive set to build.

Not a good DPS set because it doesn’t actually increase damage.

#### Paradox

<p class="flex-center" markdown="span">
  ![](/images/covenants/paradox--icon.png){width="136" loading=lazy}
  ![](/images/covenants/paradox.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Sediment)*</span>
    <span>**Used by** <br /> Tanky DPS that rely on command cards</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Buffs command cards, but makes the wielder’s exalt cost more.

For most DPS, this is a lower-damage option than [April Tribute](#april-tribute). Specific characters like [Kathigu-Ra](/handbook/awakeners/kathigu-ra/) and [Salvador](/handbook/awakeners/salvador/) can use this because they also benefit from the shielding and healing boost.

#### Lunawright

<p class="flex-center" markdown="span">
  ![](/images/covenants/lunawright--icon.png){width="136" loading=lazy}
  ![](/images/covenants/lunawright.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Sediment)*</span>
    <span>**Used by** <br /> Supports with Resonance</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Generates aliemus for other characters when the wielder triggers Resonance.

[GTulu](/handbook/awakeners/gtulu/) is the only character who wants this. [Xu](/handbook/awakeners/xu/) can technically use it, but other covenants are usually better on her.

#### Photosynthesis Ritual

<p class="flex-center" markdown="span">
  ![](/images/covenants/photosynthesis-ritual--icon.png){width="136" loading=lazy}
  ![](/images/covenants/photosynthesis-ritual.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Badges)*</span>
    <span>**Used by** <br /> Ultra supports in Caro teams</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Makes embryo fusion when the wielder’s cards enter Ultra Space.

Not a bad alternative to [Life Drain](#life-drain) in Caro/Ultra teams. Of course, you can just run Life Drain instead and not have to build this covenant set.

#### Cocoon of the Maiden

<p class="flex-center" markdown="span">
  ![](/images/covenants/cocoon-of-the-maiden--icon.png){width="136" loading=lazy}
  ![](/images/covenants/cocoon-of-the-maiden.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Badges)*</span>
    <span>**Used by** <br /> Crit DPS in Aequor/Caro teams</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Gives a Crit DMG boost when the wielder Devours or you use an embryo card on them.

Theoretically good in some scenarios, but it takes too much setup for this to be better than [April Tribute](#april-tribute). Not really worth building for new players.

#### Sweet Slug

<p class="flex-center" markdown="span">
  ![](/images/covenants/sweet-slug--icon.png){width="136" loading=lazy}
  ![](/images/covenants/sweet-slug.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Badges)*</span>
    <span>**Used by** <br /> DPS in Aequor/Ultra teams</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Gives a big buff when you switch tentacle stance and use Annihilation in the same turn.

Not a bad effect, but there aren’t a lot of Aequor/Ultra teams that can use it effectively.

#### Feast from Afar

<p class="flex-center" markdown="span">
  ![](/images/covenants/feast-from-afar--icon.png){width="136" loading=lazy}
  ![](/images/covenants/feast-from-afar.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Lightless)*</span>
    <span>**Used by** <br /> Shielders that use their defense a lot</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-no)">**Team Unique?** <br /> No</span>
  </span>
</div>

Boosts the shields from the wielder’s Defense cards. Niche but strong on specific characters like [Kathigu-Ra](/handbook/awakeners/kathigu-ra/).

Usually paired with the SR wheel [The Land of Nonexistence](https://skeydb.com/database/wheels/the-land-of-nonexistence){target="_blank"} or some other way to get more Defense cards. Otherwise, this only buffs 1 card in the deck out of 16.

#### Ring of Chamber 36

<p class="flex-center" markdown="span">
  ![](/images/covenants/ring-of-chamber-36--icon.png){width="136" loading=lazy}
  ![](/images/covenants/ring-of-chamber-36.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Lightless)*</span>
    <span>**Used by** <br /> DPS that rely on their exalt</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Buffs the wielder’s exalt, but makes your posse cost more keyflare.

Most of the time, [April Tribute](#april-tribute) is better, as the drawback on this covenant is very annoying. It’s like the anti-[Life Drain](#life-drain).

It’s usable on characters like [Sorel](/handbook/awakeners/sorel/), where the exalt is powerful enough that giving up a posse or two is worth it.

#### Doom Recurring

<p class="flex-center" markdown="span">
  ![](/images/covenants/doom-recurring--icon.png){width="136" loading=lazy}
  ![](/images/covenants/doom-recurring.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(Lightless)*</span>
    <span>**Used by** <br /> Supports that use pursuits</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Increases the Base DMG of the wielder's pursuit, and makes it grant a [DMG amplification](#dmg-amplification-base-dmg) buff.

[Arachne](/handbook/awakeners/arachne/) is the only character who wants this covenant. [Vortice](/handbook/awakeners/vortice/) doesn't benefit from it, since her pursuit is Fixed DMG. [Mouchette](/handbook/awakeners/mouchette/) can technically use it, but she benefits much more from [April Tribute](#april-tribute) or any DPS covenant, unless you’re running some kind of insane build like support Mouchette in a [GHelot](/handbook/awakeners/ghelot/) team.

#### Cursed Rabbit

<p class="flex-center" markdown="span">
  ![](/images/covenants/cursed-rabbit--icon.png){width="136" loading=lazy}
  ![](/images/covenants/cursed-rabbit.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(D-Jewels)*</span>
    <span>**Used by** <br /> Shielding and healing supports</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-no)">**Team Unique?** <br /> No</span>
  </span>
</div>

Buffs the wielder’s shields and healing. A good generic covenant set for defensive characters.

This set is expensive because it costs D-Jewels, which are needed for Dreamshards and other key materials. For most content you can run [Burial Ground’s Sighs](#burial-grounds-sighs) and it makes no difference; make sure you actually need this before you start building it.

#### Re-evolution

<p class="flex-center" markdown="span">
  ![](/images/covenants/re-evolution--icon.png){width="136" loading=lazy}
  ![](/images/covenants/re-evolution.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(D-Jewels)*</span>
    <span>**Used by** <br /> Supports that exalt in the first fight</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Essentially a budget [Madness Omen](/handbook/resources#madness-omen), this gives the wielder aliemus in the first fight. It also gives a very tiny amount over time.

This set is expensive because it costs D-Jewels, which are needed for Dreamshards and other key materials. Since it’s at best a sidegrade compared to other options, it’s hard to recommend.

#### Mare Cogitans

<p class="flex-center" markdown="span">
  ![](/images/covenants/mare-cogitans--icon.png){width="136" loading=lazy}
  ![](/images/covenants/mare-cogitans.png){width="96" loading=lazy}
</p>

<div class="grid cards" markdown>
  <span class="grid-1/1/1">
    <span>**Source** <br /> Store <br /> *(D-Jewels)*</span>
    <span>**Used by** <br /> Supports that inflict corrosion</span>
    <span style="padding: 0 4px; background-color: var(--md-highlight-yes)">**Team Unique?** <br /> Yes</span>
  </span>
</div>

Increases the corrosion inflicted by the wielder, and makes it also apply STR down.

This is a good set for certain characters like [Castor](/handbook/awakeners/castor/). However, it’s expensive because it costs D-Jewels, which are needed for Dreamshards and other key materials. Make sure you actually need this to clear higher difficulties before you start building it.