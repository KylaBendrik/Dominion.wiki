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

# Player Class
## initialize
_Gets the player ready to start the game_
1. Initialize instance variables:
* Number of actions (set at 0, since this is set at the beginning of the turn)
* Empty draw_pile
* Empty discard_pile
* Empty hand
2. Adds 7 :coppers and 3 :estates directly to the draw_pile
3. Shuffles the draw_pile
4. Draw 5 cards to be ready for the turn.
## add_card(card, location = @discard_pile)
_Adds a card to a location_
Most of the time, when the player adds a card, they will have just purchased it, so it should go directly to their discard pile. However, occasionally a card tells the player to add that card to the players hand or to their draw pile.
## discard(array_of_cards)
_Removes an array of cards from the hand, adds to discard pile_

`array_of_cards.each do  |card|
  @hand -= [card]
  @discard_pile.push(card)
end`
## draw(num = 1)
_Takes a num of cards from the draw pile and adds them to the hand_
## new_turn
_"main" method, going through the steps involved to start your turn_
This method assumes that you've already got your cards ready.
### end turn
Discard everything left in your hand
Draw 5