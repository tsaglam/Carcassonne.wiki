## Design Decisions
TODO Java, Swing, Hardcoded vs. algorithms
## Architecture
The architecture of this project follows the model-view-controller pattern, with a state machine in the controller component.
### MVC
This project follows the model-view-controller pattern. The three components of this pattern are reflected in the package structure: [`model`](https://github.com/tsaglam/Carcassonne/tree/master/src/main/java/carcassonne/model), [`view`](https://github.com/tsaglam/Carcassonne/tree/master/src/main/java/carcassonne/view), and [`control`](https://github.com/tsaglam/Carcassonne/tree/master/src/main/java/carcassonne/control). There are two additional packages, that are not strictly related to one of the three components: [`settings`](https://github.com/tsaglam/Carcassonne/tree/master/src/main/java/carcassonne/settings), which contains all classes related to the in-game settings mechanism, and [`util`](https://github.com/tsaglam/Carcassonne/tree/master/src/main/java/carcassonne/util), which contains utility classes.

Following the brief summary of the MVC pattern by [Dhruv Gairola](https://stackoverflow.com/a/5217977), we can explain the control flow in this project as follows:

1. **The users interact with the view:** In this project, the users are the players that interact with the Carcassonne UI which consists of the `MainGUI` and other UI classes, such as the `PreviewUI` and the `PlacementUI`. The players place tiles and meeples on the grid. This interaction is relayed to the `MainController` as requests. 

2. **The controller asks the model to change its state:** All requests to the `MainController` are executed on the model. The most important model classes are the `Grid`, the `TileStack`, and the `Round`. The `Grid` is the main data structure and contains all the placed tiles. The `TileStack` contains all tiles that are not placed yet. The `Round` manages the player information and keeps track of the turns.

3. **The controller may also ask the view to change:** Some requests, such as placing a tile will lead to changes to the UI. This also includes resetting the UI between rounds.

4. **The model notifies the view when its state has changed:** In this project, this mainly concerns setting changes such as changed names or player colors. To achieve this, a lightweight **observer pattern** is used.

5. **The view asks the model for state:** This happens when the view is notified on changes of if the `MainController` passed model elements as results of requests.

Note that mouse and key listeners in Swing might be considered controller code, but in this project, they reside in the `view` packages as I find it more convenient that way.

### Controller State Machine
As previously mentioned, the `MainController` handles the requests made by the UI. However, depending on the state of the game these requests might need to be handled differently. Sometimes they even might need to be ignored. Therefore, I model the state of the controller with the **state pattern**. Thus, the `control.state` package contains the different states. As a consequence, the `MainController` delegates all requests to the current controller state.

<p align="center"> 
	<img alt="controller state machine diagram" src="https://app.lucidchart.com/publicSegments/view/1f3a44a3-8142-4ede-912e-b765c1e8ba1d/image.png" width="750">
</p>

## Package Guide
In the following I will discuss the main packages in detail, to give an overview on how the project is further structured.
### UI
TODO
### Model
TODO
### Control
TODO