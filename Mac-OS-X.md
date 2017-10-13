Installing on Mac OS X
-----------------------

wget
========

Even using wget its a one line effort.

    wget --no-check-certificate -q -O - https://github.com/AnguloHerrera/gitflow-cells/raw/master/contrib/gitflow-installer.sh | sudo bash

curl
========

wget: command not found?  curl is only two lines.

    curl -L -O https://raw.github.com/AnguloHerrera/gitflow-cells/master/contrib/gitflow-installer.sh
    sudo bash gitflow-installer.sh