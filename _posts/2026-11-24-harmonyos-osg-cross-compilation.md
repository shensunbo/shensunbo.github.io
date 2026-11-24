---
layout:       post
title:        "在 Linux 上为 HarmonyOS ARM64 交叉编译 OpenSceneGraph 3.6.5"
author:       "shensunbo"
header-style: text
catalog:      true
tags:
    - graphics
    - cpp
    - linux
---

要让 OpenSceneGraph 在鸿蒙平板上画出一个立方体，可以先编出两套产物。第一套是动态核心库，用一个命令行程序检查场景构造和矩阵运算。第二套是静态 Viewer，链接进 HAP 的原生模块，由 XComponent 提供窗口。本文使用这套配置在 MatePad Air 上看到了彩色立方体。

| 项目 | 本次使用的配置 |
| --- | --- |
| 构建机 | Ubuntu 22.04 x86_64，Bash，OpenJDK 17 |
| 交叉工具链 | Linux Command Line Tools 6.1.1.460，内含 Native SDK 6.1.1.125（API 24）、CMake 3.28.2、Clang 15.0.4 |
| 目标 | `aarch64-linux-ohos`，ABI 为 `arm64-v8a`，C++ 运行库为 `c++_shared` |
| 图形配置 | OSG 3.6.5，GLES2 profile，应用请求 ES2 上下文，链接 `libGLESv3.so` 和 `libEGL.so` |
| 验证设备 | WKI-W10，HarmonyOS 7.0.0.111，API 26 |

## 准备 SDK 与源码

