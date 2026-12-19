# Mission 3 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: DQN
- Observations: cart_velocity, pole_angle, pole_angular_velocity, animal_distance
- Actions: -10, 10
- Reward function: 1 x alive each step + -8 x fell + 1 x pole angle + -10 x cart or pole hit animal + 1 x cart velocity
- Steps balanced: 300
- Mean cart offset: 33.5% of half-track

## Explanations

### Reward

I chose reward = 1 x alive - 8 x fell - 2 x |pole angle| - 10 x hit animal - 1 x |cart velocity|. The alive, fell and pole angle terms are the same as Mission 2 so the agent learns to balance. I removed the -1 x |cart position| term from Mission 2 because it pushes the cart towards the center, which is where the animal is. Instead, I added -10 x hit animal so that hitting the animal is costly and -1 x |cart velocity| so that the cart stays on its own side rather than drifting. With this reward, the cart balanced for the full 300 steps without hitting the animal. However, in an earlier run with the same reward, the cart slowly drifted into the animal at step 139, so the result can change between training runs.

### Observation

I used cart velocity, pole angle, pole angular velocity and distance to animal. The pole angle and angular velocity are needed to balance like in the other missions and cart velocity tells the agent if it is drifting. The distance to animal is required for this mission and it tells the agent which side of the animal it is on and how close it is. I left out cart position since the animal is fixed at the center, so distance to animal already gives the same information. However, seeing the animal is only useful because the reward and the episode ending make hitting it costly.

### Action

I kept push left (-10) and push right (+10) like Missions 1 and 2. These are enough to balance the pole and to move the cart away from the animal in either direction. I did not include no push since the pole is almost always falling one way so doing nothing is rarely the best move. One downside is that with only full pushes, the cart is always being pushed one way or the other and never stays completely still, which may be why an earlier run slowly drifted towards the animal.

### Policy_Map

The preferred push map is split by a smooth diagonal line like Mission 2. Above the line (red), the agent pushes right and below it (blue), it pushes left. This means that the agent pushes the cart towards the side the pole is falling so it can get back under it. The state value map is highest (yellow) along the middle band where the pole is close to upright and lowest (dark) in the top right corner where the pole is leaning right and spinning right fast. However, these maps are drawn with the cart at x = 0, which is right on the animal, and they do not change with the distance to the animal. As such, the maps only show what the agent learned about balancing and not how it learned to stay away from the animal.