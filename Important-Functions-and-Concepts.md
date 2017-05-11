**Important Functions and Concepts**


**Important Variables:**

tiles - 2 dimensional vector containing each grid of the playing field

tailCords - 2 dimensional vector containing X and Y coordinates of each piece of the tail

headXPos & headYPos - The X and Y coordinates of the head piece. 

foodXPos & foodYPos - The X and Y coordinates of the food item. 


**Functions:**

centerString - Receives a string and a text field size and then outputs it with left and right spaces to center it.

updateTail -  Updates the tail vector in order to create the illusion of it following the head. Adds a new element to the tailCords vector with the same position as the head. Then removes the first element if the score has not increased.

input - Checks for W/A/S/D key presses & changes a direction variable to indicate desired movement.

logic - Checks with a direction variable and updates the coordinates for the head position variable.

displayMap - Displays the game screen one grid piece at a time, checking to see if a head,tail, or food icon should be displayed, includes a border around the playing field.

startingScreen - Displays the screen and waits to start the game until the enter key is pressed.

tailFoodCheck - Looks through the tailCords vector and returns a true boolean value if any of them are on the same coordinate as a food item. Used in the randomFoodGenerator function.

randomFoodGenerator - Sets the food item coordinates to a random position as long as it’s not on the tail or head.

randomHeadGenerator - Sets a random coordinate for the head piece. Used at the start of a game instance.

randomDirectionGenerator - Sets the direction to a random direction. Used at the start of a game instance.

gameOverScreen - Displays the game over message along with the current score and highest score. Waits for an enter key press to start the game over.


**Main Function -** Can be split into 3 parts:

Initial Setup - Sets up the map size & displays the starting screen

Primary Loop - After the initial setup, this repeats as long as the program is running.

Game instance Loop - Nested in primary loop, each loop is an frame displayed (approx. 10fps)

- Updates the tail vector

- Displays an updated screen.

- Detects key input and process it.

- Checks for collision & triggers “game over.


**Other Concepts:**

“Windows.h” - Used to control sound effects(Beep()), console text color changes (SetConsoleTextAttribute()), and clearing the console(system(“CLS”)).

<sstream> - Used to convert integer values to string. (required for centerString function)

enum - Direction value is stored in a custom enumerication type.
