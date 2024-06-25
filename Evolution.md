# Evolution 

## Choice of the approach
We have devised three approaches for the Pac-Man game: A* search, Q-learning approach and Monte Carlo Tree Search. To identify a dominant algorithm for our final submission, we initially conducted several games within our group to compare performance of different agent.

Here is the result of our self-competition with 30 game (it shows wins/ties/loses of the red team):

![3d1aa9eeba6eda525491b75c7b19f97](https://github.com/COMP90054-2023s2/a3-2-5-years-training/assets/81947937/4fd9114a-c84a-4539-a8ce-c8b10f6efe80)

Looking at the table, it's evident that the A* search agent outperforms the other two algorithms. This could be because that the A* search has a well-defined goal state. In contrast, for the Q-learning and MCTS approaches, we must manually specify rewards for various actions to guide the player towards its objective. Balancing these rewards appropriately becomes challenging due to the complex environmental factors.

Therefore, we choose **A-star search algorithm** as the dominant agent and try to optimize its performance.

## My First Agent - Two offensive agents both target the nearest food
----

This is the preliminary version of the A* search algorithm. Both of the agents are attacker and aim to collect the closest food.

### Demo Video(Red Team)
![Untitled design (1)](https://github.com/COMP90054-2023s2/a3-2-5-years-training/assets/81947937/79729dfa-8650-45ca-b277-ee3ba2fe4047)

#### Competition results: Average wins/ties/loses 8.3-7.3-24.3 | win rate - 21%
![c1de39ed3dc6dc9fd5aa951cefb939d](https://github.com/COMP90054-2023s2/a3-2-5-years-training/assets/81947937/65c908d3-eecc-4b98-9865-454b4d19258f)

#### Strategy summary
In this model, the agents tend to reach on the same region and attempt to eat the same food. This issue reduces the efficiency of the search and increases the probability of Pac-Man agents getting captured simultaneously as shown in the demo gif. 

----
## My Second Agent - Two offensive agents target foods in different regions
----

In order to solve the problem in my first, I divide the food into clusters, assigning each Pac-Man the responsibility to eat the food within one cluster. If one Pac-Man finishes its task first, it can then proceed to assist the others.

### Demo Video (Red Team)
![Untitled design (2)](https://github.com/COMP90054-2023s2/a3-2-5-years-training/assets/81947937/4c37fc1d-a954-49b6-b0f6-9712be946575)

#### Competition results: Average wins/ties/loses 12.7-2-25 | win rate - 32%
![5101ea8b7476a473e2c60e5300401f7](https://github.com/COMP90054-2023s2/a3-2-5-years-training/assets/81947937/5fcf252c-9a3a-4800-88e0-a88a34c4819e)

#### Strategy summary
The performance of the agents improves comparing to the first version. However, in this model, the two agents will only attempt to capture opponents' Pac-Man if they are close enough, and they won't return to our team's region to actively search for enemies. Consequently, if
the opponent models are greedy and attempt to eat all the foods and carry it away at once, our agents have a high likelihood of losing as shown in the video.

----
## Final Agent - The Attacker/Defender agents
----
We can see that assigning both the two agents with offensive task is not a good choice. 

Similarly, simply designating one agent as offensive and the other as defensive isn't an optimal strategy either. If our attacker is constantly pursued by an enemy's ghost and our defender focuses solely on safeguarding our food, both agents lose their ability to search for food. Consequently, our score will stop increasing.

Therefore, our strategy is let the agents automatically choose to be a attacker or a defender base on the current game state.

### Demo Video (Red Team)
![Untitled design (3)](https://github.com/COMP90054-2023s2/a3-2-5-years-training/assets/81947937/78fb89ff-670a-44d4-9f3b-a1003a15fd06)


#### Competition results: Average wins/ties/loses 23.7-4-12.3 | win rate - 59%
![52bf73402d610ef8a83c0dbdd0e4b8f](https://github.com/COMP90054-2023s2/a3-2-5-years-training/assets/81947937/49f10692-95af-47ab-b7e8-2d1a77f6e9d3)


#### Strategy summary
From the demo video, it is evident that the orange agent transitions to a 'defender' role upon detecting invaders. Once it successfully eliminates the invaders, it reverts to an 'attacker' role to collect food. This strategic adaptation significantly enhances overall performance, resulting in a commendable 59% win rate. Nonetheless, there is room for further improvement, and potential techniques for enhancement have been discussed in the 'Design Choice - A* Search Algorithm' section.