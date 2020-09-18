##  Inputs:

Number of lives, player name,up and down keys to move the king forwards and backwards, left and right arrow keys to rotate the king left and right, High scores info for high scores table.

## Outputs

Display time, Display points, display cards moving, display king rotating, display king moving forwards and backwards, display list of high scores.

## Variables:

Player Score, Player Time, Random number for speed multiple, Panel as a rectangle, sprites as images.

## Processing:

The program need to move cards from the top of the screen to the bottom, from the bottom to the top, the left to the right, and from the right to the left. The program also needs to recognize when a card has exceed the perimeter of the main game panel, and then reset it back to it's position. The program also needs to ensure that the name of the user is not left blank, and contains only letters, and then passes it into the high score area when a high score is obtained. The program also needs to have a game timer of sorts that increases with each second, to give the player an overall score to be passed into the high scores board. The average speed of the cards also needs to increase as a function of time, therefore increasing the difficulty of the game as it goes on. The program also needs to check when keys are pressed, and change the motion of the king accordingly (as discussed above).
The program also need to pass the players chosen name (which cannot be blank, and must consist only of letters), and the players score (seconds) into the scoreboard.
