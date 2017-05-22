# Controls:
Select a brick with "space". After placing the brick in the correct angle (+/- 30°) you can change the player with "o".

If tower falls while your turn your score increases.

You can change number of players in DynamicTower Object.

# Scripts:
Script InteractableItem:
Collision detection of bricks with ground. If one brick (except first row) touches the ground you lose.

Script TopBlockPlacer:
Calculates the angle of you placed brick. Only in correct angle you can change Player (+/- 30°).