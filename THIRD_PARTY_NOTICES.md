# 第三方组件声明 / Third-Party Notices

本软件（PCR 黎明界助手）在发布安装包中内嵌或使用了以下第三方组件。
这些组件的版权归各自作者所有，并分别适用其原始许可条款；本文件不改变、也不替代任何第三方组件的许可。
本软件自身业务代码的著作权归本项目作者所有，其分发不构成对下列组件许可条款的变更。

---

## 1. Python（CPython 3.14 嵌入运行时）

- **用途**：安装包内置的 Python 运行时
- **许可**：Python Software Foundation License Version 2（PSF-2.0）
- **项目主页**：https://www.python.org/
- **许可全文**：https://docs.python.org/3/license.html

## 2. PySide6 / Qt 6（含 QtWebEngine）

- **用途**：桌面客户端界面与内嵌网页视图
- **版本**：PySide6 6.12.0 / PySide6-WebEngine 6.12.0.140（含 Qt 6 运行库）
- **许可**：LGPL-3.0-only 或 GPL-2.0-only 或 GPL-3.0-only（PySide6 绑定）；Qt 组件遵循其各自 LGPLv3 / GPLv3 条款
- **项目主页**：https://www.qt.io/qt-for-python
- **许可说明**：https://www.qt.io/licensing/open-source-lgpl-obligations

> 本软件以动态链接方式使用 LGPL 组件；随包附带的 Qt 动态库可被替换或重新链接以符合 LGPL 要求。

## 3. Frida

- **用途**：设备侧动态插桩运行时（`assets/bin/rusda-server-17.15.0-android-x86_64` 与 `vendor/pyclient17` 客户端绑定）
- **版本**：frida-python 17.15.0；设备端 server 二进制基于 Frida 17.x 构建并重命名
- **许可**：wxWindows Library Licence, Version 3.1
- **项目主页**：https://github.com/frida/frida
- **许可全文**：https://github.com/frida/frida/blob/main/COPYING

> wxWindows Library Licence 3.1 基于 GNU Library General Public Licence v2（或更新版本），
> 并附有「例外条款」，允许以二进制形式、按分发者自己的条款进行链接与再分发。

## 4. Android Platform Tools（adb）

- **用途**：与 MuMu 模拟器通信、推送设备端注入服务
- **许可**：Android SDK License / Apache License 2.0（platform-tools 目录随附 NOTICE.txt）
- **项目主页**：https://developer.android.com/tools/releases/platform-tools

## 5. 其他随 Python 运行时分发的开源包

以下包随内置 Python 运行时一同分发，均按其各自上游许可（主要为 MIT / BSD / Apache-2.0 / LGPL）提供：

| 包 | 用途 | 许可（上游） |
|---|---|---|
| numpy | 数值计算 | BSD-3-Clause |
| pillow | 图像处理 | MIT-CMU |
| requests / urllib3 / certifi / idna / charset_normalizer | 网络请求 | Apache-2.0 / MIT / MPL-2.0 / BSD |
| msgpack | 消息序列化 | Apache-2.0 |
| pydantic 1.10.26 / typing_extensions | 数据校验（刷开局模块） | MIT |
| pycryptodome | 加解密（刷开局模块） | BSD-2-Clause / Public Domain |
| SQLAlchemy / greenlet | 数据库访问（刷开局模块） | MIT |
| Werkzeug / MarkupSafe | HTTP 工具（刷开局模块） | BSD-3-Clause |
| brotli | 压缩（刷开局模块） | MIT |
| dataclasses-json / marshmallow | 数据序列化（刷开局模块） | MIT |
| gtlv | 编码解析（刷开局模块） | MIT |
| UnityPy / tpk_ar / texture2ddecoder / etcpak / astc_encoder / lz4 / fsspec / attrs / archspec / fmod_toolkit / pyfmodex | 资源解包（刷开局模块） | MIT / BSD / Apache-2.0 等（见各包元数据） |
| networkx | 图算法（刷开局模块） | BSD-3-Clause |
| PuLP | ILP 求解（刷开局模块） | MIT |
| setuptools | 运行时打包元数据 | MIT |

## 6. autopcr 派生部分

- **用途**：刷开局模块与部分资产拉取逻辑派生自 autopcr 项目
- **许可**：Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International（CC BY-NC-SA 4.0）
- **项目主页**：https://github.com/cc004/autopcr
- **说明**：该部分仅限非商业个人使用；本软件不提供任何商业授权。

## 7. 游戏内素材与第三方模型

- 游戏内卡面、头像、图标等素材版权归原权利方（Cygames / 哔哩哔哩等）所有，仅用于本工具本地界面显示，不随本仓库分发。
- NN 规则插件对应的外部模型由第三方发布，仅供非商业个人使用，**不在本仓库与安装包内默认启用**。

---

*如对上述声明有异议或需更正，请通过仓库 Issues 联系维护方。*
