```
Updated to version: 2.1.0
```

# Index
- [tauren/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#tauren)
    - [commons.py](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#commons.py)
      - [func int_slicer.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#int_slicer)
    - [logger.py](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#logger.py)
      - [func get_log.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#get_log)
  - [communicate/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#communicate)
      - [export.py](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#export.py)
        - [func frames2PDB.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#frames2PDB)
        - [func save_traj.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#save_traj)
      - [read.py](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#read.py)
        - [func load_json_config.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#load_json_config)
        - [func load_traj.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#load_traj)
  - [calculate/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#calculate)
      - [fromtraj.py](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#fromtraj.py)
        - [func calc_rmsds.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#calc_rmsds)
  - [plot/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#plot)
      - [rmsds.py](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#rmsds.py)
        - [func plot_chain_per_subplot.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#plot_chain_per_subplot)
        - [func plot_chains_single_subplot.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#plot_chains_single_subplot)
        - [func plot_combined.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#plot_combined)
  - [interface/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#interface)
      - [interface.py](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#interface.py)
  - [transform/](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#transform)
      - [transform.py](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#transform.py)
        - [func mdtraj_image_molecules.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#mdtraj_image_molecules)
        - [func reduce_equidistant.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#reduce_equidistant)
        - [func remove_solvent.()](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#remove_solvent)
# tauren/
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: package __init__.py in __init__

NAME
    __init__.py

PACKAGE CONTENTS
    _core (package)
    calculate (package)
    commons
    communicate (package)
    interface (package)
    logger
    plot (package)
    transform (package)

DATA
    __all__ = ['tlog', 'tcommons', '_core', 'tcomm', 'ttrans', 'tcalc', 't...


```

## commons.py
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: module commons.py in commons

NAME
    commons.py - CONTAINS COMMONS FUNCTIONS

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
    log = <Logger commons.py (DEBUG)>


```

### func int_slicer.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function int_slicer in module commons.py

int_slicer(slicer, top, *args, **kwargs)
    Returns a list of (integer) frames from a slicer string.
    
    Slicer can be of the following formats (INCLUSIVE):
        - "0"
        - "0,1,5,100"
        - "0:"
        - ":500"
        - "10:50"
        - "10:100:2"

```

## logger.py
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: module logger.py in logger

NAME
    logger.py - MODULE PROVIDES LOGGER TO TAUREN-MD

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

### func get_log.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function get_log in module logger.py

get_log(name)
    Configures logger for Tauren MD.

```

## communicate/
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: package __init__.py in __init__

NAME
    __init__.py

PACKAGE CONTENTS
    export
    read

DATA
    __all__ = ['read', 'export']


```

### export.py
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: module export.py in export

NAME
    export.py - MODULE PROVIDES FUNCTIONS TO EXPORT TRAJECTORIES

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
    log = <Logger export.py (DEBUG)>


```

#### func frames2PDB.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function frames2PDB in module export.py

frames2PDB(traj, *args, frames='all', prefix='_', **kwargs)
    Extracts trajectory frames to PDB files using <sufix> name.
    
    Parameters:
    
        - frames (opt, str): frame or range of frames to extract
            (INCLUSIVE), examples:
                "0", "0:", ":500", "10:50", "1,40,65,100"
            Defaults to "all" -> extracts all frames
        
        - prefix (opt, str): the prefix name for extracted PDBs.
            Defailts to "_"

```

#### func save_traj.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function save_traj in module export.py

save_traj(traj, *args, file_name='traj_output.dcd', overwrite=True, **kwargs)
    Saves trajectory to <file_name>.
    Trajectory format is given by extension name.
    
    Uses mdtraj.Trajectory.save()
    
    Parameters:
    
        - file_name (str): name of the output trajectory file.
        
        - overwrite (bool): if file_name already exists, overwrites it.

```

### read.py
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: module read.py in read

NAME
    read.py - MODULE PROVIDES FUNCTIONS TO OPEN TRAJECTORIES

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
    log = <Logger read.py (DEBUG)>


```

#### func load_json_config.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function load_json_config in module read.py

load_json_config(config_path)
    Loads configuration JSON file into a collections.namedtuple()
    
    Parameters:
    
        - config_path (str): path to .json file
    
    Returns:
    
        - namedtuple() with 'typename' = 'config and 'field_names'
            the JSON config keys.

```

#### func load_traj.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function load_traj in module read.py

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

```

## calculate/
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: package __init__.py in __init__

NAME
    __init__.py

PACKAGE CONTENTS
    fromtraj

DATA
    __all__ = ['fromtraj']


```

### fromtraj.py
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: module fromtraj.py in fromtraj

NAME
    fromtraj.py - Functions to calculate parameters from single trajectories.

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
    log = <Logger fromtraj.py (DEBUG)>


```

#### func calc_rmsds.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function calc_rmsds in module fromtraj.py

calc_rmsds(traj, *args, ref_frame=0, **kwargs)
    Calculates RMSDs from trajectory.

```

## plot/
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: package __init__.py in __init__

NAME
    __init__.py

PACKAGE CONTENTS
    _commons
    rmsds

DATA
    __all__ = ['rmsds', 'pltcommons']


```

### rmsds.py
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: module rmsds.py in rmsds

NAME
    rmsds.py - Fuctions to plot RMSDs.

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
    log = <Logger rmsds.py (DEBUG)>


```

#### func plot_chain_per_subplot.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function plot_chain_per_subplot in module rmsds.py

plot_chain_per_subplot(traj, *args, chains='all', colors='None', fig_name='RMSDS_plot_chain_per_subplot.pdf', **kwargs)
    Plots RMSD for individual chains.
    
    Draws a figure with one subplot for each chain.
    
    Parameters:
    
        - chains (str, opt, def: "all"): the chains to consider for
            plotting. Accepts integer slicer: 1:, :50, 2:30:2, etc...
        
        - colors (str of comma separated values): "blue,red,green".
        
        - fig_name (str, opt, def: "RMSDS_plot_combined.pdf"): the
            name of the output figure.

```

#### func plot_chains_single_subplot.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function plot_chains_single_subplot in module rmsds.py

plot_chains_single_subplot(traj, *args, chains='all', fig_name='RMSDS_plot_chains_single_subplot.pdf', colors='None', **kwargs)
    Plots the RMSDs of the selected chains in a single subplot.
    
    Parameters:
    
        - chains (str, opt, def: "all"): the chains to consider for
            plotting. Accepts integer slicer: 1:, :50, 2:30:2, etc...
        
        - colors (str of comma separated values): "blue,red,green".
        
        - fig_name (str, opt, def: "RMSDS_plot_combined.pdf"): the
            name of the output figure.

```

#### func plot_combined.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function plot_combined in module rmsds.py

plot_combined(traj, *args, color='blue', chains='all', fig_name='RMSDS_plot_combined.pdf', **kwargs)
    Plots a single plot with the combined RMSD for all chains.
    
    Parameters:
    
        - color (str, opt): plot color
        
        - chains (str, opt, def: "all"): the chains to consider for
            plotting. Accepts integer slicer: 1:, :50, 2:30:2, etc...
        
        - fig_name (str, opt, def: "RMSDS_plot_combined.pdf"): the
            name of the output figure.

```

## interface/
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: package __init__.py in __init__

NAME
    __init__.py

PACKAGE CONTENTS
    interface

DATA
    __all__ = ['interface']


```

### interface.py
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: module interface.py in interface

NAME
    interface.py - CONTAINS GENERAL AND SYSTEM VARIABLES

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
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: package __init__.py in __init__

NAME
    __init__.py

PACKAGE CONTENTS
    transform

DATA
    __all__ = ['transform']


```

### transform.py
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: module transform.py in transform

NAME
    transform.py - CONTAINS FUNCTIONS TO REDUCE TRAJECTORIES SIZE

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
    log = <Logger transform.py (DEBUG)>


```

#### func mdtraj_image_molecules.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function mdtraj_image_molecules in module transform.py

mdtraj_image_molecules(traj, *args, anchor_molecules=None, other_molecules=None, sorted_bonds=None, make_whole=True, **kwargs)
    Performs MDTraj.Trajectory.image_molecules, accepts same arguments.
    
    Returns:
    
        - modified trajectory

```

#### func reduce_equidistant.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function reduce_equidistant in module transform.py

reduce_equidistant(traj, *args, step=1, **kwargs)
    Reduces trajectory in equidistant frames separated by
    <step> frames.
    
    Parameters:
    
        - traj (MDTraj.Trajectory): the trajectory to modify
        
        - step (int): the number of steps between
        equidistant frames. Defaults to 1.
    
    Returns:
    
        - modified trajectory (MDTraj.Trajectory)

```

#### func remove_solvent.()
[Go to Index](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation#Index)  

```
Python Library Documentation: function remove_solvent in module transform.py

remove_solvent(traj, *args, exclude=None, **kwargs)
    Removes solvent from Trajectory.
    
    Performs: MDTraj.Trajectory.remove_solvent()
    
    Parameters:
    
        - traj (MDTraj.Trajectory)
        
        - exclude: List of solvent residue names to retain
            in the new trajectory.
    
    Returns:
        
        - solventless trajectory (MDTraj.Trajectory)

```
