* I want to be able to place civilian ships on my board so that I can start playing.

   -civilian ships will inherit all of the same placement functionality of normal ships.

   -The only real change needed will be creating them as the civilian ship class instead of the ship class.

* I want to be able to sink a civilian ship in one hit so that I can advance the game faster.

   -It seems like the ship class will only need a boolean to tell whether it is a civilian ship or not.

   -The model will then use this boolean to determine what to do when the ship gets hit and when to determine it is sunk.

   -It may be helpful to add another boolean to the ship class like isSunk() to easily check if the game is over.

   -The model can then just modify this boolean under different conditions after a shot is fired, called checkIfSunk(Ship)?


* I want to be able to hide my submarines/cruiser from the enemies scan so that I can be stealthy.

   -Another boolean addition to the ship class.

   -This boolean is set depending on the type of ship on ship creation.

   -The model can then check this boolean before returning scan results.

* As a user I would like to be able to update the back-end game state using the front-end website so that I can play the game without having to be the developer of the game.

   -Implement the necessary functions in the given main file.

   -It seems that maintaining a game object throughout the main file will be necessary? Otherwise, how will the back-end state be saved? Does this conflict with the front-end being stateless?
  
   -New tests will have to be implemented for the relevant methods created in the game class for proper test coverage.


