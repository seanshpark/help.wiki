## Packages
```

sudo apt-get install libgoogle-glog-dev libgtest-dev libgflags-dev \
      libiomp-dev libleveldb-dev liblmdb-dev libopencv-dev libopenmpi-dev \
      libsnappy-dev libprotobuf-dev

sudo apt-get install openmpi-bin  protobuf-compiler
sudo apt-get install python-dev python-pip

pip install --user future numpy protobuf typing hypothesis
pip install --user pyyaml image tqdm scikit-image
```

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

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PYTORCH_HOME/build/lib.linux-x86_64-2.7/caffe2/python
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PYTORCH_HOME/build/lib.linux-x86_64-2.7/torch/lib

export PYTHONPATH=$PYTHONPATH:$PYTORCH_HOME/build

python $1 $2 $3 $4 $5
```

## Tutorials

- https://github.com/yunjey/pytorch-tutorial
