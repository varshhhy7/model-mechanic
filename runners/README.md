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

The notebook has not yet been executed on the user's Kaggle account. Local validation covers notebook structure and Python syntax only. GPU and dataset access remain unverified until the notebook completes on Kaggle.

`kaggle_runner.py` remains an empty placeholder for the later experiment launcher.
