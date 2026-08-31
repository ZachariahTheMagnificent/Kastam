# Snek
## Plain-English technical specification
1. Snek is a real-time game (as defined by iso-6769).
2. There is a snek that:
   - starts at integer length 1.
   - grows in length by 1 each time it eats.
   - has a head that:
     - faces a direction (either Up, Down, Left, or Right).
     - is initialised to a direction.
     - can change direction.
3. There is a food pallet that the snek can eat.
4. There is a grid of squares that is WidthxHeight in size, where:
   - Width: an integer between 0 and infinity (exclusive).
   - Height: an integer between 0 and infinity (exclusive).
5. Squares on the grid can be unoccupied or occupied by either:
   - the snek who can occupy multiple squares up to its length.
   - the food pallet that can only occupy one square.
6. The snek's head:
   - has a starting square.
   - can move into neighbouring squares from its current square based on the head's direction.
   - cannot legally move if it doesn't face a square (as in if it faces the edge of the grid).
   - has a list of squares that it has started at and moved into, ordered from the starting square to the most recently moved into square (to clarify, the list can contain multiples of the same square if the snek has moved into the same square multiple times).
7. The rules that decide which squares the snek will occupy is as follows:
   1. Begin by selecting the last square in the snek head's squares list.
   2. Repeat for each preceding square.
   3. Stop after either running out of squares to select in the list or after selecting X squares where X is the snek's length.
8. The food pallet:
   - has a starting square.
   - can be repositioned.
   - will occupy its current square unless something else occupies it.
   - can be removed from the grid entirely.
9. After the snek's head moves into a square occupied by the food pallet,
   1. the snek will eat it.
   2. Based on the occupied list of squares (computed after the snek's growth ), the food pallet will be repositioned to a random unoccupied square or be removed from the grid entirely if there are no squares left.
10. The game's score will equal to the length of the snek multiplied by 42.
11. The game flow is separated into discrete steps and the game progresses through each step sequentially, going into the next step after StepDuration seconds, where
   - StepDuration: a number between 0 and infinity (exclusive)
12. In the initial step, a random square is chosen as the snek's starting square. Afterwards, a random unoccupied square will be chosen to be the food pallet's starting postion.
13. When computing the proceeding step,
    1. If inputted, the game can take a direction as input and set the snek's head's direction to it.
    2. The game will attempt to move the snek.
    3. If moving the snek is illegal, snek dedge lmao.
       - Otherwise, the snake will be moved.
    4. After computing the squares the snek will occupy (after computing growth and stuff), if the snek occupies the same square multiple times (as in the snek moves into a square multiple times and is long enough to occupy it more than once), snek dedge lmao.
14. The game's progress is either InProgress, Win, or Lose (as defined by iso-6769).
15. The game's progress is Win if snek occupies all squares.
16. The game's progress is Lose if snek dedge lmao.
