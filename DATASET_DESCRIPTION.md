# Dataset Description

The complete CSV datasets contain geometric parameters, frequency samples, and S-parameter targets obtained from CST Studio Suite simulations. Although the exported CSV files do not explicitly include physical units in their column headers, the numerical values follow the unit conventions specified below.

## Antenna Dataset

| Column | Description | Unit |
|---|---|---|
| ID | Geometry grouping identifier | Dimensionless |
| F | Frequency | GHz |
| Lfeed | Feed line length | mm |
| Lp | Patch length | mm |
| Lslot | Slot length | mm |
| Lslot_plus | Additional slot length parameter | mm |
| Rc | Corner rounding radius | mm |
| Wfeed | Feed line width | mm |
| Wp | Patch width | mm |
| Wslot | Slot width | mm |
| Wslot_plus | Additional slot width parameter | mm |
| t | Geometric parameter defined in the manuscript | mm |
| xsub | Substrate dimension along the x-axis | mm |
| ysub | Substrate dimension along the y-axis | mm |
| S11 | Reflection coefficient magnitude | dB |

## FSS Dataset

| Column | Description | Unit |
|---|---|---|
| ID | Geometry grouping identifier | Dimensionless |
| P | Unit-cell periodicity | mm |
| D | Square-loop dimension | mm |
| W | Conductive strip width | mm |
| G | Gap between adjacent elements | mm |
| F | Frequency | GHz |
| S11 | Reflection coefficient magnitude | dB |
| S21 | Transmission coefficient magnitude | dB |

## Data Conventions

- All geometric parameters are expressed in millimeters (mm).
- Frequency values are expressed in gigahertz (GHz).
- S-parameter magnitudes are expressed in decibels (dB).
- ID is a dimensionless identifier used for group-aware data splitting.

The supplied partial datasets each contain 3,300 data rows and 11 unique geometry IDs. The complete datasets are required to reproduce the training and evaluation results reported in the manuscript.

The detailed geometric definitions and corresponding antenna and FSS configurations are provided in the associated manuscript.
