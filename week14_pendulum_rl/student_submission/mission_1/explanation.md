# Mission 1 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: Q-learning
- Observations: pole_angle, pole_angular_velocity
- Actions: -10, 10
- Reward function: 1 x alive each step
- Steps balanced: 189
- Mean cart offset: 26.9% of half-track

## Explanations

### Reward

I chose reward = 1 x alive each step as the CartPole score is the number of steps the pole stays balanced, so this reward lines up with the goal. When the pole falls, the episode ends and the agent no longer gets any reward. This means that the agent learns to avoid the states that lead to a fall. It is also simple and did not need any weights to be tuned.

### Observation

I chose pole angle and pole angular velocity as the angle tells the agent which way the pole is leaning while the angular velocity tells it which way and how fast it is falling. This is enough to decide which way to push. I left out cart position and cart velocity because each observation is split into 8 buckets, so every extra one multiplies the size of the Q-table by 8. With two observations, there are 64 states (8 x 8) rather than 4,096 so the table fills in much faster. One limitation is that the agent cannot see if the cart is drifting towards the edge of the track.

### Action

I used push left (-10) and push right (+10). These are the minimum needed to correct a lean in either direction and with only two actions, the Q-table stays small (2 values per state) so training is faster. A force of 10 is strong enough to catch the pole without overshooting too much. I did not include no push since the pole is almost always falling one way so doing nothing is rarely the best move.

### Policy_Map

The preferred push map shows that the agent learned to push the cart towards the side that the pole is falling. When the pole leans right and rotates right, it pushes right (red) and when it leans left and rotates left, it pushes left (blue). This moves the cart back under the pole. The state value map is highest (yellow) when the angular velocity is small as those states lead to more steps survived. The value drops off (dark) at the top and bottom where the pole is spinning fast since those states usually end in a fall. Like the grid-game notebook, each bucket is a row and the color shows the best move the agent wrote down for it.