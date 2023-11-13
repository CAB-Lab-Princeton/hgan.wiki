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
   cd wbi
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
