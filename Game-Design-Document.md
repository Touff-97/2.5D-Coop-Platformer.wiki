## Game Design Document

*Placeholder* is a 2.5D, coop-platformer game inspired by:
* [Fireboy and Watergirl](https://www.wikidata.org/wiki/Q71376572)
* [Lego videogames](https://es.wikipedia.org/wiki/Lego_Indiana_Jones:_The_Original_Adventures)
* [Platformer's](https://es.wikipedia.org/wiki/Videojuego_de_plataformas)
* [Metroidvania's](https://es.wikipedia.org/wiki/Metroidvania)

***

### Player Characters

***

- [ ] Player 1: *Placeholder*
    - [ ] Shorter in height
    - [ ] Stronger jump
    - [ ] Can wall-jump
    - [ ] Kicks stuff

Player 2: *Placeholder*
* Taller in height
* Struggles to jump
* Can carry heavy loads
* Vaults up obstacles

***

### Controls

***

#### Controller Scheme
* Start button - Join and connect
* Left Stick Left - Move left
* Left Stick Right - Move right
* A button - Jump
* B button - Action
* X button - Save
* Y button - Switch

#### Keyboard Scheme - Player 1
* Space bar - Join and connect
* A key - Move left
* D key - Move tight
* W key - Jump
* E key - Action
* Q key - Save
* F key - Switch

#### Keyboard Scheme - Player 2
* Enter - Join and connect
* Left arrow - Move left
* Right arrow - Move tight
* Up arrow - Jump
* Shift key - Action
* 0 numpad - Save
* Control key - Switch

***

### Scene Elements

***

Two player characters controlled by a single person (by switching between them) or two people (one each)

Platforms that form the level, static, moving, one-way...

Camera that stays in between both characters, or favours the active players

Collectibles:

* Coins, all throughout, grab all to 100% the level
* Tokens, ceramic collage pieces, a set number in each stage
* Paper Boats, hidden pieces, one or more per level
* Monument piece, the goal piece to collect per level

Player GUI, player icon, name and coin tracker

Collectibles GUI, token, paper boats and monument pieces trackers

Main Menu

Settings Menu

Pause menu

Win menu

***

### Scoring

***

To 100% a level you'll have to collect the collectibles dropped throughout the levels.

* Coins, 250-1.000 point
* Tokens, 2.500 points
* Paper boats, 5.000 points
* Monument piece, 10.000 points

***

### Saving/Loading

***

When the game is loaded, try to load from a checkpoint tracker.

When the game is closed, save any collectibles gained and checkpoint position.

***

### Sounds

***

Queue sounds for:
* Background music loop per level
* Collect sound per collectible
* On button pressed sounds per action
* Level 100% clear sound
* Transition sound
* Menu button sound, pressed, hover

***

### Animations

***

Player animations, jumping, falling, wall-sliding, walking, idle...