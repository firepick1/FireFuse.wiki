#### Until apt-get catches up, you need to do this on the Raspberry Pi:
1. `sudo mkdir /opt/node; cd $_` _a happy home for Nodejs_
1. `sudo wget http://nodejs.org/dist/v0.10.22/node-v0.10.22-linux-arm-pi.tar.gz` _there may be a newer version_
1. `sudo tar xvzf node-*-linux-arm-pi.tar.gz` _explode_
1. `rm node-v0.10.22-linux-arm-pi.tar.gz` Press Enter at remove message 
1. `sudo mv node*/* .` _simplify path_
1. `sudo ex -s -c 'g/PATH/s/"$/:\/opt\/node\/bin"/' -c wq /etc/profile` _add node to $PATH_ 
1. `source /etc/profile` _reset $PATH_
1. `node --version` _test_
