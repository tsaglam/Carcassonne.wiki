This project implements Carcassonne as an open-source platform-independent computer game that supports up to five players simultaneously with a shared-screen multiplayer mode, where any player can also be controlled by the computer. It stays true to Carcassonne's original look and gameplay while making some changes, such as new tiles and minor tweaks to the emblems. It currently contains the complete main game, some tiles from extensions, and some completely new functionalities.

### Differences to the board game
These are the differences when comparing this project's gameplay to the original board game:
* When two players share a castle, street, or field, the points are halved and not shared.
* Points are counted per castle or street element, not tile.
* Emblems appear on slightly different tiles to give some incentive for larger castles.
* New tiles that do not exist in the original board game were added.
* "Cathedral" tiles are monasteries in castles, not some special tiles from an extension.
* Customization options allow gameplay that is even further astray from the original.

### UI Overview
- **Main UI:** The main UI shows both the tabletop, placed tiles, and meeples in a scrollable and zoomable view. Players can interact with the main UI to place tiles and meeples. The menu bar of the main UI contains three menus and some game stats. The _Game_ menu allows starting and aborting a new round, the _Options_ menu offers options for customizing the gameplay, and the _View_ menu allows zooming in and out. The game stats show the number of unplaced meeples for every player and the current score. Additionally, the game stats show the current size of the tile stack.
<p align="center">
<img width="800" alt="Screenshot 2021-02-03 at 12 30 04" src="https://user-images.githubusercontent.com/4396919/106741261-bf072a00-661b-11eb-98d9-702c641c7ffa.png">
</p>

- **Tile Placement UI:** This UI shows the tile the active player drew from the stack. It also allows rotating and skipping the placement of the tile. The tile is placed by clicking on the desired spot in the main UI.

<p align="center">
<img width="116" alt="Screenshot 2021-02-03 at 09 46 47" src="https://user-images.githubusercontent.com/4396919/106741289-c62e3800-661b-11eb-892e-6eea0a82c4e2.png">
<img width="115" alt="Screenshot 2021-02-03 at 09 46 59" src="https://user-images.githubusercontent.com/4396919/106741301-c9292880-661b-11eb-905e-4c2a95f80c0b.png">
</p>

- **Meeple Placement UI:** This UI shows the options for placing a meeple on a placed tile. Placement options that are impossible due to other placed meeples are grayed out. The UI also allows skipping the meeple placement whenever a player does not want to place a meeple. Meeples can also be placed by clicking the meeple preview in the main UI.
<p align="center">
<img width="133" alt="Screenshot 2021-02-03 at 09 47 44" src="https://user-images.githubusercontent.com/4396919/106741471-07bee300-661c-11eb-8936-79875bc48b09.png">
</p>

- **Post-Game Statistics:** This UI shows the players' final scores after the game. It also shows how many points stem from castles, roads, fields, and monasteries.
<p align="center">
<img width="567" alt="Screenshot 2021-02-03 at 12 46 19" src="https://user-images.githubusercontent.com/4396919/106742894-e9f27d80-661d-11eb-945c-87202d40083b.png">
</p>

### Customization Options
These options can be accessed in the _Options_ menu of the menu bar.
- **Number of players:** Determines how many players participate in the following new round (2-5 players).
- **Meeple Placement Rules:** Players can customize the rules regarding placing meeples.
    - Disable specific meeple types to prevent placing meeples on fields, roads, castles, or monasteries.
    - Allow direct placement on own patterns, meaning placing a meeple directly on castles/fields/roads on which the player already placed a meeple.
- **Player settings:** Enables changing the names and colors of the players.
- **AI Players:** Any player can be computer-controlled, so you can play against the computer or watch AI players compete with each other.
    - **Difficulty:** Easy, Moderate, or Hard. Hard places farmers earlier, while Easy sometimes picks a weaker move at random.
    - **AI Aesthetic:** Affects the shape in which AI players grow the landscape (Compass, Diamond, Round, or Rounded Square). The effect is most visible with only AI players and a bigger tile stack.
- **Grid Size:** Players can change the size of the grid. The grid can be seen as the tabletop, which constrains the placement of tiles. Large grids do not restrict the gameplay, while small grids allow special gameplay scenarios. How about a quick game on a 5x5 grid?
<p align="center">
<img width="695" alt="Screenshot 2021-02-03 at 09 49 50" src="https://user-images.githubusercontent.com/4396919/106743090-35a52700-661e-11eb-90e0-f3ca53713082.png">
</p>

- **Hand of Tiles:** Players can hold up to 5 tiles on their hands and choose which tile they want to place each turn. A new tile is still drawn after each turn. Skipping will skip the selected tile. This mechanic reduces the effect of luck in the gameplay and offers more room for strategy.
<p align="center"><img width="500" alt="hand of tiles" src="https://user-images.githubusercontent.com/4396919/89123550-949fad00-d4d0-11ea-8d6c-cf4e520359f4.png"></p>

- **Tile Distribution Customization:** Players can change the tile distribution and specify exactly how often each tile will be in the stack. Do you want to play without monasteries? Or with more castle tiles? Choose whatever distribution you like. Players can customize the tile stack size by choosing between a 1x, 2x, 3x, and 4x multiplier. This allows for really long rounds that properly utilize the large grid sizes.
<p align="center"><img width="800" alt="Screenshot 2021-02-03 at 09 49 28" src="https://user-images.githubusercontent.com/4396919/106743049-258d4780-661e-11eb-9088-f607e4f52c41.png"></p>

### Key Bindings
The following key bindings are available to make playing the game more convenient:
* **Zooming:** Zooming functionality can be found in the view menu (step-less and large steps), but zooming is also possible with the plus <kbd>+</kbd> and minus <kbd>-</kbd> keys (large steps) and through scrolling the mouse wheel while holding the <kbd>cmd</kbd>/<kbd>ctrl</kbd> key (small steps).
* **Centering the View:** The view can be centered by pressing the <kbd>cmd</kbd>/<kbd>ctrl</kbd> key.
* **Rotating Tiles:** Tiles can be rotated with the <kbd>←</kbd> and <kbd>→</kbd> arrow keys.
* **Selecting Tiles:** When playing with a hand of tiles, players can select tiles with the <kbd>↑</kbd> and <kbd>↓</kbd> arrow keys.
* **Skipping:** Placing a tile or meeple can be skipped with the <kbd>esc</kbd> key.

<p align="center">
<img width="500px" alt="the zoom slider in action" src="https://user-images.githubusercontent.com/4396919/81582960-f7414b00-93b0-11ea-9df5-bfafa1d56a80.gif">
</p>