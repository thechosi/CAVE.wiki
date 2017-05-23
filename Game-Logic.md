# Controls:

Use a Fly-Stick Simulation: W-Forward, S-Backwards, A-Left, D-Right, Y-Up, X-Down, U,H,J,K,N,M-Rotation

Select a brick with "space". After placing the brick in the correct angle (+/- 30°) you can change the player with "o".

If tower falls while your turn your score increases.

You can change number of players in DynamicTower Object.

# Scripts:
Script InteractableItem:
Collision detection of bricks with ground. If one brick except the first row and the brick youo selected touches the ground you lose.

Script TopBlockPlacer:
Calculates the angle of you placed brick. Only in correct angle you can change Player (+/- 30°).

Script TowerInteractivity:
- Function select(): selects the first brick you want to select and highlights it with green colour. You can´t choose another one.
- Function deselect(): deselects the selected brick. Only called when changing the player.
- Function changeRow(): changes the row of the selected brick to the top one. If the top row has already 3 bricks it adds one Row to the tower.
- Function NrOfPlayers(): returns number of players.

