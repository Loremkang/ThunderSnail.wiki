Welcome to the ThunderSnail wiki!

# 如何编写测试文件
项目采用[googletest](https://github.com/google/googletest)来做测试框架。

在`tests`目录下编写测试用例源码文件（用C++），构建后会生成`build/test`，执行该文件就会进行单元测试：

```shell
ThunderSnail git:(test_framework) % ./build/test
Running main() from /home/yinan/repos/ThunderSnail/build/_deps/googletest-src/googletest/src/gtest_main.cc
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from BaseStructTest
[ RUN      ] BaseStructTest.MaxLinkSize
[       OK ] BaseStructTest.MaxLinkSize (0 ms)
[----------] 1 test from BaseStructTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 1 test.
```

新建一个单元测试`tests/base_struct_test.cc`：
```c++
#include <gtest/gtest.h>

extern "C" {
#include "common_base_struct/common_base_struct.h"
}

TEST (BaseStructTest, MaxLinkSize) {
  EXPECT_EQ(GetMaxLinkSize(5, 5), 128);
}
```

注意：如果需要，把所需要的源码目录、头文件目录添加至`CMakeLists.txt`中的`test`构建部分去。当前这部分的样子：
```cmake
# Build tests:
aux_source_directory(${CMAKE_CURRENT_SOURCE_DIR}/tests SRC_TEST)
add_executable(test ${SRC_TEST} ${SRC_COMMON_BASE_STRUCT})
target_include_directories(test PRIVATE .)
target_link_libraries(test gtest_main)
add_test(NAME example_test COMMAND test)
```

更多使用方法可以参考cmake的文档。如：[gtest README](https://github.com/google/googletest/blob/main/googletest/README.md)