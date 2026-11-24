---
layout:       post
title:        "鸿蒙 OSG 启动闪退排查：EGL 已绑定，为什么 glGetString 仍返回空"
author:       "shensunbo"
header-style: text
catalog:      true
tags:
    - graphics
    - cpp
    - testing
---

同一台 MatePad Air，OSG 3.6.5 的核心测试能创建立方体、验证矩阵变换，一接入 Viewer，应用就在显示第一帧前退出。最有价值的一次实验是把 OSG 整个移出测试包，只保留 XComponent、EGL 和一次版本查询。此时进程还能显示诊断页，页面停在 `glGetString(GL_VERSION) returned null, GL 0x0`。这一步把排查范围缩到了绘制第一帧之前。

设备是云调试中的 WKI-W10 真机，HarmonyOS 7.0.0.111，API 26。应用使用 API 24 SDK 编译，目标为 arm64-v8a。下面的 1.1.0、1.2.0、1.3.0 都是测试应用版本号。

## 两次启动都停在版本查询

1.1.0 的 HiLog 里，两次启动相隔约 8 秒，进程号不同，退出前最后两条 OSG 消息相同。以下为首次启动按时间和标签摘录的消息正文。

```text
14:08:49  OsgRender  GraphicsContext::WindowingSystemInterfaces::getWindowingSystemInterface() failed, no interfaces available.
14:08:49  OsgRender  Error: OpenGL version test failed, requires valid graphics context.
```

