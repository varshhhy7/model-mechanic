# Kaggle runners

Start with `kaggle_setup.ipynb`. It verifies GPU execution, clones the public Model Mechanic repository, and reads 32 SST-2 training examples. The implementation files remain in the repository.

1. Create a private Kaggle notebook and import this notebook file.
2. Enable Internet and select an available GPU in the notebook settings.
3. Run the cells in order.
4. Confirm `SETUP PASSED` appears.
5. Save a notebook version and download `/kaggle/working/model-mechanic-setup/setup-report.json`.
6. Stop the session when finished.

The setup report records the repository commit, software versions, GPU, dataset fingerprint, and selected example indices. The notebook reuses an existing checkout without updating it automatically; inspect and update that checkout deliberately when changing experiments.

The setup installs the datasets package only if it is missing. It uses the PyTorch installation supplied by the Kaggle environment. No AWS or GitHub credentials are needed for cloning this public repository.

## Validation status

Verified on Kaggle on 29 November 2026 using repository commit `9068056056a9bbf987a3fd44fcc5d3059cbc47ef`:

- Notebook: https://www.kaggle.com/code/manivarshith2/model-mechanic
- Private notebook, T4 x2 accelerator selected, Internet enabled.
- The check used GPU 0: Tesla T4, reporting 14.56 GiB of device memory.
- Python 3.13.16; PyTorch 2.11.0+cu130.
- GPU matrix calculation passed; all 22 experiment directories were found.
- Loaded 32 SST-2 training examples with negative/positive labels.
- Final output: `SETUP PASSED`; no model training performed.
- Version 1 saved successfully with outputs, named `Setup verified: GPU, repository, SST-2`.
- The draft session was stopped after verification; its editor status returned to off.

This validates environment setup and dataset access only. It does not validate an experiment implementation or establish training performance. The notebook's saved output contains `model-mechanic-setup/setup-report.json` with the detailed environment and dataset record.

`kaggle_runner.py` remains an empty placeholder for the later experiment launcher.
