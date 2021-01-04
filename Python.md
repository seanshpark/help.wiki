## Learn

- [The Hitchhiker’s Guide to Python!](https://docs.python-guide.org/)
   - https://buildmedia.readthedocs.org/media/pdf/python-guide/latest/python-guide.pdf

## Virtual environment

```
sudo apt-get install virtualenv
sudo apt-get install python3-venv
```

Create and enter
```
virtualenv --system-site-packages -p python3 ./py3venv

source ./py3venv/bin/activate
```

Install packages
```
pip install --upgrade pip
pip install --upgrade setuptools
pip install --upgrade numpy
pip install --upgrade tensorflow-cpu
```

Exit
```
deactivate
```
