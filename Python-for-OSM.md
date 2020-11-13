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

## Quick notes

In order to get MON running, I had to edit setup.py and remove some dependencies that were not pulled, and install those modules by hand.

The `common` component uses a key to store passwords encrypted. In Kubernetes this is stored in the OSMXXX_DATABASE_COMMONKEY key of a secret for each one of the components. When executing MON outside the Kubernetes deployment, you must set the OSMMON_DATABASE_COMMONKEY enironment variable appropriately. 
