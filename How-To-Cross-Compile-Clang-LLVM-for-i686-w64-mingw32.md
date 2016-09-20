```
git clone https://github.com/akihikodaki/llvm.git
git clone https://github.com/akihikodaki/clang.git llvm/tools/clang
mkdir output
cd output
cmake -DCMAKE_AR=/usr/bin/i686-w64-mingw32-ar -DCMAKE_C_COMPILER=/usr/bin/i686-w64-mingw32-gcc -DCMAKE_CXX_COMPILER=/usr/bin/i686-w64-mingw32-g++ -DCMAKE_INSTALL_PREFIX=/mingw32 -DCMAKE_LIBRARY_ARCHITECTURE=i686-w64-mingw32 -DCMAKE_RANLIB=/usr/bin/i686-w64-mingw32-ranlib -DCMAKE_SYSTEM_NAME=Windows -DLLVM_TARGETS_TO_BUILD='ARM;X86' ../llvm
make -j$((`nproc`*2)) install
cp /usr/i686-w64-mingw32/bin/libgcc_s_sjlj-1.dll /mingw32/bin
cp /usr/i686-w64-mingw32/bin/libstdc++-6.dll /mingw32/bin
cp /usr/i686-w64-mingw32/bin/libwinpthread-1.dll /mingw32/bin
```

That's it. CMake is ~~awful~~awesome, isn't it?