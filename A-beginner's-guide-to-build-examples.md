# Setup
## gcc/clang on Linux/Mac/Cygwin/MinGW/etc..
```sh
git clone https://github.com/tiny-dnn/tiny-dnn.git
cd tiny-dnn
mkdir build
cd build
cmake -DBUILD_EXAMPLES=ON ..
make
```

## Visual Studio on Windows
* Clone git repository or Download ZIP file and extract it.
* Please make sure you have installed [CMake](https://cmake.org/download/) and [Visual Studio](https://www.visualstudio.com/downloads/).
* Start Command Prompt window (cmd.exe).
* Make `build` folder at the project path.
* Set current directory to the folder.
* Generate projects with below command.
(Don't forget to delete `CMakeCache.txt` prior to running the command.)
```
Visual Studio 2015
32bit : cmake -G "Visual Studio 14 2015" -DBUILD_EXAMPLES=ON ..
64bit : cmake -G "Visual Studio 14 2015 Win64" -DBUILD_EXAMPLES=ON ..

Visual Studio 2017
32bit : cmake -G "Visual Studio 15 2017" -DBUILD_EXAMPLES=ON ..
64bit : cmake -G "Visual Studio 15 2017 Win64" -DBUILD_EXAMPLES=ON ..
```

* Open `tiny_dnn.sln` file with Visual Studio.
* Build Solution (F7)
