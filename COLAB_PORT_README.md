# Initial Google Colab port

Target repository: **jccalinawan/NALSM** (this repository), branch **colab-port**.
The original `main` branch is left unchanged.

## Initial scope

- Add a Colab notebook that clones this branch.
- Inspect the runtime and GPU.
- Test TensorFlow's installed `compat.v1` graph/session interface without attempting an incompatible TensorFlow 2.1 installation.
- Smoke-test imports of the repository's principal model modules.
- Document the remaining port and verification milestones.

## Current status

This is an initial compatibility scaffold, not yet a complete functional port. No model equations or training routines have been rewritten. Full training, dataset workflows, noise generation, saving/reloading, accuracy evaluation, branching-factor analysis, and kernel-quality analysis still require execution tests and, where necessary, targeted adaptations.

## Run

Open [NALSM_Colab_Port.ipynb](https://colab.research.google.com/github/jccalinawan/NALSM/blob/colab-port/NALSM_Colab_Port.ipynb) in Google Colab. Select a GPU runtime, then run the notebook from top to bottom.

Do not install TensorFlow 2.1 into Colab's modern Python runtime. The notebook tests the preinstalled TensorFlow's `tensorflow.compat.v1` support first.
