---
layout:       post
title:        "改了 CMake 的 option()，为什么 Android 还在编译旧分支？"
author:       "shensunbo"
header-style: text
catalog:      true
tags:
    - android
    - cpp
    - tools
---

为了验证单相机着色器的四次纹理采样，我把 `CMakeLists.txt` 里的 `SINGLE_CAM_SSAA` 默认值从 `OFF` 改成 `ON`，还在对应的 C++ 条件分支里故意写了一个语法错误。结果 Android Release 包在 23 秒后显示 `BUILD SUCCESSFUL`。从 APK 的原生库中查出两份单相机片元着色器，普通版和增强版都只对相机纹理采样了一次。

同一变体的两个文件解释了这个结果：

```text
CMakeCache.txt        SINGLE_CAM_SSAA:BOOL=OFF
configure_stdout.txt  -- [singleCam] effective: ssaa=FALSE
```

## 为什么重新配置后还是 OFF

项目用 CMake 3.22.1。下面把开关的声明和消费简化到一个已经创建的渲染目标上：

```cmake
option(SINGLE_CAM_SSAA "Enable four-tap single-camera sampling" ON)

if(SINGLE_CAM_SSAA)
    target_compile_definitions(renderer PRIVATE SINGLE_CAM_SSAA)
endif()
```

