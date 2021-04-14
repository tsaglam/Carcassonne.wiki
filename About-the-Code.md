## Design Decisions
This project is implemented in pure Java, the UI is implemented with [Swing](https://docs.oracle.com/en/java/javase/11/docs/api/java.desktop/javax/swing/package-summary.html). There are no external dependencies or APIs used in this project since this is a hobby project where I wanted to build everything from the ground up. Since I develop mostly on macOS, the UI looks best on that operating system. However, I am also optimizing a bit for Windows 10. The game is designed to be used with a mouse/touchpad and a keyboard. It has not been tested for touchscreen usage. The game supports resolutions up to 4k, with HighDPI being supported.

## Architecture
The architecture of this project follows the model-view-controller pattern, with a state machine in the controller component.
I wanted to build a project that has a clean structure, from the high-level architecture down to the code. Subsequentially code quality and documentation are very important to me.
### MVC
This project follows the model-view-controller pattern. With this very concise summary of the MVC pattern by [Dhruv Gairola](https://stackoverflow.com/a/5217977) in mind, we can explain the control flow in this project as follows:

1. **The users interact with the view:** In this project, the users are the players that interact with the Carcassonne UI which consists of the `MainGUI` and other UI classes, such as the `PreviewUI` and the `PlacementUI`. The players place tiles and meeples on the grid. This interaction is relayed to the `MainController` as requests. 

2. **The controller asks the model to change its state:** All requests to the `MainController` are executed on the model. The most important model classes are the `Grid`, the `TileStack`, and the `Round`. The `Grid` is the main data structure and contains all the placed tiles. The `TileStack` contains all tiles that are not placed yet. The `Round` manages the player information and keeps track of the turns.

3. **The controller may also ask the view to change:** Some requests, such as placing a tile will lead to changes to the UI. This also includes resetting the UI between rounds.

4. **The model notifies the view when its state has changed:** In this project, this mainly concerns setting changes such as changed names or player colors. To achieve this, a lightweight **observer pattern** is used. However, this is realized through the settings class which is realized as a central component that is separate from the model.

5. **The view asks the model for the state:** This happens when the view is notified on changes of if the `MainController` passed model elements as results of requests.

Note that the mouse and key listeners in Swing might be considered controller code. However, in this project, they reside in the `view` packages as it is more convenient to group them with the correlating UI components.

<p align="center"> 
	<img alt="mvc component interaction" src="https://app.lucidchart.com/publicSegments/view/3b382c15-817b-40f3-95d5-e5b0a670d453/image.png" width="1000">
</p>

### Controller State Machine
As previously mentioned, the `MainController` handles the requests made by the UI. However, depending on the state of the game these requests might need to be handled differently. Sometimes they even might need to be ignored. Therefore, I model the state of the controller with the **state pattern**. Thus, the `control.state` package contains the different states:
* **Idle**: No round is started. This is the start-up state.
* **Placing**: A player is in the process of placing a tile.
* **Manning**: A player is in the process of placing a meeple on his placed tile.
* **Game Over**: The game is over (aborted or ended) and the game statistics are shown.

The `MainController` tracks one of these states as the current one and delegates all requests to that controller state. Some requests that are delegated will lead to state changes. These state transitions are depicted in the following diagram:

<p align="center"> 
	<img alt="controller state machine diagram" src="https://app.lucidchart.com/publicSegments/view/1f3a44a3-8142-4ede-912e-b765c1e8ba1d/image.png" width="700">
</p>

## Tile Encoding: Hardcoding vs. Algorithmic Calculations
Early on I considered how much information I wanted to hardcode into the game. Hardcoding all the information in a static data structure seemed not that elegant to me, that's why I decided to hard code as little information as possible into the game. I supply a very simple terrain structure for each tile and how often it is used in a default tile stack. Everything else is derived algorithmically.

<p align="center"> 
	<img alt="tile terrain information encoding" src="https://app.lucidchart.com/publicSegments/view/81a0dd11-fb90-44cd-820f-a6ee663fd3f1/image.png" width="750">
</p>

See the example in the figure above. As for every tile, it is divided into 9 tile zones. For each zone, a terrain type (`CASTLE`, `ROAD`, `MONASTERY`, `FIELDS`, or `OTHER`) is encoded. This specific tile occurs 3 times in the default stack. This means the only information that is hardcoded for this tile is one integer and 9 enumerals.

From this terrain information, we derive all other required information. This includes the checks for the rules and gameplay constraints. For example:

* **Meeple spots**:  On which zones of a tile meeple can be placed depends on the terrain of the zones
* **Emblems**: Whether a tile has an emblem is based on how many zones, on a tile have castle terrain
* **Tile rotation**: The terrain information of a rotated tile is calculated from the original terrain information
* **Tile placement**: Whether a tile can be placed depends on the terrain of the interfacing zones of the tile to place and the neighboring tiles of the grid spot
* **Multi-tile grid patterns**: These grid patterns, such as castle structures, road networks, and fields, are built recursively based on the tiles on the grid and the correlating terrain information
	* **Inter-tile connections**: Whether two zones on a tile are connected (e.g. does the road in the example above connect from the west to the east?) is crucial for grid patterns, especially for field connections it is not trivial to derive that information from the terrain information
* **Meeple placement**: Whether a meeple can be placed depends on the meeple spots and if the spot is part of an occupied grid pattern


## Package Guide
The three MVC components are reflected in the package structure: [`model`](https://github.com/tsaglam/Carcassonne/tree/master/src/main/java/carcassonne/model), [`view`](https://github.com/tsaglam/Carcassonne/tree/master/src/main/java/carcassonne/view), and [`control`](https://github.com/tsaglam/Carcassonne/tree/master/src/main/java/carcassonne/control). There are two additional packages, that are not strictly related to one of the three components: [`settings`](https://github.com/tsaglam/Carcassonne/tree/master/src/main/java/carcassonne/settings), which contains all classes related to the in-game settings mechanism, and [`util`](https://github.com/tsaglam/Carcassonne/tree/master/src/main/java/carcassonne/util), which contains utility classes. In the following, we explain these packages in greater detail.
### Model
The `model` package contains three subpackages:

* `grid` contains the grid data structures and the types for the different multi-tile grid patterns.
* `terrain` contains the types regarding the terrain representation as discussed earlier in the tile encoding section. This includes the potential spots for meeple placement.
* `tile` contains the tile representation and tile-related tiles like the tile stack and tile distribution type.
Additionally, the `model` package directly contains the three high-level model types: `Round`, `Player`, and `Meeple`.
### View
The `view` package contains five subpackages:

* `main` contains everything regarding the main UI except the menu bar. The main UI depicts the grid and the meeples in a zoomable and scrollable view.
* `menubar` contains the types for the menu bar and its menus
* `secondary` contains the small sub UIs for rotating tiles and placing meeples, which are still essential for the gameplay
* `tertiary` contains all other, non-essential, UI classes like the tile distribution UI, the post-game statistics UI, and the player settings UI
* `util` contains a variety of UI utility classes
### Control
As previously mentioned, the `control` package has only one subpackage, named `states` which contains the abstract superclass for the concrete states and the concrete states themselves.
### Util
The `util` package contains utility classes regarding image manipulation and performance that are somewhat disconnected from the MVC package structure.
### Settings
The `settings` package contains the game settings, which is a central component of the system that is used by all other components.
