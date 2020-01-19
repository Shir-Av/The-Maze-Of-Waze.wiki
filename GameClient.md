GameClient

This class represents the auto-play scenario. This class uses a "server" (jar file) named GameServer, which we perform in-game operations.

**This class mathods are:**
- void initGraph(int level) - Initializes the game variable to be the user-selected stage (by setting the stage on the server), creates a fruit array variable, and a robot variable and calls the function "initFruits".

- void initFruits() - Import the fruit information from the server, add to the array we created and sort the list from biggest to lowest fruit value.

- void initRobots() - Imports the information about the robots from the server and creates a new robot and adds to the list of robots we created.

- startAutomaticGame(level) - Triggers set_automatic_game(level) method and starts the game throw the GameServer server and starts the thread.

- set_automatic_game(level) - Initializes the initial structure of the game, exports the amount of bots from the server, places the bots in an initial position according to the algorithm "edgeWithFruit" and adds the new information of the bots to the server.

- edge_data edgeWithFruit(Fruit f) - This function reads the information about the fruits from the server and with the use of a function "isOnEdge" Checks the edge on which the fruit is placed and updates the information on the server.

- edge_data nextEdge(int robSrc) - Using the Algorithm "edgeWithFruit" and Algorithm "shortestPathDist" From the Previous Assignment The function will return the next target of the robot considering the closest fruit and the shortest path (in terms of weight) .

- void moveRobots () - By running the Move method from the function server, you will move the robots onto the game screen according to the target set in the function "nextedge".

