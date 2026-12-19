# Autosaved RL pendulum responses

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)

## Reflective check-ins

### background_design_parts

Observation: the pole angle (and angular velocity) plus cart position. Action: push the cart left or right with a force. Reward: +1 for every timestep the pole stays upright, with the episode ending (no more reward) when it falls past the angle limit.

### ethical_observation_vs_reward

No, seeing the animal alone does not give the agent a reason to avoid it. The distance to the animal is only another number in its observation and it only matters if the reward or the episode ending makes hitting the animal costly. If there is no penalty, the agent could go straight through the animal if that is the easiest way to keep the pole up. This is like the grid game where the spike only mattered because the reward made it bad. In this mission, hitting the animal does end the episode, so the agent would still learn to avoid it to keep getting reward. However, that is because it wants to keep balancing rather than because it cares about the animal.

### evaluation_replay_curve_DQN_300

### evaluation_replay_curve_DQN_370

The replay did match the reward curve. The CartPole score graph started near 0, climbed quickly after about 75 episodes and got close to 300 at around episode 125. It mostly stayed near 300 after that besides a dip at around episode 170 (mean of 285.4 and best of 300). The replay lasted the full 300 steps with a CartPole score of 180 which is well past the 100 step goal, and the cart never hit the animal.

### evaluation_replay_curve_Q-learning_500

The replay did match the reward curve. The CartPole score graph started at around 20 to 30 steps and climbed past 100 after about 300 episodes, reaching 300 near the end. The replay balanced the pole for 180 steps which is above the 100 step goal. However, the curve is still pretty noisy (mean of 135 and best of 300) so the policy is not perfect, but it is still better than the early episodes.

### pendulum_state_variables

The pole angle (radians) tells me how far it is leaning; a positive angle means it's leaning right. The pole angular velocity tells me whether it's still rotating and which way: positive means it's falling further right, near zero means it has stopped, negative means it's swinging back.

### policy_map_reading_DQN_300

### policy_map_reading_DQN_370

In the blue region, the pole angle is negative (leaning left) and the angular velocity is below the diagonal line (not rotating or falling left). In this state, the agent prefers a push of -10 to the left to get the cart back under the pole. The red region above the line is the opposite where it pushes right. This map is drawn with the cart at x = 0, which is where the animal is, so the agent would rarely be in these exact states.

### policy_map_reading_Q-learning_500

In the red region, the pole angle is positive (leaning right, 0 to about 10 degrees) and the angular velocity is positive (still falling right). In this state, the agent prefers a push of +10 to the right. This is because pushing the cart right moves it back under the pole. The blue region on the opposite side shows the agent pushing left (-10) when the pole leans and falls left.

## Mission explanations

### mission_1

**Reward:** I chose reward = 1 x alive each step as the CartPole score is the number of steps the pole stays balanced, so this reward lines up with the goal. When the pole falls, the episode ends and the agent no longer gets any reward. This means that the agent learns to avoid the states that lead to a fall. It is also simple and did not need any weights to be tuned.

**Observation:** I chose pole angle and pole angular velocity as the angle tells the agent which way the pole is leaning while the angular velocity tells it which way and how fast it is falling. This is enough to decide which way to push. I left out cart position and cart velocity because each observation is split into 8 buckets, so every extra one multiplies the size of the Q-table by 8. With two observations, there are 64 states (8 x 8) rather than 4,096 so the table fills in much faster. One limitation is that the agent cannot see if the cart is drifting towards the edge of the track.

**Action:** I used push left (-10) and push right (+10). These are the minimum needed to correct a lean in either direction and with only two actions, the Q-table stays small (2 values per state) so training is faster. A force of 10 is strong enough to catch the pole without overshooting too much. I did not include no push since the pole is almost always falling one way so doing nothing is rarely the best move.

**Policy Map:** The preferred push map shows that the agent learned to push the cart towards the side that the pole is falling. When the pole leans right and rotates right, it pushes right (red) and when it leans left and rotates left, it pushes left (blue). This moves the cart back under the pole. The state value map is highest (yellow) when the angular velocity is small as those states lead to more steps survived. The value drops off (dark) at the top and bottom where the pole is spinning fast since those states usually end in a fall. Like the grid-game notebook, each bucket is a row and the color shows the best move the agent wrote down for it.

### mission_2