第一条容易让人去改窗口后端。本项目构建时明确设了 `OSG_WINDOWING_SYSTEM=None`，窗口由 XComponent 提供，Viewer 通过 `GraphicsWindowEmbedded` 接入。第一条日志只说明 OSG 没找到已注册的窗口系统接口。第二条更具体。查 3.6.5 的 `src/osg/GLExtensions.cpp`，构造函数取 `glGetString(GL_VERSION)`，仅在结果为空时打印这条消息。这就有了一个可以脱离 OSG 单独测试的调用。[OSG 3.6.5 的 GLExtensions 实现](https://github.com/openscenegraph/OpenSceneGraph/blob/OpenSceneGraph-3.6.5/src/osg/GLExtensions.cpp)

随后日志出现窗口终止和进程退出。这份导出没有 CppCrash 的 Reason、信号或故障线程栈。因此能定位到的是**退出前已发生 GL 版本查询失败**，最终终止进程的指令仍未知。

## 用独立 EGL 包找出第一个失败的调用

诊断包 1.2.0 的原生模块只链接 EGL/GLES 和鸿蒙窗口等系统库。渲染线程取得 NativeWindow，建立 window surface，请求 ES2 上下文。计划先画三色三角形，约四秒后再画立方体。为了让黑屏也能提供证据，ArkUI 页面单独显示阶段、错误和已提交帧数。

下面是这一轮检查的顺序，放在实际渲染线程上。代码省略了前面已成功创建 display、surface 和 context 的步骤。

```cpp
if (eglMakeCurrent(display, surface, surface, context) != EGL_TRUE) {
    // 在这里记录 eglGetError()，保留失败调用的名字。
    return;
}
if (eglGetCurrentDisplay() != display ||
    eglGetCurrentContext() != context ||
    eglGetCurrentSurface(EGL_DRAW) != surface) {
    // 当前线程的绑定与刚创建的对象不一致。
    return;
}
const GLubyte* version = glGetString(GL_VERSION);
if (version == nullptr) {
    // 记录本次返回值和 glGetError()，终止本轮 GL 初始化。
    return;
}
```

设备截图显示版本查询返回空，`GL 0x0`，已提交 **0 帧**。从这版程序的分支顺序可以判断，同一线程上的三个 EGL 句柄比较已经通过。`0x0` 是此次读取到的 `GL_NO_ERROR`；版本查询本身仍返回了空指针。此时连 shader 编译都还没开始，调整相机、顶点或着色器无法解释这次失败。

第二次导出的 HiLog 有 16,500 行，却缺少 `EglProbe` 的初始化段。上述结果来自设备页面和对应版本的代码顺序。把阶段和错误留在 ArkUI 层，让这次排查即使错过日志窗口也有证据可用。

## 两个入口需要分别检查

先看最终打包的 ELF。旧版原生模块链接了 `libGLESv2.so`。这来自社区补丁对 GLES2 profile 的默认查找逻辑。华为的 Native OpenGL ES 文档列出的链接库是 `libGLESv3.so` 和 `libEGL.so`，其中 GLES 库导出了本例使用的 ES2 函数。这样就可以保持原来的 shader 和上下文请求，只改变调用从哪个共享库进入驱动。[华为 OpenGL ES 接入说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/opengles/)

OpenHarmony 公开实现提供了一个解释。在 GLES2 包装层，带返回值的调用会查当前线程的函数表，找不到对应入口时可返回零。在 GLES3 包装层，代码从 EGL 获取表和线程键。两条路径的差异与这次的现象吻合。它们是用于分析的公开源码，设备上厂商驱动的具体实现仍需单独取证。[GLES2 包装层](https://github.com/openharmony/graphic_graphic_2d/blob/master/frameworks/opengl_wrapper/src/GLES2/gles2.cpp) · [GLES3 包装层](https://github.com/openharmony/graphic_graphic_2d/blob/master/frameworks/opengl_wrapper/src/GLES3/gles3.cpp)

| 调用路径 | 1.3.0 的改动 | 检查位置 |
| --- | --- | --- |
| 直接调用，如 `glGetString` | OSG 构建和应用最终链接都选择 SDK 的 `libGLESv3.so`，保留 GLES2 profile | 最终 HAP 中原生库的 `DT_NEEDED` |
| OSG 按名称查扩展函数 | OHOS 分支的 `osg::getGLExtensionFuncPtr` 改用 `eglGetProcAddress`，为 osg 目标加入 EGL 依赖 | 静态归档中对 `eglGetProcAddress` 的引用，以及最终模块的 EGL 依赖 |

另外在 Viewer 初始化前加了一次版本查询。结果为空时直接把错误交给页面，保留第一处失败的信息。独立诊断包 1.2.1 还记录直接调用与通过 EGL 查询函数地址后的结果，供后续设备对比；本次有可见画面证据的是 OSG 1.3.0。补丁和构建参数见配套编译文章。[交叉编译 OpenSceneGraph 3.6.5]({% post_url 2026-11-24-harmonyos-osg-cross-compilation %})

## 检查最后安装的包，再看设备上的像素

下面的命令从任意工作目录执行，先将 `hap` 设为刚签名的测试包，PATH 中应有鸿蒙 SDK 的 `llvm-readelf`。检查 HAP 内的最终原生模块，可以发现构建缓存或打包阶段误用了旧库。

```bash
hap="/替换为实际路径/测试包.hap"
libdir=$(mktemp -d)
unzip -p "$hap" libs/arm64-v8a/libosgprobe.so > "$libdir/libosgprobe.so"
llvm-readelf -h "$libdir/libosgprobe.so" | grep Machine
llvm-readelf -d "$libdir/libosgprobe.so" | grep NEEDED
llvm-readelf -n "$libdir/libosgprobe.so" | grep 'Build ID'
```

新版应为 AArch64，动态依赖中同时出现 `libGLESv3.so` 和 `libEGL.so`，且没有旧的 `libGLESv2.so`。本例曾用旧诊断包反查同一个依赖条件，检查按预期失败。采用静态 OSG 的包要查 `libosgprobe.so`；如果采用动态 OSG，还要查实际装入包里的 `libosg.so`。

1.3.0 在 WKI-W10 上显示了彩色立方体，页面同时报告 framebuffer 像素检查通过。渲染器在交换缓冲前读立方体中心像素，在 `eglSwapBuffers` 成功后才累计提交帧数。截图中计数为 **209**，渲染区为 **1864 × 701**，驱动返回 **Maleoon 935B / OpenGL ES 3.2**。2800 × 1840 是设备屏幕分辨率，前一个尺寸才是本次绘制区域。

这张截图验证了两项修改合用后，这台设备能完成该场景的可见绘制。两项改动没有逐项回退做设备对照，不能把恢复单独归因给某一项。持续旋转、暂停恢复、切到后台再返回，还需要连续画面或交互记录。

## 遇到类似闪退时怎么抓日志

1. 在云调试的 HiLog 页选择全部级别，清除关键词过滤，**先开始采集，再启动应用**。复现后立即导出，记下应用版本和启动时间。在导出的文件里按进程号、线程号以及渲染标签（本例为 `OsgRender` 或 `EglProbe`）定位，保留首次错误前后的上下文。[云调试日志说明](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddebug-viewlog-0000001089261141/)
2. 给渲染线程的每个边界留一条记录。先记 Surface 创建与尺寸，然后记 `eglMakeCurrent` 结果、当前 EGL 句柄、GL 版本，再记 shader 编译/链接、首帧读回和首次交换。若进程仍在，页面同步显示最后完成的阶段。
3. 如果发生原生崩溃，另取 CppCrash 的 Reason、故障线程、完整调用栈和模块 Build ID，同时保留对应 HAP 和未剥离符号的原生库。先用 `llvm-readelf -n` 匹配 Build ID，再用 `llvm-addr2line -C -f -e libosgprobe.so 0x模块相对PC` 解析故障帧。只有窗口终止日志时，把结论停在最后一个有证据的调用。[华为 CppCrash 故障分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cppcrash-guidelines/)
