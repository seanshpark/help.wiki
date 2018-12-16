## Build

```
git clone https://github.com/pytorch/pytorch.git
cd pytorch
git submodule update --init --recursive
python setup.py build
```

Test build with `test.py` file
```py
from caffe2.python import core
```

Use build from source
```
#!/bin/bash

PYTORCH_HOME=(folder to pythorch)
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PYTORCH_HOME/build/caffe2/python
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PYTORCH_HOME/build/torch/lib
export PYTHONPATH=$PYTHONPATH:$PYTORCH_HOME/build

python ./test.py
```
