# Pre Reqs
- MDP formulations - Gym , dm-control 
- Physics simulation -- MuJoCo


## MDP formulations - [Gym docs](https://www.gymlibrary.ml/)
- env = gym.make('hopper-v3')
- obs = env.get_obs()
- obs_next, rewards, done, env_info = env.step(actions)
- obs = env.reset()

## Physics sim: MuJoCo
- [sim.model](https://github.com/deepmind/mujoco/blob/main/include/mujoco/mjmodel.h) - non temporal data
- [sim.data[t]](https://github.com/deepmind/mujoco/blob/main/include/mujoco/mjdata.h) - temporal data
- sim.forward() # forward kinematic
- sim.step() # time integration

