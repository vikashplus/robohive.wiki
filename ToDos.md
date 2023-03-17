# ChangeLog 
v0.5 
- `env_base` refactored to better support visual tasks. Each envs now supports `get_obs`, `get_proprioception`, and `get_exteroception`. Note get_exteroception() has to be explicitly called for `self.extero_dct` to update.
- 


# ToDos
Hand Manipulation Suite 
- [ ] Change baoding envs to use xml models instead of precompiled mjb models.
- [ ] Can custom `get_env_state` and `set_env_state` be replaced with the default versions in `env_base`?
- [ ] Rename obj_vec_dict.py to obs_vec_dict.py
- [ ] Rename sim to SimHive

utils 
- [x] Consolidate all path utils in one file. Currently they are split in three place -- viz_paths, render_paths, path_utils.

Myo 
- [ ] harmonize the reorient and baoding between the myochallenge and non myochallenge 
- [ ] Add success visual indicators to the pan env.

Robot
- [ ] Add a simpler robot class 
- [ ] Merge real time gain updating on [Hardware_franka](https://github.com/vikashplus/mj_envs/pull/44/files)