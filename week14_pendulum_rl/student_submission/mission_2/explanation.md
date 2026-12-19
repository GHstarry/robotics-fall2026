# Mission 2 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: DQN
- Observations: cart_position, cart_velocity, pole_angle, pole_angular_velocity
- Actions: -10, 10
- Reward function: 1 x alive each step + -8 x fell + 1 x pole angle + 1 x cart position
- Steps balanced: 300
- Mean cart offset: 2.4% of half-track

## Explanations

### Reward

I chose reward = 1 x alive - 8 x fell - 2 x |pole angle| - 1 x |cart position|. The alive term rewards every step the pole stays up while the -8 fell term gives a large penalty when it falls, so the agent learns to avoid falling. The -2 x |pole angle| term gives a smaller penalty the more the pole leans which gives the DQN a clearer signal than only using alive. The -1 x |cart position| term is for the centering part of the mission as the reward goes down the further the cart moves from the center. My first try with alive + cos(cart position) only lasted about 10 steps.

### Observation

I used all four observations: cart position, cart velocity, pole angle and pole angular velocity. The pole angle and angular velocity are needed to balance the pole like in Mission 1. However, this mission also needs the cart to stay near the center, so the agent needs cart position to know where it is on the track and cart velocity to know if it is drifting away. Unlike the Q-table, the DQN does not split the observations into buckets so adding more observations does not make the table blow up in size. With all four, the cart only drifted an average of 2% of the half-track from the center.

### Action

I kept the same two actions as Mission 1, push left (-10) and push right (+10). These are enough to correct the pole in either direction and also to move the cart back towards the center. With only two actions, the network only has to compare two Q-values for each state so it learns faster. A force of 10 is strong enough to catch the pole without overshooting too much.

### Policy_Map

The preferred push map is mostly split by a smooth diagonal line. In the red band above the line, the agent pushes right and below it (blue), it pushes left. This means that the agent pushes the cart towards the side the pole is falling so it can get back under it. The line is tilted as the agent will still push right when the pole leans slightly left if the pole is already rotating right fast enough, and the same goes for the other way. There is also a blue strip along the very top and a small red corner at the bottom left, but these are extreme spins the agent almost never reaches so the network's guesses there do not mean much. The state value map is highest (yellow) along a band through the middle where the pole is close to upright and lowest (dark) in the top right and bottom left corners where it is leaning and spinning the same way fast. Unlike the grid-game notebook and the Q-table, there are no separate rows as the network estimates a value for every state, which is why both maps are smooth.