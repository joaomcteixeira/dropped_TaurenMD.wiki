This page gathers the list of all user configurable actions in Tauren-MD.  

All actions are functions inside Tauren-MD modules, that are stored inside `tauren` directory; if you are a developer please go forward exploting it if you wish `;-)`.

The tables bellow describe the actions available, the `config entry` columns gives the direct command to add to the `actions` dictionary inside the `tauren_config.json` - read further [here](https://github.com/joaomcteixeira/Tauren-MD/wiki/User-Interface).

# Transform actions

Transform actions, as the name says, are all those actions that somehow transform the MD trajectory. They are found inside the module `tauren.core.transform`.

| Name | config entry  | Second Header |
| ------------- | ------------- | ------------- |
| Reduce Equidistant | Reduces trajectory in equidistant frames separated by <step>... [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#reduce_equidistant)| `"reduce_equidistant": [true, {"step":10}]`  |
| Remove Solvent  | Removes solvent from Trajectory | `"remove_solvent": [true, {}]` |
| Image Molecules | Performs [MDTraj.Trajectory.image_molecules](http://mdtraj.org/development/api/generated/mdtraj.Trajectory.html#mdtraj.Trajectory.image_molecules) | `"try_mdtraj_image_molecules": [true, {"anchor_molecules": null, "other_molecules": null, "sorted_bonds": null, "make_whole": null}]` |

# Export actions

Export actions, as the name says, are all those actions that relate to exporting something from the MD trajectory. They are found inside the module `tauren.core.export`.

| Name | config entry  | Second Header |
| ------------- | ------------- | ------------- |
| Frames2PDB | Extracts trajectory frames to PDB files... [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#frames2pdb) | `"frames2PDB": [true, {"frames": "all", "suffix":"_"}]` |
| save_traj | Saves trajectory to file... [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#save_traj) | `"save_traj": [true, {"file_name": "traj_OUTPUT.dcd", overwrite=true}]` |
