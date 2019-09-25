
## Git & Github



### Setting up your github account


### Setting up SSH

SSH (Secure Shell Protocal) is a cryptographic network protocol for operating network services securely over an unsecured network. In other words it provides a way for thing or person A to prove who/what they are to thing or person B.

Within the context of the COGS project and github it's what we use to authenticate ourselves to make remote
changes to repositories.

*How does it work?* You create two files on your machine, a `private key` and a `public key`. The public
key you give to other people to identity who you are (think business card), the
private key is **never ever under any circumstances given to anyone ever** and is used to confirm if
a person/thing connecting to you really is someone who you gave your public key/business card.

To set this up you'll need to use you MAC command line (if in doubt click launchpad on the task bar and search for "terminal").

With that open just follow [the instructions here](https://flaviocopes.com/how-to-setup-git-ssh-keys/)





TODO - tutorial on usage + our branching strategy.

// Todo notes
* Ensure user has a GitHub account and that it’s added to the GitHub org.
* Set up SSH keypair and upload public key to GitHub.
* Set up local Git GUI.
* Ensure user can create example/test repo in org account.
* Show how to link the .ipynb to a .py with jupytext
* Add the .py and .gitignore, commit with comment and push.
