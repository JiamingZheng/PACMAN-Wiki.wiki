# AI Method 1 - Heuristic Search Algorithm

This page discusses the Heuristic, specifically the A* Search, implemented to create Pac-Man agents for the game. The agents switched between two different roles （Attacker and Defender), which are aimed at maximizing the score by collecting food pellets and protecting our foods from being eaten by the opponents.

# Table of Contents
* [Motivation](#motivation)
* [Application](#application)
* [Trade-offs](#trade-offs)     
   - [Advantages](#advantages)
   - [Disadvantages and improvements](#disadvantages)

### Motivation  

A*（A-star） is a heuristic search algorithm commonly used for pathfinding and search problems. It combines cost and heuristic functions to find the shortest path or optimal solution. A* search evaluates each possible path and selects the most promising ones for exploration, efficiently reducing the search space to find solutions. This characteristic renders A* exceptionally proficient in maze solving and game pathfinding, which is the pivotal element in the Pac-Man game. By establishing a well-defined current target for the agents, A* search can efficiently determine an optimal solution to reach this goal.

[Back to top](#table-of-contents)

### Application  
Below is the key components of the A* search:

****State Space****: Coordinates of cells except ‘walls’ in the Maze.

****Initial state****: Coordinate of the current position of the agent.

****Goal state****: Coordinate of the defined target.

****Actions****: {North, South, East, West, Stop}

****Transition function****:

f((x, y), North) = (x, y+1), 

f((x, y), South) = (x, y-1),

f((x, y), East) = (x+1, y), 

f((x, y), West) = (x-1, y), 

f((x, y), Stop) = (x, y)

****Cost of actions****: 1

****Heuristic function****: Manhattan distance between the initial state and the goal state. 

#### Strategy to determine the target

****Role switch****
![276547255-0a74b045-7479-495d-9efb-8e81149366d8](https://github.com/JiamingZheng/PACMAN-Wiki/assets/81947937/32accdcc-6ccd-4f71-abc0-aae2c8ead58d)

While setting both agents to an offensive mode can enhance food consumption efficiency, it yields poor results when facing 'very greedy' enemies. This is because entirely giving up defense gives opponents the opportunity to eat and transport all the food to their region at once.

Simply designating one agent as offensive and the other as defensive isn't an optimal strategy either. If our attacker is constantly pursued by an enemy's ghost and our defender focuses solely on safeguarding our food, both agents lose their ability to search for food. Consequently, our score will stop increasing.

Therefore, our strategy is let the agents choose to be a attacker or a defender base on the current game state. At the beginning of the game, both agents are set to be 'Attacker'.

****Attacker Strategy****

If the agents have entered the opponents' region, it will be set to 'attack' mode.

![276390569-a3f911b0-834d-4f79-b843-b9f336230629](https://github.com/JiamingZheng/PACMAN-Wiki/assets/81947937/53a8dbf8-8f56-4fa9-9cb4-b1b56a326b98)

Basically, the attacker will perform 2 main actions: Search food to eat and escape when detecting an opponent's ghost.

If the attacker finds its teammate is kept chasing by an enemy, it will set the position of the capsule as his goal to help the teammate break the dilemma. 

To prevent one agent from losing too much food when being killed, if the number of foods carrying of the agent reaches the capacity, its goal is to cross the closest boundary to return the team’s region. The size of the food capacity dynamically changes based on the amount of food remaining in the field to fit different game scenarios.

If both agents are simultaneously set as attackers, in order to prevent both agents from searching for food within the same vicinity, one agent will set to priority selecting the nearest food in the upper half of the maze as its goal. The second agent will firstly search the lower half of the maze. 

****Defender Strategy****

If the agents return to our region and detect the presence of invader, it will be set to 'defender' mode.

![276390771-28e9e11d-0d23-4611-a193-83d934f16d55](https://github.com/JiamingZheng/PACMAN-Wiki/assets/81947937/6d227eb5-028d-4826-9f51-02086ec1f31a)

The method for detecting the presence of invaders involves comparing the quantity of food between the current and previous rounds. If the defender detects any food disappearance, it will commence patrolling towards the food's location. If the defender does not detect any invaders, the defender will transition to 'Attack' mode.

If the defender identifies any opponent's Pac-Man entering its version, it will set the enemy's position as the current goal to capture the enemy.


**After the current target is determined from the strategy discuss above, the A* search algorithm output an optimal action through the initial state and goal state.**

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
1. **Efficient and easy to implement**: A* is excellent at finding the shortest path from one point to another. In the Pacman game, where efficient navigation is crucial, A* helps agents quickly reach their goal position. Furthermore, the A* is relatively straightforward to implement, Once the search agent is constructed, you only need to input the coordinates of the start state and the goal state, and a suitable solution will be promptly found.

2. **Flex and real-time driven**: A* only necessitates the input of the initial and goal states, without delving into how the goal state is computed. Hence, it affords us complete flexibility in selecting the agent's target computation strategy. At each step, we can assign varying targets to the agent.  This real-time decision-making system ensures that the agent can determine the optimal action throughout the game.

#### *Disadvantages and improvements* 
1. _As mentioned, if both agents are 'Attacker', they will search food in their own cluster. This clusters are manually divided. The number of food items in each cluster may not be well balanced, and the distribution of food in certain mazes might not be suitable or efficient for search purposes._

**Possible Improvement**: Use unsupervised machine learning methods such as K-means and the coordinates of food, path and walls as attribute to divide the cluster more wisely.

2. _This A* agent will only consider a single target position but not take into account various environmental factors comprehensively. For instance, when searching for food, it will exclusively aim to greedily consume the nearest food item. Although the path generated by A* is the shortest for eating one food, this strategy may not be the optimal choice when it comes to collect a group of food pellets. Furthermore, this Moreover, this feature can lead to the agent becoming stuck in certain situations. For example, if an enemy is keeping chasing our agent, our agent will only try to run away from the ghost. At this case, choosing to be actively eliminated rather than wasting time on escape might be a better option._

**Possible Improvement**:Redesigned the goal state of the A* search agent to let the system can receive a list of positions to output a better solutions. Add more strategy to estimate the enemy's future moves such that the agent can simulate the actions for next couple steps to ensure the current action is optimal.

3. All actions are assigned a uniform cost of 1. This uniform cost setting may lead to suboptimal choices by the A* algorithm. For instance, the agent might choose an action to approach food, even if this action increases the risk of being eliminated.

**Possible Improvement**: Add weights to actions under different situations.

[Back to top](#table-of-contents)