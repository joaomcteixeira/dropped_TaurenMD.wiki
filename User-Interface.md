Tauren-MD is built such that all its functionalities can be used without requiring any programming skills to the user.  

The only necessary requirement is to configure the `config.json` file according to your preferences and run the `tauren_main.py` file.

# tauren_main.py

To get help on how to run the `tauren_main.py` file simply run:

```
python tauren_main.py -h
```

# Tauren-MD configuration file

The Tauren-MD configuration file, [tauren_config.json](https://github.com/joaomcteixeira/Tauren-MD/blob/master/tauren_config.json), is a JSON dictionary. It is composed of two main blocks (dictionaries):

1. "Input Data"
1. "Actions"

## Input Data

The `"input_data"` dictionary inside the `tauren_config.json` file, contains the `PATHS` to the necessary input data. In the current version those are `trajectory` and `topology`, repectively, the path to the trajectory and topology files. These files should be as described by `openlib.load_traj()`:

```
- traj_file (str): trajectory file name (path)
    Formats allowed: ".xtc", ".nc", ".trr", ".h5", ".pdb",
        ".binpos", ".dcd"

- topo_file (str): topology file name (path)
    Formats allowed: ".pdb" and ".cif"
```

If the input data is not provided in the JSON file, it should be provided via the OPTIONAL ARGUMENTS `--trajectory` and `--topology` of the `tauren_main.py` (see `python tauren_main.py -h`). If input data is provided in the JSON file but also in the OPTIONAL ARGUMENTS, the OPTIONAL ARGUMENTS will prevail.

## Actions

The `"actions"` dictionary contains all the _actions_ that will be performed by the Tauren-MD workflow BY ORDER `:-)`. 

The `actions` dictionary `keys` are the name of the action to be perform, and each key's `value` is a list where the first element is a boolean (`true` or `false`) that specifies whether that action will be performed and the second element is a dictionary of the `kwargs` of the function that is associated with that action. For example:

```json
"actions": {
    "remove_solvent": [true, {}],
    "reduce_equidistant": [true, {"step":10}],
    "frames2PDB": [true, {"frames": "all", "suffix":"_"}]
    }
```

with this configuration, Tauren-MD will (by order):

1. remove solvent molecules from trajectory
1. reduce the trajectory in equidistant frames spaced by 10 frames
1. export all frames from the reduced trajectory

# Add and remove actions

To activate (add) or inactivate (remove) an action you can either set the boolean flag to `false` or remove that entry from the `actions` dictionary, for example:

_this:_

```json
"actions": {
    "remove_solvent": [true, {}],
    "reduce_equidistant": [false, {"step":10}],
    "frames2PDB": [true, {"frames": "all", "suffix":"_"}]
    }
```

_is equal to this:_

```json
"actions": {
    "remove_solvent": [true, {}],
    "frames2PDB": [true, {"frames": "all", "suffix":"_"}]
    }
```

Also, when adding actions, REMEMBER to add the trailing comma `,` after the action command, EXCEPT for the last action - see the examples above.

If a given action does not has additional options, an empty dictionary `{}` should be passed as second element of the configuration list, as is the case of `"remove_solvent": [true, {}]`.

You can access the full list of actions and its options [here](https://github.com/joaomcteixeira/Tauren-MD/wiki/List-of-Actions).
