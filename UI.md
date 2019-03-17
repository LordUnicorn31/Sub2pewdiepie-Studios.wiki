# User Interface

Workflow of scenes

//foto

## Explanation of scenes

**Capcom intro**: The company intro to the game. Shows the logo of the company.

**Main Screen**:

Starts with an animation of the game's logo. You need to press Start, and then it shows a menu with the following options: 
* Game starts: Brings you to the "Choose fighter scene"
* V.S. Battle: Brings you to the "Choose fighter 2player scene"
* Option mode: Brings you to the "Options scene"
**Option menu**:

Shows the following options:
* Difficulty of Single Player mode (from 0 to 7)
* Time limit (Y/N)
* Control display of both playable controllers
* Stereo (Stereo / Monaural)
* Music test (The player can access to the music contents)
* S.E. Test (The player can acces to the sfx contents)

The player returns to the main scene pressing Start button

**Game start**:

It shows the world map and all the characters the player has unlocked. When the player selects a character, a sprite of a plane "travels" from the character's country to another one (randomized).

If the player has returned from a fight he has won, a red cross sprite is added on the enemy's flag.
**In Game (single player mode)**:

The action scene. It starts with a little animation of two sprites followed one after the other ("Ready", and "Fight").

The scene displays:
* Two players (One can be controlled by the player, the other one is controlled by the IA).
* Two life bars with the according character's name. 
* A little sprite that shows the letters "K.O" is displayed between the life bars.
* The score the player has earned from the fights before
* The missing time to finish the fight

It ends with a "You Win" animation if the player wins the fight, a "You Lose" animation if the AI loses and a "Time Out" if the missing time equals zero. In that case, the player with more life wins.

**Win/Defeat phrase**

It displays the front sprites of both character that fought in the scene before. If the player has won, it displays the player's character win word. Else, it displays the AI controlled one.

**Continue?**

It displays the player's character front sprite with a descending number in front. If the player doesn't press "Start" in the following time, it takes the player's name (3 characters) and returns the player to the Rankings scene. Else, it returns the player to the "Game Start" scene.

**Bonus scene**

It appears between fights. It displays
* A rock/car to be destroyed by the player
* The player
* The missing time on the top

Once the missing time equals zero, the player is returned to the "Game Start" scene

**Ending Scene**

It displays the animation of the player's character. It's a cutscene with a centered video and text at the bottom.

Once finished, it returns the player to the "Main Menu" scene.

