
### Installing on a Mac

**DONT** attempt to use the basic python installation that comes with your MAC. It's python2 and is used to power the desktop UI (so many of the libraries are protected).

You should not be using this for **anything**.

Instead, install [pyenv](https://github.com/pyenv/pyenv) for powerful but simple virtual environment management.

To install do:

* `brew install pyenv`
* `pyenv install 3.6.6` (this installs python 3.6.6 in a virtual env)
* set this as your default python interpreter with `pyenv global 3.6.6`


Install our python libraries with:

`pip install -U -r https://github.com/ONS-OpenData/databaker-docker/raw/master/requirements.txt`


### GitHub

Create GitHub account, get log in details to [Git](https://github.com/ONS-OpenData).

Note - **make sure to setup two factor authentication**.

### Sourcetree

Create source tree account to interact with Git

[Sourcetree](https://www.sourcetreeapp.com/)

### Source tree Help

[Sourcetree Help](https://confluence.atlassian.com/get-started-with-sourcetree)

### Install Jupytext

!!!!!!!! TODO - mac install !!!!!!!!!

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
