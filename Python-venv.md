# Python virtual environment

If necessary, install `venv` module 

```bash
apt install python3.10-venv
```

In the parent directory of the target, create the virtual environment. The name of the virtual environment is the same as the directory created

```bash
python3 -m venv <dir-for-venv>
```

To activate, execute the script `bin/activate` in the virtual environment directory

```bash
cd <dir-for-env>
bin/activate
```

To deactivate, exit the shell or execute `deactivate` (not `bin/deactivate`)

```bash
deactivate
```