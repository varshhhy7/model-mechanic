# Colab in VS Code

Use Google's official Colab extension to execute notebook cells on a remote Colab runtime directly from VS Code.

1. Install the `google.colab` extension and its Jupyter dependency.
2. Open `runners/colab_setup.ipynb`.
3. Choose **Select Kernel > Colab > New Colab Server** and choose an available GPU runtime.
4. Complete Google's browser sign-in when prompted, then return to VS Code.
5. Run the notebook cells in order.

The setup notebook checks GPU execution, clones the public repository into `/content/model-mechanic`, and reads 32 SST-2 training examples. It does not train a model. This Colab setup has not yet been executed on the user's account.

## Python files

The local workspace and remote Colab runtime have separate filesystems. For quick iterations, use the extension's **Upload to Colab** action on the Python files you edit, then execute their remote paths from the connected notebook. Alternatively, push changes to GitHub and update the remote checkout.

Notebook cells execute on the selected kernel. An ordinary local VS Code terminal still executes on the laptop; it does not automatically use the Colab GPU. The extension also has an experimental Colab terminal feature.

Save notebooks locally and preserve remote checkpoints and results before removing a Colab server. Use **Colab: Remove Server** when finished.

Official instructions: https://github.com/googlecolab/colab-vscode/wiki/User-Guide
