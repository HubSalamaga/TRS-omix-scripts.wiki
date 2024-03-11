# **Setting up the environment**

Recommended way to make us of provided scripts is running them in isolated conda environment. Within the repository environment.yml file is provided it contains all the packages needed to run the pipeline.

The fastest way to configure the environment is simply running 

`conda create env -f environment.yml -n TRS`

And then executing the scripts in with this environment activated 

`conda activate TRS`