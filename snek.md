# Snek
## Plain-English technical specification
 1. Snek is a real-time game (as defined by iso-6769).
12. There is a list of turns.
11. There is a TurnDuration which is a number between 0 and infinity (exclusive).
 2. There is a snek that:
    - has a list of food it has eaten.
    - has an integer length of 1 + the number of food it has eaten.
    - has a head that:
      - has a list of directions it has moved towards (ordered from first to last moved).
      - each direction can be either up, down, left, right, or undefined.
 4. There is a food pallet that the snek can eat.
 5. There is a grid of squares that is WidthxHeight in size, where:
    - Width: an integer between 0 and infinity (exclusive).
    - Height: an integer between 0 and infinity (exclusive).
 6. Squares on the grid can be unoccupied or occupied by either:
    - the snek who can occupy multiple squares up to its length.
    - the food pallet that can only occupy one square.
 7. The snek's head:
    - has a starting square.
    - has a list of squares that it has moved into (ordered from least to most recent).
    - has a list of squares that it been to, that is the list of moved into squares + the starting square inserted at the beginning.
 8. The list of squares that it has moved into is defined as follows:
    1. Set the starting square as the current square.
    2. Choose the first direction from the snek's head's list of directions.
    4. Choose a square that is adjacent to the current square and is in the direction stated by the chosen direction.
       - If the chosen direction is undefined, don't choose any square.
    5. Add the chosen square to the list of squares if it exists.
    6. Repeat step 2 with the next direction and the chosen square as the current square until you run out of directions to choose.
    7. It is illegal for the list of directions to contain a sequence of directions that'll lead us to pick a nonexisting square (as in the sequence causes the head to go to the edge of the grid and face the edge where there is no square in front of it)
 9. The squares the snek occupies is defined as follows:
    1. Begin by selecting the last square in the snek's head's been-to squares list.
    2. Repeat for each preceding square.
    3. Stop after either running out of squares to select in the list or after selecting X squares where X is the snek's length.
10. The food pallet:
    - has list of squares it was positioned at (from least to most recent).
    - occupies its current square unless something else occupies it.
11. The snek's and the food pallet's starting square is defined as follows:
      1. select a random square as the snek's starting square.
      2. select a different random square as the food pallet's starting square.
12. For the initial turn:
    - the snek's head's list of directions is empty.
    - the snek's list of eaten food is empty.
10. After the snek's head moves into a square occupied by the food pallet,
    1. the snek will eat it.
    2. Based on the occupied list of squares (computed after the snek's growth ), the food pallet will be repositioned to a random unoccupied square or be removed from the grid entirely if there are no squares left.
14. When computing the proceeding step,
    1. If inputted, the game can take a direction as input and set the snek's head's direction to it.
    2. The game will attempt to move the snek.
    3. If moving the snek is illegal, snek dedge lmao.
       - Otherwise, the snake will be moved.
    4. After computing the squares the snek will occupy (after computing growth and stuff), if the snek occupies the same square multiple times (as in the snek moves into a square multiple times and is long enough to occupy it more than once), snek dedge lmao.
11. There is a game score equal to the snek's length multiplied by 42.
15. The game's progress is either InProgress, Win, or Lose (as defined by iso-6769).
16. The game's progress is Win if snek occupies all squares.
17. The game's progress is Lose if snek dedge lmao.
