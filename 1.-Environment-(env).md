# Features
RoboHive tasks are formulated as MPD environments, which are exposed using OpenAI gym API. In addition to them being feature complete in terms of gym environments, Robohive environment supports necessary features that make the robohive ecosystem unique for simulation as well as real world robotics. Below is a summary of Robohive features 
- Gym API
- Large diversity of tasks 
- Physically realistic task and scene simulation.
- Visually expressive tasks
- Support for common robotic hardware
- Simulation/hardware agnostic environment/ task definition
- Sim2real support 
- Vectorized/ batched envs to support MBRL 
- Support for visual observations
- Support for foundation models for visual latent representations.
- Dense and sparse rewards
- Success criterias for evaluations

# Basic Functionality
Next we outline basic functionalities of Robohive envs

1. Environment Registration 
2. Passing arguments to the environment
3. Forward an environment
4. Stepping an environment ahead in time
5. Env details
   - Action space - pos, delta pos
   - Observations + batched
   - Rewards + batched 
   - Env_infos 
   - Done 
6. Env close 

# Design Principles
Next we outline fundamental design principles behind RoboHive envs.
1. Simulation hardware agnostic - robot class
2. Partial observability – sim / sim_obsd
3. Batched rewards, observations
4. Env interpretability (obs / red dict)
5. Dict vs vector observations
6. Visual observations 
7. Visual representation features - R3M, RRL, VIP
