## Deep Learning ICP - 7

Defining Problem: 

1.Program a new simple version game for CartPole without considering DQN

#### End Outputs:

#### Running CartPole without DQN:

There was no learning, and the robot failed completely. Running CartPole without the DQN made the pole just drop and move straight to the side.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-ICP7/Documentation/pic1.PNG)

#### Code:

 env = gym.make('CartPole-v0')
 env.reset()
 for _ in range(1000):
     env.render()
     env.step(env.action_space.sample())

#### Running CartPole with DQN:

This picture shows the computer balancing the pole.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-ICP7/Documentation/pic2.PNG)

#### Results after 1000 episodes:

After mulitple high scores I noticed that the computer would suddenly get a very bad score in the range of 100s and it seemed like the computer was trying different methods of balancing the pole and then it would start doing good again. The results were very promising and the computer frequently hit the score 499. 

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-ICP7/Documentation/pic3.PNG)

2.Try the same code with another game like MountainCar-v0(how the scores change? You should be able to analysis the score)

#### End Outputs:

#### Running MountainCar with DQN:

This picture shows the computer failing at completing the MountainCar game.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-ICP7/Documentation/pic4.PNG)

#### Results after 1000 episodes:

The computer hit a score of 199 almost every time and didn't seem to learn the game. The computer also never successfully completed the game.

![](https://github.com/kalyankilaru/CSEE5590_python_DeepLearning/blob/master/DL-ICP7/Documentation/pic5.PNG)

As the program keeps running, the score keeps decrease. The agent is using RL to tune the model and therefore decrease the error and improve the accuracy as the program runs.