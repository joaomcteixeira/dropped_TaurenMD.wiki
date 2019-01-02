```
Updated to version: 2.0.0
```

# communicate

`from tauren import communicate`

## read

### load_json_config

```
load_json_config(config_path)
    Loads configuration JSON file into a collections.namedtuple()
    
    Parameters:
    
        - config_path (str): path to .json file
    
    Returns:
    
        - namedtuple() with 'typename' = 'config and 'field_names'
            the JSON config keys.

```

### load_traj

```
load_traj(traj_file, topo_file)
    Loads MD trajectory.
    
    Parameters:
    
        - traj_file (str): trajectory file name (path)
            Formats allowed: ".xtc", ".nc", ".trr", ".h5", ".pdb",
                ".binpos", ".dcd"
        
        - topo_file (str): topology file name (path)
            Formats allowed: ".pdb" and ".cif"
    
    Returns:
    
        - mdtraj.Trajectory object
        (http://mdtraj.org/1.9.0/api/generated/mdtraj.Trajectory.html)
```

## export

`from tauren.core import export`

### frames2PDB

```
frames2PDB(traj, frames="all", suffix="_"):
    """
    Extracts trajectory frames to PDB files using <sufix> name.
    
    Parameters:
    
        - frames (opt, str): frame or range of frames to extract
            (INCLUSIVE), examples:
                "0", "0:", ":500", "10:50", "1,40,65,100"
            Defaults to "all" -> extracts all frames
        
    """
```

### save_traj

```
save_traj(traj, file_name="traj_output.dcd", overwrite=True):
    """
    Saves trajectory to <file_name>.
    Trajectory format is given by extension name.
    
    Uses mdtraj.Trajectory.save()
    
    Parameters:
    
        - file_name (str): name of the output trajectory file.
        
        - overwrite (bool): if file_name already exists, overwrites it.
    """
```

# transform

`from tauren import transform`

## transform

### reduce_equidistant

```
reduce_equidistant(traj, step=1):
    """
    Reduces trajectory in equidistant frames separated by
    <step> frames.
    
    Parameters:
    
        - traj (MDTraj.Trajectory): the trajectory to modify
        
        - step (int): the number of steps between
        equidistant frames. Defaults to 1.
    
    Returns:
    
        - modified trajectory (MDTraj.Trajectory)
    """
```

### remove_solvent

Performs [MDTraj.Trajectory.remove_solvent()](http://mdtraj.org/development/api/generated/mdtraj.Trajectory.html#mdtraj.Trajectory.remove_solvent).

```
remove_solvent(traj, exclude=None):
    """
    Removes solvent from Trajectory.
    
    Parameters:
    
        - traj (MDTraj.Trajectory)
        
        - accepts same parameters as MDTraj.Trajectory.remove_solvent()
    
    Returns:
        
        - solventless trajectory (MDTraj.Trajectory)
    """
```

### mdtraj_image_molecules

Performs Performs [MDTraj.Trajectory.image_molecules()](http://mdtraj.org/development/api/generated/mdtraj.Trajectory.html#mdtraj.Trajectory.image_molecules).

```
mdtraj_image_molecules(
        traj,
        anchor_molecules=None,
        other_molecules=None,
        sorted_bonds=None,
        make_whole=True
        ):
    """
    Performs MDTraj.Trajectory.image_molecules, accepts same arguments.
    
    Returns:
    
        - modified trajectory
    """
```
