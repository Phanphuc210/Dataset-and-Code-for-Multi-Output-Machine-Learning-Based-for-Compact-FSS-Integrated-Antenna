# Dataset and Source Code for Multi-Output Machine Learning-Based S-Parameter Prediction of a Compact FSS-Integrated Antenna

## Overview
The notebooks train artificial neural networks (ANNs) to predict antenna S11 and FSS S11 and S21. They compare conventional training against EarlyStopping combined with ReduceLROnPlateau.

## Availability and files
The complete datasets and training notebooks are archived at Zenodo: https://doi.org/10.5281/zenodo.22074721. The public code repository is https://github.com/Phanphuc210/Dataset-and-Code-for-Multi-Output-Machine-Learning-Based-for-Compact-FSS-Integrated-Antenna.

| File | Purpose |
|---|---|
| `Antenna_code_train.ipynb` | Antenna ANN training and evaluation |
| `FSS_code_train.ipynb` | FSS multi-output ANN training and evaluation |
| `ANTENNA_DATA.csv` | Full antenna training dataset (439,873,687 bytes) |
| `FSS_DATA.csv` | Full FSS training dataset (959,891,880 bytes) |
| `Antenna_data_part.csv` | Antenna sample; inspection only |
| `FSS_data_part.csv` | FSS sample; inspection only |
| `requirements.txt` | Pinned software dependencies observed in the inspected environment |
| `DATASET_DESCRIPTION.md` | Dataset schema |
| `REPRODUCIBILITY.md` | Execution procedure and output descriptions |
| `LICENSE` | MIT license for source code |
| `DATA_LICENSE.md` | CC BY 4.0 terms for data |
| `SHA256SUMS.txt` | SHA-256 checksums for the archived research files |

The full CSV files are required for reproduction of the reported training results. The partial CSV files are not substitutes for the full datasets. Full datasets are hosted on Zenodo rather than GitHub.

## Installation
The notebook metadata records Python 3.12.13. The existing Miniconda environment (`mlantennaTensorflow`) was inspected on December 2, 2026, on Windows (AMD64). The observed package versions are pinned in `requirements.txt`. The dependency check (`python -m pip check`, executed via `%pip check` in VS Code) returned `No broken requirements found.` on December 2, 2026. These are the versions observed at inspection; historical versions at the time of training are not independently verified.

Create and activate an isolated environment using Conda:

```bash
conda create -n mlantennaTensorflow python=3.12.13
conda activate mlantennaTensorflow
python -m pip install -r requirements.txt
python -m pip check
```

Install Visual Studio Code with the Microsoft Python and Jupyter extensions. Select the Python interpreter or notebook kernel corresponding to the environment above. The standalone `notebook` package is not required for this VS Code workflow.

## Running the notebooks
1. Download the two full CSV files from Zenodo if they are not already present.
2. Place them in the same directory as the notebooks, using the exact names `ANTENNA_DATA.csv` and `FSS_DATA.csv`.
3. Open this directory in Visual Studio Code. Open each notebook separately, select the environment above as its kernel, restart the kernel, and execute all cells in order.
4. Review the printed evaluation tables and generated loss and training-time plots. See `REPRODUCIBILITY.md` for details.

## Model and evaluation
Both networks use hidden layers of 192, 96, 48 and 24 neurons with ReLU activations and linear outputs. The antenna network has 13 inputs and one output; the FSS network has five inputs and two outputs. Both use Adam (initial learning rate 0.0008), MSE loss, batch size 512 and a maximum of 200 epochs. Group-aware splits use ID and seed 42 (20% test groups, then 10% of the remaining groups for validation; nominally 72% training, 8% validation, and 20% testing). Training uses seed 123. Scaling is fitted on the training subset only. Early stopping uses patience 35, min_delta 0.0001 and start_from_epoch 30. Learning rate reduction uses factor 0.5, patience 10, cooldown 3 and minimum learning rate 0.000001.

Evaluation includes MAE, MSE, RMSE, R² and explained variance on the original output scale. Training times depend on the execution environment. Numerical variation is possible across hardware and software versions.

## License and citation
Source code: MIT (see LICENSE). Datasets: CC BY 4.0 (see DATA_LICENSE.md). Cite the associated publication and the Zenodo record (https://doi.org/10.5281/zenodo.22074721) when reusing the research materials.

## Contact
Phan Huu Phuc — phanhuuphuc.work@gmail.com
