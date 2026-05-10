In the parent directory of the target, create the virtual environment. The name of the virtual environment is the same as the directory created

```bash
python3 -m venv <dir-for-venv>
```

To activate, execute the script `bin/activate` in the virtual environment directory

```bash
cd <dir-for-env>
source bin/activate
```

To deactivate, exit the shell or execute `deactivate` (not `bin/deactivate`)

```bash
deactivate
```

## Notebooks in the venv

Install jupyter lab in the virtual environment (must be activated)

```
pip3 install jupyter
```

Make sure there is not another jupyter executable in the path, out of the virtual environment. Now it can be launched with `jupyter lab`