OSG 源码来自上游 3.6.5 发布标签，OHOS 的平台检测、GLES2 配置及窗口系统选择来自社区仓库的补丁。华为提供 Native SDK 和图形接口。下面从源码构建，便于控制 ABI、组件和 GL 入口。[OSG 3.6.5 发布页](https://github.com/openscenegraph/OpenSceneGraph/releases/tag/OpenSceneGraph-3.6.5) · [TPC 社区适配仓库](https://gitcode.com/CPF-ApplicationTPC/tpc_c_cplusplus) · [华为开发者下载中心](https://developer.huawei.com/consumer/cn/download/)

准备 Git、curl、GNU patch、tar 和解压后的 Linux 命令行工具。以下命令在一个新建的空工作目录中用同一个 Bash 会话执行。把第一行改成实际解压目录，该目录应直接包含 `sdk/` 和 `tool/`。

```bash
export CLT="/替换为实际路径/command-line-tools"
export OHOS_NDK_HOME="$CLT/sdk/default/openharmony/native"
export PATH="$OHOS_NDK_HOME/build-tools/cmake/bin:$OHOS_NDK_HOME/llvm/bin:$PATH"
toolchain="$OHOS_NDK_HOME/build/cmake/ohos.toolchain.cmake"
gles="$OHOS_NDK_HOME/sysroot/usr/lib/aarch64-linux-ohos/libGLESv3.so"
test -r "$toolchain" && test -r "$gles" && cmake --version
```

取同一个上游源码包，按固定提交取出补丁。社区目录里还提供了构建配方和校验文件，实际要应用的文件名是 `osg_test.patch`。

```bash
set -euo pipefail
curl -fL https://codeload.github.com/openscenegraph/OpenSceneGraph/tar.gz/refs/tags/OpenSceneGraph-3.6.5 -o osg.tar.gz
git clone https://gitcode.com/CPF-ApplicationTPC/tpc_c_cplusplus.git tpc
rev=a893043a8781ea0b78f90b9bd2e9cc2a647f253d
git -C tpc show "${rev}:thirdparty/OpenSceneGraph/osg_test.patch" > community.patch
echo '7002fa30a3bcf6551d2e1050b4ca75a3736013fd190e4f50953717406864da1952deb09f530bc8c5ddf6e4b90204baec7dbc283f497829846d46d561f66feb4b  osg.tar.gz' | sha512sum -c -
echo '46c4dd04404fd7016573e07fe0aafce929a3d0aa5497eceb997daf33ddc3caae  community.patch' | sha256sum -c -
tar -xzf osg.tar.gz
src="$PWD/OpenSceneGraph-OpenSceneGraph-3.6.5"
patch --forward -d "$src" -p1 < community.patch
```

## 给 OSG 的 OHOS 分支接上 EGL

社区补丁会将 `OPENGL_PROFILE` 固定为 `GLES2`。本次真机使用的版本又做了两处调整。配置 CMake 时指定 SDK 中的 `libGLESv3.so`，让直接调用的 GL 函数走鸿蒙文档列出的库。对 OSG 运行时按名称查询的扩展函数，改用 `eglGetProcAddress`，并为 `osg` 目标显式链接 EGL。应用仍然使用 ES2 的头文件、上下文请求和着色器。[华为 OpenGL ES 接入说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/opengles/)

下面是叠加在社区补丁之上的本地补丁。将代码块原样保存为当前目录的 `ohos-gles-dispatch.patch`，然后执行 `patch --forward -d "$src" -p1 < ohos-gles-dispatch.patch`。

```diff
--- a/src/osg/GLExtensions.cpp
+++ b/src/osg/GLExtensions.cpp
@@ -49,8 +49,8 @@
     #else
         #include <dlfcn.h>
     #endif
-#elif defined(__EMSCRIPTEN__)
-    // Emscripten ships EGL, which we use to get OpenGL function addresses.
+#elif defined(__EMSCRIPTEN__) || defined(OHOS) || defined(__OHOS__)
+    // Use the EGL dispatch table for these platforms.
     #include <EGL/egl.h>
 #else
     #include <dlfcn.h>
@@ -330,7 +330,10 @@
     void* osg::getGLExtensionFuncPtr(const char *funcName)
     {
         // OSG_NOTICE<<"osg::getGLExtensionFuncPtr("<<funcName<<")"<<std::endl;
-    #if defined(__ANDROID__)
+    #if defined(OHOS) || defined(__OHOS__)
+        // HarmonyOS GLESv2 and EGL can have distinct thread dispatch tables.
+        return convertPointerType<void*, __eglMustCastToProperFunctionPointerType>(eglGetProcAddress(funcName));
+    #elif defined(__ANDROID__)
         #if defined(OSG_GLES1_AVAILABLE)
             static void *handle = dlopen("libGLESv1_CM.so", RTLD_NOW);
         #elif defined(OSG_GLES2_AVAILABLE)
--- a/src/osg/CMakeLists.txt
+++ b/src/osg/CMakeLists.txt
@@ -449,6 +449,11 @@
     ${DL_LIBRARY}
 )
 
+IF(OHOS)
+    FIND_LIBRARY(OHOS_EGL_LIBRARY EGL)
+    LIST(APPEND TARGET_EXTERNAL_LIBRARIES ${OHOS_EGL_LIBRARY})
+ENDIF()
+
 #LINK_INTERNAL(${LIB_NAME}
 #    OpenThreads
 #)
```

## 分别构建动态核心和静态 Viewer

共用同一个工具链，各自使用独立的构建目录。这里关闭应用、示例和插件，窗口后端设为 `None`。后续由 ArkUI 提供原生窗口，OSG 使用嵌入式 GraphicsWindow。

```bash
common=(
  -G Ninja
  "-DCMAKE_TOOLCHAIN_FILE=$toolchain"
  -DOHOS_ARCH=arm64-v8a -DOHOS_STL=c++_shared
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_POSITION_INDEPENDENT_CODE=ON
  -DCMAKE_SKIP_RPATH=ON
  -DBUILD_OSG_APPLICATIONS=OFF -DBUILD_OSG_EXAMPLES=OFF -DBUILD_OSG_PLUGINS=OFF
  -DOSG_WINDOWING_SYSTEM=None -DOSG_TEXT_USE_FONTCONFIG=OFF
  -DOSG_CPP_EXCEPTIONS_AVAILABLE=ON
  "-DOPENGL_gl_LIBRARY=$gles"
)
cmake -S "$src" -B build/shared "${common[@]}" \
  -DDYNAMIC_OPENSCENEGRAPH=ON -DDYNAMIC_OPENTHREADS=ON
cmake --build build/shared --target osg --parallel 4

cmake -S "$src" -B build/static "${common[@]}" \
  -DDYNAMIC_OPENSCENEGRAPH=OFF -DDYNAMIC_OPENTHREADS=OFF
cmake --build build/static --target osgViewer --parallel 4
```

动态目录的 `lib/` 中应有 `libosg.so` 和 `libOpenThreads.so` 及其版本链接。静态目录会生成七个归档，包含 osgViewer、osgGA、osgText、osgDB、osgUtil、osg 和 OpenThreads。用 SDK 的 LLVM 工具检查架构和实际依赖。

```bash
llvm-readelf -h build/shared/lib/libosg.so | grep Machine
llvm-readelf -d build/shared/lib/libosg.so | grep -E 'SONAME|NEEDED|RPATH|RUNPATH'
llvm-nm -u build/static/lib/libosg.a | grep -w eglGetProcAddress
```

本例的动态库显示 `Machine: AArch64`，依赖包含 `libGLESv3.so` 和 `libEGL.so`，没有指向构建机的 RPATH。静态归档中对 `eglGetProcAddress` 的未定义引用由最终链接的 EGL 库解析。若改了库名但 ELF 仍显示旧依赖，检查当前构建目录的 `CMakeCache.txt`，并在新目录重新配置。

## 将 Viewer 链进 HAP

在 ArkUI 工程的 Native 模块中使用 OHOS toolchain、相同 ABI 和 C++ 运行库。以下是 C++14 模块的 CMake 片段。`osgprobe` 是已经创建的共享库目标，`OSG_SRC` 和 `OSG_BUILD` 分别设为前面的源码目录和 `build/static` 的绝对路径。

```cmake
target_compile_features(osgprobe PRIVATE cxx_std_14)
target_compile_definitions(osgprobe PRIVATE OSG_LIBRARY_STATIC)
target_include_directories(osgprobe SYSTEM PRIVATE
    "${OSG_BUILD}/include" "${OSG_SRC}/include")
set(osg_archives)
foreach(component IN ITEMS osgViewer osgGA osgText osgDB osgUtil osg OpenThreads)
    list(APPEND osg_archives "${OSG_BUILD}/lib/lib${component}.a")
endforeach()
target_link_libraries(osgprobe PRIVATE
    -Wl,--start-group ${osg_archives} -Wl,--end-group
    libEGL.so libGLESv3.so libace_napi.z.so libace_ndk.z.so
    libnative_window.so libhilog_ndk.z.so)
```

生成头文件的查找顺序很重要。构建目录提供 `osg/Config`、`osg/GL`、`OpenThreads/Config` 等文件，其中 `OT_LIBRARY_STATIC` 随构建方式变化。分发时可以按 `static/{include,lib}` 和 `shared/{include,lib}` 各存一套，将各自的生成头文件和公开头文件放入对应目录。动态库保留 SONAME 链接，同时记录来源版本、补丁、校验和及上游许可证。应用使用的 `libc++_shared.so` 由配套 SDK 提供。

在 XComponent 的 Surface 创建回调中取得 NativeWindow，交给渲染线程。该线程创建 EGL 窗口表面和上下文，成功执行 `eglMakeCurrent` 后再初始化单线程 Viewer 和 `GraphicsWindowEmbedded`。每帧调用 `viewer.frame()`，再由应用执行 `eglSwapBuffers`。Surface 销毁时先结束渲染线程，再释放窗口。这个流程把 EGL 上下文的所有权和实际执行 GL 指令的线程对应起来。

## 从编译产物验收到屏幕像素

| 检查 | 本次结果 | 能回答的问题 |
| --- | --- | --- |
| ARM64 ELF、依赖和生成头文件 | 动态核心和静态 Viewer 都通过交叉链接 | 下游 OHOS 工程能否使用这批库 |
| 核心检查 HAP | 设备上报告版本、立方体场景构造及矩阵变换通过 | 原生模块能否加载并执行 OSG 核心代码 |
| 静态 Viewer HAP | 真机可见彩色立方体，页面报告 framebuffer 像素检查通过 | XComponent、EGL 和 OSG 是否一起完成了本场景的可见绘制 |

在本例工程根目录，已有脚本依次执行 `make verify`、`make hap-release`、`make export-osg`。导出目录为 `prebuilt/osg/3.6.5/ohos-arm64-v8a/`。云设备测试使用与应用匹配的发布证书和 Profile，将 Release HAP 签名、验签后上传。模型、图片和字体加载需要再启用相应插件，并拿实际资源单独验证。

如果核心检查已经通过，Viewer 却在创建窗口后退出，可对照同一台设备的排查记录，从第一条 GL 调用开始查。[鸿蒙 OSG 启动闪退排查]({% post_url 2026-11-24-harmonyos-osg-gl-crash %})