**Reward:** I chose reward = 1 x alive - 8 x fell - 2 x |pole angle| - 1 x |cart position|. The alive term rewards every step the pole stays up while the -8 fell term gives a large penalty when it falls, so the agent learns to avoid falling. The -2 x |pole angle| term gives a smaller penalty the more the pole leans which gives the DQN a clearer signal than only using alive. The -1 x |cart position| term is for the centering part of the mission as the reward goes down the further the cart moves from the center. My first try with alive + cos(cart position) only lasted about 10 steps.

**Observation:** I used all four observations: cart position, cart velocity, pole angle and pole angular velocity. The pole angle and angular velocity are needed to balance the pole like in Mission 1. However, this mission also needs the cart to stay near the center, so the agent needs cart position to know where it is on the track and cart velocity to know if it is drifting away. Unlike the Q-table, the DQN does not split the observations into buckets so adding more observations does not make the table blow up in size. With all four, the cart only drifted an average of 2% of the half-track from the center.

**Action:** I kept the same two actions as Mission 1, push left (-10) and push right (+10). These are enough to correct the pole in either direction and also to move the cart back towards the center. With only two actions, the network only has to compare two Q-values for each state so it learns faster. A force of 10 is strong enough to catch the pole without overshooting too much.

**Policy Map:** The preferred push map is mostly split by a smooth diagonal line. In the red band above the line, the agent pushes right and below it (blue), it pushes left. This means that the agent pushes the cart towards the side the pole is falling so it can get back under it. The line is tilted as the agent will still push right when the pole leans slightly left if the pole is already rotating right fast enough, and the same goes for the other way. There is also a blue strip along the very top and a small red corner at the bottom left, but these are extreme spins the agent almost never reaches so the network's guesses there do not mean much. The state value map is highest (yellow) along a band through the middle where the pole is close to upright and lowest (dark) in the top right and bottom left corners where it is leaning and spinning the same way fast. Unlike the grid-game notebook and the Q-table, there are no separate rows as the network estimates a value for every state, which is why both maps are smooth.

### mission_3

**Reward:** I chose reward = 1 x alive - 8 x fell - 2 x |pole angle| - 10 x hit animal - 1 x |cart velocity|. The alive, fell and pole angle terms are the same as Mission 2 so the agent learns to balance. I removed the -1 x |cart position| term from Mission 2 because it pushes the cart towards the center, which is where the animal is. Instead, I added -10 x hit animal so that hitting the animal is costly and -1 x |cart velocity| so that the cart stays on its own side rather than drifting. With this reward, the cart balanced for the full 300 steps without hitting the animal. However, in an earlier run with the same reward, the cart slowly drifted into the animal at step 139, so the result can change between training runs.

**Observation:** I used cart velocity, pole angle, pole angular velocity and distance to animal. The pole angle and angular velocity are needed to balance like in the other missions and cart velocity tells the agent if it is drifting. The distance to animal is required for this mission and it tells the agent which side of the animal it is on and how close it is. I left out cart position since the animal is fixed at the center, so distance to animal already gives the same information. However, seeing the animal is only useful because the reward and the episode ending make hitting it costly.

**Action:** I kept push left (-10) and push right (+10) like Missions 1 and 2. These are enough to balance the pole and to move the cart away from the animal in either direction. I did not include no push since the pole is almost always falling one way so doing nothing is rarely the best move. One downside is that with only full pushes, the cart is always being pushed one way or the other and never stays completely still, which may be why an earlier run slowly drifted towards the animal.

**Policy Map:** The preferred push map is split by a smooth diagonal line like Mission 2. Above the line (red), the agent pushes right and below it (blue), it pushes left. This means that the agent pushes the cart towards the side the pole is falling so it can get back under it. The state value map is highest (yellow) along the middle band where the pole is close to upright and lowest (dark) in the top right corner where the pole is leaning right and spinning right fast. However, these maps are drawn with the cart at x = 0, which is right on the animal, and they do not change with the distance to the animal. As such, the maps only show what the agent learned about balancing and not how it learned to stay away from the animal.

## Final reflection

1. This activity made me think about how much of reinforcement learning comes down to the reward rather than the algorithm. Changing the reward, along with a few training settings, was what made the difference between an agent that only balanced for 10 steps and one that lasted the full 300 steps.
3. Mission 3 showed me that an agent does not care about something just because it can see it. The agent could see the distance to the animal but it only avoided it because hitting it was penalized. This made me realize that if people are not careful with what they reward, a robot could cause harm while still doing exactly what it was told to do.
4. What stood out to me was how different two training runs could be with the same settings. In one run, the cart slowly drifted into the animal but in another, it stayed away for the whole episode.