`option()` 的第三个参数给这个开关提供初始值。第一次配置时，如果调用方没有指定它，CMake 就把默认值写进当前构建目录的 `CMakeCache.txt`。以后在同一个目录重新配置，只要已有这个缓存项，`option()` 就保留原值。这使得开发者通过 `-D` 选好的配置可以跨多次构建继续使用。[CMake 3.22 的 option() 文档](https://cmake.org/cmake/help/v3.22/command/option.html)

我在一个独立的 Android 构建目录里做了四次配置。整个过程中，源码里的默认值一直是 `ON`。

| 配置顺序 | 对同一个构建目录执行的操作 | 配置后的缓存值 |
| --- | --- | --- |
| 1 | 首次配置，省略这个选项 | `ON` |
| 2 | 显式传 `-DSINGLE_CAM_SSAA=OFF` | `OFF` |
| 3 | 再配置一次，省略这个选项 | `OFF` |
| 4 | 用 `-U SINGLE_CAM_SSAA` 移除这一项，再由脚本初始化 | `ON` |

原问题对应第三行。构建系统可以重新执行整份 `CMakeLists.txt`，同时继续使用上一次保存的选项。Gradle 输出里的 `FROM-CACHE` 出现在提取原生符号表的任务上；判断这个开关要看同一变体的 CMake 配置和 Clang 命令。

## 为什么故意写错代码也能通过

那个语法错误位于 `#if defined(SINGLE_CAM_SSAA)` 内，在保存 GLSL 的 C++ 原始字符串之外。NDK 的 Clang 先运行预处理器。宏关闭时，这段文本在 C++ 语法检查之前就被跳过了。我对同一个包含着色器头文件的 `.cpp` 做了两次 NDK 语法检查：关闭时通过；开启后，编译命令出现 `-DSINGLE_CAM_SSAA`，同一处代码立即报错。

需要临时确认分支是否参与编译时，可以把下面三行放在被目标包含的 C++ 头文件里，验证后移除：

```cpp
#if defined(SINGLE_CAM_SSAA)
#error "SINGLE_CAM_SSAA branch reached"
#endif
```

位置很重要。这个项目把 GLSL 作为字符串嵌进 C++，交给图形驱动在运行时编译。写在原始字符串 `R"(...)"` 里的 GLSL 语法错误可以随 APK 一起打包。另外，代码使用 `defined(...)` 判断宏是否存在，手工给 **Clang** 传 `-DSINGLE_CAM_SSAA=0` 仍然会进入分支。上面那段 CMake 在选项为 `OFF` 时会省去这个宏定义。

## 怎样切换本次构建

**直接用 CMake 构建时**，从当前变体的 CMake 配置命令中找到 `-B` 后面的目录。下面的 `b` 指向已经配置过的目录，使用与原构建一致的 CMake：

```bash
b='替换为本次构建的 -B 目录'
grep '^SINGLE_CAM_SSAA:' "$b/CMakeCache.txt"
cmake -DSINGLE_CAM_SSAA:BOOL=ON "$b"
```

要回到原先的关闭状态，再显式传 `-DSINGLE_CAM_SSAA:BOOL=OFF`。如果要验证“新源码的默认值是什么”，则单独运行 `cmake -U SINGLE_CAM_SSAA "$b"`。这条命令只移除指定的缓存项，然后重新配置；若上层构建脚本仍显式传值，下次从那个入口构建时仍会采用上层的设置。[CMake 命令行文档](https://cmake.org/cmake/help/v3.22/manual/cmake.1.html)

**日常从 Gradle 打包时**，把开关接到实际调用 CMake 的 Android 模块。在它的 `build.gradle.kts` 里读取 Gradle 项目属性，再将值作为 CMake 的配置参数传入。[Gradle 项目属性](https://docs.gradle.org/current/userguide/build_environment.html#sec:project_properties) · [Android 原生构建参数](https://developer.android.com/studio/projects/gradle-external-native-builds)

```kotlin
android {
    defaultConfig {
        externalNativeBuild {
            cmake {
                providers.gradleProperty("SINGLE_CAM_SSAA").orNull?.let { value ->
                    require(value == "ON" || value == "OFF") {
                        "SINGLE_CAM_SSAA must be ON or OFF"
                    }
                    arguments += "-DSINGLE_CAM_SSAA=$value"
                }
            }
        }
    }
}
```

接好以后，在 Android 工程根目录通过同一个入口打包。把示例任务换成项目实际使用的变体：

```bash
./gradlew :app:assembleRelease -PSINGLE_CAM_SSAA=ON
./gradlew :app:assembleRelease -PSINGLE_CAM_SSAA=OFF
```

两条命令分别用于开启和关闭。省略属性时，这段 Kotlin 不传对应的 `-D`，结果取决于所用构建目录的缓存或首次配置的默认值。若本地脚本或 CI 封装了 `./gradlew`，还要确认它最终执行的命令带上了这个 `-P` 参数。

## 怎样确认开关到达了着色器

我按同一变体、同一 ABI 核对了三处。Android Gradle Plugin 可能为不同配置生成不同的 `.cxx` 子目录，先从本次配置命令的 `-B` 路径定位，再读目录中的文件。

| 检查位置 | 本次开启时 | 本次关闭时 |
| --- | --- | --- |
| Gradle 生成的 CMake 配置命令 | `-DSINGLE_CAM_SSAA=ON` | `-DSINGLE_CAM_SSAA=OFF` |
| 该目录的 `CMakeCache.txt` | `SINGLE_CAM_SSAA:BOOL=ON` | `SINGLE_CAM_SSAA:BOOL=OFF` |
| 两个着色器源文件对应的 Clang 命令 | 有 `-DSINGLE_CAM_SSAA` | 没有该宏 |

最后一行能发现“缓存里已经是 ON，但宏加到了别的 target”这类问题。Ninja 工程开启 `CMAKE_EXPORT_COMPILE_COMMANDS` 后，可以用 `jq` 从编译数据库取出消费着色器头文件的那一个翻译单元。将下面的文件名换成自己的 `.cpp`。[CMake 编译数据库文档](https://cmake.org/cmake/help/v3.22/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html)

```bash
jq -r '.[] | select(.file | endswith("/enhance_shader_provider.cpp")) | .command' \
  "$b/compile_commands.json"
```

如果第一处就缺少参数，查 Gradle 或外层打包脚本的转发。如果缓存已是 `ON`，目标编译命令仍缺宏，查 CMake 的平台条件和目标定义。如果连对应的翻译单元都找不到，先确认这个变体是否从源码编译渲染库；直接链接预编译库的变体，要在产出那份库的工程里切换开关。这样就能把问题定位到具体的一步，也保留了其他构建缓存。
