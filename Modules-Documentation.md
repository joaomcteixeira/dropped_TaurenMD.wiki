```
Updated with version: 0.4
```
# Index
- [package... tauren](#tauren)
  - [module... core.py](#corepy)
  - [module... load.py](#loadpy)
    - [function... load_json_config](#load_json_config)
    - [function... load_traj](#load_traj)
    - [function... namedtuple](#namedtuple)
  - [module... logger.py](#loggerpy)
    - [function... get_log](#get_log)
  - [module... plot.py](#plotpy)
    - [function... rmsd_chain_per_subplot](#rmsd_chain_per_subplot)
    - [function... rmsd_combined_chains](#rmsd_combined_chains)
    - [function... rmsd_individual_chains_one_subplot](#rmsd_individual_chains_one_subplot)
  - [module... produce.py](#producepy)
    - [function... rmsds_combined_chains](#rmsds_combined_chains)
    - [function... rmsds_separated_chains](#rmsds_separated_chains)
  - [module... tauren.py](#taurenpy)
    - [class... TaurenMDTraj](#TaurenMDTraj)
      - [function... calc_rmsds](#calc_rmsds)
      - [function... calc_rmsds_combined_chains](#calc_rmsds_combined_chains)
      - [function... calc_rmsds_separated_chains](#calc_rmsds_separated_chains)
      - [function... export_data](#export_data)
      - [function... frames2PDB](#frames2PDB)
      - [function... get_num_of_chains](#get_num_of_chains)
      - [function... image_molecules](#image_molecules)
      - [function... reduce_equidistant](#reduce_equidistant)
      - [function... remove_solvent](#remove_solvent)
      - [function... report](#report)
      - [function... save_traj](#save_traj)
      - [function... slice](#slice)
      - [function... slice_in_chains](#slice_in_chains)
    - [class... TaurenTraj](#TaurenTraj)
    - [class... TrajObservables](#TrajObservables)
      - [function... store](#store)
# tauren
[Go to Index](#Index)
```
Python Library Documentation: module __init__

NAME
    __init__ - Tauren-MD package.
```
## core.py
[Go to Index](#Index)
```
Python Library Documentation: module core

NAME
    core

DATA
    topology_types = ('.pdb', '.cif')
    trajectory_types = ('.xtc', '.nc', '.trr', '.h5', '.pdb', '.binpos', '...
```
## load.py
[Go to Index](#Index)
```
Python Library Documentation: module load

NAME
    load - MODULE PROVIDES FUNCTIONS TO OPEN TRAJECTORIES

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
    
    load_traj(traj_file, topo_file, traj_type='mdtraj')
        Loads MD trajectory.
        
        Parameters
        ----------
        traj_file : str
            Trajectory file name (path)
                Formats allowed: ".xtc", ".nc", ".trr", ".h5", ".pdb",
                    ".binpos", ".dcd"
            
        topo_file : str
            Topology file name (path)
                Formats allowed: ".pdb" and ".cif"
        
        traj_type : str
            Defaults to "mdtraj".
            The type of trajectory generated.
        
        Returns
        -------
        Tauren Trajectory

DATA
    log = <Logger load (DEBUG)>
```
### load_json_config
[Go to Index](#Index)
```
Python Library Documentation: function load_json_config in module load

load_json_config(config_path)
    Loads configuration JSON file into a collections.namedtuple()
    
    Parameters:
    
        - config_path (str): path to .json file
    
    Returns:
    
        - namedtuple() with 'typename' = 'config and 'field_names'
            the JSON config keys.
```
### load_traj
[Go to Index](#Index)
```
Python Library Documentation: function load_traj in module load

load_traj(traj_file, topo_file, traj_type='mdtraj')
    Loads MD trajectory.
    
    Parameters
    ----------
    traj_file : str
        Trajectory file name (path)
            Formats allowed: ".xtc", ".nc", ".trr", ".h5", ".pdb",
                ".binpos", ".dcd"
        
    topo_file : str
        Topology file name (path)
            Formats allowed: ".pdb" and ".cif"
    
    traj_type : str
        Defaults to "mdtraj".
        The type of trajectory generated.
    
    Returns
    -------
    Tauren Trajectory
```
### namedtuple
[Go to Index](#Index)
```
Python Library Documentation: function namedtuple in module collections

namedtuple(typename, field_names, *, rename=False, defaults=None, module=None)
    Returns a new subclass of tuple with named fields.
    
    >>> Point = namedtuple('Point', ['x', 'y'])
    >>> Point.__doc__                   # docstring for the new class
    'Point(x, y)'
    >>> p = Point(11, y=22)             # instantiate with positional args or keywords
    >>> p[0] + p[1]                     # indexable like a plain tuple
    33
    >>> x, y = p                        # unpack like a regular tuple
    >>> x, y
    (11, 22)
    >>> p.x + p.y                       # fields also accessible by name
    33
    >>> d = p._asdict()                 # convert to a dictionary
    >>> d['x']
    11
    >>> Point(**d)                      # convert from a dictionary
    Point(x=11, y=22)
    >>> p._replace(x=100)               # _replace() is like str.replace() but targets named fields
    Point(x=100, y=22)
```
## logger.py
[Go to Index](#Index)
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
### get_log
[Go to Index](#Index)
```
Python Library Documentation: function get_log in module logger

get_log(name)
    Configures logger for Tauren MD.
```
## plot.py
[Go to Index](#Index)
```
Python Library Documentation: module plot

NAME
    plot - Tauren-MD Plotting Functions.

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
    rmsd_chain_per_subplot(x_data, y_data, *, labels='No labels provided', suptitle='RMSDs per chain', x_label='Frame Number', y_label='RMSDs', colors=['b', 'g', 'r', 'c', 'm', 'y', 'k', 'w'], alpha=0.7, grid=True, grid_color='lightgrey', grid_ls='-', grid_lw=1, grid_alpha=0.5, legend=True, legend_fs=6, legend_loc=4, fig_name='rmsd_chain_per_subplot.pdf', **kwargs)
        Plots a single plot with the combined RMSD.
        
        Data Relevant Parameters
        ----------
        
        These parameters concern data representation and are considered
        of highest importance because their incorrect use can mislead
        data analysis and consequent conclusions.
        
        x_data : interable
            Container of the X axis data. Should be accepted
            by matplotlib.
        
        y_data : np.ndarray, shape=(N, M)
            Container of the Y axis data.
            Where N is the number of chains (data series), and
            M the data for each series (RMSDs of a given chain)
        
        labels : str, optional
            The chain labels to represent in plot legend.
            Defauts to: "no labels provided".
        
        fig_name : str, optional
            The file name with which the plot figure will be saved
            in disk. Defaults to rmsd_individual_chains_one_subplot.pdf.
            You can change the file type by specifying its extention in
            the file name.
        
        Plot Style Parameters
        ---------------------
        
        Plot style parameters concern only plot style, i.e., colors, shapes,
        fonts, etc... and do not distort the actual data. The large number
        of style parameters available renders unpractical their complete
        description in this docstring. Parameter names are self-explanatory
        and are listed in the function definition as represented by
        help() called on this function.
    
    rmsd_combined_chains(x_data, y_data, *, label='No labels provided', suptitle='Combined Chain RMSDs', x_label='Frame Number', y_label='RMSDs', color='blue', alpha=0.7, grid=True, grid_color='lightgrey', grid_ls='-', grid_lw=1, grid_alpha=0.5, legend=True, legend_fs=6, legend_loc=4, fig_name='plot_rmsd_combined.pdf', **kwargs)
        Plots a single plot with the combined RMSD.
        
        Data Relevant Parameters
        ----------
        
        These parameters concern data representation and are considered
        of highest importance because their incorrect use can mislead
        data analysis and consequent conclusions.
        
        x_data : interable of numbers
            Container of the X axis data. Should be accepted
            by matplotlib.
        
        y_data : np.ndarray, shape=(M,)
            Container of the Y axis data.
            Where M is the RMSDs data for the combined chains.
        
        label : str, optional
            The label to represent in plot legend.
            Defauts to: "no labels provided".
        
        fig_name : str, optional
            The file name with which the plot figure will be saved
            in disk. Defaults to rmsd_individual_chains_one_subplot.pdf.
            You can change the file type by specifying its extention in
            the file name.
        
        Plot Style Parameters
        ---------------------
        
        Plot style parameters concern only plot style, i.e., colors, shapes,
        fonts, etc... and do not distort the actual data. The large number
        of style parameters available renders unpractical their complete
        description in this docstring. Parameter names are self-explanatory
        and are listed in the function definition as represented by
        help() called on this function.
    
    rmsd_individual_chains_one_subplot(x_data, y_data, *, labels='No labels provided', suptitle="Chains' RMSDs", x_label='Frame Number', y_label='RMSDs', colors=['b', 'g', 'r', 'c', 'm', 'y', 'k', 'w'], alpha=0.7, grid=True, grid_color='lightgrey', grid_ls='-', grid_lw=1, grid_alpha=0.5, legend=True, legend_fs=6, legend_loc=4, fig_name='rmsd_individual_chains_one_subplot.pdf', **kwargs)
        Plots a single plot with the combined RMSD.
        
        Data Relevant Parameters
        ----------
        These parameters concern data representation and are considered
        of highest importance because their incorrect use can mislead
        data analysis and consequent conclusions.
        
        x_data : interable
            Contains X axis data.
            Should be accepted by matplotlib.
        
        y_data : np.ndarray, shape=(N, M)
            Container of the Y axis data.
            Where N is the number of chains (data series), and
            M the data for each series (RMSDs of a given chain)
        
        labels : str, optional
            The chain labels to represent in plot legend.
            Defauts to: "no labels provided".
        
        fig_name : str, optional
            The file name with which the plot figure will be saved
            in disk. Defaults to rmsd_individual_chains_one_subplot.pdf.
            You can change the file type by specifying its extention in
            the file name.
        
        Plot Style Parameters
        ---------------------
        
        Plot style parameters concern only plot style, i.e., colors, shapes,
        fonts, etc... and do not distort the actual data. The large number
        of style parameters available renders unpractical their complete
        description in this docstring. Parameter names are self-explanatory
        and are listed in the function definition as represented by
        help() called on this function.

DATA
    log = <Logger plot (DEBUG)>
```
### rmsd_chain_per_subplot
[Go to Index](#Index)
```
Python Library Documentation: function rmsd_chain_per_subplot in module plot

rmsd_chain_per_subplot(x_data, y_data, *, labels='No labels provided', suptitle='RMSDs per chain', x_label='Frame Number', y_label='RMSDs', colors=['b', 'g', 'r', 'c', 'm', 'y', 'k', 'w'], alpha=0.7, grid=True, grid_color='lightgrey', grid_ls='-', grid_lw=1, grid_alpha=0.5, legend=True, legend_fs=6, legend_loc=4, fig_name='rmsd_chain_per_subplot.pdf', **kwargs)
    Plots a single plot with the combined RMSD.
    
    Data Relevant Parameters
    ----------
    
    These parameters concern data representation and are considered
    of highest importance because their incorrect use can mislead
    data analysis and consequent conclusions.
    
    x_data : interable
        Container of the X axis data. Should be accepted
        by matplotlib.
    
    y_data : np.ndarray, shape=(N, M)
        Container of the Y axis data.
        Where N is the number of chains (data series), and
        M the data for each series (RMSDs of a given chain)
    
    labels : str, optional
        The chain labels to represent in plot legend.
        Defauts to: "no labels provided".
    
    fig_name : str, optional
        The file name with which the plot figure will be saved
        in disk. Defaults to rmsd_individual_chains_one_subplot.pdf.
        You can change the file type by specifying its extention in
        the file name.
    
    Plot Style Parameters
    ---------------------
    
    Plot style parameters concern only plot style, i.e., colors, shapes,
    fonts, etc... and do not distort the actual data. The large number
    of style parameters available renders unpractical their complete
    description in this docstring. Parameter names are self-explanatory
    and are listed in the function definition as represented by
    help() called on this function.
```
### rmsd_combined_chains
[Go to Index](#Index)
```
Python Library Documentation: function rmsd_combined_chains in module plot

rmsd_combined_chains(x_data, y_data, *, label='No labels provided', suptitle='Combined Chain RMSDs', x_label='Frame Number', y_label='RMSDs', color='blue', alpha=0.7, grid=True, grid_color='lightgrey', grid_ls='-', grid_lw=1, grid_alpha=0.5, legend=True, legend_fs=6, legend_loc=4, fig_name='plot_rmsd_combined.pdf', **kwargs)
    Plots a single plot with the combined RMSD.
    
    Data Relevant Parameters
    ----------
    
    These parameters concern data representation and are considered
    of highest importance because their incorrect use can mislead
    data analysis and consequent conclusions.
    
    x_data : interable of numbers
        Container of the X axis data. Should be accepted
        by matplotlib.
    
    y_data : np.ndarray, shape=(M,)
        Container of the Y axis data.
        Where M is the RMSDs data for the combined chains.
    
    label : str, optional
        The label to represent in plot legend.
        Defauts to: "no labels provided".
    
    fig_name : str, optional
        The file name with which the plot figure will be saved
        in disk. Defaults to rmsd_individual_chains_one_subplot.pdf.
        You can change the file type by specifying its extention in
        the file name.
    
    Plot Style Parameters
    ---------------------
    
    Plot style parameters concern only plot style, i.e., colors, shapes,
    fonts, etc... and do not distort the actual data. The large number
    of style parameters available renders unpractical their complete
    description in this docstring. Parameter names are self-explanatory
    and are listed in the function definition as represented by
    help() called on this function.
```
### rmsd_individual_chains_one_subplot
[Go to Index](#Index)
```
Python Library Documentation: function rmsd_individual_chains_one_subplot in module plot

rmsd_individual_chains_one_subplot(x_data, y_data, *, labels='No labels provided', suptitle="Chains' RMSDs", x_label='Frame Number', y_label='RMSDs', colors=['b', 'g', 'r', 'c', 'm', 'y', 'k', 'w'], alpha=0.7, grid=True, grid_color='lightgrey', grid_ls='-', grid_lw=1, grid_alpha=0.5, legend=True, legend_fs=6, legend_loc=4, fig_name='rmsd_individual_chains_one_subplot.pdf', **kwargs)
    Plots a single plot with the combined RMSD.
    
    Data Relevant Parameters
    ----------
    These parameters concern data representation and are considered
    of highest importance because their incorrect use can mislead
    data analysis and consequent conclusions.
    
    x_data : interable
        Contains X axis data.
        Should be accepted by matplotlib.
    
    y_data : np.ndarray, shape=(N, M)
        Container of the Y axis data.
        Where N is the number of chains (data series), and
        M the data for each series (RMSDs of a given chain)
    
    labels : str, optional
        The chain labels to represent in plot legend.
        Defauts to: "no labels provided".
    
    fig_name : str, optional
        The file name with which the plot figure will be saved
        in disk. Defaults to rmsd_individual_chains_one_subplot.pdf.
        You can change the file type by specifying its extention in
        the file name.
    
    Plot Style Parameters
    ---------------------
    
    Plot style parameters concern only plot style, i.e., colors, shapes,
    fonts, etc... and do not distort the actual data. The large number
    of style parameters available renders unpractical their complete
    description in this docstring. Parameter names are self-explanatory
    and are listed in the function definition as represented by
    help() called on this function.
```
## produce.py
[Go to Index](#Index)
```
Python Library Documentation: module produce

NAME
    produce

FUNCTIONS
    rmsds_combined_chains(taurentraj, calc_rmsds_combined_chains, *, export_data=False, plot_rmsd_combined_chains=False, **kwargs)
    
    rmsds_separated_chains(taurentraj, calc_rmsds_separated_chains, *, export_data=False, plot_rmsd_chain_per_subplot=False, plot_rmsd_individual_chains_one_subplot=False, **kwargs)

DATA
    log = <Logger produce (DEBUG)>
```
### rmsds_combined_chains
[Go to Index](#Index)
```
Python Library Documentation: function rmsds_combined_chains in module produce

rmsds_combined_chains(taurentraj, calc_rmsds_combined_chains, *, export_data=False, plot_rmsd_combined_chains=False, **kwargs)
```
### rmsds_separated_chains
[Go to Index](#Index)
```
Python Library Documentation: function rmsds_separated_chains in module produce

rmsds_separated_chains(taurentraj, calc_rmsds_separated_chains, *, export_data=False, plot_rmsd_chain_per_subplot=False, plot_rmsd_individual_chains_one_subplot=False, **kwargs)
```
## tauren.py
[Go to Index](#Index)
```
Python Library Documentation: package tauren

NAME
    tauren - TAUREN OBJECTS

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

PACKAGE CONTENTS
    _interface
    core
    load
    logger
    plot
    produce
    tauren

CLASSES
    builtins.dict(builtins.object)
        TrajObservables
    builtins.object
        TaurenTraj
            TaurenMDTraj
    
    class TaurenMDTraj(TaurenTraj)
     |  TaurenMDTraj(trajectory, topology)
     |  
     |  Stores and handles trajectory data.
     |  
     |  Parameters
     |  ----------
     |  trajectory : Molecular Dynamics trajectory
     |  
     |  topology : topology used to initiate the trajectory
     |      
     |  Exceptions:
     |      raise TypeError if trajectory is not of trajtype.type.
     |  
     |  Method resolution order:
     |      TaurenMDTraj
     |      TaurenTraj
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, trajectory, topology)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  calc_rmsds_combined_chains(self, *, chains='all', ref_frame=0, storage_key='rmsds_combined_chains', **kwargs)
     |      Calculates combined RMSDs for a set of chains.
     |      
     |      Calculated RMSDs are stored in the form of np.ndarray
     |      in trajectory's observables attribute.
     |      Storage key is the tuple of strings: (storage_key, chains).
     |      
     |      Parameters
     |      ----------
     |      chains : str or list of int, optional
     |          Defaults to "all", all chains are used.
     |          
     |          If str type
     |          -----------
     |          The chains slicer identifying the chains upon which
     |          perform the combined RMSD calculation.
     |          
     |          Slicer the standard Python slicing formats
     |          BUT these are INCLUSIVE:
     |          - "0"
     |          - "0,1,5,100"
     |          - "0:"
     |          - ":500"
     |          - "10:50"
     |          - "10:100:2"
     |          
     |          If list of integers
     |          --------------
     |          The exact chain numbers.
     |          
     |      
     |      ref_frame : int
     |          The reference frame for the RMSD calculation.
     |      
     |      storage_key : str, optional
     |          The first element of the key tuple with which the
     |          calculated RMSD data will be stored in the trajectory's
     |          observables' dictionary. Defaults to "rmsds_combined_chains".
     |      
     |      Returns
     |      -------
     |      key : tuple
     |      The key with which data was stored in observables
     |      attribute dictionary.
     |      
     |      Exceptions
     |      ----------
     |      TypeError
     |          If chains is list of ints and list contains
     |          other then int type elements.
     |      
     |      IndexError
     |          If trajectory can not be sliced according to chains.
     |  
     |  calc_rmsds_separated_chains(self, *, chains='all', storage_key='rmsds_separated_chains', **kwargs)
     |      Calculates RMSDs for each chain separately.
     |      
     |      Parameters
     |      ----------
     |      chains : str or list of int, optional
     |          Defaults to "all", all chains are used.
     |          
     |          If str type
     |          -----------
     |          The chains slicer identifying the chains upon which
     |          perform the combined RMSD calculation.
     |          
     |          Slicer the standard Python slicing formats
     |          BUT these are INCLUSIVE:
     |          - "0"
     |          - "0,1,5,100"
     |          - "0:"
     |          - ":500"
     |          - "10:50"
     |          - "10:100:2"
     |          
     |          If list if int
     |          --------------
     |          The exact chain numbers.
     |          
     |      
     |      ref_frame : int
     |          The reference frame for the RMSD calculation.
     |      
     |      storage_key : str, optional
     |          The first element of the key tuple with which the
     |          calculated RMSD data will be stored in the trajectory's
     |          observables' dictionary. Defaults to "rmsds_separated_chains".
     |      
     |      Exceptions
     |      ----------
     |      TypeError
     |          If chains is list of ints and list contains
     |          other then int type elements.
     |      
     |      IndexError
     |          If trajectory can not be sliced according to chains.
     |  
     |  export_data(self, key, file_name='table.csv', sep=',', header='')
     |      Exports data arrays to file.
     |  
     |  frames2PDB(self, frames='all', prefix='_', **kwargs)
     |      Extracts trajectory frames to PDB files using prefix name.
     |      
     |      Parameters
     |      ----------
     |      frames : str, optional
     |          Frame or range of frames to extract.
     |          Defaults to "all", all chains are used.
     |          
     |          If str type
     |          -----------
     |          The chains slicer identifying the chains upon which
     |          perform the combined RMSD calculation.
     |          
     |          Slicer the standard Python slicing formats
     |          BUT these are INCLUSIVE:
     |          - "0"
     |          - "0,1,5,100"
     |          - "0:"
     |          - ":500"
     |          - "10:50"
     |          - "10:100:2"
     |          
     |          If list of integers
     |          --------------
     |          The exact chain numbers.
     |          
     |      prefix  : str, optional
     |          The prefix name for extracted PDBs.
     |          Defaults to "_".
     |  
     |  get_num_of_chains(self)
     |      Returns the number (integer) of chains in topology.
     |  
     |  image_molecules(self, *, anchor_molecules=None, other_molecules=None, sorted_bonds=None, make_whole=True, inplace=True)
     |      Performs MDTraj.Trajectory.image_molecules, accepts same arguments.
     |      
     |      Other Parameters
     |      ----------------
     |      inplace : bool
     |          Whether trajectory is modified in place or a copy
     |          is created (returned).
     |          Defaults to True
     |  
     |  reduce_equidistant(self, step=1, inplace=True)
     |      Reduces trajectory in equidistant frames separated by
     |      step frames.
     |      
     |      Parameters
     |      ----------
     |      step : int
     |          The number of steps between equidistant frames.
     |          Defaults to 1.
     |      
     |      inplace : bool
     |          Whether trajectory is modified in place or a copy
     |          is created (returned).
     |          Defaults to True
     |  
     |  remove_solvent(self, *, exclude=None, inplace=True)
     |      Removes solvent from Trajectory.
     |      
     |      Performs: MDTraj.Trajectory.remove_solvent()
     |      
     |      Parameters
     |      ----------
     |      exclude : list
     |          List of solvent residue names to retain
     |              in the new trajectory.
     |          Defaults to None.
     |      
     |      inplace : bool
     |          Whether trajectory is modified in place or a copy
     |          is created (returned).
     |          Defaults to True
     |  
     |  report(self)
     |  
     |  save_traj(self, file_name='traj_output.dcd', overwrite=True)
     |      Saves trajectory to file.
     |      
     |      Trajectory format is given by extension name,
     |      must be compatible with mdtraj.Trajectory.save().
     |      
     |      Parameters
     |      ----------
     |      file_name : str
     |          Name of the output trajectory file.
     |      
     |      overwrite : bool
     |          If file_name already exists, overwrites it.
     |  
     |  slice(self, start, stop, step=1, inplace=True)
     |      Slices trajectory.
     |      
     |      Parameters
     |      ----------
     |      start : int
     |          The starting frame
     |      
     |      stop : int
     |          The ending frame (EXCLUDED)
     |      
     |      step : int, optional
     |          Slicing step.
     |          Defaults to 1.
     |      
     |      inplace : bool
     |          Whether trajectory is modified in place or a copy
     |          is created (returned).
     |          Defaults to True
     |  
     |  slice_in_chains(self, chain_list, operator='or')
     |      Slices the trajectory according to a list of chains.
     |      
     |      Parameters
     |      ----------
     |      chain_list : list of ints or int convertable strings
     |          Example: [1, 4, 6, 7]
     |      
     |      operator : str, optional ["or", "and"], defaults "or"
     |          The logical operator to perform slicing.
     |          According to MDTraj.
     |      
     |      Returns
     |      -------
     |      The sliced trajectory.
     |      
     |      Exceptions
     |      ----------
     |      IndexError
     |          If trajectory can not be sliced according to chains.
     |  
     |  ----------------------------------------------------------------------
     |  Static methods defined here:
     |  
     |  calc_rmsds(trajectory, *, ref_frame=0, **kwargs)
     |      Calculates trajectory RMSDs.
     |      
     |      Parameters
     |      ----------
     |      trajectory : mdtraj.Trajectory
     |          The trajectory upon which operate.
     |      
     |      ref_frame : int, optional
     |          Defaults to 0.
     |          The reference frame for RMSDs calculation.
     |      
     |      Return
     |      ------
     |      np.ndarray : float
     |          The calculated RMSDs.
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from TaurenTraj:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class TaurenTraj(builtins.object)
     |  Stores and handles trajectory data.
     |  
     |  Parameters
     |  ----------
     |  trajectory : Molecular Dynamics trajectory
     |  
     |  topology : topology used to initiate the trajectory
     |      
     |  Exceptions:
     |      raise TypeError if trajectory is not of trajtype.type.
     |  
     |  Methods defined here:
     |  
     |  __init__(self)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class TrajObservables(builtins.dict)
     |  Stores observables obtained from traj analysis.
     |  
     |  Method resolution order:
     |      TrajObservables
     |      builtins.dict
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  store(self, key, data)
     |      Stored data with key.
     |      
     |      Warns user and ignores execution if key exists.
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.dict:
     |  
     |  __contains__(self, key, /)
     |      True if the dictionary has the specified key, else False.
     |  
     |  __delitem__(self, key, /)
     |      Delete self[key].
     |  
     |  __eq__(self, value, /)
     |      Return self==value.
     |  
     |  __ge__(self, value, /)
     |      Return self>=value.
     |  
     |  __getattribute__(self, name, /)
     |      Return getattr(self, name).
     |  
     |  __getitem__(...)
     |      x.__getitem__(y) <==> x[y]
     |  
     |  __gt__(self, value, /)
     |      Return self>value.
     |  
     |  __init__(self, /, *args, **kwargs)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  __iter__(self, /)
     |      Implement iter(self).
     |  
     |  __le__(self, value, /)
     |      Return self<=value.
     |  
     |  __len__(self, /)
     |      Return len(self).
     |  
     |  __lt__(self, value, /)
     |      Return self<value.
     |  
     |  __ne__(self, value, /)
     |      Return self!=value.
     |  
     |  __repr__(self, /)
     |      Return repr(self).
     |  
     |  __setitem__(self, key, value, /)
     |      Set self[key] to value.
     |  
     |  __sizeof__(...)
     |      D.__sizeof__() -> size of D in memory, in bytes
     |  
     |  clear(...)
     |      D.clear() -> None.  Remove all items from D.
     |  
     |  copy(...)
     |      D.copy() -> a shallow copy of D
     |  
     |  get(self, key, default=None, /)
     |      Return the value for key if key is in the dictionary, else default.
     |  
     |  items(...)
     |      D.items() -> a set-like object providing a view on D's items
     |  
     |  keys(...)
     |      D.keys() -> a set-like object providing a view on D's keys
     |  
     |  pop(...)
     |      D.pop(k[,d]) -> v, remove specified key and return the corresponding value.
     |      If key is not found, d is returned if given, otherwise KeyError is raised
     |  
     |  popitem(...)
     |      D.popitem() -> (k, v), remove and return some (key, value) pair as a
     |      2-tuple; but raise KeyError if D is empty.
     |  
     |  setdefault(self, key, default=None, /)
     |      Insert key with a value of default if key is not in the dictionary.
     |      
     |      Return the value for key if key is in the dictionary, else default.
     |  
     |  update(...)
     |      D.update([E, ]**F) -> None.  Update D from dict/iterable E and F.
     |      If E is present and has a .keys() method, then does:  for k in E: D[k] = E[k]
     |      If E is present and lacks a .keys() method, then does:  for k, v in E: D[k] = v
     |      In either case, this is followed by: for k in F:  D[k] = F[k]
     |  
     |  values(...)
     |      D.values() -> an object providing a view on D's values
     |  
     |  ----------------------------------------------------------------------
     |  Class methods inherited from builtins.dict:
     |  
     |  fromkeys(iterable, value=None, /) from builtins.type
     |      Create a new dictionary with keys from iterable and values set to value.
     |  
     |  ----------------------------------------------------------------------
     |  Static methods inherited from builtins.dict:
     |  
     |  __new__(*args, **kwargs) from builtins.type
     |      Create and return a new object.  See help(type) for accurate signature.
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes inherited from builtins.dict:
     |  
     |  __hash__ = None

DATA
    log = <Logger tauren (DEBUG)>
```
### TaurenMDTraj
[Go to Index](#Index)
```
Python Library Documentation: class TaurenMDTraj in module tauren

class TaurenMDTraj(TaurenTraj)
 |  TaurenMDTraj(trajectory, topology)
 |  
 |  Stores and handles trajectory data.
 |  
 |  Parameters
 |  ----------
 |  trajectory : Molecular Dynamics trajectory
 |  
 |  topology : topology used to initiate the trajectory
 |      
 |  Exceptions:
 |      raise TypeError if trajectory is not of trajtype.type.
 |  
 |  Method resolution order:
 |      TaurenMDTraj
 |      TaurenTraj
 |      builtins.object
 |  
 |  Methods defined here:
 |  
 |  __init__(self, trajectory, topology)
 |      Initialize self.  See help(type(self)) for accurate signature.
 |  
 |  calc_rmsds_combined_chains(self, *, chains='all', ref_frame=0, storage_key='rmsds_combined_chains', **kwargs)
 |      Calculates combined RMSDs for a set of chains.
 |      
 |      Calculated RMSDs are stored in the form of np.ndarray
 |      in trajectory's observables attribute.
 |      Storage key is the tuple of strings: (storage_key, chains).
 |      
 |      Parameters
 |      ----------
 |      chains : str or list of int, optional
 |          Defaults to "all", all chains are used.
 |          
 |          If str type
 |          -----------
 |          The chains slicer identifying the chains upon which
 |          perform the combined RMSD calculation.
 |          
 |          Slicer the standard Python slicing formats
 |          BUT these are INCLUSIVE:
 |          - "0"
 |          - "0,1,5,100"
 |          - "0:"
 |          - ":500"
 |          - "10:50"
 |          - "10:100:2"
 |          
 |          If list of integers
 |          --------------
 |          The exact chain numbers.
 |          
 |      
 |      ref_frame : int
 |          The reference frame for the RMSD calculation.
 |      
 |      storage_key : str, optional
 |          The first element of the key tuple with which the
 |          calculated RMSD data will be stored in the trajectory's
 |          observables' dictionary. Defaults to "rmsds_combined_chains".
 |      
 |      Returns
 |      -------
 |      key : tuple
 |      The key with which data was stored in observables
 |      attribute dictionary.
 |      
 |      Exceptions
 |      ----------
 |      TypeError
 |          If chains is list of ints and list contains
 |          other then int type elements.
 |      
 |      IndexError
 |          If trajectory can not be sliced according to chains.
 |  
 |  calc_rmsds_separated_chains(self, *, chains='all', storage_key='rmsds_separated_chains', **kwargs)
 |      Calculates RMSDs for each chain separately.
 |      
 |      Parameters
 |      ----------
 |      chains : str or list of int, optional
 |          Defaults to "all", all chains are used.
 |          
 |          If str type
 |          -----------
 |          The chains slicer identifying the chains upon which
 |          perform the combined RMSD calculation.
 |          
 |          Slicer the standard Python slicing formats
 |          BUT these are INCLUSIVE:
 |          - "0"
 |          - "0,1,5,100"
 |          - "0:"
 |          - ":500"
 |          - "10:50"
 |          - "10:100:2"
 |          
 |          If list if int
 |          --------------
 |          The exact chain numbers.
 |          
 |      
 |      ref_frame : int
 |          The reference frame for the RMSD calculation.
 |      
 |      storage_key : str, optional
 |          The first element of the key tuple with which the
 |          calculated RMSD data will be stored in the trajectory's
 |          observables' dictionary. Defaults to "rmsds_separated_chains".
 |      
 |      Exceptions
 |      ----------
 |      TypeError
 |          If chains is list of ints and list contains
 |          other then int type elements.
 |      
 |      IndexError
 |          If trajectory can not be sliced according to chains.
 |  
 |  export_data(self, key, file_name='table.csv', sep=',', header='')
 |      Exports data arrays to file.
 |  
 |  frames2PDB(self, frames='all', prefix='_', **kwargs)
 |      Extracts trajectory frames to PDB files using prefix name.
 |      
 |      Parameters
 |      ----------
 |      frames : str, optional
 |          Frame or range of frames to extract.
 |          Defaults to "all", all chains are used.
 |          
 |          If str type
 |          -----------
 |          The chains slicer identifying the chains upon which
 |          perform the combined RMSD calculation.
 |          
 |          Slicer the standard Python slicing formats
 |          BUT these are INCLUSIVE:
 |          - "0"
 |          - "0,1,5,100"
 |          - "0:"
 |          - ":500"
 |          - "10:50"
 |          - "10:100:2"
 |          
 |          If list of integers
 |          --------------
 |          The exact chain numbers.
 |          
 |      prefix  : str, optional
 |          The prefix name for extracted PDBs.
 |          Defaults to "_".
 |  
 |  get_num_of_chains(self)
 |      Returns the number (integer) of chains in topology.
 |  
 |  image_molecules(self, *, anchor_molecules=None, other_molecules=None, sorted_bonds=None, make_whole=True, inplace=True)
 |      Performs MDTraj.Trajectory.image_molecules, accepts same arguments.
 |      
 |      Other Parameters
 |      ----------------
 |      inplace : bool
 |          Whether trajectory is modified in place or a copy
 |          is created (returned).
 |          Defaults to True
 |  
 |  reduce_equidistant(self, step=1, inplace=True)
 |      Reduces trajectory in equidistant frames separated by
 |      step frames.
 |      
 |      Parameters
 |      ----------
 |      step : int
 |          The number of steps between equidistant frames.
 |          Defaults to 1.
 |      
 |      inplace : bool
 |          Whether trajectory is modified in place or a copy
 |          is created (returned).
 |          Defaults to True
 |  
 |  remove_solvent(self, *, exclude=None, inplace=True)
 |      Removes solvent from Trajectory.
 |      
 |      Performs: MDTraj.Trajectory.remove_solvent()
 |      
 |      Parameters
 |      ----------
 |      exclude : list
 |          List of solvent residue names to retain
 |              in the new trajectory.
 |          Defaults to None.
 |      
 |      inplace : bool
 |          Whether trajectory is modified in place or a copy
 |          is created (returned).
 |          Defaults to True
 |  
 |  report(self)
 |  
 |  save_traj(self, file_name='traj_output.dcd', overwrite=True)
 |      Saves trajectory to file.
 |      
 |      Trajectory format is given by extension name,
 |      must be compatible with mdtraj.Trajectory.save().
 |      
 |      Parameters
 |      ----------
 |      file_name : str
 |          Name of the output trajectory file.
 |      
 |      overwrite : bool
 |          If file_name already exists, overwrites it.
 |  
 |  slice(self, start, stop, step=1, inplace=True)
 |      Slices trajectory.
 |      
 |      Parameters
 |      ----------
 |      start : int
 |          The starting frame
 |      
 |      stop : int
 |          The ending frame (EXCLUDED)
 |      
 |      step : int, optional
 |          Slicing step.
 |          Defaults to 1.
 |      
 |      inplace : bool
 |          Whether trajectory is modified in place or a copy
 |          is created (returned).
 |          Defaults to True
 |  
 |  slice_in_chains(self, chain_list, operator='or')
 |      Slices the trajectory according to a list of chains.
 |      
 |      Parameters
 |      ----------
 |      chain_list : list of ints or int convertable strings
 |          Example: [1, 4, 6, 7]
 |      
 |      operator : str, optional ["or", "and"], defaults "or"
 |          The logical operator to perform slicing.
 |          According to MDTraj.
 |      
 |      Returns
 |      -------
 |      The sliced trajectory.
 |      
 |      Exceptions
 |      ----------
 |      IndexError
 |          If trajectory can not be sliced according to chains.
 |  
 |  ----------------------------------------------------------------------
 |  Static methods defined here:
 |  
 |  calc_rmsds(trajectory, *, ref_frame=0, **kwargs)
 |      Calculates trajectory RMSDs.
 |      
 |      Parameters
 |      ----------
 |      trajectory : mdtraj.Trajectory
 |          The trajectory upon which operate.
 |      
 |      ref_frame : int, optional
 |          Defaults to 0.
 |          The reference frame for RMSDs calculation.
 |      
 |      Return
 |      ------
 |      np.ndarray : float
 |          The calculated RMSDs.
 |  
 |  ----------------------------------------------------------------------
 |  Data descriptors inherited from TaurenTraj:
 |  
 |  __dict__
 |      dictionary for instance variables (if defined)
 |  
 |  __weakref__
 |      list of weak references to the object (if defined)
```
#### calc_rmsds
[Go to Index](#Index)
```
Python Library Documentation: function calc_rmsds in module tauren

calc_rmsds(trajectory, *, ref_frame=0, **kwargs)
    Calculates trajectory RMSDs.
    
    Parameters
    ----------
    trajectory : mdtraj.Trajectory
        The trajectory upon which operate.
    
    ref_frame : int, optional
        Defaults to 0.
        The reference frame for RMSDs calculation.
    
    Return
    ------
    np.ndarray : float
        The calculated RMSDs.
```
#### calc_rmsds_combined_chains
[Go to Index](#Index)
```
Python Library Documentation: function calc_rmsds_combined_chains in module tauren

calc_rmsds_combined_chains(self, *, chains='all', ref_frame=0, storage_key='rmsds_combined_chains', **kwargs)
    Calculates combined RMSDs for a set of chains.
    
    Calculated RMSDs are stored in the form of np.ndarray
    in trajectory's observables attribute.
    Storage key is the tuple of strings: (storage_key, chains).
    
    Parameters
    ----------
    chains : str or list of int, optional
        Defaults to "all", all chains are used.
        
        If str type
        -----------
        The chains slicer identifying the chains upon which
        perform the combined RMSD calculation.
        
        Slicer the standard Python slicing formats
        BUT these are INCLUSIVE:
        - "0"
        - "0,1,5,100"
        - "0:"
        - ":500"
        - "10:50"
        - "10:100:2"
        
        If list of integers
        --------------
        The exact chain numbers.
        
    
    ref_frame : int
        The reference frame for the RMSD calculation.
    
    storage_key : str, optional
        The first element of the key tuple with which the
        calculated RMSD data will be stored in the trajectory's
        observables' dictionary. Defaults to "rmsds_combined_chains".
    
    Returns
    -------
    key : tuple
    The key with which data was stored in observables
    attribute dictionary.
    
    Exceptions
    ----------
    TypeError
        If chains is list of ints and list contains
        other then int type elements.
    
    IndexError
        If trajectory can not be sliced according to chains.
```
#### calc_rmsds_separated_chains
[Go to Index](#Index)
```
Python Library Documentation: function calc_rmsds_separated_chains in module tauren

calc_rmsds_separated_chains(self, *, chains='all', storage_key='rmsds_separated_chains', **kwargs)
    Calculates RMSDs for each chain separately.
    
    Parameters
    ----------
    chains : str or list of int, optional
        Defaults to "all", all chains are used.
        
        If str type
        -----------
        The chains slicer identifying the chains upon which
        perform the combined RMSD calculation.
        
        Slicer the standard Python slicing formats
        BUT these are INCLUSIVE:
        - "0"
        - "0,1,5,100"
        - "0:"
        - ":500"
        - "10:50"
        - "10:100:2"
        
        If list if int
        --------------
        The exact chain numbers.
        
    
    ref_frame : int
        The reference frame for the RMSD calculation.
    
    storage_key : str, optional
        The first element of the key tuple with which the
        calculated RMSD data will be stored in the trajectory's
        observables' dictionary. Defaults to "rmsds_separated_chains".
    
    Exceptions
    ----------
    TypeError
        If chains is list of ints and list contains
        other then int type elements.
    
    IndexError
        If trajectory can not be sliced according to chains.
```
#### export_data
[Go to Index](#Index)
```
Python Library Documentation: function export_data in module tauren

export_data(self, key, file_name='table.csv', sep=',', header='')
    Exports data arrays to file.
```
#### frames2PDB
[Go to Index](#Index)
```
Python Library Documentation: function frames2PDB in module tauren

frames2PDB(self, frames='all', prefix='_', **kwargs)
    Extracts trajectory frames to PDB files using prefix name.
    
    Parameters
    ----------
    frames : str, optional
        Frame or range of frames to extract.
        Defaults to "all", all chains are used.
        
        If str type
        -----------
        The chains slicer identifying the chains upon which
        perform the combined RMSD calculation.
        
        Slicer the standard Python slicing formats
        BUT these are INCLUSIVE:
        - "0"
        - "0,1,5,100"
        - "0:"
        - ":500"
        - "10:50"
        - "10:100:2"
        
        If list of integers
        --------------
        The exact chain numbers.
        
    prefix  : str, optional
        The prefix name for extracted PDBs.
        Defaults to "_".
```
#### get_num_of_chains
[Go to Index](#Index)
```
Python Library Documentation: function get_num_of_chains in module tauren

get_num_of_chains(self)
    Returns the number (integer) of chains in topology.
```
#### image_molecules
[Go to Index](#Index)
```
Python Library Documentation: function image_molecules in module tauren

image_molecules(self, *, anchor_molecules=None, other_molecules=None, sorted_bonds=None, make_whole=True, inplace=True)
    Performs MDTraj.Trajectory.image_molecules, accepts same arguments.
    
    Other Parameters
    ----------------
    inplace : bool
        Whether trajectory is modified in place or a copy
        is created (returned).
        Defaults to True
```
#### reduce_equidistant
[Go to Index](#Index)
```
Python Library Documentation: function reduce_equidistant in module tauren

reduce_equidistant(self, step=1, inplace=True)
    Reduces trajectory in equidistant frames separated by
    step frames.
    
    Parameters
    ----------
    step : int
        The number of steps between equidistant frames.
        Defaults to 1.
    
    inplace : bool
        Whether trajectory is modified in place or a copy
        is created (returned).
        Defaults to True
```
#### remove_solvent
[Go to Index](#Index)
```
Python Library Documentation: function remove_solvent in module tauren

remove_solvent(self, *, exclude=None, inplace=True)
    Removes solvent from Trajectory.
    
    Performs: MDTraj.Trajectory.remove_solvent()
    
    Parameters
    ----------
    exclude : list
        List of solvent residue names to retain
            in the new trajectory.
        Defaults to None.
    
    inplace : bool
        Whether trajectory is modified in place or a copy
        is created (returned).
        Defaults to True
```
#### report
[Go to Index](#Index)
```
Python Library Documentation: function report in module tauren

report(self)
```
#### save_traj
[Go to Index](#Index)
```
Python Library Documentation: function save_traj in module tauren

save_traj(self, file_name='traj_output.dcd', overwrite=True)
    Saves trajectory to file.
    
    Trajectory format is given by extension name,
    must be compatible with mdtraj.Trajectory.save().
    
    Parameters
    ----------
    file_name : str
        Name of the output trajectory file.
    
    overwrite : bool
        If file_name already exists, overwrites it.
```
#### slice
[Go to Index](#Index)
```
Python Library Documentation: function slice in module tauren

slice(self, start, stop, step=1, inplace=True)
    Slices trajectory.
    
    Parameters
    ----------
    start : int
        The starting frame
    
    stop : int
        The ending frame (EXCLUDED)
    
    step : int, optional
        Slicing step.
        Defaults to 1.
    
    inplace : bool
        Whether trajectory is modified in place or a copy
        is created (returned).
        Defaults to True
```
#### slice_in_chains
[Go to Index](#Index)
```
Python Library Documentation: function slice_in_chains in module tauren

slice_in_chains(self, chain_list, operator='or')
    Slices the trajectory according to a list of chains.
    
    Parameters
    ----------
    chain_list : list of ints or int convertable strings
        Example: [1, 4, 6, 7]
    
    operator : str, optional ["or", "and"], defaults "or"
        The logical operator to perform slicing.
        According to MDTraj.
    
    Returns
    -------
    The sliced trajectory.
    
    Exceptions
    ----------
    IndexError
        If trajectory can not be sliced according to chains.
```
### TaurenTraj
[Go to Index](#Index)
```
Python Library Documentation: class TaurenTraj in module tauren

class TaurenTraj(builtins.object)
 |  Stores and handles trajectory data.
 |  
 |  Parameters
 |  ----------
 |  trajectory : Molecular Dynamics trajectory
 |  
 |  topology : topology used to initiate the trajectory
 |      
 |  Exceptions:
 |      raise TypeError if trajectory is not of trajtype.type.
 |  
 |  Methods defined here:
 |  
 |  __init__(self)
 |      Initialize self.  See help(type(self)) for accurate signature.
 |  
 |  ----------------------------------------------------------------------
 |  Data descriptors defined here:
 |  
 |  __dict__
 |      dictionary for instance variables (if defined)
 |  
 |  __weakref__
 |      list of weak references to the object (if defined)
```
### TrajObservables
[Go to Index](#Index)
```
Python Library Documentation: class TrajObservables in module tauren

class TrajObservables(builtins.dict)
 |  Stores observables obtained from traj analysis.
 |  
 |  Method resolution order:
 |      TrajObservables
 |      builtins.dict
 |      builtins.object
 |  
 |  Methods defined here:
 |  
 |  store(self, key, data)
 |      Stored data with key.
 |      
 |      Warns user and ignores execution if key exists.
 |  
 |  ----------------------------------------------------------------------
 |  Data descriptors defined here:
 |  
 |  __dict__
 |      dictionary for instance variables (if defined)
 |  
 |  __weakref__
 |      list of weak references to the object (if defined)
 |  
 |  ----------------------------------------------------------------------
 |  Methods inherited from builtins.dict:
 |  
 |  __contains__(self, key, /)
 |      True if the dictionary has the specified key, else False.
 |  
 |  __delitem__(self, key, /)
 |      Delete self[key].
 |  
 |  __eq__(self, value, /)
 |      Return self==value.
 |  
 |  __ge__(self, value, /)
 |      Return self>=value.
 |  
 |  __getattribute__(self, name, /)
 |      Return getattr(self, name).
 |  
 |  __getitem__(...)
 |      x.__getitem__(y) <==> x[y]
 |  
 |  __gt__(self, value, /)
 |      Return self>value.
 |  
 |  __init__(self, /, *args, **kwargs)
 |      Initialize self.  See help(type(self)) for accurate signature.
 |  
 |  __iter__(self, /)
 |      Implement iter(self).
 |  
 |  __le__(self, value, /)
 |      Return self<=value.
 |  
 |  __len__(self, /)
 |      Return len(self).
 |  
 |  __lt__(self, value, /)
 |      Return self<value.
 |  
 |  __ne__(self, value, /)
 |      Return self!=value.
 |  
 |  __repr__(self, /)
 |      Return repr(self).
 |  
 |  __setitem__(self, key, value, /)
 |      Set self[key] to value.
 |  
 |  __sizeof__(...)
 |      D.__sizeof__() -> size of D in memory, in bytes
 |  
 |  clear(...)
 |      D.clear() -> None.  Remove all items from D.
 |  
 |  copy(...)
 |      D.copy() -> a shallow copy of D
 |  
 |  get(self, key, default=None, /)
 |      Return the value for key if key is in the dictionary, else default.
 |  
 |  items(...)
 |      D.items() -> a set-like object providing a view on D's items
 |  
 |  keys(...)
 |      D.keys() -> a set-like object providing a view on D's keys
 |  
 |  pop(...)
 |      D.pop(k[,d]) -> v, remove specified key and return the corresponding value.
 |      If key is not found, d is returned if given, otherwise KeyError is raised
 |  
 |  popitem(...)
 |      D.popitem() -> (k, v), remove and return some (key, value) pair as a
 |      2-tuple; but raise KeyError if D is empty.
 |  
 |  setdefault(self, key, default=None, /)
 |      Insert key with a value of default if key is not in the dictionary.
 |      
 |      Return the value for key if key is in the dictionary, else default.
 |  
 |  update(...)
 |      D.update([E, ]**F) -> None.  Update D from dict/iterable E and F.
 |      If E is present and has a .keys() method, then does:  for k in E: D[k] = E[k]
 |      If E is present and lacks a .keys() method, then does:  for k, v in E: D[k] = v
 |      In either case, this is followed by: for k in F:  D[k] = F[k]
 |  
 |  values(...)
 |      D.values() -> an object providing a view on D's values
 |  
 |  ----------------------------------------------------------------------
 |  Class methods inherited from builtins.dict:
 |  
 |  fromkeys(iterable, value=None, /) from builtins.type
 |      Create a new dictionary with keys from iterable and values set to value.
 |  
 |  ----------------------------------------------------------------------
 |  Static methods inherited from builtins.dict:
 |  
 |  __new__(*args, **kwargs) from builtins.type
 |      Create and return a new object.  See help(type) for accurate signature.
 |  
 |  ----------------------------------------------------------------------
 |  Data and other attributes inherited from builtins.dict:
 |  
 |  __hash__ = None
```
#### store
[Go to Index](#Index)
```
Python Library Documentation: function store in module tauren

store(self, key, data)
    Stored data with key.
    
    Warns user and ignores execution if key exists.
```
