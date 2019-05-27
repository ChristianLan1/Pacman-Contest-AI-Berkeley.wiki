## Description
<!-- blank line -->

**Author:**
XINJIE LAN

### Design Decisions Made


For the attacking agent, I designed and implemented approximate q learning and A Star search. I have incrementally built 15 versions of attacking agent. In the final version, my attacking agent is able to eat dots, escape from ghost, get capsule, kill ghosts, and take a detour to enter the enemy territory. The approximate q learning is the main frame work here for my agent to attack. I used this technique because the formula I learnt from the lecture is easy to understand. Although features took me a lot of time to define, the weights that used to learn is given as wia ←wia + α[r + γmaxa’Q(s’, a’ ) − Q(s, a)] fi(s). The A Start search only implemented when there is a tie position which my agent and enemy agent detect each other on the border. The idea is that when they get stuck on the border, my agent can use A Star to search a path from my side to any point of the border. I met a lot of difficulties when I doing this project and came up with different approaches to overcome them. I’ll introduce some of the main challenges below. 


### Challenges Experienced

First, defining of good features in order to make my Pacman start running in the first three versions was hard. The feature of distances was too large. It results that the weights will be extremely huge and diverge eventually. So I had to normalize them. Also, the reward was set to zero at the first place, and this results that my Pacman didn’t move at all. So I tried several negative constants and finally set it relate to the current score and food. 
Second, when I implementing A Star search, the definitions of successors took me a lot of time, I thought I could directly use the method which is provided in the game class to generate the successors. However, I noticed that it can only generate at most two successors. I had to define my own successors, and these successor states had to meet some requirements in avoid of illegal actions.  
Third, the unexpected learning outcome really caused me a huge problem. For example, when an enemy is chasing my agent with one step close, it will go back to home. Sometimes, when it finds there is a food on his way back, he doesn't care about running anymore. He would get the food and died. In order to solve this problem, I had to added a feature and set a decision tree that when to invoke this feature. For example, I set a feature which function is search the food which is not surrounded by three walls. This is achieved by delete the corner food from the food list and set the distance to food to be zero. The definition of this feature is the distance to the non-corner food. Only when the successor position equal to the corner food, this feature will be invoked. In this way, my Pacman increased his survival chance greatly. 


### Possible Improvements

Use the Monte-Carlo tree search to simulate several steps when escaping to avoid the dead areas 
The further improvement for this agent is that reward functions can be studied more. Now it’ only related to the food list and score, a more sophisticate reward function like potential functions will help find a good reward so the learning process would be quick. What’s more, sometimes the A Star search cannot find a path to the goal point because the time limitation. The current heuristic is just the min distance from the nodes expanded to the goal. A better heuristic function can be designed to expand fewer nodes.


## Experimental Section
<!-- blank line -->

### Performance


| Approaches               | Justification| Performance         | 
|--------------------------|:-------------------------------------------------------|:---------------|
|“Corner Food” feature|When the pacman is chasing, it will not eat corner food |Good | 
|“Path Planning”|Detour to enter enemy territory when equilibrium state happen|Good  | 
|“Eat Ghost” feature |When the ghost is scared, it will chase and eat ghosts |Adequate|
|Time & Score Trade Off |Pacman will return to home food when he is carrying more than 6 dots|Adequate|

### Discussion
For the “Corner Food” approach, it performs relative good when stealing a food. When the enemy ghost sticks to my agent as soon as I enter their territory, this feature will help me safely get a food because it will not directly going into a dead corner. However, the problem for this approach is that if the food is right next to the corner food, it cannot distinguish this situation and could possibly run into an alley. If the map has a lot of food which right next to the corner food, the performance might not be that good. Compare to without using this feature, the agent will go into the corner for sure, so this feature relatively reduced this situation. 

For the “Path Planning” approach, it performs very well when there are a lot of walls sitting on the border of territories. In this way, my agent can run into the enemy territory without detection. However, if there is no wall on the border, enemy still could possibly stick to my agent. 

For the “Eat Ghost” approach, when I studied the replays from pre-contest, I noticed that for those of enemy defending agent who can run when scared, this approach performs very bad. My agent would sacrifice getting food time to chasing the enemy. However, for those of who don’t know running, this approach works very well. In the last version, I set the eating ghost time to be 8 steps and then let it eats more food. When the scared time left to 12 seconds, my Pacman will return to home. 

The “Time & Score Trade Off” approach is the result of observing pre-contest. I have experimented three scenarios: eating as much as he can, eating four dots then go home, eating six dots then go home. I found when get six dots then go home and start attacking again, we have the highest ranking which is 28/142. However, the disadvantage is that when we face the enemy who has two attacking agents, the results are extremely bad because my Pacman does not eat as fast as they do. 

