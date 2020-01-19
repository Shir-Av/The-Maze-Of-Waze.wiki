**MyGameGUI**

This class represents a Graphical User Interface - GUI of the game. In this class the manual game scenario is realized. This class uses a "server" (jar file) named GameServer, which we perform in-game operations.

**This class mathods are:**

- public void initGUI() - This method creates the game window according to the minimum and maximum range of X Y.

- void initFruits() - Import the fruit information from the server, add to the array we created and sort the list from biggest to lowest fruit value.

- void initRobots() - Imports the information about the robots from the server and creates a new robot and adds to the list of robots we created.

- void scoreAndTimer() - This method imports the result information and the number of moves from the server during the game run and displays it in the game window.

-  void gameMode (int mode) - This method receives from the user the stage of the game he wants to play and adjusts the type of game to manual or automatic According to the player's choice.

- void start_manual_game(int level) - This function calls the function "set_manual_game" which starts the game and then runs the game run on the server and runs the Tread.

- void set_manual_game(int level) - This method draws the graph stage chosen by the player and calls the function  drawFruits() to initialize the fruits.
In addition, the function reads from the server the amount of robots for that stage and asks the user to place the robots in a prime location of their choice.
At the end ,the function draws the robots in the player's selected location.

- int robotPressed() - As long as the game runs this function checks which robot is clicked by comparing the mouse click position to the location of the existing robots in our array list.

- Object[] checkNeighbors (int robSrc) - Given a source node, the function will return a list of all the destination nodes  that the source reaches- Neighbors.

- void drawGraph(DGraph g) - This method draws the nodes and edges of the selected stage according to the server data, in addition the function draws the result and time remaining as well as the number of stage we play.

- void drawFruits () - The function draws the fruits according to the server point in the selected stage.

- void drawRobots() - The function will draw the robots that are in the array list we created and according to the listed location.

- Range range_x() - The function initializes the range according to the maximum and minimum X points

- Range range_y() - The function initializes the range according to the maximum and minimum Y points

-  public void run() - This function runs the main Thread of the program given the choice of game type: automatic or manual





