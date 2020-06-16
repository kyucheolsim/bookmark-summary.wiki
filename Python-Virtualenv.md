## Python2 Virtualenv
### Install
`$ sudo apt-get -y install python-pip`   
`$ sudo pip2 install --upgrade pip`  
`$ sudo pip install virtualenv`  

### Create
`$ virtualenv venv`  
`$ source venv/bin/activate`   
`$ ...`   
`$ deactivate `   
`$ python2 -m virtualenv venv`  
`$ source venv/bin/activate`  
`$ ...`  
`$ deactivate ` 

## Python3 Virtualenv
### Install
`$ sudo apt-get update`  
`$ sudo apt-get -y upgrade`  
`$ sudo apt-get install -y python3-pip`  
`$ sudo apt-get install build-essential libssl-dev libffi-dev python-dev`  
\> _There are a few more packages and development tools to install for a robust set-up_  
`$ sudo apt-get install -y python3-venv`  
`$ sudo pip3 install --upgrade pip`  
\> _upgrade pip to the latest version_  

### Create
`$ python3 -m venv venv`  
`$ source venv/bin/activate`  
`$ pip install --upgrade pip`  
`$ ...`  
`$ deactivate`  

### Migrate
`$ source venv/bin/activate`  
`$ pip freeze > migrate.package.venv`  
`$ ...`  
`$ source venv/bin/activate`  
`$ pip install –r migrate.package.venv`  