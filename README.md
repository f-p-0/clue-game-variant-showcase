# Clue Board Game Variant Showcase

I collaborated with a partner to create a desktop version of the Clue board game in Java in my Software Engineering course at Colorado School of Mines. The game features a custom 22×22 board, rooms, and characters, and lets one human player compete against five computer opponents.

*The source repository has been kept private.*



## Gameplay demo

https://github.com/user-attachments/assets/6e3885d3-c8a6-4b48-af11-d308f6e02c78





## Screenshots

### Board and legal moves
<img src="assets/Clue Board Game Variant Mid-Game Screenshot.png" alt="Legal move targets being highlighted after a roll of 6 in the Attic, including a secret passage. Side panel has the human player's in-hand and seen cards." width="600">

Legal move targets being highlighted after a roll of 6 in the Attic, including a room reachable by a secret passage. The side panel has the human player's in-hand and seen cards.


### Making a suggestion
<img src="assets/Clue Board Game Variant Suggestion Dialog.png" alt="Suggestion dialog box that appears when the human player enters a room, automatically selecting their current room." width="600">

This suggestion dialog box appears each time the human player enters a room. Their current room is fixed as part of the suggestion and is automatically selected in the dialog box.


### Making an accusation
<img src="assets/Clue Board Game Variant Accusation Dialog.png" alt="Accusation dialog box that opens when the human player clicks Make Accusation at the start of their turn." width="600">

When the human player clicks the Make Accusation button to try to win the game, they are presented with this dialog box to make their accusation.


### Winning the game
<img src="assets/Clue Board Game Variant Game Win.png" alt="Win confirmation that appears when the human player makes the correct accusation." width="600">

Win confirmation that appears when the human player makes the correct accusation.



## How it works

### Game setup
  * When the program begins, two configuration files are loaded and parsed. One of these is a text file with information about the rooms, players, and weapons featured in the game. The other is a CSV file with the layout of the board. The program uses these files to initialize internal objects and data structures like a 2D array of BoardCell objects representing the board and the player objects. When the game makes the card objects, it sets aside one random person, room, and weapon for the solution, and deals the remaining cards to the players.


### Player turns
  * During a human player turn, a die is rolled, and the legal moves based on the player location and roll count are calculated recursively. The legal moves are then highlighted on the board. When a location is clicked, the program maps the click coordinates into a cell on the board and checks if it was one of the valid targets, moving the player if it was. The human player can make an accusation at the start of their turn by clicking the \"Make Accusation\" button. Entering a room automatically opens the suggestion dialog, which locks the room field to the player’s current room and lets them choose the person and weapon.
  
  * During a computer player turn, legal moves are calculated, and one of them is chosen as the computer's target. The computer prioritizes rooms whose cards it hasn’t seen, and if none are reachable, a location is randomly chosen. If a computer player enters a room, they automatically make a suggestion by randomly choosing a weapon and a person from the unseen cards in the deck. When the computer player has 3 unknown cards left, they make an accusation with those 3 cards to win the game.


### Handling suggestions and accusations
  * The game checks other players’ hands in turn order, starting with the next player, and stops at the first player with a matching card. If that player has several matches, the game picks one at random. If we return to the original player, no players are able to disprove the suggestion. The GUI panels are then updated to reflect the result of the suggestion. If the human player made the suggestion, the card and the player it's from are shown in the bottom panel, and the side panel is updated with new clues. If a computer player made the suggestion, only the player who disproved it is shown. The card is kept hidden.
  * If a player makes an accusation, the resulting cards are checked against those in the solution created during the setup. A message appears with the person, room, and weapon that were included, and whether it is correct. If a computer player made an accusation, the player who made it is shown. The game then ends.



## My contributions

My partner and I shared development across the project. Here are some areas where I contributed most:

  * I implemented the text file parser to read in and validate the game information regarding the players, rooms, and weapons, and initialize the corresponding objects and data structures in the game.
  * I drew the board, room labels, and doorways in Java Swing, highlighting the legal human player destinations calculated by a recursive function in the backend.
  * I handled player input in Swing dialog boxes and wrote the logic for checking accusations against the hidden solution, displaying the appropriate message while ending the game. I also wrote the logic for handling suggestions and updating the GUI panels with the result. 
  * I wrote many of the JUnit test cases we used during our test-driven development, including tests for file loading, target calculations, and suggestion/accusation handling. The tests were used both while implementing the features being tested and after future feature additions or refactors, to ensure the game still behaved as expected.
