# AI Method 3 - Monte Carlo Tree Search
Monte Carlo Tree Search (MCTS) finds its roots in the fusion of randomized simulations with systematic tree search methods. The primary motivation behind MCTS is to harness the power of random simulations. It offers insights into potential outcomes while building a tree to guide search towards more promising paths. In domains where traditional search methods become computationally infeasible, MCTS emerges as a scalable and adaptive solution.

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)
  

### Motivation  
MCTS offers a good balance between exploration of unvisited game states and exploitation of known ones without the need for explicit domain knowledge. As a non-deterministic approach, MCTS becomes an ideal choice for complex environments like Pacman. Besides, it could focus on more promising game sequences. In a Pacman game the number of possible states and actions can be enormous and the outcomes are uncertain. The properties of MCTS match such conditions, therefore I selected this AI technique to design my capture agents. 

[Back to top](#table-of-contents)

### Application  
The MCTS has a structured form consisting of four major steps: Selection, Expansion, Simulation, and Backpropagation. Each node in the tree represents a game state, and it keeps track of the number of visits and total reward. The game state contains pacmans’ position, ghosts' positions, remaining foods, and any other essential information. I defined functions to extract the possible actions from a given state, which was essential for the MCTS operation.

![276705023-eb798562-23f0-4efb-84ef-695bdb6b269d](https://github.com/JiamingZheng/PACMAN-Wiki/assets/81947937/35303772-82d7-42f2-aa7b-2528aba8ff1f)


After expanding a node, a simulation or rollout is performed to estimate the value of the node. This is a play until a terminal state (game over or completing the level). The simulate function achieves this by choosing random legal actions until the end. The simulation policy is to choose a random legal action until the game ends. This is a simple and unbiased way of estimating the value of a new node.

The reward function computes a value based on the game's outcome. It involves factors like the number of foods eaten here, whether Pacman was caught by a ghost, or if the level was completed. 

The tree policy decides which node to select during the tree traversal. In this case, the UCB1 formula is used, which considers both exploration and exploitation. The formula balances the average reward of a node and exploration based on the number of times the node has been visited compared to its siblings.

The MCTS will run for a set number of iterations (or until a computational budget is reached) to decide the next action for Pacman. Each iteration involves traversing the tree from the root to a leaf, simulating a game from that leaf, and then backpropagating the results.



[Back to top](#table-of-contents)

### Trade-offs  
![276712131-68455a69-fcaa-4098-a2f6-6ac372712a31](https://github.com/JiamingZheng/PACMAN-Wiki/assets/81947937/87ad962d-ffdf-463f-b36f-1b443114b098)


#### *Advantages*  
MCTS offers several benefits for the Pacman game:

1. Domain-Independence: It doesn't require assumed knowledge for any specific domains. It makes it versatile for various game configurations.

2. Adaptability: The algorithm adapts in real-time, and can refine its decision-making when more simulations are running.

3. Balanced Exploration and Exploitation: Through algorithms like UCB1, MCTS ensures both new game states and known favorable states are considered.


#### *Disadvantages*
Despite its strengths, there are some drawbacks:

1. Computational Intensity: MCTS can be resource-intensive, especially as the game tree grows.

2. Sub-Optimality: Random simulations might not always converge to the optimal strategy.

3. Tuning Required: Parameters like exploration factors might need modification for different game scenarios.


[Back to top](#table-of-contents)

### Future improvements  
To enhance the MCTS implementation for the Pacman game, several strategies can be employed:

1. Exploration Exploitation Balance: Instead of a fixed UCB1 formula, dynamic parameters could be used to adjust the balance between exploration and exploitation based on the game's context.

2. Heuristic Simulation Policy: Rather than choosing random actions, heuristics or lightweight models could guide the simulation to more probable or promising game outcomes.

3. Enhanced Pruning: Developing more sophisticated tree pruning strategies could conserve computational resources better. Older branches or statistically insignificant branches of the tree could be pruned to focus on more promising paths. 


[Back to top](#table-of-contents)