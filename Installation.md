# Table of Contents

1. [Install Keras with Apache MXNet backend](#1-install-keras-with-apache-mxnet-backend)
    1. [CPU Setup](#11-cpu-setup)
    2. [GPU Setup](#12-gpu-setup)
2. [Configure Keras backend](#2-configure-keras-backend)
3. [Validate the Installation](#3-validate-the-installation)
4. [Train a simple handwritten digit recognition model](#4-train-a-simple-handwritten-digit-recognition-model)
5. [Next Steps](#5-next-steps) 

# 1 Install Keras with Apache MXNet backend

`Warning` Keras with MXNet backend is still in experimental Beta phase. You can view the detailed list of known issues and unsupported functionalities [here](https://github.com/awslabs/keras-apache-mxnet/issues/18).

Steps involved
1. Install Keras dependencies - Numpy and Nose
2. Install CUDA and cuDNN - This is required only if you are installing on a GPU machine.
3. Install MXNet - [https://github.com/apache/incubator-mxnet](https://github.com/apache/incubator-mxnet)
4. Install Keras with MXNet backend - [https://github.com/awslabs/keras-apache-mxnet](https://github.com/awslabs/keras-apache-mxnet)

```
NOTE 

The following installation instructions are tested on Ubuntu 14.04/16.04 and Mac OS EL Capitan and Sierra.
```

## 1.1 CPU Setup

### Install dependencies

```bash
    $ pip install numpy --user
    $ pip install nose --user
    $ pip install nose-parameterized --user
```
### Install MXNet

```bash
    $ pip install mxnet --user
```

### Install Keras with MXNet backend

`UPDATE - Add keras-mxnet pip after the release`

```bash
    $ pip install git+https://github.com/awslabs/keras-apache-mxnet.git@keras2_mxnet_backend --user
```

## 1.2 GPU Setup

### Install dependencies

```bash
    $ pip install numpy --user
    $ pip install nose --user
    $ pip install nose-parameterized --user
```

### Install CUDA and cuDNN

```
NOTE

If you are running on AWS, you can launch an EC2 instance with AWS Deep Learning Base AMI to get CUDA, cuDNN and other required dependencies pre-configured. Follow the [tutorial here](https://docs.aws.amazon.com/dlami/latest/devguide/tutorial-base.html)

```
Install the following NVIDIA libraries to setup with GPU support:

1. Install CUDA 9.1 following the NVIDIA's [installation guide](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/).
2. Install cuDNN 7.1 for CUDA 9.1 following the NVIDIA's [installation guide](https://developer.nvidia.com/cudnn). You may need to register with NVIDIA for downloading the cuDNN library.

```
NOTE 

Make sure to add CUDA install path to `LD_LIBRARY_PATH`.
```
For Example on Ubuntu machine, if you have downloaded CUDA debian package (`cuda-repo-ubuntu1604-9-1-local_9.1.85-1_amd64.deb`) and cuDNN 7.1 library (`cudnn-9.1-linux-x64-v7.1.tgz`), below are set of commands you run to setup CUDA and cuDNN.

```bash

#  Setup CUDA 9.0.
$  sudo apt-get update
$  sudo apt-get install build-essential
$  sudo apt-get install linux-headers-$(uname -r)
#  Assuming you have downloaded CUDA deb package from https://developer.nvidia.com/cuda-downloads
$  sudo dpkg -i cuda-repo-ubuntu1604-9-1-local_9.1.85-1_amd64.deb
$  sudo apt-get update
$  sudo apt-get install cuda

$  export CUDA_HOME=/usr/local/cuda-8.0
$  PATH=${CUDA_HOME}/bin:${PATH}
$  export PATH
$  export LD_LIBRARY_PATH=/usr/local/cuda/lib64/:$LD_LIBRARY_PATH

#  Setup cuDNN 7.1 for CUDA 8.0.
#  Assuming you have registered with NVIDA and downloaded cuDNN 5.1 for CUDA 8 from
#  https://developer.nvidia.com/compute/machine-learning/cudnn/secure/v7.1.2/prod/9.1_20180316/cudnn-9.1-linux-x64-v7.1
$  tar -xvzf cudnn-9.1-linux-x64-v7.1.tgz
$  sudo cp cuda/include/cudnn.h /usr/local/cuda/include/
$  sudo cp cuda/lib64/* /usr/local/cuda/lib64/
```

You can verify your CUDA setup with the following commands.

```bash
$  nvcc --version
$  nvidia-smi
```

### Install MXNet

```bash
    # If you use CUDA9. If CUDA8, use, mxnet-cu80
    $ pip install mxnet-cu90
```

### Install Keras with MXNet backend

```bash
    $ pip install git+https://github.com/awslabs/keras-apache-mxnet.git@keras2_mxnet_backend --user
```

# 2 Configure Keras backend

You should set Keras backend to 'mxnet' to run your Keras code with MXNet backend. You can either set the environment variable or edit the keras config file.

`Option 1` Set the environment variable

```bash
    $ export KERAS_BACKEND=mxnet
```

`Option 2` Edit the keras config file

Open "*~/.keras/keras.json*" file and set "*backend=mxnet*".

```
NOTE

If you cannot find ~/.keras/keras.json file, just load the Keras library once, to get the config state created. Use the below command.

    $ python
    >>> import keras as k
        Using mxnet backend
```
# 3 Validate the Installation

You can validate the installation by trying to import Keras in Python terminal and verifying that Keras is using *mxnet* backend.
 
```bash
    $ python
    >>> import keras as k
        Using mxnet backend
```
Next, get hands-on by training a simple Multi Layer Perceptron (MLP) model for handwritten digit recognition using MNIST dataset.

# 4 Train a simple handwritten digit recognition model

In this section, to verify the installation, let us get more hands on training a simple Multi Layer Perceptron (MLP) model for handwritten digit recognition using MNIST dataset.

awslabs/keras-apache-mxnet repository already consists of code to train the model. For simplicity, we only submit the model training job as a black box to see the training in action and do not focus on teaching what the model does.

```bash
    # Download the dmlc/keras code base.
    $ git clone --recursive https://github.com/awslabs/keras-apache-mxnet

    # Launch the model training job.
    $ python keras/examples/mnist_mlp.py
```
Your output should look something like below.

```

    Using MXNet backend.
    60000 train samples
    10000 test samples
    ____________________________________________________________________________________________________
    Layer (type)                     Output Shape          Param #     Connected to                     
    ====================================================================================================
    dense_1 (Dense)                  (None, 512)           401920      dense_input_1[0][0]              
    ____________________________________________________________________________________________________
    activation_1 (Activation)        (None, 512)           0           dense_1[0][0]                    
    ____________________________________________________________________________________________________
    dropout_1 (Dropout)              (None, 512)           0           activation_1[0][0]               
    ____________________________________________________________________________________________________
    dense_2 (Dense)                  (None, 512)           262656      dropout_1[0][0]                  
    ____________________________________________________________________________________________________
    activation_2 (Activation)        (None, 512)           0           dense_2[0][0]                    
    ____________________________________________________________________________________________________
    dropout_2 (Dropout)              (None, 512)           0           activation_2[0][0]               
    ____________________________________________________________________________________________________
    dense_3 (Dense)                  (None, 10)            5130        dropout_2[0][0]                  
    ____________________________________________________________________________________________________
    activation_3 (Activation)        (None, 10)            0           dense_3[0][0]                    
    ====================================================================================================
    Total params: 669,706
    Trainable params: 669,706
    Non-trainable params: 0
    ____________________________________________________________________________________________________
    Train on 60000 samples, validate on 10000 samples
    Epoch 1/20
    /home/ubuntu/.local/lib/python2.7/site-packages/mxnet/module/bucketing_module.py:368: UserWarning: Optimizer created manually outside Module but rescale_grad is not normalized to 1.0/batch_size/num_workers (1.0 vs. 0.0078125). Is this intended?
      force_init=force_init)
    60000/60000 [==============================] - 98s - loss: 1.2175 - acc: 0.6823 - val_loss: 0.5459 - val_acc: 0.8675
    Epoch 2/20
    43136/60000 [====================>.........] - ETA: 25s - loss: 0.5554 - acc: 0.8458 
```

Congratulations! You have successfully installed Apache MXNet, Keras with MXNet backend and trained your first model!

# 5 Next Steps

* Read the Keras documentation at [Keras.io](https://keras.io/).
* For more examples explore [keras/examples](https://github.com/awslabs/keras-apache-mxnet/tree/master/examples) directory.
* Tutorial on how to use multiple GPUs with MXNet backend - [Multi-GPU Distributed Training with Keras and Apache MXNet](https://github.com/awslabs/keras-apache-mxnet/wiki/Multi-GPU-Distributed-Training-with-Keras-and-Apache-MXNet)

