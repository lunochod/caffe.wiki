## Requirements

1. clBLAS
2. openblas

## Get the Source Code

`git clone https://github.com/lunochod/caffe.git`

## Configure and Build with OpenCL Support

`mkdir -p caffe/build/OpenCL`

`cd caffe/build/OpenCL`

`cmake -DBLAS=open -DUSE_OPENCL=ON -DUSE_TIMER=OFF -DCMAKE_INSTALL_PREFIX=debug ../../`

`make -j4`

`make install`

## Run the Unit Tests

`make runtest`

## Run CIFAR10 Example

`cd debug`

`./examples/cifar10/create_cifar10.sh`

`./examples/cifar10/train_quick.sh`
