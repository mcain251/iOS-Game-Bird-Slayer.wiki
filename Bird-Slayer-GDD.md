## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The goal of this game is simple. You are a living, breathing, moving stature. Dodge the poo-projectiles the birds drop your way. Shoot back at them to kill them to gain points or to destroy the projectiles.

#### Gameplay Mechanics
As you earn score, you also earn points. At certain point intervals, you can choose to upgrade certain capabilities. Use these capabilities to earn a greater score. Upon death, your score is recorded and progress is reset. Play again to try to get a higher score.

Another possibility is 

Upgrades include: health up, speed up, bullet speed up, fire rate up.
Possible upgrades include: bullet damage up, spread, new weapons, health regeneration, shield.

Enemy types include: normal bird with vertical projectile, smart bird with aimed projectile, large bird with more health and larger projectile.
Possible enemy types include: bird with exploding egg projectile (blast damage), bird with acid projectile (stays on ground for short amount of time), small fast bird that is worth a lot of points, swooping bird that attacks player.

#### Level Design
There is only one endless level. It consists of a park with layered scenery. 

[Back to top ^](#)

---

### Technical

#### Scenes
* There will only be one scene that encompasses the gameplay with objects representing UI. A main menu scene may be added later

#### Controls/Input
If the user touches the left side of the screen, he/she can move their finger left and right to move the character, much like a virtual joystick. If the user touches the right side of the screen, he/she can move their finger left and right to aim the gun. As long as their is a touch on the right side of the screen, the gun will fire automatically.

Once the player reaches a certain number of points, an upgrade menu appears. The player can touch one of the categories to upgrade it one level.

#### Classes/SKS
* Classes
  * a Bird class is needed to store individual characteristics of various birds
  * a Hero class may be required to define actions
* SKS
  * GameScene.sks - the scene that combines gameplay elements
  * Bird.sks - defines the birds' appearance and physical properties
  * Poo.sks - defines the poo-projectiles' appearance and physical properties
  * Hero.sks - defines the hero's appearance and physical properties
  * Bullet.sks - defines the bullets' appearance and physical properties
  * UpgradeScreen.sks - defines the appearance and objects relating to the upgrade screen
  * Tutorial.sks - defines the appearance of the control tutorial
  * MainMenu.sks (optional) - intro scene that has a play button

[Back to top ^](#)

---

### MVP Milestones

#### Day 1
_core mechanics_
* make controls
* design basic objects
* design basic hero and enemy functionality
* add scoring

#### Day 2
_game-feel polish_
* integrate upgrades
* balance score
* add different enemies
* add difficulty scaling

#### Day 3
_aesthetics_
* make art assets
* make animations
* integrate art
(actual - add different enemies and add difficulty scaling on top of aesthetics)

[Back to top ^](#)