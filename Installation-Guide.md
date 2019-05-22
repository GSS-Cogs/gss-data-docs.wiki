### Install Python as Anaconda - includes Key tools  
[Anaconda](https://www.anaconda.com/distribution/)
Download Python 3.7 version
The open-source Anaconda Distribution is the easiest way to perform Python data wrangling that download 1500+ Python Packages

[Installation guide](https://docs.anaconda.com/anaconda/install/)

Open Jupyter Note book - To run the notebook, run the following command at the Terminal (Mac/Linux) or 
                          Command Prompt (Windows): 
`jupyter notebook `

Note: Anaconda uses its own package manager, `conda`, whereas the standard Python package manager is `pip`. To install the project requirements using `pip`, run the following command:

```
pip install -U -r https://github.com/ONS-OpenData/databaker-docker/raw/master/requirements.txt
```

If you use `conda`, follow the instructions below to add these requirements individually.

### Install Databaker 
[Databaker](https://github.com/sensiblecodeio/databaker)

You can access databaker by creating a new Jupyter notebook and running the following in a Jupyter cell:

`from databaker.tutorial import tutorial`

`tutorial()`

### GitHub

Create GitHub account, get log in details to [Git](https://github.com/ONS-OpenData)

### Sourcetree

Create source tree account to interact with Git

[Sourcetree](https://www.sourcetreeapp.com/)

### Source tree Help 

[Sourcetree Help](https://confluence.atlassian.com/get-started-with-sourcetree)

### GSS Utils

Install GSS Utils from [Git](https://github.com/ONS-OpenData/gss-utils)

### Install Jupytext

[Jupytext install Git](https://github.com/mwouts/jupytext#installation)

Follow below guidelines for windows installation, on Anaconda prompt run
`conda install -c conda-forge jupytext`.

Generate a Jupyter config file, on anaconda prompt
`jupyter notebook --generate-config`.

install the contents manager manually by appending below code to your .jupyter/jupyter_notebook_config.py file

`c.NotebookApp.contents_manager_class = "jupytext.TextFileContentsManager"`, Then, restart Jupyter Notebook

Run below extensions on Anaconda prompt to view Jupytext in Jupyter Notebook, Then, restart Jupyter Notebook

`jupyter nbextension install --py jupytext`

`jupyter nbextension enable --py jupytext` 

***

