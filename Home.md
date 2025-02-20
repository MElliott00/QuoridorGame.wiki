Welcome to the QuoridorGame wiki!

Quoridor Overview
Quoridor is a strategy board game played on a 9x9 grid where two players try to move their pawns from their starting side of the board to the opposite side. However, each player is allowed to place up to 10 barriers on the board to block the opponent's movement.

**Game Rules**
1. Board: A 9x9 grid with 81 squares, and each player starts on one of the middle rows (e.g., player 1 starts at the bottom, player 2 starts at the top).
2. Movement: A pawn moves one square at a time, either horizontally or vertically.
3. Barriers: Players can place barriers to block their opponent's path. Each barrier covers 2 squares and can be placed either horizontally or vertically between two squares.
4. Objective: The goal is to be the first player to reach the opposite side of the board.
5. Turns: On a player's turn, they can either move their pawn or place a barrier.

**Player's Actions on Each Turn**
 1. Move: The player moves their pawn by one square in any of the four cardinal directions.
 2. Place a Barrier: The player can place one of their remaining barriers on the board. The barrier can block the opponent from moving through certain paths but can’t completely block a player’s ability to reach the other side.

**Designing the Intelligent Agent**
Heuristic Evaluation Function
The goal of the agent is to maximize its chances of winning, so the heuristic evaluation function should take the following factors into account:
1.Distance to Goal: The most basic heuristic is the number of steps from the current position to the goal (the opposite side of the board).
 * Lower is better for the agent, since it means the agent is closer to the goal.
2.Opponent’s Distance: The agent should also consider how close the opponent is to their goal.
* Lower is worse for the agent, since it means the opponent is closer to the goal.
3.Barrier Control: The number of barriers blocking the opponent’s path is crucial. A good heuristic would assign higher value to positions where the agent has effectively blocked the opponent’s shortest paths.
* Higher is better for the agent, as it indicates the opponent is restricted in movement.
4.Central Control: Players often perform better when they control the center of the board because it provides more flexibility for movement.
* Higher is better for the agent if it controls the center of the board.
5.Available Barriers: The number of remaining barriers also impacts the evaluation. The fewer barriers a player has, the fewer moves they can make to block their opponent.

Search Algorithms
1.α-β Pruning:
* Goal: α-β pruning is used to optimize the minimax algorithm by eliminating branches that don’t need to be explored, which can significantly speed up decision-making.
* In Quoridor, the minimax search explores each possible board configuration (action) and evaluates it using the heuristic function.
* α-β pruning can be applied to stop exploring moves that are worse than a previously explored move (i.e., pruning moves that won't affect the outcome).
* Key Challenge: Since there are many possible barrier placements and moves, you need to cut off searches at some reasonable depth to avoid excessive computation.
2.Monte Carlo Tree Search (MCTS):
* Goal: MCTS is useful for decision-making when there’s uncertainty or a large branching factor (which is the case in Quoridor due to the many possible board configurations).
* MCTS works by performing random simulations of the game to explore the possible outcomes and selecting moves based on the average results of those simulations.

**The four phases of MCTS are:**
1.Selection: Start from the root and select a child node that has not been fully explored.
2.Expansion: Add a new child node representing a possible move.
3.Simulation: Simulate random moves from this new node to estimate the outcome.
4.Backpropagation: Update the parent nodes with the results from the simulation.
* The agent would run simulations from the current state, select the action with the highest simulated success rate, and repeat the process.

**Implementation Outline**
1.State Representation: Represent the board as a 2D grid where each square holds either a player’s pawn or a barrier.
2.Game State Evaluation: Use the heuristic function to evaluate the state after each move.
3.Search Algorithm: Implement α-β pruning for optimal decision-making, or use MCTS for simulations.
4.Opponent’s Strategy: Implement an opponent that also employs intelligent strategies.

Challenges:
1.The board complexity due to possible barrier placements.
2.The agent's performance will depend heavily on the depth of search (how far it looks ahead).
3.Fine-tuning the heuristic weights to balance exploration (MCTS) vs exploitation (α-β pruning).

Game Functions
Explanation of the Code
1.Pygame Initialization: pygame.init() initializes Pygame. We set the screen dimensions (SCREEN_WIDTH and SCREEN_HEIGHT) and the size of each grid cell (CELL_SIZE).
2.Game Variables:
* board: This represents the 9x9 grid, with 0 representing an empty square.
* player1_pos and player2_pos: These are tuples representing the positions of players on the grid.
* barriers: A list to store barrier positions on the board.
3.Drawing the Board: The draw_board() function draws the grid and players’ positions:
* Grid: Draws the 9x9 grid with lines using pygame.draw.rect.
* Barriers: Horizontal and vertical barriers are drawn as black rectangles.
* Players: Players' pawns are drawn as circles (blue for Player 1, red for Player 2).
4.Player Movement: The move_player() function moves the players' pawns on the board based on the player's input (WASD for Player 1, Arrow keys for Player 2).
5.Placing Barriers: The place_barrier() function places a horizontal or vertical barrier on the board when the player presses specific keys (Q/E for Player 1, Z/X for Player 2).
6.Main Game Loop:
* Handles events like key presses to move players or place barriers.
* Continuously updates the screen and redraws the board.
Key Controls
•Player 1:
* Movement: W (up), A (left), S (down), D (right)
* Place Horizontal Barrier: Q
* Place Vertical Barrier: E
•Player 2:
* Computer Player




