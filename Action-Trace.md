Use `--log_action_trace true` option to save `action_trace.csv` in the log directory.

The CSV file will have the following format (with `-` indicating that the field is the same as before).

Use `minos/server/visualize_traces.js --trace_file <filename>` to visualize the action traces.

Example:
```
task,episode,sceneId,tick,px,py,pz,rotation,actions,actionArgs,forces
point_goal,1,mp3d.17DRP5sb8fy,0,-0.6081,0.5362,1.2773,,goal,
-,-,-,0,2.9483,0.5444,3.3210,3.2470,idle,
-,-,-,1,2.9483,0.5444,3.3210,3.2470,idle,
-,-,-,2,2.9483,0.5444,3.3210,3.2470,idle,
```

The `position` of the agent is given by `px,py,pz`.  The rotation of the agent about the up axis (Y) is given by `rotation` (in radians).  