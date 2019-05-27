## Description
<!-- blank line -->

**Author:**
LIUYI CHAI



### Design Decisions Made

In my program, I chose to use the Heuristic and A-star combining with the basic approach that returns best action by computing the features& weights. The Heuristic technique is mainly used to find the best path to a certain position.

**Design 1:** 
Patrol around the border
* Defined a method to return all the positions on the border line. This method will be called in the getFeatures method to pick a target in random.
* Removed the stop action from actions list in chooseAction method
* This function is mainly implemented in the getFeatures method as “toBorderOrFood” feature

**Design 2:**
Locate the position where the pacdots disappeared when the invader is out of my sight
* Defined a global variable to restore the food list that I need to defend. In every state I’ll compare the defendingFoodList with the food left in my territory, once the food in my territory reduced, I’ll locate the position where the food disappeared as a target, and update the global variable
* Added an “if” clause to update the defending food list when the food in my territory increased
* This function is mainly implemented in the getFeatures method as “toBorderOrFood” feature

**Design 3:**
Keep close to the opponent near the border and move step by step with it
* Defined a feature called “nearDist” and assign it with the minimum distance between the agent and the opponents
* Removed all the actions that will lead the agent to become a pacman from the legal actions list under this situation in chooseAction class

**Design 4:**
When in scared state, follow the invader but reverse direction if the distance between them is 1
* Called the reverse feature and assign it to 1 when it’s time to escape
* Assigned the “onDefense” feature to 0 so that the agent can cross the border when escaping

**Design 5:**
Find a best path to the position where the pacdots disappeared
* Called the A* method to get a list of actions, and return the first action in the chooseAction method
* If the running time is out or the program is overloaded, it will return nothing and just skip the A* to find the path by the basic approach that return best action by feature& weight and values.

### Challenges Experienced
* The agent always chooses to stop when patrolling
* Can’t detect the invader if it’s far from the agent and out of its sight
* Can’t detect reduction of food when someone was eaten and split its pacdots before
* Easy to be eaten by the opponent when staying close to it at the border because the agent may cross the border and become pacman for one step
* Sometimes the scared agent will get stuck in an alley when escaping
* The A-star is not efficient enough that sometimes it doesn’t work when the running time is over 1s

### Possible Improvements
* Use the Monte-Carlo tree search to simulate several steps when escaping to avoid the dead areas 
* Find another heuristic used in the A* to improve its efficiency
* Try some other strategies such as forcing the invader into a dead area and stop before killing him if we've got more scores; offending or defending together under some situations.



## Experimental Section
<!-- blank line -->

### Performance


| Approaches               | Justification| Performance         | 
|--------------------------|:-------------------------------------------------------|:---------------|
|Use A-star to find path|A-star can be a good alternative to the basic approach that defining a feature with minimum maze distance then computing the value with weight|Average | 
|Stick to the opponent on the border|By doing so, it's difficult for the opponent gets an opportunity to invade|Good  | 
|Keep following the the invader when I'm scared until the dist is 1  |This strategy is for grabbing every opportunity to kill the invader once the scared state’s time is up |Average|
|Locate the position where the pacdots disapearred|It is a smart strategy to detect the invader when he is out of sight|Good|

### Discussion
When testing the first approach, the agent could find the path accurately, but sometimes severe delay occurred. Since the A-star was called in every game state and repeatedly computed the expansion, the running time was easy to be more than 1s. A simple but unsatisfied way to fix the problem is adding a timer in the A-star and just quitting the algorithm when time is out. But anyways, in most situations the A-star worked well and it's at least better than the basic approach. There are a lot of work to do with the algorithm in the future to find a decent way to fix this problem.

The agent could improve the success rate of defending when testing the second approach, but easy to waste time with the defensive agent of the opponent team. Even so, the agent could detect the invader easily not only because the "sticking" feature is just a second choice when there is no danger, but also because the the map is not big. Therefore, it is overall a successful attempt to improve the defending.

In the third test, the agent done a good job when the invader chose to eating pacdots instead of attacking, but sometimes failed to escape when the invader chased and the defender escaped into an dead area. This problem can be resolved by implementing the Monti-Carlo tree search, but it may aggravate the delay of running time, so it's not necessary to bring the Monti-Carlo in because it's not a big problem in the actual competition.

When testing the last approach, the agent could detect the position rapidly, but when the food left in my territory is too little, it will take a long time to detect the invader. It may be resolved by defining a situation that when the food in my territory is less than 6, the agent should patrol around the food. But this strategy is sort of useless because the left food always spreads wide in the map. 





