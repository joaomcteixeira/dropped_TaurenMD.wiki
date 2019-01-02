```
Updated to version: 2.1.0
```

- [tauren/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#tauren)
        - [commons](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#commons)
        - [logger](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#logger)
    - [communicate/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#communicate)
            - [export](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#export)
            - [read](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#read)
    - [calculate/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#calculate)
            - [fromtraj](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#fromtraj)
    - [plot/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#plot)
            - [rmsds](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#rmsds)
    - [interface/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#interface)
            - [interface](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#interface)
    - [transform/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#transform)
            - [transform](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#transform)
# tauren/

```
Python Library Documentation: module __init__

NAME
    __init__

DATA
    __all__ = ['tlog', 'tcommons', '_core', 'tcomm', 'ttrans', 'tcalc', 't...


```

## commons


```
Python Library Documentation: module commons

NAME
    commons - CONTAINS COMMONS FUNCTIONS

DESCRIPTION
    Copyright © 2018-2019 Tauren-MD Project
    
    Contributors to this file:
    - João M.C. Teixeira (https://github.com/joaomcteixeira)
    
    Tauren-MD is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    Tauren-MD is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
    GNU General Public License for more details.
    
    You should have received a copy of the GNU General Public License
    along with Tauren-MD. If not, see <http://www.gnu.org/licenses/>.

FUNCTIONS
    int_slicer(slicer, top, *args, **kwargs)
        Returns a list of (integer) frames from a slicer string.
        
        Slicer can be of the following formats (INCLUSIVE):
            - "0"
            - "0,1,5,100"
            - "0:"
            - ":500"
            - "10:50"
            - "10:100:2"

DATA
    log = <Logger commons (DEBUG)>


```

## logger


```
Python Library Documentation: module logger

NAME
    logger - MODULE PROVIDES LOGGER TO TAUREN-MD

DESCRIPTION
    Copyright © 2018-2019 Tauren-MD Project
    
    Contributors to this file:
    - João M.C. Teixeira (https://github.com/joaomcteixeira)
    
    Tauren-MD is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    Tauren-MD is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
    GNU General Public License for more details.
    
    You should have received a copy of the GNU General Public License
    along with Tauren-MD. If not, see <http://www.gnu.org/licenses/>.

FUNCTIONS
    get_log(name)
        Configures logger for Tauren MD.

DATA
    log_file_name = 'tauren-md.log'
    tauren_log_config = {'disable_existing_loggers': False, 'formatters': ...


```

## communicate/

```
Python Library Documentation: module __init__

NAME
    __init__

DATA
    __all__ = ['read', 'export']


```

### export


```
Python Library Documentation: module export

NAME
    export - MODULE PROVIDES FUNCTIONS TO EXPORT TRAJECTORIES

DESCRIPTION
    Copyright © 2018-2019 Tauren-MD Project
    
    Contributors to this file:
    - João M.C. Teixeira (https://github.com/joaomcteixeira)
    
    Tauren-MD is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    Tauren-MD is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
    GNU General Public License for more details.
    
    You should have received a copy of the GNU General Public License
    along with Tauren-MD. If not, see <http://www.gnu.org/licenses/>.

FUNCTIONS
    frames2PDB(traj, *args, frames='all', prefix='_', **kwargs)
        Extracts trajectory frames to PDB files using <sufix> name.
        
        Parameters:
        
            - frames (opt, str): frame or range of frames to extract
                (INCLUSIVE), examples:
                    "0", "0:", ":500", "10:50", "1,40,65,100"
                Defaults to "all" -> extracts all frames
            
            - prefix (opt, str): the prefix name for extracted PDBs.
                Defailts to "_"
    
    save_traj(traj, *args, file_name='traj_output.dcd', overwrite=True, **kwargs)
        Saves trajectory to <file_name>.
        Trajectory format is given by extension name.
        
        Uses mdtraj.Trajectory.save()
        
        Parameters:
        
            - file_name (str): name of the output trajectory file.
            
            - overwrite (bool): if file_name already exists, overwrites it.

DATA
    log = <Logger export (DEBUG)>


```

### read


```
Python Library Documentation: module read

NAME
    read - MODULE PROVIDES FUNCTIONS TO OPEN TRAJECTORIES

DESCRIPTION
    Copyright © 2018-2019 Tauren-MD Project
    
    Contributors to this file:
    - João M.C. Teixeira (https://github.com/joaomcteixeira)
    
    Tauren-MD is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    Tauren-MD is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
    GNU General Public License for more details.
    
    You should have received a copy of the GNU General Public License
    along with Tauren-MD. If not, see <http://www.gnu.org/licenses/>.

FUNCTIONS
    load_json_config(config_path)
        Loads configuration JSON file into a collections.namedtuple()
        
        Parameters:
        
            - config_path (str): path to .json file
        
        Returns:
        
            - namedtuple() with 'typename' = 'config and 'field_names'
                the JSON config keys.
    
    load_traj(traj_file, topo_file)
        Loads MD trajectory.
        
        Parameters:
        
            - traj_file (str): trajectory file name (path)
                Formats allowed: ".xtc", ".nc", ".trr", ".h5", ".pdb",
                    ".binpos", ".dcd"
            
            - topo_file (str): topology file name (path)
                Formats allowed: ".pdb" and ".cif"
        
        Returns:
        
            - tuple (mdtraj.Trajectory object, )
            (http://mdtraj.org/1.9.0/api/generated/mdtraj.Trajectory.html)

DATA
    log = <Logger read (DEBUG)>


```

## calculate/

```
Python Library Documentation: module __init__

NAME
    __init__

DATA
    __all__ = ['fromtraj']


```

### fromtraj


```
Python Library Documentation: module fromtraj

NAME
    fromtraj - Functions to calculate parameters from single trajectories.

DESCRIPTION
    Copyright © 2018-2019 Tauren-MD Project
    
    Contributors to this file:
    - João M.C. Teixeira (https://github.com/joaomcteixeira)
    
    Tauren-MD is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    Tauren-MD is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
    GNU General Public License for more details.
    
    You should have received a copy of the GNU General Public License
    along with Tauren-MD. If not, see <http://www.gnu.org/licenses/>.

FUNCTIONS
    calc_rmsds(traj, *args, ref_frame=0, **kwargs)
        Calculates RMSDs from trajectory.

DATA
    log = <Logger fromtraj (DEBUG)>


```

## plot/

```
Python Library Documentation: module __init__

NAME
    __init__

DATA
    __all__ = ['rmsds', 'pltcommons']


```

### rmsds


```
Python Library Documentation: module rmsds

NAME
    rmsds - Fuctions to plot RMSDs.

DESCRIPTION
    Copyright © 2018-2019 Tauren-MD Project
    
    Contributors to this file:
    - João M.C. Teixeira (https://github.com/joaomcteixeira)
    
    Tauren-MD is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    Tauren-MD is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
    GNU General Public License for more details.
    
    You should have received a copy of the GNU General Public License
    along with Tauren-MD. If not, see <http://www.gnu.org/licenses/>.

FUNCTIONS
    plot_chain_per_subplot(traj, *args, chains='all', colors='None', fig_name='RMSDS_plot_chain_per_subplot.pdf', **kwargs)
        Plots RMSD for individual chains.
        
        Draws a figure with one subplot for each chain.
        
        Parameters:
        
            - chains (str, opt, def: "all"): the chains to consider for
                plotting. Accepts integer slicer: 1:, :50, 2:30:2, etc...
            
            - colors (str of comma separated values): "blue,red,green".
            
            - fig_name (str, opt, def: "RMSDS_plot_combined.pdf"): the
                name of the output figure.
    
    plot_chains_single_subplot(traj, *args, chains='all', fig_name='RMSDS_plot_chains_single_subplot.pdf', colors='None', **kwargs)
        Plots the RMSDs of the selected chains in a single subplot.
        
        Parameters:
        
            - chains (str, opt, def: "all"): the chains to consider for
                plotting. Accepts integer slicer: 1:, :50, 2:30:2, etc...
            
            - colors (str of comma separated values): "blue,red,green".
            
            - fig_name (str, opt, def: "RMSDS_plot_combined.pdf"): the
                name of the output figure.
    
    plot_combined(traj, *args, color='blue', chains='all', fig_name='RMSDS_plot_combined.pdf', **kwargs)
        Plots a single plot with the combined RMSD for all chains.
        
        Parameters:
        
            - color (str, opt): plot color
            
            - chains (str, opt, def: "all"): the chains to consider for
                plotting. Accepts integer slicer: 1:, :50, 2:30:2, etc...
            
            - fig_name (str, opt, def: "RMSDS_plot_combined.pdf"): the
                name of the output figure.

DATA
    log = <Logger rmsds (DEBUG)>


```

## interface/

```
Python Library Documentation: module __init__

NAME
    __init__

DATA
    __all__ = ['interface']


```

### interface


```
Python Library Documentation: module interface

NAME
    interface - CONTAINS GENERAL AND SYSTEM VARIABLES

DESCRIPTION
    Copyright © 2018-2019 Tauren-MD Project
    
    Contributors to this file:
    - João M.C. Teixeira (https://github.com/joaomcteixeira)
    
    Tauren-MD is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    Tauren-MD is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
    GNU General Public License for more details.
    
    You should have received a copy of the GNU General Public License
    along with Tauren-MD. If not, see <http://www.gnu.org/licenses/>.

DATA
    actions_dict = {'frames2PDB': <function frames2PDB>, 'plot_chain_per_s...
    topology_types = ('.pdb', '.cif')
    trajectory_types = ('.xtc', '.nc', '.trr', '.h5', '.pdb', '.binpos', '...


```

## transform/

```
Python Library Documentation: module __init__

NAME
    __init__

DATA
    __all__ = ['transform']


```

### transform


```
Python Library Documentation: module transform

NAME
    transform - CONTAINS FUNCTIONS TO REDUCE TRAJECTORIES SIZE

DESCRIPTION
    Copyright © 2018-2019 Tauren-MD Project
    
    Contributors to this file:
    - João M.C. Teixeira (https://github.com/joaomcteixeira)
    
    Tauren-MD is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    Tauren-MD is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
    GNU General Public License for more details.
    
    You should have received a copy of the GNU General Public License
    along with Tauren-MD. If not, see <http://www.gnu.org/licenses/>.

FUNCTIONS
    mdtraj_image_molecules(traj, *args, anchor_molecules=None, other_molecules=None, sorted_bonds=None, make_whole=True, **kwargs)
        Performs MDTraj.Trajectory.image_molecules, accepts same arguments.
        
        Returns:
        
            - modified trajectory
    
    reduce_equidistant(traj, *args, step=1, **kwargs)
        Reduces trajectory in equidistant frames separated by
        <step> frames.
        
        Parameters:
        
            - traj (MDTraj.Trajectory): the trajectory to modify
            
            - step (int): the number of steps between
            equidistant frames. Defaults to 1.
        
        Returns:
        
            - modified trajectory (MDTraj.Trajectory)
    
    remove_solvent(traj, *args, exclude=None, **kwargs)
        Removes solvent from Trajectory.
        
        Performs: MDTraj.Trajectory.remove_solvent()
        
        Parameters:
        
            - traj (MDTraj.Trajectory)
            
            - exclude: List of solvent residue names to retain
                in the new trajectory.
        
        Returns:
            
            - solventless trajectory (MDTraj.Trajectory)

DATA
    log = <Logger transform (DEBUG)>


```