Secure-c is a tool built on top of clang. We can build it the [same way as we build clang](https://clang.llvm.org/get_started.html).  

Before building secure-c, we need to have `cmake` and `python` installed.

#### On Linux
```console
git clone http://rnd-github-us.huawei.com/se-tools/secure-c.git
cd secure-c
mkdir build
cd build
cmake -DLLVM_ENABLE_PROJECTS=clang -G "Unix Makefiles" ../llvm
make 
```

#### On Windows (with MSVC)

* download [Visual Studio community edition](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=15)
* install, make sure component "Visual C++" is selected during the installation
```console
git clone http://rnd-github-us.huawei.com/se-tools/secure-c.git
cd secure-c
mkdir build
cd build
cmake -DLLVM_ENABLE_PROJECTS=clang -G "Visual Studio 15 2017" ../llvm  (it takes several minutes to finish)
```
Now use Visual Studio to open "build/LLVM.sln". Right click on project `secure-c` under `Clang Executables`, and then click `build`. This will build all dependent Clang/LLVM projects and finally secure-c.

