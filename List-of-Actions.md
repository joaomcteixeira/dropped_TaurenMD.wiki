This page gathers the list of all user configurable actions in Tauren-MD.  

All actions are functions inside Tauren-MD modules, that are stored inside `tauren` directory; if you are a developer please go forward exploting it if you wish `;-)`.

The tables bellow describe the actions available, the `config entry` columns gives the direct command to add to the `actions` dictionary inside the `tauren_config.json` - read further [here](https://github.com/joaomcteixeira/Tauren-MD/wiki/User-Interface).

# Transform actions

Transform actions, as the name says, are all those actions that somehow transform the MD trajectory. They are found inside the module `tauren.core.transform`.

| Name | config entry  | Second Header |
| ------------- | ------------- | ------------- |
| Reduce Equidistant | `"reduce_equidistant": [true, {"step":10}]`  | Reduces trajectory in equidistant frames separated by <step> frames. step (int): the number of steps between equidistant frames. Defaults to 1 |
| Remove Solvent  | `"remove_solvent": [true, {}]` | Removes solvent from Trajectory |
|Image Molecules | `"try_mdtraj_image_molecules": [true, {"anchor_molecules": null, "other_molecules": null, "sorted_bonds": null, "make_whole": null}]` | Performs [MDTraj.Trajectory.image_molecules](http://mdtraj.org/development/api/generated/mdtraj.Trajectory.html#mdtraj.Trajectory.image_molecules) |

# Export actions

Export actions, as the name says, are all those actions that relate to exporting something from the MD trajectory. They are found inside the module `tauren.core.export`.

| Name | config entry  | Second Header |
| ------------- | ------------- | ------------- |
| Frames2PDB | `"frames2PDB": [true, {"frames": "all", "suffix":"_"}]` | Extracts trajectory frames to PDB files using _sufix_ name. _frames_ (opt, str): frame or range of frames to extract (INCLUSIVE), examples: "0", "0:", ":500", "10:50", "1,40,65,100". Defaults to "all" -> extracts all frames |
| save_traj | `"save_traj": [true, {"file_name": "traj_OUTPUT.dcd", overwrite=true}]` | Saves trajectory to file, trajectory format is given by extension name. |
