```
Updated to version: 0.3
```

This page gathers the list of all user configurable actions in Tauren-MD.  

All actions are functions inside Tauren-MD modules, that are stored inside `tauren` directory; if you are a **developer** please go forward exploting it if you wish `;-)`, you can read the full documentation [here](https://github.com/joaomcteixeira/Tauren-MD/wiki/Modules-Documentation).

If you are an **user** and just want to use Tauren-MD, the templates bellow describe the actions available. Just copy the actions dicitionary to the configuration file file accordingly to your preferences. You may wish to read first the [user documentation](https://github.com/joaomcteixeira/Tauren-MD/wiki/User-Interface).

# Transform

Actions that transform the trajectory.

## remove solvent

```json
"remove_solvent": {
    "exclude":null
    }
```

## image molecules

```json
"try_image_molecules": {
    "anchor_molecules": null,
    "other_molecules": null,
    "sorted_bonds": null,
    "make_whole": null
    }
```

## reduce equidistant

```json
"reduce_equidistant": {
    "step":10
    },
```

## slice

```json
"slice": {
    "start": 1,
    "stop": 100,
    "step": 1
    }
```

# Export

## Frames to PDB

```json
"frames2PDB": {
    "frames": "all",
    "prefix": "_"
    }
```

## save trajectory

```json
"save_traj": {
    "file_name": "traj_OUTPUT.dcd",
    "overwrite":true
    }
```

# Data calculation and plotting

## RMSDs of combined chains

```json
"produce_rmsds_combined_chains": {
            
    "calc_rmsds_combined_chains": {
        "chains": "all",
        "ref_frame": 0
        },
    
    "export_data": {
        "file_name": null,
        "sep": ","
        },
    
    "plot_rmsd_combined_chains": {
        "label": null,
        "suptitle": "Combined Chain RMSDs",
        "x_label": "Frame Number",
        "y_label": "RMSDs",
        "color": "blue",
        "alpha": 0.7,
        "grid": true,
        "grid_color": "lightgrey",
        "grid_ls": "-",
        "grid_lw": 1,
        "grid_alpha": 0.5,
        "legend": true,
        "legend_fs": 6,
        "legend_loc": 4,
        "fig_name": null
        }
    }
```

## RMSDs of separated chains

```json
"produce_rmsds_separated_chains": {
            
    "calc_rmsds_separated_chains" : {
        "chains": "all",
        "ref_frame": 0
        },
    
    "export_data": {
        "file_name": null,
        "sep": ","
        },
    
    "plot_rmsd_chain_per_subplot": {
        "labels": null,
        "suptitle": "RMSDs per chain",
        "x_label": "Frame Number",
        "y_label": "RMSDs",
        "colors": null,
        "alpha": 0.7,
        "grid": true,
        "grid_color": "lightgrey",
        "grid_ls": "-",
        "grid_lw": 1,
        "grid_alpha": 0.5,
        "legend": true,
        "legend_fs": 6,
        "legend_loc": 4,
        "fig_name": null
        },
    
    "plot_rmsd_individual_chains_one_subplot": {
        "labels": null,
        "suptitle": "Chains' RMSDs",
        "x_label": "Frame Number",
        "y_label": "RMSDs",
        "colors": null,
        "alpha": 0.7,
        "grid": true,
        "grid_color": "lightgrey",
        "grid_ls": "-",
        "grid_lw": 1,
        "grid_alpha": 0.5,
        "legend": true,
        "legend_fs": 6,
        "legend_loc": 4,
        "fig_name": null
        }

}
```

