# AI Method 2 - Reinforcement Learning Approach

This page discusses the reinforcement learning approach, specifically the deep Q-learning technique, implemented to create a Pac-Man agent for the game. Both agents are decided to be offensive after multiple testing, which are aimed at maximizing the score by collecting food pellets and avoiding ghosts.


# Table of Contents
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

### Motivation  

Q-Learning is a model-free reinforcement learning algorithm used to find the optimal action-selection policy for a given finite Markov decision process. It aims to learn the value of being in a state and taking a specific action, which is called the Q-value. After performing a specific action, the Q-value would be updated and the agent can learn the difference between and update its features for future action-selection. The motivation behind the implementation is simple: ideally, the agent would be able to learn which actions provide the highest reward after a significant amount of iterations. Since the action choices for the Pacman game are limited, it should not be difficult for the agent to learn the most rewarding action in theory. Therefore, the Q-learning approach is implemented and tested, and compared with other approaches.

[Back to top](#table-of-contents)

### Application

In application, the Q-learning approach has been meticulously integrated into the model's learning process. Through continuous iterations and updating from the environment, the model aims to optimize its strategies and decision-making processes incrementally. The specific learning features for the model that are considered to be important and have the potential to improve the performance are shown below:

- closest-food
- ghost-next-step
- eat-a-food
- score-difference
- food-lost

_closest-food_ determines the distance to the closest food from the agent, which has a final weight of around 0.953 after training.
_ghost-next-step_ determines the position of the ghost that is next to the agent, so the agent can avoid it as it would reduce the reward significantly, and it has a final weight of around -64.714 after training.
_eat-a-food_ is the feature of eating a food and carrying it, it has the final weight of around 17.749.
_score-difference_ calculates the score, when the agent brings back food, it increases, similarly it decreases if the opponent brings back food. The final weight is around 7.674.
_food-lost_ is the number the food eaten by the enemy, which is determined by the difference between the food in the current state and the next state.

Next, let's break down the detailed steps for the implementation of Q-learning:

#### 1.Initialisation and Exploitation

The agent is initialised with specific parameters and weights based on the formula of Q-learning, as well as other parameters that are based on the Pacman environment (such as walls, boundary, etc.). The agent either exploits the optimal action by choosing an action from the current state based on a policy derived from the current Q-table after it was trained, otherwise, it would perform [exploration](#2exploration).

#### 2.Exploration

During the training phase, the agent has a chance to explore all possible actions with an exploration probability with probability ε where an action is chosen uniformly at random. After exploring the new actions it would update its weight for all the features and be prepared for its next iteration.

#### 3.Learning and Updating

After taking an action, the agent receives a reward and transitions to a new state. To get the reward of transitioning to the next state, the agent will receive a positive or negative reward based on the following conditional statements:

- Change in score (+reward if score is increased, -reward otherwise)
- Food is eaten by the enemy (-reward)
- Agent eaten by enemy (greatly reduces the reward)
- Agent eats a food (+reward)

The Q-value is then updated using the equation:

$$New Q(s,a)={Q(s,a)+α[R(s, a)+γmaxQ'(s',a')−Q(s,a)]}$$

Where Q(s,a) is the current Q-value, α is the learning rate, R(s, a) is the reward for taking an action in state s, γ is the discount rate, and maxQ'(s',a') is the maximum expected future reward.

![276520738-b011a5cb-431c-4603-bb2c-c47600645c38 (1)](https://github.com/JiamingZheng/PACMAN-Wiki/assets/81947937/7112596c-2718-4fc9-a430-5166fe38bbcc)

_GIF of the agent before and after training_

[Back to top](#table-of-contents)

### Trade-offs  

#### *Advantages*

- Model-Free, Q-learning does not require a model or probability distribution, making it more suitable for scenarios that do not have a pre-defined model such as the Pacman problem.
- Less conditional, compared to search algorithms such as a* search, the Q-learning model does not require us to add in different conditional statements, instead it is able to learn the optimal action on its own throughout the training process.

#### *Disadvantages*

- Sample size requirement, Q-Learning often requires many samples to learn a good policy, which can be inefficient. In this project, the same agent has been through 100 iterations but it may still not produce the most optimal policy.
- Difficulty in learning abstract features, it is hard for the agent to learn some actions that is not clearly defined good or bad. For example, learning when to defend and when to attack, or which route to escape would be most optimal.

[Back to top](#table-of-contents)

### Future improvements  
- State switching, switching between Offensive and Defensive agents during the game could improve the performance, although a defensive agent was implemented but was not used in the final stage due to poor performance. However, the switching between the 2 forms could make it difficult for the agent to learn an optimal policy, thus it might require more sample sizes.
- Improve the strategy of avoiding ghosts. Consider not only the distance to the ghosts but also the direction in which they are moving and whether they are in a position to cut off the agent’s path back to its territory and ultimately find an optimal path.


[Back to top](#table-of-contents)