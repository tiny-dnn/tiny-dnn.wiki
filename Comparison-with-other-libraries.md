
|  | <sub>Prerequisites</sub> | <sub>Modeling</sub> | <sub>Training</sub> | <sub>Execution</sub> | <sub>GPU Support</sub> | <sub>Installing</sub> | <sub>Windows Support</sub> | <sub>Pre-Trained Model</sub> |
|------------|-----------------------------------------------------------------------------|---------------------------|---------------------------|----------------------------|-------------|-------------|-----------------|--------------------------|
| tiny-dnn |<sub>__Nothing__(Optional:TBB,OpenMP)</sub>| C++ | C++ | C++ | No | Unnecessary | Yes | Yes(via caffe-converter) |
| [caffe](https://github.com/BVLC/caffe) | <sub>BLAS,Boost,protobuf,glog,gflags,hdf5,(Optional:CUDA,OpenCV,lmdb,leveldbetc)</sub> | Config File | C++, Python | C++, Python | Yes | Necessary | No | Yes |
| [Theano](https://github.com/Theano/Theano) | <sub>Numpy,Scipy,BLAS,(optional:nose,Sphinx,CUDAetc)</sub> | Python Code | Python | Python | Yes | Necessary | Yes | No<sup>1</sup> |
| [TensorFlow](https://www.tensorflow.org/) | <sub>numpy,six,protobuf,(optional:CUDA,Bazel)</sub> | Python Code | Python | Python, C++<sup>2</sup> | Yes | Necessary | Yes | No<sup>1</sup> |
| [Mxnet](http://mxnet.io/) | <sub>BLAS(optional:CUDA)</sub> | C++, Python, R, Julia ... | C++, Python, R, Julia ... | C++<sup>4</sup>, Python, R, Julia ... | Yes | Necessary<sup>3</sup> | Yes | Yes(via caffe-converter) |

<sup>1</sup> unofficial version is available  
<sup>2</sup> limited C++ API  
<sup>3</sup> It is rumoured installation is unnecessary with the Mxnet amalgamation Api  
<sup>4</sup> both full API and limited api via amalgamation  
