Mark Sprouse:

Card:
As a Battleship Player, I want the AI in hard-mode to respond to its hits in order to increase its chances of hitting my ships so that the difficulty is higher and the challenge is greater.

Conversation:
* The AI will fire randomly around the board when in easy mode
* The will begin firing randomly around the board when in hard mode
* When it gets a hit, it will fire around that hit for the next shots until it has no more shots around that spot or it hits another location
* Once the trail is cold, it will return to firing randomly

Confirmation:
1. Start a game and place all ships
1. Fire on their board
1. Check to see that the AI fired upon the player's board
1. Fire on their board
1. Check to see if the shot is another random location if the previous shot was a miss
1. Fire again
1. Check to see if the shot is adjacent to the last shot if it was a hit
1. Fire until both cases above have been executed     


Dakota Zaengle:

Card:
As a 'By the rules' player, I want to be able to choose a difficulty so I can play at my skill level.

Conversation:

Developer: Should the difficulty be change-able mid game?

User: No, that would be both disorienting for the player, and cheating.

Developer: How should you select difficulty?

User: Easy/Hard buttons would be nice, all the drop-downs are exhausting.

Developer: How should the selection be displayed? When should it be displayed?

User: I don't want the page to reload, so on the same page would be best. At the beginning before I do anything would be the best time to select difficulty.

Confirmation:
1. Load the page and see the new Difficulty Selection window.
1. Try to get out of the window without selecting a difficulty.
1. Select Easy/Hard.
1. Place ships.
1. See if the AI has either placed ships in given positions (easy) or random positions (hard).
    This will confirm that easy/hard selection has been passed to the server and the server has responded to it.

Juan Mugica
Card:
As a battleship player, I would like the ai to place ships in an easy, repetitive way so I can familiarize myself with the workings of the game. I would also like the option for a harder mode where the placing is random and always different.

Conversation:
*The ai should place ships in the same manner whenever set to easy
*The ai should place ships in a random and more complex way when the game is set to hard

Confirmation:
1. There will be a hard coded set of coordinates and orientations set for the easier difficulty.
1. There will be a method that will randomize the orientations and coordinates of the ship placements, always ensuring no overlaps.