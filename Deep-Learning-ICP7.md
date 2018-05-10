## Deep Learning ICP - 7

Defining Problem: 

1.Program a new simple version game for CartPole without considering DQN

2.Try the same code with another game like MountainCar-v0(how the scores change? You should be able to analysis the score)

### End Outputs:

#### Running CartPole without DQN:

There was no learning, and the robot failed completely. Running CartPole without the DQN made the pole just drop and move straight to the side.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-ICP7/Documentation/pic1.PNG)

#### Code:
 import random
 import gym
 import numpy as np
 from collections import deque
 from keras.models import Sequential
 from keras.layers import Dense
 from keras.optimizers import Adam

 env = gym.make('CartPole-v0')
 env.reset()
 for _ in range(1000):
     env.render()
     env.step(env.action_space.sample())

#### Running CartPole with DQN:

This picture shows the computer balancing the pole.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-ICP7/Documentation/pic2.PNG)