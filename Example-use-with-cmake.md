```cmake
# CMakeLists.txt
project(myNbApp)
cmake_minimum_required(VERSION 3.1)

find_package(librcnb)

add_executable(main src/main.c)
target_link_libraries(main rcnb)
```

```c
// src/main.c
#include <rcnb/cencode.h>

int main() {
    // blah blah blah
}
```