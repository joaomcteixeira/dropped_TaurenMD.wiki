```
Updated to version: 2.1.0
```

This page gathers the list of all user configurable actions in Tauren-MD.  

All actions are functions inside Tauren-MD modules, that are stored inside `tauren` directory; if you are a developer please go forward exploting it if you wish `;-)`, you can read the full documentation [here](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation).

If you are a user and just want to use Tauren-MD, the tables bellow describe the actions available. Just choose them and configure the `config` file accordingly. You may wish to read first the [user documentation](https://github.com/joaomcteixeira/Tauren-MD/wiki/User-Interface).

# Transform actions

Transform actions, as the name says, are all those actions that somehow transform the MD trajectory. They are found inside the module `tauren.core.transform`.

| Name | Short description |
| ------------- | ------------- |
| Reduce Equidistant | Reduces trajectory in equidistant frames separated by <step>... [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#transform-1)|
| Remove Solvent  | Removes solvent from Trajectory... [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#remove_solvent) |
| Image Molecules | Wrap molecules to unit cell, centers in the solvent... [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#mdtraj_image_molecules) |

# Export actions

Export actions, as the name says, are all those actions that relate to exporting something from the MD trajectory. They are found inside the module `tauren.communicate.export`.

| Name | Short description |
| ------------- | ------------- |
| Frames2PDB | Extracts trajectory frames to PDB files... [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#frames2PDB) |
| save_traj | Saves trajectory to file... [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#save_traj) |

# Plotting

## RMSDs

| Name | Short description |
| ------------- | ------------- |
| Plot combined RMSDs | Plots combined RMSDs [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#plot_combined) |
| Plot Chains' RMSDs | Plots chains' RMSDs in different subplots [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#plot_chain_per_subplot)|
| Plot Chains' RMSDs in single subplot | [more](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#plot_chains_single_subplot) |
