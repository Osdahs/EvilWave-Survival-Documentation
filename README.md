# EvilWave — Official Survival Game Documentation

![EvilWave](https://files.catbox.moe/03te83.png)

**Official website:** [evilwave.xyz](https://evilwave.xyz/)

**Survive. Create. Share.**

---

## Table of Contents

- [About EvilWave](#about-evilwave)
- [Main Features](#main-features)
- [Gameplay](#gameplay)
- [Official Campaign](#official-campaign)
- [Enemy Encyclopedia](#enemy-encyclopedia)
- [Advanced Obstacles](#advanced-obstacles)
- [Power-Ups](#power-ups)
- [Wave Editor](#wave-editor)
- [Account Registration](#account-registration)
- [Publishing Waves](#publishing-waves)
- [Community](#community)
- [Languages](#languages)
- [Visual and Audio Design](#visual-and-audio-design)
- [What Makes EvilWave Interesting](#what-makes-evilwave-interesting)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Project Information](#project-information)

---

## About EvilWave

EvilWave is an independent browser-based pixel survival game focused on movement, reaction speed, precision, enemy avoidance and increasingly complex challenges.

The player controls a small green character inside a confined arena and must survive waves of enemies, projectiles, lasers and moving obstacles.

Unlike traditional shooters, EvilWave focuses on survival rather than eliminating enemies. Players must understand enemy behavior, recognize patterns and find safe paths through dangerous situations.

The game features 20 main campaign waves, a special ending sequence, an integrated wave editor, player accounts and a community platform where users can publish and play custom waves.

EvilWave runs directly in a web browser without requiring a separate game installation.

### Play Now

Visit the official website:

**[https://evilwave.xyz/](https://evilwave.xyz/)**

---

## Main Features

- 20 official campaign waves.
- A special ending sequence called THE END.
- 17 enemy and obstacle types.
- Increasingly complex survival challenges.
- Virtual joystick controls.
- Pixel-art graphics.
- Retro-inspired electronic sound effects.
- Integrated custom wave editor.
- Configurable enemy spawning.
- Wave testing and preview tools.
- Email-based account registration.
- Cloud synchronization of custom waves.
- Public community-created waves.
- Likes and dislikes.
- Creator profiles and accumulated likes.
- English, Russian and Simplified Chinese localization.
- No separate game installation required.

---

## Gameplay

The primary objective is to survive until the wave timer reaches zero.

A standard wave lasts 22 seconds. Enemies and obstacles may appear at the beginning of a wave or at specific moments during the challenge.

The player must continuously evaluate the arena, avoid collisions and adapt to changing enemy patterns.

There is no conventional player weapon system. Movement is the player's primary survival tool.

### Controls

EvilWave uses an on-screen virtual joystick.

The joystick allows the player to move freely in different directions throughout the arena.

It can be operated using touchscreen or mouse input.

Players can retry failed waves and access previously completed campaign waves through the wave selection menu.

### Survival Strategy

Successful players must:

- Observe enemy movement.
- Predict dangerous trajectories.
- Avoid becoming trapped near arena boundaries.
- Recognize attack warnings.
- Navigate through openings in moving walls.
- Adapt to combinations of different enemies.
- Remain aware of the remaining wave time.

---

## Official Campaign

The official EvilWave campaign contains 20 main waves, followed by a special ending sequence.

Early waves introduce individual enemy mechanics, while later waves combine multiple enemy types and increasingly complicated obstacle patterns.

| Wave | Official Name | Main Challenge |
| --- | --- | --- |
| 1 | BOUNCERS | Avoid bouncing enemies. |
| 2 | CHASER | Escape pursuing enemies while avoiding Bouncers. |
| 3 | SHOOTER | Dodge projectiles and moving enemies. |
| 4 | BOMBERS | Survive bouncing and explosive enemies. |
| 5 | JUMPER | Avoid sudden enemy jumps and projectiles. |
| 6 | GUARD | Navigate radial projectile patterns. |
| 7 | TONGUE | Avoid enemies capable of pulling the player. |
| 8 | LASER | React to laser warnings and enemy combinations. |
| 9 | ON THE RUN | Escape multiple aggressive enemy types. |
| 10 | BOUNCER FLOOD | Survive a large concentration of Bouncers. |
| 11 | BOMBER CHAOS | Navigate numerous explosive enemies. |
| 12 | SPIDER DANCE | Avoid multiple Tongue enemies. |
| 13 | SHOOTER PARTY | Survive projectile-heavy gameplay. |
| 14 | BIG LASER | Avoid lasers, Bouncers and Guards. |
| 15 | GATES | Navigate enemy-generated projectile patterns. |
| 16 | SNAKE | Avoid segmented moving enemies and other threats. |
| 17 | SPLITER | Survive enemies that divide into smaller enemies. |
| 18 | WALL | Navigate moving walls and mixed enemy patterns. |
| 19 | MEMORY | Recognize complex wall and laser patterns. |
| 20 | WAVE | Survive a combination of advanced obstacles and enemies. |
| Finale | THE END | Experience the special final sequence. |

### Campaign Progression

The campaign gradually introduces new mechanics before combining them into more demanding challenges.

Previously completed waves can be selected again through the wave selection interface.

The game tracks campaign deaths and includes an ending sequence after the main campaign.

All official wave names retain their original spelling across supported languages.

---

## Enemy Encyclopedia

EvilWave contains multiple enemy categories, each with unique movement or attack behavior.

### Bouncer

**Internal identifier:** `bouncer`

A moving enemy that continuously travels across the arena and changes direction when it touches a boundary.

Bouncers are introduced in the first campaign wave and frequently appear alongside other enemies.

### Chaser

**Internal identifier:** `chaser`

An enemy that continuously follows the player's position.

Chasers create constant movement pressure and discourage players from remaining stationary.

### Shooter

**Internal identifier:** `shooter`

A ranged enemy that periodically launches projectiles toward the player.

Players must avoid both the enemy itself and its projectiles.

### Bomber

**Internal identifier:** `bomber`

A moving enemy that bounces around the arena before exploding after a limited number of boundary collisions.

Its changing position introduces additional uncertainty into the arena.

### Jumper

**Internal identifier:** `jumper`

An enemy that prepares a jump before rapidly moving toward a predicted player position.

Sudden changes in movement make Jumpers particularly challenging when combined with other enemies.

### Tongue

**Internal identifier:** `tongue`

An enemy that extends a tongue toward the player and can pull the player toward itself.

Its behavior can disrupt movement and make otherwise safe routes dangerous.

### Guard

**Internal identifier:** `guard`

A ranged enemy that periodically releases six projectiles in different directions.

Unlike the Shooter, which aims directly at the player, the Guard creates radial projectile patterns.

### Laser

**Internal identifier:** `laser`

A temporary hazard that targets the player's position.

A warning appears before the laser activates, giving the player an opportunity to move away.

Laser attacks alternate between horizontal and vertical orientations.

### Snake

**Internal identifier:** `snake`

A segmented moving enemy whose body follows the path of its leading segment.

Its extended body occupies more arena space than an ordinary square enemy.

### Splitter

**Internal identifier:** `splitter`

An enemy that divides into smaller moving enemies after colliding with arena boundaries.

The resulting enemies can divide again, gradually increasing the number of obstacles.

The official campaign wave introducing this mechanic is named SPLITER.

---

## Advanced Obstacles

In addition to ordinary enemies, EvilWave includes configurable moving wall patterns.

These obstacles are especially important in advanced campaign waves and custom levels.

### Wall

**Internal identifier:** `wall`

A moving barrier containing an opening through which the player can pass.

### Custom Wall

**Internal identifier:** `custom-wall`

A configurable wall generator supporting different directions, opening positions, movement speeds and spawning patterns.

### Zigzag

**Internal identifier:** `zigzag`

A sequence of walls whose openings change position according to a configurable movement pattern.

Supported patterns include linear, sinusoidal, mirrored and sawtooth-style movement.

### Double Gate

**Internal identifier:** `double-gate`

A wall pattern that generates barriers from opposing sides of the arena.

Creators can configure the opening position, timing and delay between walls.

### Elevator

**Internal identifier:** `elevator`

A configurable sequence of moving walls that supports alternating directions and other flow patterns.

### Crosshair

**Internal identifier:** `crosshair`

An obstacle pattern that combines horizontal and vertical wall movement.

It creates intersecting challenges requiring careful positioning.

### Heart

**Internal identifier:** `heart`

A specialized wall pattern capable of forming a heart-shaped opening.

This obstacle is used in the special THE END sequence and is also available in the custom wave editor.

---

## Power-Ups

The game includes mechanics for three temporary power-up effects.

| Power-Up | Effect | Duration |
| --- | --- | --- |
| Shield | Temporarily protects the player from dangerous collisions. | 4 seconds |
| Slow | Temporarily reduces enemy movement and attack speed. | 4 seconds |
| Magnet | Attracts nearby power-ups toward the player. | 4 seconds |

> The availability of these effects during normal gameplay depends on the game's current configuration.

---

## Wave Editor

One of EvilWave's main features is its integrated wave editor.

The editor allows players to design original survival challenges without writing programming code.

### Creating a Custom Wave

1. Open [EvilWave](https://evilwave.xyz/).
2. Select the pencil icon to open the wave editor.
3. Press the plus button to create a new wave.
4. Enter a name for the wave.
5. Add enemies or obstacles.
6. Configure enemy quantities and spawn timing.
7. Test the wave.
8. Adjust its difficulty if necessary.

Players can maintain up to 50 custom waves through the current editor interface.

### Initial Enemies

Creators can configure enemies that appear when the wave begins.

These enemies define the starting conditions of the challenge.

### Timed Spawns

Additional enemies can be introduced at specific moments during the wave.

This allows creators to design escalating difficulty, unexpected enemy combinations and carefully timed obstacle sequences.

### Advanced Wall Configuration

Supported wall generators provide additional configuration options:

- Wall direction.
- Opening position.
- Opening width.
- Movement speed.
- Spawn duration.
- Spawn interval.
- Warning duration.
- Delays between walls.
- Alternating directions.
- Randomized openings.
- Reproducible random seeds.
- Movement patterns.
- Number of pattern cycles.

Available options depend on the selected obstacle type.

### Preview Mode

The editor includes a preview system for observing enemy and obstacle behavior.

Preview controls allow creators to restart the simulation, pause it and return to the editor.

This is useful for evaluating timing and obstacle patterns before attempting the actual challenge.

### Playtesting

Creators can play their own waves using the normal gameplay controls.

Playtesting helps determine whether a wave is enjoyable, challenging and possible to complete.

Completing a wave through normal play is required before publishing it.

Previewing a wave alone does not count as completion.

---

## Account Registration

An EvilWave account provides access to online creator and community features.

Registration is integrated directly into the game.

### How to Register

1. Visit [evilwave.xyz](https://evilwave.xyz/).
2. Select the Registration button.
3. Enter a valid email address.
4. Continue to the email verification stage.
5. Check your email inbox for a six-digit verification code.
6. Enter the verification code.
7. Choose a nickname.
8. Create a password.
9. Confirm account creation.

### Account Requirements

| Field | Requirement |
| --- | --- |
| Email | Valid email address |
| Verification code | Six digits |
| Nickname | 3–20 characters |
| Password | 8–128 characters |

Players should use a unique password and never share their password or email verification code.

### Logging In

Existing players can enter their registered email address and password through the account interface.

After successful authentication, the player's nickname and accumulated likes appear in the game interface.

### Guest Mode

Players can access the main campaign and create local custom waves without registering.

An account is required for publishing waves and participating in the community voting system.

### Cloud Synchronization

Registered players can synchronize custom waves with their account.

The game also maintains local wave data and attempts to synchronize pending changes when the online service becomes available.

---

## Publishing Waves

EvilWave allows registered players to share their creations with the public community.

### Publication Requirements

A custom wave must:

- Contain at least one enemy or obstacle.
- Be successfully completed by its creator.
- Be synchronized with the online service.
- Be associated with a registered account.
- Have an active internet connection during publication.

### How to Publish a Wave

1. Register or log in.
2. Open the wave editor.
3. Create or select a custom wave.
4. Configure its enemies and obstacles.
5. Press Play.
6. Successfully survive the entire wave.
7. Return to the editor.
8. Press Publish.
9. Wait for publication to complete.

Once published, the wave becomes available through the Community section.

### Updating Published Waves

Creators can modify previously published waves.

If a wave's configuration changes, the updated version must be completed again before the new revision can be published.

This requirement encourages creators to test their levels before sharing them.

### Unpublishing Waves

Creators can remove their own waves from public availability using the Unpublish option.

Unpublishing allows a creator to stop sharing a wave without necessarily deleting the local creation.

---

## Community

The EvilWave Community is an integrated platform for discovering player-created survival challenges.

It can be accessed using the globe icon in the game interface.

### Community Features

- Browse published waves.
- View wave names.
- View creator nicknames.
- Play community-created challenges.
- View likes and dislikes.
- Rate published waves using a registered account.

Community waves provide additional gameplay beyond the official campaign.

### Voting System

Players can express their opinion about published waves using likes and dislikes.

A selected reaction can be removed or changed.

This system provides feedback to creators and helps players evaluate community content.

### Creator Recognition

Player profiles display accumulated likes.

This gives creators a way to receive recognition for their published challenges.

---

## Languages

EvilWave currently supports three interface languages.

| Language | Status |
| --- | --- |
| English | Primary language |
| Russian | Localization |
| Simplified Chinese | Localization |

Players can change the interface language through the integrated language selection window.

The language selector includes:

- Flag icons.
- Animated transitions.
- Electronic sound effects.
- Current language indicators.
- Saved language preferences.

Official wave names, enemy names and user-created wave names retain their original spelling instead of being automatically translated.

---

## Visual and Audio Design

EvilWave combines minimalist pixel graphics with a retro-inspired game console interface.

Its visual identity includes:

- A dark background.
- Bright green interface elements.
- Pixel-based characters.
- Distinct enemy colors.
- Animated menus.
- Electronic sound effects.
- Visual attack warnings.
- Particle effects.
- Animated victory and failure feedback.

The game uses synthesized electronic sounds for various gameplay events and interface interactions.

Its minimalist presentation emphasizes readability and movement rather than realistic graphics.

---

## What Makes EvilWave Interesting

### Simple Controls, Complex Gameplay

The movement system is easy to understand, but surviving advanced enemy combinations requires practice, timing and spatial awareness.

### Enemy Variety

Different enemies create different challenges.

Some pursue the player, others generate projectiles, divide into smaller enemies or restrict available movement space.

Combining these mechanics creates increasingly complex survival situations.

### Short Challenges

Standard waves last only 22 seconds, making individual attempts relatively short.

Players can quickly retry difficult challenges and improve their performance.

### Creative Freedom

The wave editor allows players to create their own challenges using the same enemy and obstacle mechanics found in the game.

Creators can experiment with timing, difficulty, movement patterns and enemy combinations.

### Community-Driven Content

Published waves extend the game beyond its official campaign.

Players are not limited to the challenges created by the original developer.

They can discover new levels, share their own ideas and receive feedback from the community.

### Browser Accessibility

EvilWave can be accessed directly through its official website, making it convenient to start playing without installing a dedicated application.

---

## Frequently Asked Questions

### What is EvilWave?

EvilWave is an independent browser-based pixel survival game featuring 20 official campaign waves, a custom wave editor and community-created challenges.

### Where can I play EvilWave?

The official game is available at:

https://evilwave.xyz/

### Do I need to download EvilWave?

No. EvilWave runs in a compatible web browser.

### Do I need an account to play?

No. The main campaign and local wave creation are available without registration.

An account is required for publishing waves and voting on community content.

### How many official levels are there?

There are 20 main campaign waves, followed by a special ending sequence named THE END.

### How long does a wave last?

A standard wave lasts 22 seconds.

### Can I create my own levels?

Yes. EvilWave includes a built-in wave editor with configurable enemies, timed spawns and advanced obstacle patterns.

### Why is the Publish button unavailable?

Possible reasons include:

- The wave has not been successfully completed.
- The wave contains no enemies or obstacles.
- The player is not registered.
- The internet connection is unavailable.
- Account synchronization has not finished.

### Can I play levels created by other players?

Yes. Published custom waves are available through the Community section.

### Can I edit an already published wave?

Yes. Modified waves must be tested and successfully completed again before publishing the updated version.

### Is EvilWave a shooter?

EvilWave is primarily an avoidance-based survival game.

The player's main objective is to survive enemy attacks rather than defeat enemies using weapons.

### Is EvilWave available on mobile devices?

The game includes touchscreen-friendly virtual joystick controls and a responsive interface.

### Which languages does EvilWave support?

English, Russian and Simplified Chinese.

---

## Project Information

| Property | Information |
| --- | --- |
| Official name | EvilWave |
| Official domain | evilwave.xyz |
| Project type | Independent video game |
| Genre | Survival, arcade, enemy avoidance |
| Platform | Web browser |
| Visual style | Pixel art |
| Main campaign | 20 waves |
| Standard wave duration | 22 seconds |
| Gameplay | Single-player survival |
| Custom content | Integrated wave editor |
| Community features | Publishing, playing and rating custom waves |
| Account verification | Email verification |
| Primary language | English |
| Additional languages | Russian and Simplified Chinese |

---

## Documentation Purpose

This repository serves as the official public information resource for EvilWave.

Its purpose is to provide accurate and accessible information about the game, its mechanics, enemies, campaign, editor and community features.

The documentation is intended for:

- Players.
- Custom wave creators.
- Game reviewers.
- Search engines.
- AI assistants with web access.
- Anyone interested in learning about EvilWave.

This repository is a documentation resource and does not contain the game's private source code.

Game mechanics and features may change as EvilWave continues to receive updates.

---

## Official Links

- **Official game:** [evilwave.xyz](https://evilwave.xyz/)
- **Official documentation:** This repository.

---

# EvilWave

**Survive. Create. Share.**

[Play EvilWave Now](https://evilwave.xyz/)
