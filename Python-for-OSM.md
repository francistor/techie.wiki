## Developer IDE

Use Intellij Idea community edition with Python Community Edition plugin

## Install python3 and pip3

Python3 should already be installed

```
sudo apt install -y python3-pip
sudo apt install build-essential libssl-dev libffi-dev python3-dev
```

## Install Openstack clients

```
pip3 install python-keystoneclient
pip3 install gnocchiclient
```

Quick notes

In order to get MON running, I had to edit setup.py and remove some dependencies that were not pulled, and install those modules by hand.
