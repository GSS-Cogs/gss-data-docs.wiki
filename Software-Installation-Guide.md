
### Installing Python3 on a Mac

The data transformation part of the COGS project uses python3.

*DONT* attempt to use the basic python installation that comes with your MAC. It's python2 and is used to power the desktop UI (a few of the libraries are protected, this can result in unexpected and hard to trace issues).

This guide will show the most minimalist steps required to get up and running.

* install brew via `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
* install python3 with brew `brew install python3`
* install COGS python packages `pip3 install -U -r https://github.com/ONS-OpenData/databaker-docker/raw/master/requirements.txt`
* `pip3 install jupyterlab`

Please note - this will be quite slow.

Just remember to differentiate this install from the default python2 when you use it (i.e by using `pip3` and `python3`).

### Pep8 Automatic Code Formatting

Python written for the COGS project is aiming to be compliant with the [pep8 Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/).

This is accomplished via a jupyter lab plugin for code formatting (you won't need to remember the entire standard).

From a terminal run:
* `pip install --upgrade autopep8`
* `jupyter labextension install @ryantam626/jupyterlab_code_formatter`
* `pip install jupyterlab_code_formatter`
* `jupyter serverextension enable --py jupyterlab_code_formatter`

To use the formatter as part of your workflow via the menu option - please see the demonstration [here](https://github.com/ryantam626/jupyterlab_code_formatter).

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

#### 2.) Setting up SSH

SSH (Secure Shell Protocal) is a cryptographic network protocol for operating network services securely over an unsecured network. In other words it provides a way for thing or person A to prove who/what they are to thing or person B.

Within the context of the COGS project and github it's what we use to authenticate ourselves to make remote
changes to repositories.

To set this up you'll need to create two files on your machine, a `private key` and a `public key`. Without going into the technical details there are two rules to know:

* `public_key` - can be shared as needed.
* `private key` - is **never ever under any circumstances given to anyone ever**.

To set this up you'll need to make use of your MAC command line (if in doubt click launchpad on the task bar and search for "terminal").

Then just follow [the instructions here](https://flaviocopes.com/how-to-setup-git-ssh-keys/) but please note - the guide will walk you through *generating* both keys, but only *uploading* the public one - this is 100% fine. Once the private key is generated as per the guide you don't need to do anything with it.


#### 3.) Join the GSS-Cogs Github Organisation

The COGS github account can be viewed here: "https://github.com/GSS-Cogs"

Once your ready to join let someone know via a slack message that includes your github username (you'll create this during signup) for an invite.


### Sourcetree

*Note - hold off on this one for now please. An operating system update may be required for our machines.*

Sourcetree is a UI that overlays git to allow for easier management and interaction with git repositories.

If you're unfamiliar with github and the command line this is highly recommended and will likely save you a great many headaches.

[Install Sourcetree](https://www.sourcetreeapp.com/)

Click [Sourcetree Help](https://confluence.atlassian.com/get-started-with-sourcetree) for more information and guidence on how to use Sourcetree.

### Install Jupytext

*Note - please ignore for now. Haven't tried it on a mac yet.*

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
