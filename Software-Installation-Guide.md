
### Installing on a Mac

The data transformation part of the COGS project uses python3.

*DONT* attempt to use the basic python installation that comes with your MAC. It's python2 and is used to power the desktop UI (a few of the libraries are protected, this can result in unexpected and hard to trace issues).

This guide will show the most minimalist steps required to get up and running.

* install brew via `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
* install python3 with brew `brew install python3`
* install COGS python packages `pip3 install -U -r https://github.com/ONS-OpenData/databaker-docker/raw/master/requirements.txt`
* `pip3 install jupyterlab`

Just remember to differentiate this install from the default python2 (i.e by using `pip3` and `python3`).


### GitHub


#### 1.) Creating a github account

Create GitHub account, get log in details to [Git](https://github.com/GSS-Cogs).

If you don't have a github account you can create one using the following link:

first though:
* You'll want to sign up for free account, don't pay for anything.
* You **do** want two factor authentication
* It's up to you if you want to create a Bio.
* Do **not** create a organisation, we already have one.


https://help.github.com/en/articles/signing-up-for-a-new-github-account

#### 2.) Join the GSS-Cogs Github Organisation

The COGS github account can be viewed here: "https://github.com/GSS-Cogs"

Once your ready to join let someone know on github with a message that includes your githubID (you'll create this during signup) for an invite.

### Sourcetree

Sourcetree is an optional UI that overlays git to allow for easier managment and interaction with git based repositories.

If you're unfamiliar with github and the command line this is highly recommended and will likely save you a great many headaches.

[Install Sourcetree](https://www.sourcetreeapp.com/)

Click [Sourcetree Help](https://confluence.atlassian.com/get-started-with-sourcetree) for more information and guidence on how to use Sourcetree.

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


docker run -it -p 8888:8888 --user $(id -u):$(id -g) --group-add users -w /workspace -v $PWD:/workspace cloudfluff/databaker jupyter notebook --ip=0.0.0.0
docker run -it --rm --user $(id -u):$(id -g) --group-add users -v "$(pwd)":/home/jovyan -p 8888:8888 jupyter/scipy-notebook
