Mark Sprouse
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
As a 'By the rules' player, I want to be able to play the game without accidentally changing difficulty so I don't change the AI mid game.

Developer: How should you select difficulty?

User: Easy/Hard buttons would be nice, all the drop-downs are exhausting.

Developer: How should the selection be displayed? When should it be displayed?

User: I don't want the page to reload, so on the same page would be best. At the beginning before I do anything would be the best time to select difficulty.

Test to see if the user can get into the game without selecting a difficulty.
Test if the difficulty is actually changed, does the AI place things according to the selected difficulty. Does the AI fire according to the selected difficulty.

