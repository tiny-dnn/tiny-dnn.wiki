## Video Presentations
- [Deep Learning in C++: Comparing tiny-dnn, Caffe, Dynet and other libraries with 1D data](https://www.youtube.com/watch?v=6flxcxogxbY)

## Feature Comparison

|  | <sub>Prerequisites</sub> | <sub>Modeling</sub> | <sub>Training</sub> | <sub>Execution</sub> | <sub>GPU Support</sub> | <sub>Installing</sub> | <sub>Windows Support</sub> | <sub>Pre-Trained Model</sub> |
|------------|-----------------------------------------------------------------------------|---------------------------|---------------------------|----------------------------|-------------|-------------|-----------------|--------------------------|
| <sub>tiny-dnn</sub> |<sub>__Nothing__(Optional:TBB,OpenMP)</sub>| <sub>C++</sub> | <sub>C++</sub> | <sub>C++</sub> | <sub>No</sub> | <sub>Unnecessary</sub> | <sub>Yes</sub> | <sub>Yes(via caffe-converter)</sub> |
| <sub>[caffe](https://github.com/BVLC/caffe)</sub> | <sub>BLAS,Boost,protobuf,glog,gflags,hdf5,(Optional:CUDA,OpenCV,lmdb,leveldbetc)</sub> | <sub>Config File</sub> | <sub>C++, Python</sub> | <sub>C++, Python</sub> | <sub>Yes</sub> | <sub>Necessary</sub> | <sub>[Yes](https://github.com/BVLC/caffe/tree/windows)</sub> | <sub>Yes</sub> |
| <sub>[Theano](https://github.com/Theano/Theano)</sub> | <sub>Numpy,Scipy,BLAS,(optional:nose,Sphinx,CUDAetc)</sub> | <sub>Python Code</sub> | <sub>Python</sub> | <sub>Python</sub> | <sub>Yes</sub> | <sub>Necessary</sub> | <sub>Yes</sub> | <sub>No<sup>1</sup></sub> |
| <sub>[TensorFlow](https://www.tensorflow.org/)</sub> | <sub>numpy,six,protobuf,(optional:CUDA,Bazel)</sub> | <sub>Python Code</sub> | <sub>Python</sub> | <sub>Python, C++<sup>2</sup></sub> | <sub>Yes</sub> | <sub>Necessary</sub> | <sub>Yes</sub> | <sub>No<sup>1</sup></sub> |
| <sub>[Mxnet](http://mxnet.io/)</sub> | <sub>BLAS(optional:CUDA)</sub> | <sub>C++, Python, R, Julia ...</sub> | <sub>C++, Python, R, Julia ...</sub> | <sub>C++<sup>4</sup>, Python, R, Julia ...</sub> | <sub>Yes</sub> | <sub>Necessary<sup>3</sup></sub> | <sub>Yes</sub> | <sub>Yes(via caffe-converter)</sub> |

<sup>1</sup> unofficial version is available  
<sup>2</sup> limited C++ API  
<sup>3</sup> It is rumoured installation is unnecessary with the Mxnet amalgamation Api  
<sup>4</sup> both full API and limited api via amalgamation  
