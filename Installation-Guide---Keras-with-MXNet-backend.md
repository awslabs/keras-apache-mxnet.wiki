Follow the below installation guide to get started with Keras2 with MXNet backend.

Note: This is still a work in progress alpha product. We will create a PR with keras-team/keras repository.

```
# Clone Repository
$ mkdir keras
$ git clone https://github.com/awslabs/keras-apache-mxnet ./keras/
$ cd keras/

# MXNet backend code is in keras2_mxnet_backend branch. Check it out.
$ git fetch
$ git checkout keras2_mxnet_backend
$ git pull

# Install Keras
$ sudo python setup.py install

# OR, using pip

$ pip install -e .

# Install MXNet

# CPU default MXNet package
$ pip install mxnet

# GPU. If CUDA8 (P2 instances)
$ pip install mxnet-cu80

OR

# GPU. If CUDA9 (P3 instances)
$ pip install mxnet-cu90
```