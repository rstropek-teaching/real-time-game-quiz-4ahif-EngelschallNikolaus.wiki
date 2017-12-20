# Connector
Connector is, as one might already guess, the absolutely classic game "Connect Four", with the only difference that a player has to fulfill a line of a certain amount of discs that he or she can choose at the beginning of the game. (In other words: Connect Four with a variable length)

## Game Concept
The game is played by two players. At the beginning each player chooses username (no login though) and a color. The first player defines the length, which a player has to fulfill to win the game.

After that, the game field appears. The field is a grid which has a certain size that is either standardized depending on the amount of lines that have to be fulfilled or is also chosen by the player.
In that grid, the two players start to drop down their discs (which have the same color as the one chosen) into the grid alternating.

The game goes on until either the grid is fully filled so that no disc can be placed anymore (=draw) or one of the players has won the game by drawing a line (either diagonal, horizontal or vertical) with discs of his color that is as long as the parameter chosen at the beginning.

Example:<br>
![Example](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e9/Connect4.PNG/250px-Connect4.PNG)