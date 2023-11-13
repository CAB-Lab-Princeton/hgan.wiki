To contribute to the code, follow these guidelines to set up a local environment for running the application.

## Prerequisites  
  
- [Conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) (miniconda or anaconda)  

## Setting up the environment

1. Create a new conda environment named `hgan` with Python version 3.9.
	```
	conda create --name hgan python=3.9 pip
	```
2. Activate the environment.
	```
	conda activate hgan
	``` 
	The command prompt will change to indicate the new conda environment by prepending `(hgan)`.

3. When you are done with the development, deactivate the `hgan` environment and return to `(base)` by the following command:
	```
	conda deactivate
	```

## Installation

1. Clone the repository and enter it:
   ```
   git clone git@github.com:CAB-Lab-Princeton/hgan.git
   cd hgan
   ```

2. Install the package in editable mode and any optional development dependencies:
   ```
   pip install -e .[dev]
   ```

## Run Unit Tests

This step is crucial to see if the package is working correctly.
```
cd <path/to/repo/clone>
pytest
```

## Contributing to the code

- Make sure that the package is installed in developer mode as described above. **Start a new branch**.
```
cd </path/to/repo/clone>
git checkout -b <your_awesome_branch_name>
```

- Install the [pre-commit](https://pre-commit.com/) hook. This will allow you to identify style/formatting/coding issues every time you commit your code. Pre-commit automatically formats the files in your repository according to certain standards, and/or warns you if certain best practices are not followed.
```
pre-commit install
```

- _Tweak/modify the code, make the code better!_ Send a PR towards the `main` branch.

Our CI will automatically run the `pre-commit` and `pytest` steps for PRs towards the protected branches, so running these steps on your local installation will prevent surprises for you later.


### Troubleshooting installation issues

The codebase uses both `pytorch` and `tensorflow`. In theory, simply doing a `pip install .[dev]` should be sufficient to fetch all dependencies for `hgan`. However, in certain cases this has been known to cause dependency issues, or issues related to both libraries not being able to access the GPU.

To check if your installation will allow both `pytorch` and `tensorflow` to utilize the GPU correctly, we recommend running the following code in the activated `conda` environment:

- `python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU')); import torch; print(torch.cuda.is_available())"`
- `python -c "import torch; print(torch.cuda.is_available()); import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"`

Both these commands import `torch` and `tensorflow` and query their GPU use. The commands are identical except that they switch the order of the imports and check each case (this has been known to cause problems in the past!).

If you see something like (in either order):
```
[PhysicalDevice(name='/physical_device:GPU:0', device_type='GPU'), PhysicalDevice(name='/physical_device:GPU:1', device_type='GPU')]
True
```

then you should be good to go.

The `hgan demo` command is also useful to run at this stage. This command will exercise certain portions of the code (running models against realtime and pre-packaged datasets).


The following sequence of steps have been known to work on the Linux server where we've deployed the code successfully:
```
conda create --name hgan python=3.9 pip
conda activate hgan
conda install pytorch torchvision torchaudio tensorflow-gpu pytorch-cuda=11.8 "numpy<1.24" jax jaxlib -c pytorch -c nvidia
conda install -c conda-forge scikit-image "numpy==1.23.5" scikit-video matplotlib moviepy pacmap pandas tqdm wandb

pip install -e .[dev]
```

Finally, an `environment.yaml` file (for Linux) is made available at the root of the repository. You can choose to create an environment using:

```
conda env create -f environment.yml
```

and skip all of the installation steps in this section. Note that this will install all dependencies except the `hgan` package itself, so make sure to do a `pip install -e .` in the activated environment.

