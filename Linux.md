Execute the following commands:

    $ curl -OL https://raw.github.com/AnguloHerrera/gitflow-cells/master/contrib/gitflow-installer.sh
    $ chmod +x gitflow-installer.sh
    $ sudo ./gitflow-installer.sh

For user installation, for example in ```~/bin``` :

    $ INSTALL_PREFIX=~/bin ./gitflow-installer.sh

And if the installation directory (here, ```~/bin```) is in the user's path, git will find the git-flow extensions.