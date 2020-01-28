# Goals
My main goal with [this branch](https://github.com/KylaBendrik/Dominion/tree/experiment1) is to try having most of the program in the Player class, somewhat replicating the experience of playing the game in real life:
### Real life
* Beth plays a Village
* Beth buys an Estate
* Beth discards the cards in play and her hand
* Beth draws 5 cards to be ready for next turn
### Program
* beth = Player.new
* beth.new_turn
* beth.play(:village)
* beth.buy(:estate)
* beth.end_turn
